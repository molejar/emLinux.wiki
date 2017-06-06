Every embedded Linux system needs four major components to
work:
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

>Development PC must be running Linux OS.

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

#### Pre-compiled toolchains

#### Existing project for generating toolchains

## Bootloader

## Linux Kernel

## Root-FS
