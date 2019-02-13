# Building Istio Proxy

The DRAFT instructions provided below specify the steps to build [Istio Proxy](https://github.com/istio/proxy) version 1.0.5 on Linux on IBM Z for following distributions:

* RHEL (7.4, 7.5, 7.6)    
* SLES (12 SP3, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_ 	 
  * _When following the steps below please use a standard permission user unless otherwise specified._
  * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Install dependencies  

* RHEL (7.4, 7.5, 7.6)  
    ```
    sudo yum install -y git tar java-1.8.0-openjdk java-1.8.0-openjdk-devel zip gcc-c++ unzip python libtool automake cmake golang curl wget gcc vim patch binutils-devel bzip2 make
	```

    * Build GCC 6.3.0:  

      ```bash
      cd /<source_root>/
      wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-6.3.0/gcc-6.3.0.tar.gz  
      tar -xvzf gcc-6.3.0.tar.gz  
      cd gcc-6.3.0/  
      ./contrib/download_prerequisites  
      cd /<source_root>/  
      mkdir gcc_build  
      cd gcc_build/  
      ../gcc-6.3.0/configure --prefix="/opt/gcc" --enable-shared --with-system-zlib --enable-threads=posix --enable-__cxa_atexit --enable-checking --enable-gnu-indirect-function --enable-languages="c,c++" --disable-bootstrap --disable-multilib  
      make  
      sudo make install  
      export PATH=/opt/gcc/bin:$PATH  
      sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
      export C_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/6.3.0/include  
      export CPLUS_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/6.3.0/include
      sudo ln -sf /opt/gcc/lib64/libstdc++.so.6.0.22 /lib64/libstdc++.so.6
      export LD_LIBRARY_PATH='/opt/gcc/$LIB'
      ```	

    * Build Cmake 3.7.2:  

      ```bash
      cd /<source_root>
      wget https://cmake.org/files/v3.7/cmake-3.7.2.tar.gz
      tar xzf cmake-3.7.2.tar.gz
      cd cmake-3.7.2
      ./configure --prefix=/usr/local
      make && sudo make install
      ```  
	  
* SLES 12 SP3  
    ```
	sudo zypper install -y java-1_8_0-openjdk java-1_8_0-openjdk-devel wget git tar pkg-config zip unzip python libtool automake cmake zlib-devel gcc6 gcc6-c++ binutils-devel patch which curl   
	sudo ln -sf /usr/bin/gcc-6 /usr/bin/gcc
	sudo ln -sf /usr/bin/g++-6 /usr/bin/g++
	sudo ln -sf /usr/bin/gcc /usr/bin/cc
	```   	

* SLES 15 
    ```
	sudo zypper install -y java-1_8_0-openjdk java-1_8_0-openjdk-devel wget git tar pkg-config zip unzip python libtool automake cmake zlib-devel gcc gcc-c++ binutils-devel patch which curl python-xml libxml2-devel ninja
	```   		

* Ubuntu 16.04  
	```
	sudo apt-get update
	sudo apt-get install -y git tar openjdk-8-jdk pkg-config zip g++ zlib1g-dev unzip python libtool automake cmake curl wget build-essential realpath ninja-build clang-format-5.0 gcc g++
	```  
        
    * Build GCC 6.3.0:  
      ```bash
      cd /<source_root>/
      wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-6.3.0/gcc-6.3.0.tar.gz  
      tar -xvzf gcc-6.3.0.tar.gz  
      cd gcc-6.3.0/  
      ./contrib/download_prerequisites  
      cd /<source_root>/  
      mkdir gcc_build  
      cd gcc_build/  
      ../gcc-6.3.0/configure --prefix="/opt/gcc" --enable-shared --with-system-zlib --enable-threads=posix --enable-__cxa_atexit --enable-checking --enable-gnu-indirect-function --enable-languages="c,c++" --disable-bootstrap --disable-multilib  
      make  
      sudo make install  
      export PATH=/opt/gcc/bin:$PATH  
      sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
      export C_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/6.3.0/include  
      export CPLUS_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/6.3.0/include
      sudo ln -sf /opt/gcc/lib64/libstdc++.so.6.0.22 /usr/lib/s390x-linux-gnu/libstdc++.so.6
      export LD_LIBRARY_PATH='/opt/gcc/$LIB'
      ```	

	
* Ubuntu 18.04  
	```
	sudo apt-get update
	sudo apt-get install -y git openjdk-8-jdk pkg-config zip zlib1g-dev unzip python libtool automake cmake curl wget build-essential rsync clang g++-6 libgtk2.0-0 ninja-build clang-format-5.0  
	sudo rm -rf /usr/bin/gcc /usr/bin/g++ /usr/bin/cc
	sudo ln -sf /usr/bin/gcc-6 /usr/bin/gcc
	sudo ln -sf /usr/bin/g++-6 /usr/bin/g++
	sudo ln -sf /usr/bin/gcc /usr/bin/cc		
	```
		
* Install Go - v1.10.5
  
    ```  
    cd /<source_root>/
    wget https://storage.googleapis.com/golang/go1.10.5.linux-s390x.tar.gz
    tar -xzf go1.10.5.linux-s390x.tar.gz
    export PATH=/<source_root>/go/bin:$PATH
    export GOROOT=/<source_root>/go
    go version
    ```   
      
## Step 2: Build dependencies
#### 2.1)  Build Bazel version 0.15.2

* Download Bazel 
  ```shell
   cd /<source_root>/
   mkdir bazel && cd bazel
   wget https://github.com/bazelbuild/bazel/releases/download/0.15.2/bazel-0.15.2-dist.zip
   unzip bazel-0.15.2-dist.zip
   chmod -R +w .
  ```

* Build Bazel

  ```shell
  bash ./compile.sh
  export PATH=$PATH:/<source_root>/bazel/output/
  ```  

  _**Note:** While building Bazel, if build fails with an error `java.lang.OutOfMemoryError: Java heap space `, add below java options in `scripts/bootstrap/compile.sh`:_  

  ```diff  
  @@ -114,7 +114,7 @@
       cat "$paramfile" >&2
     fi

  -  run "${JAVAC}" -classpath "${classpath}" -sourcepath "${sourcepath}" \
  +  run "${JAVAC}" -J-Xms1g -J-Xmx1g -classpath "${classpath}" -sourcepath "${sourcepath}" \
         -d "${output}/classes" -source "$JAVA_VERSION" -target "$JAVA_VERSION" \
         -encoding UTF-8 "@${paramfile}"  
  ```  	

#### 2.2) Build Ninja (Only on RHEL and SLES 12 SP3)    

   ```bash   
    cd /<source_root>/  
    git clone git://github.com/ninja-build/ninja.git && cd ninja
    git checkout v1.8.2
    ./configure.py --bootstrap
    sudo ln -sf /<source_root>/ninja/ninja /usr/local/bin/ninja     # for RHEL only
    export PATH=/usr/local/bin:$PATH                                # for RHEL only
    sudo ln -sf /<source_root>/ninja/ninja /usr/bin/ninja           # for SLES 12 SP3 only
    ninja --version       
   ```
  
#### 2.3) Download Envoy  

   ```bash   
    cd /<source_root>/  
    git clone https://github.com/istio/envoy
    cd envoy/
    git checkout 2d8386532f      
   ```    

* Edit file `/<source_root>/envoy/ci/build_container/build_recipes/benchmark.sh`:

    ```diff    	
	@@ -4,7 +4,7 @@ set -e
	export COMMIT="e1c3a83b8197cf02e794f61228461c27d4e78cfb"  # benchmark @ Jan 11, 2018
	
	git clone https://github.com/google/benchmark.git
	-(cd benchmark; git reset --hard "$COMMIT")
	+(cd benchmark; git checkout v1.4.0)
	mkdir build
	
	cd build
    ```

* Edit file `/<source_root>/envoy/ci/build_container/build_recipes/luajit.sh`:

    ```diff
	@@ -2,11 +2,9 @@

	set -e
	
	-VERSION=2.0.5
	-
	-curl https://github.com/LuaJIT/LuaJIT/archive/v"$VERSION".tar.gz -sLo LuaJIT-"$VERSION".tar.gz
	-tar xf LuaJIT-"$VERSION".tar.gz
	-cd LuaJIT-"$VERSION"
	+git clone https://github.com/linux-on-ibm-z/LuaJIT.git
	+cd LuaJIT
	+git checkout v2.1
	
	# Fixup Makefile with things that cannot be set via env var.
	cat > ../luajit_make.diff << 'EOF'
	
    ```

   
* Edit file `/<source_root>/envoy/ci/prebuilt/BUILD`:  

    ```diff  
	@@ -43,7 +43,7 @@ cc_library(
         ":windows_x86_64": ["thirdparty_build/lib/luajit.lib"],
         "//conditions:default": ["thirdparty_build/lib/libluajit-5.1.a"],
     }),
	-hdrs = glob(["thirdparty_build/include/luajit-2.0/*"]),
	+hdrs = glob(["thirdparty_build/include/luajit-2.1/*"]),
     includes = ["thirdparty_build/include"],
     # TODO(mattklein123): We should strip luajit-2.0 here for consumers. However, if we do that
     # the headers get included using -I vs. -isystem which then causes old-style-cast warnings.
    ```  
	
* Edit file `/<source_root>/envoy/source/common/network/utility.cc`:  

    ```diff  
	@@ -379,16 +379,16 @@ bool Utility::portInRangeList(const Address::Instance& address, const std::list<
	
	absl::uint128 Utility::Ip6ntohl(const absl::uint128& address) {
	// TODO(ccaraman): Support Ip6ntohl for big-endian.
	-  static_assert(ABSL_IS_LITTLE_ENDIAN,
	-                "Machines using big-endian byte order is not supported for IPv6.");
	-  return flipOrder(address);
	+  //static_assert(ABSL_IS_LITTLE_ENDIAN,
	+  //              "Machines using big-endian byte order is not supported for IPv6.");
	+  return address;
	}
	
	absl::uint128 Utility::Ip6htonl(const absl::uint128& address) {
	// TODO(ccaraman): Support Ip6ntohl for big-endian.
	-  static_assert(ABSL_IS_LITTLE_ENDIAN,
	-                "Machines using big-endian byte order is not supported for IPv6.");
	-  return flipOrder(address);
	+  //static_assert(ABSL_IS_LITTLE_ENDIAN,
	+  //              "Machines using big-endian byte order is not supported for IPv6.");
	+  return address;
	}
	
	absl::uint128 Utility::flipOrder(const absl::uint128& input) {
		
	```


* Edit file `/<source_root>/envoy/source/exe/signal_action.cc`:  

    ```diff  
	@@ -20,6 +20,8 @@ void SignalAction::sigHandler(int sig, siginfo_t* info, void* context) {
		error_pc = reinterpret_cast<void*>(ucontext->uc_mcontext->__ss.__rip);
	#elif defined(__powerpc__)
		error_pc = reinterpret_cast<void*>(ucontext->uc_mcontext.regs->nip);
	+#elif defined(__s390x__)
	+    error_pc =  reinterpret_cast<void*>(ucontext->uc_mcontext.psw.addr);
	#else
	#warning "Please enable and test PC retrieval code for your arch in signal_action.cc"
	// x86 Classic: reinterpret_cast<void*>(ucontext->uc_mcontext.gregs[REG_EIP]);
	```  

* Edit file `/<source_root>/envoy/source/extensions/filters/common/lua/lua.h`:  

    ```diff  
	@@ -11,7 +11,7 @@
	#include "common/common/c_smart_ptr.h"
	#include "common/common/logger.h"
	
	-#include "luajit-2.0/lua.hpp"
	+#include "luajit-2.1/lua.hpp"
	
	namespace Envoy {
	namespace Extensions {
	```   

	
#### 2.3) Download BoringSSL  

   ```bash    
    cd /<source_root>/  
    git clone https://github.com/linux-on-ibm-z/boringssl
    cd boringssl  
    git checkout boringssl-Istio102-s390x
   ```	    
	
## Step 3: Building Istio-proxy	
#### 3.1) Download source code of Istio Proxy version 1.0.5

   ```bash
    cd /<source_root>/
    git clone https://github.com/istio/proxy.git
    cd proxy && git checkout 1.0.5
   ```

* Edit file `/<source_root>/proxy/WORKSPACE`:

   _**Note:** Substitute for /<source_root>/ in the below diff._  

    ```diff
	@@ -29,13 +29,20 @@ bind(
     actual = "//external:ssl",
	)
	
	-# When updating envoy sha manually please update the sha in istio.deps file also
	-ENVOY_SHA = "2d8386532f68899ca1fe6476dc458b0df1260b29"
	+local_repository(
	+    name = "boringssl",
	+    path = "/<source_root>/boringssl",
	+)
	+
	+bind(
	+    name = "ssl",
	+    actual = "@boringssl//:ssl",
	+)
	
	-http_archive(
	-    name = "envoy",
	-    strip_prefix = "envoy-" + ENVOY_SHA,
	-    url = "https://github.com/istio/envoy/archive/" + ENVOY_SHA + ".zip",
	+# When updating envoy sha manually please update the sha in istio.deps file also
	+local_repository(
	+  name = "envoy",
	+  path = "/<source_root>/envoy",
	)
	
	load("@envoy//bazel:repositories.bzl", "envoy_dependencies")
    ```
	
#### 3.2) Build Istio Proxy
Proxy binaries should be built in both `debug` and `release` mode. Once the build completes, the binary file named `envoy` will be created under `/<source_root>/proxy/bazel-bin/src/envoy/`. Take backup of the debug binary before proceeding with release mode.

* In DEBUG mode
	* On Ubuntu and RHEL     
      ```bash
      cd /<source_root>/proxy
      make build
      ```
	  
	* On SLES
	
	  * Edit file `/<source_root>/proxy/Makefile` as:  
		   
        ```diff     
        @@ -24,7 +24,7 @@ HUB ?=  
        TAG ?=  

        build:  
        -       @bazel $(BAZEL_STARTUP_ARGS) build $(BAZEL_BUILD_ARGS) //...  
        +       @bazel $(BAZEL_STARTUP_ARGS) build --copt "-DENVOY_IGNORE_GLIBCXX_USE_CXX11_ABI_ERROR=1" $(BAZEL_BUILD_ARGS) //...  

        # Build only envoy - fast  
        build_envoy:    
        ```  
      
	  * Build Proxy  
	    ```bash
		cd /<source_root>/proxy
		make build
		```  
		
* In RELEASE mode

    * Edit file `/<source_root>/proxy/Makefile` as:  
  
        * On Ubuntu 16.04 and RHEL       
    
        ```diff    
        @@ -24,7 +24,7 @@    
        TAG ?=    
 
        build:  
        -       @bazel $(BAZEL_STARTUP_ARGS) build $(BAZEL_BUILD_ARGS) //...    
        +       @bazel $(BAZEL_STARTUP_ARGS) build -c opt $(BAZEL_BUILD_ARGS) //...    
 
        # Build only envoy - fast    
        build_envoy:	    
        ```     

        * On Ubuntu 18.04   
	
        ```diff  
        @@ -24,7 +24,7 @@  
        TAG ?=  
 
		build:  
        -       @bazel $(BAZEL_STARTUP_ARGS) build $(BAZEL_BUILD_ARGS) //...  
        +       @bazel $(BAZEL_STARTUP_ARGS) build -c opt --copt="-fno-strict-aliasing" --cxxopt="-fno-strict-aliasing"  $(BAZEL_BUILD_ARGS) //...  

        # Build only envoy - fast  
        build_envoy:	 
        ```    
		
		* On SLES
	   
        ```diff     
        @@ -24,7 +24,7 @@ HUB ?=  
        TAG ?=  

        build:  
        -       @bazel $(BAZEL_STARTUP_ARGS) build $(BAZEL_BUILD_ARGS) //...  
        +       @bazel $(BAZEL_STARTUP_ARGS) build -c opt  --copt "-DENVOY_IGNORE_GLIBCXX_USE_CXX11_ABI_ERROR=1" $(BAZEL_BUILD_ARGS) //...   
			

        # Build only envoy - fast  
        build_envoy:    
        ```  
      	
    * Build Proxy   
	
       ```bash
       cd /<source_root>/proxy
       make build
       ```

       _**Note:** While building Istio Proxy, if build fails with an error `java.lang.OutOfMemoryError: Java heap space`, add below options in `/<source_root>/proxy/Makefile`:_  

      ```diff
      build:
      -       @bazel $(BAZEL_STARTUP_ARGS) build $(BAZEL_BUILD_ARGS) //...
      +       @bazel $(BAZEL_STARTUP_ARGS) --host_jvm_args="-Xms512m" --host_jvm_args="-Xmx2g"  build $(BAZEL_BUILD_ARGS) //...
      ```  	

## Step 4:  Execute Test Suite (Optional)

* Edit file `/<source_root>/proxy/Makefile` to run only ipv4 test cases as ipv6 ones are not supported:

  * On Ubuntu and RHEL   
   ```diff 	
   @@ -34,7 +34,7 @@ clean:
           @bazel clean

    test:
   -       bazel $(BAZEL_STARTUP_ARGS) test $(BAZEL_TEST_ARGS) //...
   +       bazel $(BAZEL_STARTUP_ARGS) test $(BAZEL_TEST_ARGS) //... --test_env=ENVOY_IP_TEST_VERSIONS=v4only

    test_asan:
           CC=clang-5.0 CXX=clang++-5.0 bazel $(BAZEL_STARTUP_ARGS) test $(BAZEL_TEST_ARGS) --config=clang-asan //...
   ```
   
  * On SLES

   ```diff 	
   @@ -34,7 +34,7 @@ clean:
           @bazel clean

    test:
   -       bazel $(BAZEL_STARTUP_ARGS) test $(BAZEL_TEST_ARGS) //...
   +       bazel $(BAZEL_STARTUP_ARGS) test --copt "-DENVOY_IGNORE_GLIBCXX_USE_CXX11_ABI_ERROR=1" $(BAZEL_TEST_ARGS) //... --test_env=ENVOY_IP_TEST_VERSIONS=v4only

    test_asan:
           CC=clang-5.0 CXX=clang++-5.0 bazel $(BAZEL_STARTUP_ARGS) test $(BAZEL_TEST_ARGS) --config=clang-asan //...
   ```

* Edit file `/<source_root>/proxy/src/istio/mixerclient/referenced.cc` to fix test //src/istio/mixerclient:referenced_test  
   ```diff
   @@ -220,28 +220,53 @@ void Referenced::CalculateSignature(const Attributes &attributes,
            hasher.Update(value.bytes_value());
           break;
          case Attributes_AttributeValue::kInt64Value: {
   +       #if __BYTE_ORDER == __LITTLE_ENDIAN
            auto data = value.int64_value();
   -        hasher.Update(&data, sizeof(data));
   +       #elif __BYTE_ORDER == __BIG_ENDIAN
   +        auto data = le64toh(value.int64_value());
   +       #endif
   +       hasher.Update(&data, sizeof(data));
          } break;
          case Attributes_AttributeValue::kDoubleValue: {
   +       #if __BYTE_ORDER == __LITTLE_ENDIAN
            auto data = value.double_value();
            hasher.Update(&data, sizeof(data));
   +       #elif __BYTE_ORDER == __BIG_ENDIAN
   +        auto data = value.double_value();
   +        char val[sizeof(data)];
   +        memcpy(val, &data, sizeof(data));
   +        double result;
   +        char *dest = (char *)&result;
   +        for(int i=0; i<(int)sizeof(double); i++)
   +        {
   +                dest[i] = val[sizeof(double)-i-1];
   +        }
   +        hasher.Update(&result, sizeof(result));
   +       #endif
          } break;
          case Attributes_AttributeValue::kBoolValue: {
            auto data = value.bool_value();
           hasher.Update(&data, sizeof(data));
          } break;
         case Attributes_AttributeValue::kTimestampValue: {
   +        #if __BYTE_ORDER == __LITTLE_ENDIAN
            auto seconds = value.timestamp_value().seconds();
   -        auto nanos = value.timestamp_value().nanos();
   -        hasher.Update(&seconds, sizeof(seconds));
   +       #elif __BYTE_ORDER == __BIG_ENDIAN
   +        auto seconds = le64toh(value.timestamp_value().seconds());
   +       #endif
   +       auto nanos = value.timestamp_value().nanos();
   +       hasher.Update(&seconds, sizeof(seconds));
            hasher.Update(kDelimiter, kDelimiterLength);
            hasher.Update(&nanos, sizeof(nanos));
         } break;
          case Attributes_AttributeValue::kDurationValue: {
   +        #if __BYTE_ORDER == __LITTLE_ENDIAN
            auto seconds = value.duration_value().seconds();
   -        auto nanos = value.duration_value().nanos();
   -        hasher.Update(&seconds, sizeof(seconds));
   +       #elif __BYTE_ORDER == __BIG_ENDIAN
   +        auto seconds = le64toh(value.duration_value().seconds());
   +       #endif
   +       auto nanos = value.duration_value().nanos();
   +       hasher.Update(&seconds, sizeof(seconds));
            hasher.Update(kDelimiter, kDelimiterLength);
           hasher.Update(&nanos, sizeof(nanos));
          } break;
   ```

* Run the test suite
   ```bash
   cd /<source_root>/proxy
   make test
   ```

   _**Note:** Below test failures are seen on IBM Z platform:_
   ```
   //src/envoy/http/authn:authenticator_base_test  
   //src/envoy/http/authn:authn_utils_test 
   //src/envoy/http/authn:http_filter_integration_test
   ```  
   
## References:
   https://github.com/istio/proxy  
   https://github.com/istio/istio/wiki/Dev-Guide