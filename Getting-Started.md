Every embedded Linux system consists in four major components:
* **Toolchain**, which doesn’t run on the target platform, but
allows to generate code for the target from a development
machine.
* **Bootloader**, which is responsible for the initial boot process
of the system, and for loading the kernel into memory
* **Linux Kernel**, with all the device drivers
* **Root filesystem**, which contains all the applications and
libraries

<p align="center">
  <img src="https://github.com/molejar/emLinux/blob/master/doc/images/emlinux_key_components.png" alt="Embedded Linux key components"/>
</p>
</br>

>Development PC must be running Linux OS, therefore in Windows OS we need use [[virtual machine | VM]].

## Toolchain

The toolchain is usually a cross-compilation toolchain, which runs on a
development machine and generates code for the embedded
platform. It has the following components:
* **binutils**, the binary manipulation utility including an
assembler and a linker
* **gcc**, the C/C++ (and more) compiler, which is the standard
in the open-source world
* **C library**, which offers the POSIX interface to userspace
applications. Several C libraries are available: glibc, eglibc and
uClibc, with different size/features.
* **gdb**, the debugger, which allows remote debugging

#### Pre-compiled toolchains:
* [Debian](https://wiki.debian.org/CrossToolchains), Ubuntu and other Linux distributions embedded cross-toolchain (the easiest solution for usage)
* [Linaro](https://releases.linaro.org/components/toolchain/binaries/latest/) provides monthly GCC source archive snapshots of the current Linaro GCC release branch, as well as quarterly releases of pre-built Linaro GNU cross-toolchain binary archives.

#### Toolchain generators:
* [Crosstool-NG](http://crosstool-ng.github.io/) is a tool that automates the process of generating the toolchain. Allows more flexibility than pre-compiled toolchains.
* [Buildroot](https://buildroot.org/), [PTXdist](http://www.pengutronix.de/software/ptxdist/index_en.html), [Yocto](https://www.yoctoproject.org/), ...

## Bootloader
Main role of the bootloader is to initialize some basic hardware peripherals, load the Linux kernel image and run it. For embedded systems today exist two open-source projects:

* [U-Boot](http://www.denx.de/wiki/U-Boot) is the de-facto standard in open-source bootloaders. Available on ARM, PowerPC, MIPS, m68k, Microblaze, x86, NIOS, SuperH, Sparc. Huge hardware support available, large number of features (networking, USB, SD, etc.)
* [BareBox](http://www.barebox.org) is a newer open-source bootloader, with a cleaner design than U-Boot, but less hardware support at the moment


## Linux Kernel
The [Linux kernel](https://www.kernel.org/) is a core piece of the embedded system.
* Manage all the hardware resources: CPU, memory, I/O.
* Provide a set of portable, architecture and hardware independent APIs to allow user space applications and libraries to use the hardware resources.
* Handle concurrent accesses and usage of hardware resources from different applications.
  Example: a single network interface is used by multiple user space applications through various network connections. The kernel is responsible to **multiplex** the hardware resource.

## Root-FS
In a Linux system, applications, libraries, configurations and data are stored into files in a filesystem called as **rootfs**. The **rootfs** directory structure is defined by [Filesystem Hierarchy Standard (FHS)](https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard) and is common for most Unix-like operating systems. The content of **rootfs** is specific for every [Linux distribution](https://en.wikipedia.org/wiki/Linux_distribution). Many of big Linux distributions like: [Debian](https://www.debian.org/ports/arm/#about), [Ubuntu](https://www.ubuntu.com/download/server/arm), [Fedora](https://arm.fedoraproject.org) and [Arch Linux](https://archlinuxarm.org) already have a port for ARM platform. For most embedded systems are this distributions still too heavy and complex, but they are usable for rapid development and prototyping. Today exist more projects for autonomous generating a custom and lightweight Linux distributions and this are targeted to final production. 

#### Some of the favorite Root-FS generators:
* [Buildroot](https://buildroot.org) is a simple, efficient and easy-to-use tool to generate embedded Linux systems through cross-compilation.
* [PTXdist](http://www.pengutronix.de/software/ptxdist/index_en.html) is a GPL licensed build system for userlands, started by Pengutronix. It uses the Kconfig configuration system from the Linux kernel.
* [Yocto Project](https://www.yoctoproject.org) is an open source collaboration project that provides templates, tools and methods to help you create custom Linux-based systems for embedded products regardless of the hardware architecture