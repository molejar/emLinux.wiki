### Embedded Linux system key components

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


