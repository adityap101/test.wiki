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
    * Instructions for installation can be found [here](https://docs.docker.com/install/linux/docker-ce/binaries/#install-static-binaries).
  * SLES 12 SP3
    * Instructions for installation can be found [here](https://docs.docker.com/install/linux/docker-ce/binaries/#install-static-binaries).
  * Ubuntu (16.04, 18.04)
    * Instructions for installation can be found [here](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-repository).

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

   * Run test cases
   ```sh
     cd $GOPATH/src/github.com/containerd/cri/
     make test
     make test-integration   # Integration Test suit
     make test-cri           # Validation Test suit
   ```

   _**Notes:**_  
   * _Below are the two Integration tests which are failing as images being used for this tests are not multi-arch supported:_  
        `TestVolumeCopyUp`  
        `TestVolumeOwnership` 

   * _There are 3 Validation tests from below mentioned modules are failing as images being used for this tests are not multi-arch supported :_  
        `Security Context`   
        `Streaming`  

   * _**(only on RHEL)** There is one test from below module is failing in v1.11.1 however it is passing on master:_  
        `SELinux`
	  
### Step 4: Verification with Kubernetes (Optional)
   * Start the version of containerd with cri plugin that you built and installed above as root in a seperate terminal:
   ```sh
     sudo containerd
   ```
   
   * Add below line in `/etc/default/kubelet` :
   ```sh
     KUBELET_EXTRA_ARGS="--container-runtime=remote --runtime-request-timeout=15m --container-runtime-endpoint=unix:///run/containerd/containerd.sock"
   ```
   
   * Install Kubeadm, Kubelet and Kubectl
	 * RHEL (7.3, 7.4, 7.5)
       * Download Kubernetes binary of version 1.11.2 from [here](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG-1.11.md#server-binaries).
     * SLES 12 SP3
       * Download Kubernetes binary of version 1.11.2 from [here](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG-1.11.md#server-binaries).
     * Ubuntu (16.04, 18.04)
       * Instructions for installation can be found [here](https://kubernetes.io/docs/setup/independent/install-kubeadm/#installing-kubeadm-kubelet-and-kubectl).
	   
   * Bring up the cluster using below command:
   ```sh
     sudo kubeadm init --ignore-preflight-errors=all
   ```

   _**Note:**_
   * _At the time of creation of these build instructions cri was verified using Kubeadm v1.11.2._
	 
#### References: 
https://github.com/containerd/cri
