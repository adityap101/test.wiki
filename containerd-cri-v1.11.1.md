# Building cri

The instructions provided below specify the steps to build cri(container runtime interface) version 1.11.1, a containerd plugin implementation of Kubernetes on Linux on IBM Z for the following distributions:

* RHEL (7.3, 7.4, 7.5)
* SLES 12 SP3
* Ubuntu (16.04, 18.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

### Prerequisites:
* Docker
  * RHEL (7.3, 7.4, 7.5)
    * Instructions for installation of Docker for Rhel (7.3, 7.4, 7.5) can be found [here](https://docs.docker.com/install/linux/docker-ce/binaries/#install-static-binaries).
  * SLES 12 SP3
    * Instructions for installation of Docker for SLES 12 SP3 can be found [here](https://docs.docker.com/install/linux/docker-ce/binaries/#install-static-binaries).
  * Ubuntu (16.04, 18.04)
    * Instructions for installation of Docker for Ubuntu (16.04, 18.04) can be found [here](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-repository).

_**Note:**_ Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix.

### Step 1: Install the Dependencies

   * RHEL (7.3, 7.4, 7.5)
   ```sh  
     sudo yum install libseccomp-devel btrfs-progs-devel socat git make gcc pkgconfig glibc-static iptables libtool
     sudo ln -s /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
   ```

   * SLES 12 SP3
   ```sh  
     sudo zypper install libseccomp-devel btrfsprogs libbtrfs-devel socat git make gcc pkg-config glibc-devel-static iptables libtool
     sudo ln -s /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
   ```

   * Ubuntu (16.04, 18.04)
   ```sh  
     sudo apt-get update
     sudo apt-get install libseccomp-dev btrfs-tools socat git make gcc iptables pkg-config
   ```

   * Go
     -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)

### Step 2: Build and install cri

   * Setup Environment variable to build the package
   ```sh
     export GOPATH=/<source_root>/
     export PATH=$PATH:$GOPATH/bin
     export PATH=$PATH:/usr/sbin/:/usr/local/sbin/ ## For SLES 12 SP3
   ```

   * Build libseccomp dependency **(RHEL and SLES)**
   ```sh
     git clone https://github.com/seccomp/libseccomp.git $GOPATH/src/github.com/seccomp/libseccomp
     cd $GOPATH/src/github.com/seccomp/libseccomp
     git checkout v2.3.3
     ./autogen.sh
     ./configure
     make
     sudo make install
   ```

   * Download containerd/cri
   ```sh
     git clone https://github.com/containerd/cri $GOPATH/src/github.com/containerd/cri
     cd $GOPATH/src/github.com/containerd/cri
     git checkout v1.11.1
   ```

   * Make changes to `$GOPATH/src/github.com/containerd/cri/vendor/github.com/containerd/containerd/platforms/platforms.go`

     ```diff
     @@ -146,7 +146,7 @@ type matcher struct {
      func (m *matcher) Match(platform specs.Platform) bool {
             normalized := Normalize(platform)
             return m.OS == normalized.OS &&
     -               m.Architecture == normalized.Architecture &&
     +               //m.Architecture == normalized.Architecture &&
                     m.Variant == normalized.Variant
      }
     ```
   
   * Build containerd/cri
   ```sh
     cd $GOPATH/src/github.com/containerd/cri
     make install.deps
     make
     sudo make install
   ```
   _**Note:**_
        _The message `make: go: Command not found` is observed during the build and it can be ignored._

### Step 3: Testing (Optional)

   * Make changes to `$GOPATH/src/github.com/containerd/cri/Makefile`

     ```diff
     @@ -106,7 +106,7 @@ $(BUILD_DIR)/containerd: $(SOURCES) $(PLUGIN_SOURCES)
     				$(PROJECT)/cmd/containerd

      test:
     -       $(GO) test -timeout=10m -race ./pkg/... \
     +       $(GO) test -timeout=10m ./pkg/... \
     				-tags '$(BUILD_TAGS)' \
     				-ldflags '$(GO_LDFLAGS)' \
     				-gcflags '$(GO_GCFLAGS)'
     ```
	 
   * **(RHEL only)** Make changes to file `$GOPATH/src/github.com/containerd/cri/vendor/github.com/opencontainers/selinux/go-selinux/selinux.go` as per patch given below. After making changes, rename it to `$GOPATH/src/github.com/containerd/cri/vendor/github.com/opencontainers/selinux/go-selinux/selinux_linux.go` 
   
     ```diff
	 @@ -1,13 +1,16 @@
	 -// +build linux
	 +// +build selinux,linux
	  
	  package selinux
 
	  import (
	  "bufio"
	 +"bytes"
	  "crypto/rand"
	  "encoding/binary"
	 +"errors"
	  "fmt"
	  "io"
	 +"io/ioutil"
	  "os"
	  "path/filepath"
	  "regexp"
	 @@ -23,14 +26,16 @@ const (
	  // Permissive constant to indicate SELinux is in permissive mode
	  Permissive = 0
	  // Disabled constant to indicate SELinux is disabled
	 -Disabled         = -1
	 +Disabled = -1
	 +
	  selinuxDir       = "/etc/selinux/"
	  selinuxConfig    = selinuxDir + "config"
	 +selinuxfsMount   = "/sys/fs/selinux"
	  selinuxTypeTag   = "SELINUXTYPE"
	  selinuxTag       = "SELINUX"
	 -selinuxPath      = "/sys/fs/selinux"
	  xattrNameSelinux = "security.selinux"
	  stRdOnly         = 0x01
	 +selinuxfsMagic   = 0xf97cff8c
	  )
 
	  type selinuxState struct {
	 @@ -43,7 +48,13 @@ type selinuxState struct {
	  }
	  
	  var (
	 +// ErrMCSAlreadyExists is returned when trying to allocate a duplicate MCS.
	 +ErrMCSAlreadyExists = errors.New("MCS label already exists")
	 +// ErrEmptyPath is returned when an empty path has been specified.
	 +ErrEmptyPath = errors.New("empty path")
	 +
	  assignRegex = regexp.MustCompile(`^([^=]+)=(.*)$`)
	 +roFileLabel string
	  state       = selinuxState{
	  mcsList: make(map[string]bool),
	  }
	 @@ -91,49 +102,93 @@ func (s *selinuxState) setSELinuxfs(selinuxfs string) string {
	  return s.selinuxfs
	  }
 
	 -func (s *selinuxState) getSELinuxfs() string {
	 -s.Lock()
	 -selinuxfs := s.selinuxfs
	 -selinuxfsSet := s.selinuxfsSet
	 -s.Unlock()
	 -if selinuxfsSet {
	 -return selinuxfs
	 +func verifySELinuxfsMount(mnt string) bool {
	 +var buf syscall.Statfs_t
	 +for {
	 +err := syscall.Statfs(mnt, &buf)
	 +if err == nil {
	 +break
	 +}
	 +if err == syscall.EAGAIN {
	 +continue
	 +}
	 +return false
	 +}
	 +if uint32(buf.Type) != uint32(selinuxfsMagic) {
	 +return false
	 +}
	 +if (buf.Flags & stRdOnly) != 0 {
	 +return false
	 +}
	 +
	 +return true
	 +}
	 +
	 +func findSELinuxfs() string {
	 +// fast path: check the default mount first
	 +if verifySELinuxfsMount(selinuxfsMount) {
	 +return selinuxfsMount
	 +}
	 +
	 +// check if selinuxfs is available before going the slow path
	 +fs, err := ioutil.ReadFile("/proc/filesystems")
	 +if err != nil {
	 +return ""
	 +}
	 +if !bytes.Contains(fs, []byte("\tselinuxfs\n")) {
	 +return ""
	  }
 
	 -selinuxfs = ""
	 +// slow path: try to find among the mounts
	  f, err := os.Open("/proc/self/mountinfo")
	  if err != nil {
	 -return selinuxfs
	 +return ""
	  }
	  defer f.Close()
	  
	  scanner := bufio.NewScanner(f)
	 -for scanner.Scan() {
	 -txt := scanner.Text()
	 -// Safe as mountinfo encodes mountpoints with spaces as \040.
	 -sepIdx := strings.Index(txt, " - ")
	 -if sepIdx == -1 {
	 -continue
	 +for {
	 +mnt := findSELinuxfsMount(scanner)
	 +if mnt == "" { // error or not found
	 +return ""
	 +}
	 +if verifySELinuxfsMount(mnt) {
	 +return mnt
	  }
	 -if !strings.Contains(txt[sepIdx:], "selinuxfs") {
	 +}
	 +}
	 +
	 +// findSELinuxfsMount returns a next selinuxfs mount point found,
	 +// if there is one, or an empty string in case of EOF or error.
	 +func findSELinuxfsMount(s *bufio.Scanner) string {
	 +for s.Scan() {
	 +txt := s.Text()
	 +// The first field after - is fs type.
	 +// Safe as spaces in mountpoints are encoded as \040
	 +if !strings.Contains(txt, " - selinuxfs ") {
	  continue
	  }
	 -fields := strings.Split(txt, " ")
	 -if len(fields) < 5 {
	 +const mPos = 5 // mount point is 5th field
	 +fields := strings.SplitN(txt, " ", mPos+1)
	 +if len(fields) < mPos+1 {
	  continue
	  }
	 -selinuxfs = fields[4]
	 -break
	 +return fields[mPos-1]
	  }
	  
	 -if selinuxfs != "" {
	 -var buf syscall.Statfs_t
	 -syscall.Statfs(selinuxfs, &buf)
	 -if (buf.Flags & stRdOnly) == 1 {
	 -selinuxfs = ""
	 -}
	 +return ""
	 +}
	 +
	 +func (s *selinuxState) getSELinuxfs() string {
	 +s.Lock()
	 +selinuxfs := s.selinuxfs
	 +selinuxfsSet := s.selinuxfsSet
	 +s.Unlock()
	 +if selinuxfsSet {
	 +return selinuxfs
	  }
	 -return s.setSELinuxfs(selinuxfs)
	 +
	 +return s.setSELinuxfs(findSELinuxfs())
	  }
 
	  // getSelinuxMountPoint returns the path to the mountpoint of an selinuxfs
	 @@ -150,7 +205,7 @@ func GetEnabled() bool {
	  return state.getEnabled()
	  }
 
	 -func readConfig(target string) (value string) {
	 +func readConfig(target string) string {
	  var (
	  val, key string
	  bufin    *bufio.Reader
	 @@ -192,30 +247,42 @@ func readConfig(target string) (value string) {
	  }
 
	  func getSELinuxPolicyRoot() string {
	 -return selinuxDir + readConfig(selinuxTypeTag)
	 +return filepath.Join(selinuxDir, readConfig(selinuxTypeTag))
	  }
 
	 -func readCon(name string) (string, error) {
	 -var val string
	 +func readCon(fpath string) (string, error) {
	 +if fpath == "" {
	 +return "", ErrEmptyPath
	 +}
 
	 -in, err := os.Open(name)
	 +in, err := os.Open(fpath)
	  if err != nil {
	  return "", err
	  }
	  defer in.Close()
 
	 -_, err = fmt.Fscanf(in, "%s", &val)
	 -return val, err
	 +var retval string
	 +if _, err := fmt.Fscanf(in, "%s", &retval); err != nil {
	 +return "", err
	 +}
	 +return strings.Trim(retval, "\x00"), nil
	  }
 
	  // SetFileLabel sets the SELinux label for this path or returns an error.
	 -func SetFileLabel(path string, label string) error {
	 -return lsetxattr(path, xattrNameSelinux, []byte(label), 0)
	 +func SetFileLabel(fpath string, label string) error {
	 +if fpath == "" {
	 +return ErrEmptyPath
	 +}
	 +return lsetxattr(fpath, xattrNameSelinux, []byte(label), 0)
	  }
	  
	  // FileLabel returns the SELinux label for this path or returns an error.
	 -func FileLabel(path string) (string, error) {
	 -label, err := lgetxattr(path, xattrNameSelinux)
	 +func FileLabel(fpath string) (string, error) {
	 +if fpath == "" {
	 +return "", ErrEmptyPath
	 +}
	 +
	 +label, err := lgetxattr(fpath, xattrNameSelinux)
	  if err != nil {
	  return "", err
	  }
	 @@ -260,8 +327,12 @@ func ExecLabel() (string, error) {
	  return readCon(fmt.Sprintf("/proc/self/task/%d/attr/exec", syscall.Gettid()))
	  }
 
	 -func writeCon(name string, val string) error {
	 -out, err := os.OpenFile(name, os.O_WRONLY, 0)
	 +func writeCon(fpath string, val string) error {
	 +if fpath == "" {
	 +return ErrEmptyPath
	 +}
	 +
	 +out, err := os.OpenFile(fpath, os.O_WRONLY, 0)
	  if err != nil {
	  return err
	  }
	 @@ -276,6 +347,37 @@ func writeCon(name string, val string) error {
	  }
	  
	  /*
	 +CanonicalizeContext takes a context string and writes it to the kernel
	 +the function then returns the context that the kernel will use.  This function
	 +can be used to see if two contexts are equivalent
	 +*/
	 +func CanonicalizeContext(val string) (string, error) {
	 +return readWriteCon(filepath.Join(getSelinuxMountPoint(), "context"), val)
	 +}
	 +
	 +func readWriteCon(fpath string, val string) (string, error) {
	 +if fpath == "" {
	 +return "", ErrEmptyPath
	 +}
	 +f, err := os.OpenFile(fpath, os.O_RDWR, 0)
	 +if err != nil {
	 +return "", err
	 +}
	 +defer f.Close()
	 +
	 +_, err = f.Write([]byte(val))
	 +if err != nil {
	 +return "", err
	 +}
	 +
	 +var retval string
	 +if _, err := fmt.Fscanf(f, "%s", &retval); err != nil {
	 +return "", err
	 +}
	 +return strings.Trim(retval, "\x00"), nil
	 +}
	 +
	 +/*
	  SetExecLabel sets the SELinux label that the kernel will use for any programs
	  that are executed by the current process thread, or an error.
	  */
	 @@ -285,7 +387,10 @@ func SetExecLabel(label string) error {
	  
	  // Get returns the Context as a string
	  func (c Context) Get() string {
	 -return fmt.Sprintf("%s:%s:%s:%s", c["user"], c["role"], c["type"], c["level"])
	 +if c["level"] != "" {
	 +return fmt.Sprintf("%s:%s:%s:%s", c["user"], c["role"], c["type"], c["level"])
	 +}
	 +return fmt.Sprintf("%s:%s:%s", c["user"], c["role"], c["type"])
	  }
	  
	  // NewContext creates a new Context struct from the specified label
	 @@ -297,7 +402,9 @@ func NewContext(label string) Context {
	  c["user"] = con[0]
	  c["role"] = con[1]
	  c["type"] = con[2]
	 -c["level"] = con[3]
	 +if len(con) > 3 {
	 +c["level"] = con[3]
	 +}
	  }
	  return c
	  }
	 @@ -306,12 +413,14 @@ func NewContext(label string) Context {
	  func ReserveLabel(label string) {
	  if len(label) != 0 {
	  con := strings.SplitN(label, ":", 4)
	 -mcsAdd(con[3])
	 +if len(con) > 3 {
	 +mcsAdd(con[3])
	 +}
	  }
	  }
 
	  func selinuxEnforcePath() string {
	 -return fmt.Sprintf("%s/enforce", selinuxPath)
	 +return fmt.Sprintf("%s/enforce", getSelinuxMountPoint())
	  }
	  
	  // EnforceMode returns the current SELinux mode Enforcing, Permissive, Disabled
	 @@ -354,16 +463,22 @@ func DefaultEnforceMode() int {
	  }
	  
	  func mcsAdd(mcs string) error {
	 +if mcs == "" {
	 +return nil
	 +}
	  state.Lock()
	  defer state.Unlock()
	  if state.mcsList[mcs] {
	 -return fmt.Errorf("MCS Label already exists")
	 +return ErrMCSAlreadyExists
	  }
	  state.mcsList[mcs] = true
	  return nil
	  }
	  
	  func mcsDelete(mcs string) {
	 +if mcs == "" {
	 +return
	 +}
	  state.Lock()
	  defer state.Unlock()
	  state.mcsList[mcs] = false
	 @@ -424,14 +539,14 @@ Allowing it to be used by another process.
	  func ReleaseLabel(label string) {
	  if len(label) != 0 {
	  con := strings.SplitN(label, ":", 4)
	 -mcsDelete(con[3])
	 +if len(con) > 3 {
	 +mcsDelete(con[3])
	 +}
	  }
	  }
	 	  
	 -var roFileLabel string
	 -
	  // ROFileLabel returns the specified SELinux readonly file label
	 -func ROFileLabel() (fileLabel string) {
	 +func ROFileLabel() string {
	  return roFileLabel
	  }
	  
	 @@ -497,23 +612,25 @@ func ContainerLabels() (processLabel string, fileLabel string) {
	  roFileLabel = fileLabel
	  }
	  exit:
	 -mcs := uniqMcs(1024)
	  scon := NewContext(processLabel)
	 -scon["level"] = mcs
	 -processLabel = scon.Get()
	 -scon = NewContext(fileLabel)
	 -scon["level"] = mcs
	 -fileLabel = scon.Get()
	 +if scon["level"] != "" {
	 +mcs := uniqMcs(1024)
	 +scon["level"] = mcs
	 +processLabel = scon.Get()
	 +scon = NewContext(fileLabel)
	 +scon["level"] = mcs
	 +fileLabel = scon.Get()
	 +}
	  return processLabel, fileLabel
	  }
	  
	  // SecurityCheckContext validates that the SELinux label is understood by the kernel
	  func SecurityCheckContext(val string) error {
	 -return writeCon(fmt.Sprintf("%s.context", selinuxPath), val)
	 +return writeCon(fmt.Sprintf("%s/context", getSelinuxMountPoint()), val)
	  }
 
	  /*
	 -CopyLevel returns a label with the MLS/MCS level from src label replaces on
	 +CopyLevel returns a label with the MLS/MCS level from src label replaced on
	  the dest label.
	  */
	  func CopyLevel(src, dest string) (string, error) {
	 @@ -536,20 +653,26 @@ func CopyLevel(src, dest string) (string, error) {
	  
	  // Prevent users from relabing system files
	  func badPrefix(fpath string) error {
	 -var badprefixes = []string{"/usr"}
	 +if fpath == "" {
	 +return ErrEmptyPath
	 +}
 
	 -for _, prefix := range badprefixes {
	 -if fpath == prefix || strings.HasPrefix(fpath, fmt.Sprintf("%s/", prefix)) {
	 +badPrefixes := []string{"/usr"}
	 +for _, prefix := range badPrefixes {
	 +if strings.HasPrefix(fpath, prefix) {
	  return fmt.Errorf("relabeling content in %s is not allowed", prefix)
	  }
	  }
	  return nil
	  }
 
	 -// Chcon changes the fpath file object to the SELinux label label.
	 -// If the fpath is a directory and recurse is true Chcon will walk the
	 -// directory tree setting the label
	 +// Chcon changes the `fpath` file object to the SELinux label `label`.
	 +// If `fpath` is a directory and `recurse`` is true, Chcon will walk the
	 +// directory tree setting the label.
	  func Chcon(fpath string, label string, recurse bool) error {
	 +if fpath == "" {
	 +return ErrEmptyPath
	 +}
	  if label == "" {
	  return nil
	  }
	 @@ -568,7 +691,7 @@ func Chcon(fpath string, label string, recurse bool) error {
	  }
	  
	  // DupSecOpt takes an SELinux process label and returns security options that
	 -// can will set the SELinux Type and Level for future container processes
	 +// can be used to set the SELinux Type and Level for future container processes.
	  func DupSecOpt(src string) []string {
	  if src == "" {
	  return nil
	 @@ -576,18 +699,23 @@ func DupSecOpt(src string) []string {
	  con := NewContext(src)
	  if con["user"] == "" ||
	  con["role"] == "" ||
	 -con["type"] == "" ||
	 -con["level"] == "" {
	 +con["type"] == "" {
	  return nil
	  }
	 -return []string{"user:" + con["user"],
	 +dup := []string{"user:" + con["user"],
	  "role:" + con["role"],
	  "type:" + con["type"],
	 -"level:" + con["level"]}
	 +}
	 +
	 +if con["level"] != "" {
	 +dup = append(dup, "level:"+con["level"])
	 +}
	 +
	 +return dup
	  }
 
	 -// DisableSecOpt returns a security opt that can be used to disabling SELinux
	 -// labeling support for future container processes
	 +// DisableSecOpt returns a security opt that can be used to disable SELinux
	 +// labeling support for future container processes.
	  func DisableSecOpt() []string {
	  return []string{"disable"}
	  }
     ```
   
   * **(RHEL only)** Create new file `$GOPATH/src/github.com/containerd/cri/vendor/github.com/opencontainers/selinux/go-selinux/selinux_stub.go` with below code.
	 ```bash 
	 // +build !selinux
	  package selinux
	  import (
	 	"errors"
	 )
	  const (
	 	// Enforcing constant indicate SELinux is in enforcing mode
	 	Enforcing = 1
	 	// Permissive constant to indicate SELinux is in permissive mode
	 	Permissive = 0
	 	// Disabled constant to indicate SELinux is disabled
	 	Disabled = -1
	 )
	  var (
	 	// ErrMCSAlreadyExists is returned when trying to allocate a duplicate MCS.
	 	ErrMCSAlreadyExists = errors.New("MCS label already exists")
	 	// ErrEmptyPath is returned when an empty path has been specified.
	 	ErrEmptyPath = errors.New("empty path")
	 )
	  // Context is a representation of the SELinux label broken into 4 parts
	 type Context map[string]string
	  // SetDisabled disables selinux support for the package
	 func SetDisabled() {
	 	return
	 }
	  // GetEnabled returns whether selinux is currently enabled.
	 func GetEnabled() bool {
	 	return false
	 }
	  // SetFileLabel sets the SELinux label for this path or returns an error.
	 func SetFileLabel(fpath string, label string) error {
	 	return nil
	 }
	  // FileLabel returns the SELinux label for this path or returns an error.
	 func FileLabel(fpath string) (string, error) {
	 	return "", nil
	 }
	  /*
	 SetFSCreateLabel tells kernel the label to create all file system objects
	 created by this task. Setting label="" to return to default.
	 */
	 func SetFSCreateLabel(label string) error {
	 	return nil
	 }
	  /*
	 FSCreateLabel returns the default label the kernel which the kernel is using
	 for file system objects created by this task. "" indicates default.
	 */
	 func FSCreateLabel() (string, error) {
	 	return "", nil
	 }
	  // CurrentLabel returns the SELinux label of the current process thread, or an error.
	 func CurrentLabel() (string, error) {
	 	return "", nil
	 }
	  // PidLabel returns the SELinux label of the given pid, or an error.
	 func PidLabel(pid int) (string, error) {
	 	return "", nil
	 }
	  /*
	 ExecLabel returns the SELinux label that the kernel will use for any programs
	 that are executed by the current process thread, or an error.
	 */
	 func ExecLabel() (string, error) {
	 return "", nil
	 }
	  /*
	 CanonicalizeContext takes a context string and writes it to the kernel
	 the function then returns the context that the kernel will use.  This function
	 can be used to see if two contexts are equivalent
	 */
	 func CanonicalizeContext(val string) (string, error) {
	 	return "", nil
	 }
	  /*
	 SetExecLabel sets the SELinux label that the kernel will use for any programs
	 that are executed by the current process thread, or an error.
	 */
	 func SetExecLabel(label string) error {
	 	return nil
	 }
	  // Get returns the Context as a string
	 func (c Context) Get() string {
	 	return ""
	 }
	  // NewContext creates a new Context struct from the specified label
	 func NewContext(label string) Context {
	 	c := make(Context)
	 	return c
	 }
	  // ReserveLabel reserves the MLS/MCS level component of the specified label
	 func ReserveLabel(label string) {
	 	return
	 }
	  // EnforceMode returns the current SELinux mode Enforcing, Permissive, Disabled
	 func EnforceMode() int {
	 	return Disabled
	 }
	  /*
	 SetEnforceMode sets the current SELinux mode Enforcing, Permissive.
	 Disabled is not valid, since this needs to be set at boot time.
	 */
	 func SetEnforceMode(mode int) error {
	 	return nil
	 }
	  /*
	 DefaultEnforceMode returns the systems default SELinux mode Enforcing,
	 Permissive or Disabled. Note this is is just the default at boot time.
	 EnforceMode tells you the systems current mode.
	 */
	 func DefaultEnforceMode() int {
	 	return Disabled
	 }
	  /*
	 ReleaseLabel will unreserve the MLS/MCS Level field of the specified label.
	 Allowing it to be used by another process.
	 */
	 func ReleaseLabel(label string) {
	 	return
	 }
	  // ROFileLabel returns the specified SELinux readonly file label
	 func ROFileLabel() string {
	 	return ""
	 }
	  /*
	 ContainerLabels returns an allocated processLabel and fileLabel to be used for
	 container labeling by the calling process.
	 */
	 func ContainerLabels() (processLabel string, fileLabel string) {
	 	return "", ""
	 }
	  // SecurityCheckContext validates that the SELinux label is understood by the kernel
	 func SecurityCheckContext(val string) error {
	 	return nil
	 }
	  /*
	 CopyLevel returns a label with the MLS/MCS level from src label replaced on
	 the dest label.
	 */
	 func CopyLevel(src, dest string) (string, error) {
	 	return "", nil
	 }
	  // Chcon changes the `fpath` file object to the SELinux label `label`.
	 // If `fpath` is a directory and `recurse`` is true, Chcon will walk the
	 // directory tree setting the label.
	 func Chcon(fpath string, label string, recurse bool) error {
	 	return nil
	 }
	  // DupSecOpt takes an SELinux process label and returns security options that
	 // can be used to set the SELinux Type and Level for future container processes.
	 func DupSecOpt(src string) []string {
	 	return nil
	 }
	  // DisableSecOpt returns a security opt that can be used to disable SELinux
	 // labeling support for future container processes.
	 func DisableSecOpt() []string {
	 	return []string{"disable"}
	 }
	 ```
	 
   * **(RHEL only)** Make changes to file `$GOPATH/src/github.com/containerd/cri/pkg/server/helpers.go` 
   
     ```diff
     @@ -21,6 +18,7 @@ import (
      "fmt"
      "path"
      "path/filepath"
     +"regexp"
      "strconv"
      "strings"
 
     @@ -370,11 +368,16 @@ func initSelinuxOpts(selinuxOpt *runtime.SELinuxOption) (string, string, error)
      // Should ignored selinuxOpts if they are incomplete.
      if selinuxOpt.GetUser() == "" ||
      selinuxOpt.GetRole() == "" ||
     -selinuxOpt.GetType() == "" ||
     -selinuxOpt.GetLevel() == "" {
     +selinuxOpt.GetType() == "" {
      return "", "", nil
      }
 
     +// make sure the format of "level" is correct.
     +ok, err := checkSelinuxLevel(selinuxOpt.GetLevel())
     +if err != nil || !ok {
     +return "", "", err
     +}
     +
      labelOpts := fmt.Sprintf("%s:%s:%s:%s",
      selinuxOpt.GetUser(),
      selinuxOpt.GetRole(),
     @@ -383,6 +386,18 @@ func initSelinuxOpts(selinuxOpt *runtime.SELinuxOption) (string, string, error)
      return label.InitLabels(selinux.DupSecOpt(labelOpts))
      }
 
     +func checkSelinuxLevel(level string) (bool, error) {
     +if len(level) == 0 {
     +return true, nil
     +}
     +
     +matched, err := regexp.MatchString(`^s\d(-s\d)??(:c\d{1,4}((.c\d{1,4})?,c\d{1,4})*(.c\d{1,4})?(,c\d{1,4}(.c\d{1,4})?)*)?$`, level)
     +if err != nil || !matched {
     +return false, fmt.Errorf("the format of 'level' %q is not correct: %v", level, err)
     +}
     +return true, nil
     +}
     +
      // isInCRIMounts checks whether a destination is in CRI mount list.
      func isInCRIMounts(dst string, mounts []*runtime.Mount) bool {
      for _, m := range mounts {
     ```
	
   * **(RHEL only)** Make changes to file `$GOPATH/src/github.com/containerd/cri/pkg/server/helpers_selinux_test.go` 
     ```diff
     @@ -19,6 +16,7 @@ limitations under the License.
      package server
 
      import (
     +"strings"
      "testing"
 
      "github.com/opencontainers/selinux/go-selinux"
     @@ -35,6 +33,7 @@ func TestInitSelinuxOpts(t *testing.T) {
      selinuxOpt   *runtime.SELinuxOption
      processLabel string
      mountLabels  []string
     +expectErr    bool
      }{
      "Should return empty strings for processLabel and mountLabel when selinuxOpt is nil": {
      selinuxOpt:   nil,
     @@ -61,12 +60,108 @@ func TestInitSelinuxOpts(t *testing.T) {
      processLabel: "user_u:user_r:user_t:s0:c1,c2",
      mountLabels:  []string{"user_u:object_r:container_file_t:s0:c1,c2", "user_u:object_r:svirt_sandbox_file_t:s0:c1,c2"},
      },
     +"Should be resolved correctly when selinuxOpt has been initialized with level=''": {
     +selinuxOpt: &runtime.SELinuxOption{
     +User:  "user_u",
     +Role:  "user_r",
     +Type:  "user_t",
     +Level: "",
     +},
     +processLabel: "user_u:user_r:user_t:s0",
     +mountLabels:  []string{"user_u:object_r:container_file_t:s0", "user_u:object_r:svirt_sandbox_file_t:s0"},
     +},
     +"Should return error when the format of 'level' is not correct": {
     +selinuxOpt: &runtime.SELinuxOption{
     +User:  "user_u",
     +Role:  "user_r",
     +Type:  "user_t",
     +Level: "s0,c1,c2",
     +},
     +expectErr: true,
     +},
      } {
      t.Run(desc, func(t *testing.T) {
      processLabel, mountLabel, err := initSelinuxOpts(test.selinuxOpt)
     -assert.NoError(t, err)
     -assert.Equal(t, test.processLabel, processLabel)
     -assert.Contains(t, test.mountLabels, mountLabel)
     +if test.expectErr {
     +assert.Error(t, err)
     +} else {
     +assert.NoError(t, err)
     +if test.selinuxOpt == nil || test.selinuxOpt.Level != "" {
     +assert.Equal(t, test.processLabel, processLabel)
     +assert.Contains(t, test.mountLabels, mountLabel)
     +} else {
     +assert.Equal(t, 0, strings.LastIndex(processLabel, test.processLabel))
     +contain := strings.LastIndex(mountLabel, test.mountLabels[0]) == 0 ||
     +strings.LastIndex(mountLabel, test.mountLabels[1]) == 0
     +assert.True(t, contain)
     +}
     +}
     +})
     +}
     +}
     +
     +func TestCheckSelinuxLevel(t *testing.T) {
     +for desc, test := range map[string]struct {
     +level     string
     +expectErr bool
     +}{
     +"s0": {
     +level: "s0",
     +},
     +"s0-s0": {
     +level: "s0-s0",
     +},
     +"s0:c0": {
     +level: "s0:c0",
     +},
     +"s0:c0.c3": {
     +level: "s0:c0.c3",
     +},
     +"s0:c0,c3": {
     +level: "s0:c0,c3",
     +},
     +"s0-s0:c0,c3": {
     +level: "s0-s0:c0,c3",
     +},
     +"s0-s0:c0,c3.c6": {
     +level: "s0-s0:c0,c3.c6",
     +},
     +"s0-s0:c0,c3.c6,c8.c10": {
     +level: "s0-s0:c0,c3.c6,c8.c10",
     +},
     +"s0-s0:c0,c3.c6,c8,c10": {
     +level: "s0-s0:c0,c3.c6",
     +},
     +"s0,c0,c3": {
     +level:     "s0,c0,c3",
     +expectErr: true,
     +},
     +"s0:c0.c3.c6": {
     +level:     "s0:c0.c3.c6",
     +expectErr: true,
     +},
     +"s0-s0,c0,c3": {
     +level:     "s0-s0,c0,c3",
     +expectErr: true,
     +},
     +"s0-s0:c0.c3.c6": {
     +level:     "s0-s0:c0.c3.c6",
     +expectErr: true,
     +},
     +"s0-s0:c0,c3.c6.c8": {
     +level:     "s0-s0:c0,c3.c6.c8",
     +expectErr: true,
     +},
     +} {
     +t.Run(desc, func(t *testing.T) {
     +ok, err := checkSelinuxLevel(test.level)
     +if test.expectErr {
     +assert.Error(t, err)
     +assert.False(t, ok)
     +} else {
     +assert.NoError(t, err)
     +assert.True(t, ok)
     +}
      })
      }
      }
     ```
	
   * **(RHEL only)** Make changes to file `$GOPATH/src/github.com/containerd/cri/vendor.conf` 
	
	 ```diff
     @@ -40,7 +40,7 @@ github.com/opencontainers/image-spec v1.0.1
      github.com/opencontainers/runc 69663f0bd4b60df09991c08812a60108003fa340
      github.com/opencontainers/runtime-spec v1.0.1
      github.com/opencontainers/runtime-tools 6073aff4ac61897f75895123f7e24135204a404d
     -github.com/opencontainers/selinux 4a2974bf1ee960774ffd517717f1f45325af0206
     +github.com/opencontainers/selinux b6fa367ed7f534f9ba25391cc2d467085dbb445a
      github.com/pkg/errors v0.8.0
      github.com/pmezard/go-difflib v1.0.0
      github.com/prometheus/client_golang f4fb1b73fb099f396a7f0036bf86aa8def4ed823
	 ```

   * **(RHEL only)** Make changes to file `$GOPATH/src/github.com/containerd/cri/vendor/github.com/opencontainers/selinux/go-selinux/label/label_selinux.go` 
	 
     ```diff
     @@ -49,8 +49,10 @@ func InitLabels(options []string) (string, string, error) {
      mcon[con[0]] = con[1]
      }
      }
     +_ = ReleaseLabel(processLabel)
      processLabel = pcon.Get()
      mountLabel = mcon.Get()
     +_ = ReserveLabel(processLabel)
      }
      return processLabel, mountLabel, nil
      }
     @@ -85,9 +87,6 @@ func FormatMountLabel(src, mountLabel string) string {
      // SetProcessLabel takes a process label and tells the kernel to assign the
      // label to the next program executed by the current process.
      func SetProcessLabel(processLabel string) error {
     -if processLabel == "" {
     -return nil
     -}
      return selinux.SetExecLabel(processLabel)
      }
 
     @@ -131,7 +130,7 @@ func Relabel(path string, fileLabel string, shared bool) error {
      return nil
      }
 
     -exclude_paths := map[string]bool{"/": true, "/usr": true, "/etc": true}
     +exclude_paths := map[string]bool{"/": true, "/usr": true, "/etc": true, "/tmp": true, "/home": true, "/run": true, "/var": true, "/root": true}
      if exclude_paths[path] {
      return fmt.Errorf("SELinux relabeling of %s is not allowed", path)
      }
	 ```

   * **(RHEL only)** Make changes to file `$GOPATH/src/github.com/containerd/cri/vendor/github.com/opencontainers/selinux/go-selinux/xattrs.go` 	 
	 
	 ```diff
     @@ -1,4 +1,4 @@
     -// +build linux
     +// +build selinux,linux
 
      package selinux
	 ```

   * Run test cases
   ```sh
     cd $GOPATH/src/github.com/containerd/cri/
     make test
     make test-integration   # Integration Test suit
     make test-cri           # Validation Test suit
   ```

   _**Note:**_  
   * _Below are the two Integration tests which are failing as images being used for this tests are not multi-arch supported:_  
        `TestVolumeCopyUp`  
        `TestVolumeOwnership` 

   * _There are 3 Validation tests from below mentioned modules are failing as images being used for this tests are not multi-arch supported :_  
        `Security Context`   
        `Streaming`  
	  
#### References: 
https://github.com/containerd/cri
