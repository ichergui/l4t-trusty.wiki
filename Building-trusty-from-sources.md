# Introduction

This wiki page contains instructions to download and build Trusty source code for Tegra, several parts of this wiki were based in the document: `NVIDIA Jetson Linux Developer Guide 32.4.3 Release` [Trusty, a Trusted Execution Environment](https://docs.nvidia.com/jetson/archives/l4t-archived/l4t-3243/index.html#page/Tegra%2520Linux%2520Driver%2520Package%2520Development%2520Guide%2Ftrusty.html%23).

[L4T 32.4.3](https://developer.nvidia.com/embedded/linux-tegra-r32.4.3) is used by JetPack 4.4.

# Build Trusty

Please follow the instructions to build the Trusty.

## 1. Download and install the Toolchain

**NOTE:** NVIDIA recommends using the Linaro 7.3.1 2018.05 toolchain for L4T 32.4.3

Download the pre-built toolchain binaries from linaro website.

[ARM 32bits](http://releases.linaro.org/components/toolchain/binaries/7.3-2018.05/arm-linux-gnueabihf/)

```
$ wget http://releases.linaro.org/components/toolchain/binaries/7.3-2018.05/arm-linux-gnueabihf/gcc-linaro-7.3.1-2018.05-x86_64_arm-linux-gnueabihf.tar.xz
```

[ARM 64bits](http://releases.linaro.org/components/toolchain/binaries/7.3-2018.05/aarch64-linux-gnu/)
 
```
$ wget http://releases.linaro.org/components/toolchain/binaries/7.3-2018.05/aarch64-linux-gnu/gcc-linaro-7.3.1-2018.05-x86_64_aarch64-linux-gnu.tar.xz
``` 

* Extract both toolchains:

```
$ sudo tar -C /opt -xf gcc-linaro-7.3.1-2018.05-x86_64_aarch64-linux-gnu.tar.xz
$ sudo tar -C /opt -xf gcc-linaro-7.3.1-2018.05-x86_64_arm-linux-gnueabihf.tar.xz
```

## 2. Download Trusty sources

You can download Trusty sources via git or manually. It is recommended to use git.

### 2.1. Manually via wget

```
$ wget https://github.com/ichergui/l4t-trusty/archive/refs/heads/l4t-r32.4.3.zip
```

If you get an issue, try with the following command:

```
$ wget https://github.com/ichergui/l4t-trusty/archive/refs/heads/l4t-r32.4.3.zip --no-check-certificate
```

### 2.2. Using git

```
$ git clone -b l4t-r32.4.3 https://github.com/ichergui/l4t-trusty.git
```

## 3. Compile trusty
Please follow these steps:

* If cross-compiling on a non-Jetson system, export the following environment variables:

```
$ export CROSS_COMPILE_AARCH64=/opt/gcc-linaro-7.3.1-2018.05-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu-
$ export CROSS_COMPILE_ARM=/opt/gcc-linaro-7.3.1-2018.05-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf-
```

* For Jetson TX2 only

```
$ make t186 PROJECT=t186 TARGET=t186 BUILDROOT=./t186ref \
    TOOLCHAIN_PREFIX="${CROSS_COMPILE_AARCH64}" \
    ARCH_arm_TOOLCHAIN_PREFIX="${CROSS_COMPILE_ARM}" \
    ARCH_arm64_TOOLCHAIN_PREFIX="${CROSS_COMPILE_AARCH64}" \
    DEBUG=0 DEBUG_LVL=0 DEFAULT_OTE_APP_DEBUGLEVEL=1 NOECHO=@ \
    TRUSTY_VARIANT=l4t-public TRUSTY_MULTI_GUEST_CONFIGURATION= \
    TARGET_SOC=t186
```

* For Jetson's Xavier (AGX, NX, ...) 

```
$ make t186 PROJECT=t186 TARGET=t186 BUILDROOT=./t194ref \
    TOOLCHAIN_PREFIX="${CROSS_COMPILE_AARCH64}" \
    ARCH_arm_TOOLCHAIN_PREFIX="${CROSS_COMPILE_ARM}" \
    ARCH_arm64_TOOLCHAIN_PREFIX="${CROSS_COMPILE_AARCH64}" \
    DEBUG=0 DEBUG_LVL=0 DEFAULT_OTE_APP_DEBUGLEVEL=1 NOECHO=@ \
    TRUSTY_VARIANT=l4t-public TRUSTY_MULTI_GUEST_CONFIGURATION= \
    TARGET_SOC=t194
```

**Note:**
The trusty image is generated as:
* For Jetson TX2 
```
./t186ref/build-t186/lk.bin
```

* For Jetson's Xavier
```
 ./t194ref/build-t186/lk.bin
```

