# Building containerd/cri

The instructions provided below specify the steps to build containerd/cri version 1.0.4 on Linux on IBM Z for the following distributions:

* Ubuntu (16.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Install the Dependencies

* Ubuntu (16.04, 18.04)
    
        sudo apt-get update
        sudo apt-get install -y libseccomp-dev btrfs-tools socat git tar make wget gcc pkg-config
		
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

* Make changes to `$GOPATH/src/github.com/containerd/cri/integration/container_log_test.go`

```diff
@@ -47,7 +47,7 @@ func TestLongContainerLog(t *testing.T) {
        }()

        const (
-               testImage     = "busybox"
+               testImage     = "s390x/busybox"
                containerName = "test-container"
        )
        t.Logf("Pull test image %q", testImage)
@@ -66,7 +66,7 @@ func TestLongContainerLog(t *testing.T) {
        longLineCmd := fmt.Sprintf("i=0; while [ $i -lt %d ]; do printf %s; i=$((i+1)); done", maxSize+1, "c")
        cnConfig := ContainerConfig(
                containerName,
-               "busybox",
+               "s390x/busybox",
                WithCommand("sh", "-c",
                        fmt.Sprintf("%s; echo; %s; echo; %s", shortLineCmd, maxLenLineCmd, longLineCmd)),
                WithLogPath(containerName),
```

* Make changes to `$GOPATH/src/github.com/containerd/cri/integration/image_load_test.go`

```diff
@@ -32,8 +32,8 @@ import (

 // Test to load an image from tarball.
 func TestImageLoad(t *testing.T) {
-       testImage := "busybox:latest"
-       loadedImage := "docker.io/library/" + testImage
+       testImage := "s390x/busybox:latest"
+       loadedImage := "docker.io/" + testImage
        _, err := exec.LookPath("docker")
        if err != nil {
                t.Skip("Docker is not available: %v", err)
```

* Make changes to `$GOPATH/src/github.com/containerd/cri/integration/imagefs_info_test.go`

```diff
@@ -29,7 +29,7 @@ import (

 func TestImageFSInfo(t *testing.T) {
        t.Logf("Pull an image to make sure image fs is not empty")
-       img, err := imageService.PullImage(&runtime.ImageSpec{Image: "busybox"}, nil)
+       img, err := imageService.PullImage(&runtime.ImageSpec{Image: "s390x/busybox"}, nil)
        require.NoError(t, err)
        defer func() {
                err := imageService.RemoveImage(&runtime.ImageSpec{Image: img})
```

* Make changes to `$GOPATH/src/github.com/containerd/cri/integration/truncindex_test.go`

```diff
@@ -30,7 +30,7 @@ func genTruncIndex(normalName string) string {

 func TestTruncIndex(t *testing.T) {
        t.Logf("Pull an image")
-       const appImage = "busybox"
+       const appImage = "s390x/busybox"
        imgID, err := imageService.PullImage(&runtimeapi.ImageSpec{Image: appImage}, nil)
        require.NoError(t, err)
        imgTruncId := genTruncIndex(imgID)
```

* Run test cases
```
$GOPATH/src/github.com/containerd/cri/
make test
make test-integration

```

#### References: 
https://github.com/containerd/cri
