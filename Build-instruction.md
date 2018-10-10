This page is written based on tag v1.1-rc11.
This page will be removed when version 2.0 released, with homepage renewal.

## Prepare a source code
First, clone this repository.
```shell
git clone git@github.com:simplessd/simplessd-fullsystem
cd simplessd-fullsystem
```

Initialize and update submodules.
```shell
git submodule update --init --recursive
```

Now, full system code are prepared with proper version of SimpleSSD library.

## Install necessary programs and libraries
Install `scons`, python library, zlib library.
You man want to install optional protobuf compiler and tcmalloc for performance enhancemant.
```shell
# RedHat, CentOS, etc.
yum groupinstall "Development Tools"
yum install epel-release
yum install scons python2-devel zlib-devel
yum install protobuf-devel google-perftools-devel
```
```shell
# Debian, Ubuntu, etc.
apt install build-essentials
apt install scons python-dev zlib1-dev m4
apt install libprotobuf-dev protobuf-compiler
apt install libgoogle-perftools-dev
```

## Build
SimpleSSD FullSystem supports `X86` and `ARM` architectures.

Example command line to build SimpleSSD FullSystem.  
For more options, you can check [here](http://gem5.org/Build_System).
```shell
# Optimized build with ARM architecture
# Parallel compilation with 4 jobs, do not install git hook
scons build/ARM/gem5.opt -j 4 --ignore-style
```

## Prepare full-system files
As SimpleSSD FullSystem (`gem5`) boots unmodified Linux Kernel,
you should prepare kernel and OS disk image.

Original full-system files from `gem5` can be downloaded
[here (ARM)](http://www.gem5.org/dist/current/arm/) and
[here (X86)](http://www.m5sim.org/dist/current/x86/x86-system.tar.bz2).

These original full-system files are outdated, which does not supports NVMe.  
You can download additional files provided by CAMELab from [here](https://drive.google.com/drive/folders/14b-kJmGXOhltX9Aqr8XV9i48KkZk4Lzs?usp=sharing).

Create arbitrary directory to store all files downloaded.
Set `M5_PATH` environment variable to path of created directory.
```shell
mkdir $HOME/m5
export M5_PATH=$HOME/m5
```

Extract full system files. If you only downloaded files from CAMELab, directory tree should look like:
```shell
$M5_PATH
├─ binaries
│ ├─ boot.arm
│ ├─ boot_emm.arm
│ ├─ boot_emm.arm64
│ ├─ aarch64-vmlinux-4.9.92
│ └─ x86_64-vmlinux-4.9.92
└─ disks
  ├─ linaro-aarch64-linux.img
  └─ x86root
```

### ARM specific
We need to prepare `dtb` files (Compiled DeviceTree file which defines hardwares connected to system) to use
SimpleSSD FullSystem in ARM architecture.

Install `device tree compiler`.
```shell
# RedHat, CentOS, etc.
yum install dtc
```
```shell
# Debian, Ubuntu, etc.
apt install device-tree-compiler
```

Compile device tree files provided by SimpleSSD FullSystem.
```shell
# At root of SimpleSSD FullSystem source code
cd system/arm/dt
make
```

Move compiled files to `$M5_PATH/binaries`
```shell
mv *.dtb $M5_PATH/binaries
```

Now you are ready to run simulation.