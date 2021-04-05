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
