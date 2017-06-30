Embedded Linux VM is a Virtual Machine for local embedded Linux development, build with Vagrant tool

This project aims to make spinning up a simple local development environment incredibly quick and easy for i.MX platforms.
It should take 5-10 minutes to build or rebuild the VM from scratch with minimal interaction from user side.  

### Dependencies

You must have installed the following software in your host OS:

-  [VirtualBox](https://www.virtualbox.org/) - General-purpose full virtualizer for x86 hardware, targeted at server, desktop and embedded use.
-  [Vagrant](https://www.vagrantup.com/) - Create and configure lightweight, reproducible, and portable development environments.
-  [Git](https://git-scm.com/downloads) - Free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.

### Useful commands

* **`vagrant up`** - bring the virtual machine up and provision it
* **`vagrant ssh`** - enter SSH session for provisioned virtual machine
* **`vagrant halt`** - shutdown actually running virtual machine
* **`vagrant reload`** - reload the virtual machine with actual config, e.g. if you change the memory size or some  in `local.conf`)
* **`vagrant destroy`** - completely remove the virtual machine with all user data (when you run `vagrant up` again your VM will be completely fresh)
* **`vagrant box update`** - update the box for the current Vagrant environment if there are updates available.

The description of all Vagrant commands are located here: [https://www.vagrantup.com/docs/cli](https://www.vagrantup.com/docs/cli/)

### How to Start

Open shell terminal and navigate into root directory with `Vagrantfile` script (use Git BASH instead of CMD in Windows OS).

Install vagrant plugin for adding VirtualBox guest support in Windows OS. Run it only first time after installing Vagrant application

```bash
  $ vagrant plugin install vagrant-vbguest
```

Run `vagrant up` to bring the virtual machine box (VM-Box) up and provision it. After the VM-Box is brought up and provisioned use `vagrant ssh` to enter an SSH session on it.

```bash
  $ vagrant up
  $ ...
  $ vagrant ssh
```

For exiting from SSH session just push `Ctrl+D` keys or run `logout`. The command `vagrant halt` shutdown actually running VM-Box

```bash
  $ logout
  $ ...
  $ vagrant halt
```

### How to Customize VM-Box

The default configuration for VM is stored in [default.conf](https://github.com/molejar/emLinux/blob/master/default.conf) file and is using the YAML syntax. You can edit it directly or create a local configuration file [local.conf](https://github.com/molejar/emLinux/blob/master/local.conf) with customized settings.


### FAQ

**Machine does't start if run `vagrant up`:**<br>
*Sometime it takes longer time to start up the machine and vagrant finish with error. Just rerun the `vagrant up` command.*
<br>
<br>
**In Windows I'm not able connect to SAMBA share:**<br>
*The hostname must be unique on the same network, else can collide with other machines.*
