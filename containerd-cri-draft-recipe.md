# Building containerd/cri

The instructions provided below specify the steps to build containerd/cri version 1.0.4 on Linux on IBM Z for the following distributions:

* Ubuntu (16.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Install the Dependencies

* Ubuntu (16.04)
    
        sudo apt-get update
        sudo apt-get install libseccomp-dev btrfs-tools socat git vim tar make wget gcc pkg-config
		
* Go
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)


#### Step 2: Build and install containerd/cri

 * Setup Environment variable to build the package

        export GOPATH=/<source_root>/

 * Download containerd/cri

        git clone https://github.com/containerd/cri $GOPATH/src/github.com/containerd/cri
        cd $GOPATH/src/github.com/containerd/cri
        git checkout v1.0.4

* Build containerd/cri

        cd $GOPATH/src/github.com/containerd/cri
        make install.deps
        make
        sudo make install
		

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
```
$GOPATH/src/github.com/containerd/cri/
make test
make test-integration

```

#### References: 
https://github.com/containerd/cri
