# Building cri

The DRAFT instructions provided below specify the steps to build cri(container runtime interface) version 1.0.4, a containerd plugin implementation of Kubernetes on Linux on IBM Z for the following distributions:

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
     git checkout v1.0.4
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

   * _There are 9 Validation tests which are failing as images being used for this tests are not multi-arch supported from below Modules:_  
        `Image Manager`  
        `Security Context`   
        `Streaming`  
	  
#### References: 
https://github.com/containerd/cri