Embedded Linux VM is a Virtual Machine for local embedded Linux development, build with Vagrant tool

This project aims to make spinning up a simple local development environment incredibly quick and easy for i.MX platforms.
It should take 5-10 minutes to build or rebuild the VM from scratch with minimal interaction from user side.  

### Dependencies

You must have installed the following software in your host OS:

-  [VirtualBox](https://www.virtualbox.org/) - General-purpose full virtualizer for x86 hardware, targeted at server, desktop and embedded use.
-  [Vagrant](https://www.vagrantup.com/) - Create and configure lightweight, reproducible, and portable development environments.
-  [Git](https://git-scm.com/downloads) - Free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.


### How to Start

Open shell terminal and navigate into root directory with `Vagrantfile` script (use Git BASH instead of CMD in Windows OS).

* Install vagrant plugin for adding VirtualBox guest support in Windows OS. Run it only first time after installing Vagrant application

```bash
  $ vagrant plugin install vagrant-vbguest
```

* Run the following command to bring the Vagrant virtual machine box (VM-Box) up and provision it for compiling the tools:

```bash
  $ vagrant up
```

* After the virtual machine is brought up and provisioned use the following command to enter an SSH session on it:

```bash
  $ vagrant ssh
```

### Other useful commands 

For exiting from SSH session just push `Ctrl+D` keys or run command:

```bash
  $ logout
```

For temporarily shutdown the VM-Box use the following command:

```bash
  $ vagrant halt
```

Update the VM-Box source image if you get the message that new version have been founded.

```bash
  $ vagrant box update
```

If you change any VM-Box settings (e.g. changing the memory size in `local.conf`) you'll need to reload the box with the following command:

```bash
  $ vagrant reload
```

To delete the VM-Box and the data it contains run the following command:

```bash
  $ vagrant destroy
```

> Use it with caution!. When you run `vagrant up` again your VM box will be completely fresh.

The description of all Vagrant commands are located here: [https://www.vagrantup.com/docs/cli](https://www.vagrantup.com/docs/cli/)


### How to Customize VM-Box

The default configuration for VM is stored in `default.conf` file and is using the YAML syntax. You can edit it directly or create a local configuration file `local.conf` with customized settings.


### FAQ

**Machine does't start if run `vagrant up`:**<br>
*Sometime it takes longer time to start up the machine and vagrant finish with error. Just rerun the `vagrant up` command.*
<br>
<br>
**In Windows I'm not able connect to SAMBA share:**<br>
*The hostname must be unique on the same network, else can collide with other machines.*
