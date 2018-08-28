# Building cri

The instructions provided below specify the steps to build cri(container runtime interface) version 1.0.5, a containerd plugin implementation of Kubernetes on Linux on IBM Z for the following distributions:

* RHEL (7.3, 7.4, 7.5)
* SLES 12 SP3
* Ubuntu (16.04, 18.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Install the Dependencies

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

#### Step 2: Build and install containerd/cri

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
     git checkout v1.0.5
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

#### Step 3: Testing (Optional)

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
	 
   * rename file from `vendor/github.com/opencontainers/selinux/go-selinux/selinux.go` to `vendor/github.com/opencontainers/selinux/go-selinux/selinux_linux.go` **(RHEL only)**
   
   * create new file `vendor/github.com/opencontainers/selinux/go-selinux/selinux_stub.go` having below code **(RHEL only)**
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
	 
   * Make changes to following following files which are required to run SELinux module validation test **(RHEL only)**
   
     ```diff
	 diff --git a/pkg/server/helpers.go b/pkg/server/helpers.go
     index b09f281..16bd1e1 100644
     --- a/pkg/server/helpers.go
     +++ b/pkg/server/helpers.go
     @@ -1,12 +1,9 @@
     /*
     Copyright 2017 The Kubernetes Authors.
     -
     Licensed under the Apache License, Version 2.0 (the "License");
     you may not use this file except in compliance with the License.
      You may obtain a copy of the License at
     -
          http://www.apache.org/licenses/LICENSE-2.0
     -
      Unless required by applicable law or agreed to in writing, software
      distributed under the License is distributed on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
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
     ```diff
     diff --git a/pkg/server/helpers_selinux_test.go b/pkg/server/helpers_selinux_test.go
     index 235dcff..9d83613 100644
     --- a/pkg/server/helpers_selinux_test.go
     +++ b/pkg/server/helpers_selinux_test.go
     @@ -2,13 +2,10 @@
 
      /*
      Copyright 2017 The Kubernetes Authors.
     -
      Licensed under the Apache License, Version 2.0 (the "License");
      you may not use this file except in compliance with the License.
      You may obtain a copy of the License at
     -
          http://www.apache.org/licenses/LICENSE-2.0
     -
      Unless required by applicable law or agreed to in writing, software
      distributed under the License is distributed on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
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
	 
	 ```diff
	 diff --git a/vendor.conf b/vendor.conf
     index 437f2a3..494c012 100644
     --- a/vendor.conf
     +++ b/vendor.conf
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
	 
     ```diff
	 diff --git a/vendor/github.com/opencontainers/selinux/go-selinux/label/label_selinux.go b/vendor/github.com/opencontainers/selinux/go-selinux/label/label_selinux.go
     index 569dcf0..f0a055b 100644
     --- a/vendor/github.com/opencontainers/selinux/go-selinux/label/label_selinux.go
     +++ b/vendor/github.com/opencontainers/selinux/go-selinux/label/label_selinux.go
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
	 
	 ```diff
	 diff --git a/vendor/github.com/opencontainers/selinux/go-selinux/xattrs.go b/vendor/github.com/opencontainers/selinux/go-selinux/xattrs.go
     index 7f2ef85..67a9d8e 100644
     --- a/vendor/github.com/opencontainers/selinux/go-selinux/xattrs.go
     +++ b/vendor/github.com/opencontainers/selinux/go-selinux/xattrs.go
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

   * _There are 3 Validation tests which are failing as images being used for this tests are not multi-arch supported from below Modules:_  
        `Security Context`   
        `Streaming`  
	  
#### References: 
https://github.com/containerd/cri
