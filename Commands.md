This section is describing the collection of bash scripts targeted for embedded Linux development. Every script is from user side accessible as standard shell command with an optional arguments.

#### Common arguments usable with all commands:
* **-h/--help** &emsp;Show help message for command usage
* **-x** &emsp;&emsp;&emsp;&emsp;Use XDialog instead of cli for wizard
* **-v** &emsp;&emsp;&emsp;&emsp;Verbose (print debug info)

Thanks to intuitive wizard used in this scripts are all commands user friendly and self documented.

## build_toolchain

The `build_toolchain` command is managing the install procedure of cross-compiler needed for building bootloader (U-Boot or Barebox) and kernel images.

#### Supported Compilations:
* [Debian](https://wiki.debian.org/CrossToolchains) pre-compiled cross-toolchains (*gcc-arm-none-eabi, gcc-arm-linux-gnueabi, gcc-arm-linux-gnueabihf*)
* [Linaro](https://releases.linaro.org/components/toolchain/binaries/latest/) pre-compiled cross-toolchains (*gcc-arm-eabi, gcc-arm-linux-gnueabi, gcc-arm-linux-gnueabihf*)
* Custom compilation of cross-toolchains with [Crostool-NG](http://crosstool-ng.github.io/)

>As default select `Debian` and `gcc-arm-none-eabi`

<br />

## build_uboot

The `build_uboot` command compile the U-Boot image from selected repository for specified board. 

```bash
Usage: ./build_uboot [options] [params]

U-Boot build script for i.MX (NXP MPU)
   - use "mydata" dir for own data like patches, configs and sources

OPTIONS:
   -h/--help   Show this message
   -u/--updt   Clean sources and update local branch
   -c/--clean  Clean sources (remove all uncomited changes)
   -p/--patch  Create patch from working sources
   -m/--mcfg   Run menuconfig
   -x          Use XDialog
   -v          Verbose (print debug info)

PARAMS:
   -s/--surl   Set GitRepo URL for U-Boot SRC (optional)
   -t/--btool  Set path for external toolchain (optional)
```

<br />

## build_kernel

```bash
Usage: ./build_kernel [options] [params]

Linux Kernel build script for i.MX (NXP MPU)
   - use "mydata" dir for own patches, configs and sources

OPTIONS:
   -h/--help   Show this message
   -u/--updt   Clear sources and update local branch
   -c/--clean  Clean sources (remove all uncomited changes)
   -p/--patch  Create patch from working sources
   -z/--zip    Compress build data into zip archive
   -m/--mcfg   Run menuconfig
   -f          Include firmwares
   -x          Use XDialog
   -v          Verbose (print debug info)

PARAMS:
   -i/--img    Set Image Type (Image, uImage or zImage <default>)
   -s/--surl   Set GitRepo URL for Linux SRC (optional)
   -t/--btool  Set path for external toolchain (optional)
   -a/--laddr  Set target LOADADDR as "0x........" (optional)
```

<br />

## build_rootfs

```bash
Usage: ./build_rootfs [options] [params]

RootFS creator script for i.MX (NXP MPU)
  - use "mydata" dir for aditional files

OPTIONS:
   -h/--help   Show this message
   -i          Create initial config and exit
   -n          New build, ignore initial config
   -x          Use XDialog
   -v          Verbose

PARAMS:
   -o/--out    Extract rootfs into specified directory
```

<br />

## build_image

```bash
Usage: ./build_image [options] [params]

SDCard image creator script for i.MX (NXP MPU)
  - use "uboot"  dir for bootloader image and env
  - use "kernel" dir for kernel image and *.dtb files
  - use "rootfs" dir for rootfs pkgs or rawdata

OPTIONS:
   -h/--help   Show this message
   -i/--init   Create required dirs and exit
   -e/--extr   Extract SD Card Image <path to image>
   -c          Comress SD image: zip or gzip (default: zip)
   -x          Use XDialog
   -v          Verbose

PARAMS:
   -s/--sfatp  Set FAT16 partition size in MB (default: 20)
   -f/--sfree  Set RootFS free space in MB (default: 200)
```

<p align="center">
  <img src="https://github.com/molejar/emLinux/blob/master/doc/images/sd_image.png" alt="2GB SD-Cart Image Format"/>
  <br />
  <strong>Example of SD-Card Image Format (2GB)</strong>
</p>