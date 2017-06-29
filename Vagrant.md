Vagrant is a tool for building and managing virtual machine environments in a single workflow. With an easy-to-use workflow and focus on automation, Vagrant lowers development environment setup time, increases production parity, and makes the "works on my machine" excuse a relic of the past.

### Useful commands

* **`vagrant up`** - bring the virtual machine up and provision it
* **`vagrant ssh`** - enter SSH session for provisioned virtual machine
* **`vagrant halt`** - shutdown actually running virtual machine
* **`vagrant reload`** - reload the virtual machine with actual config, e.g. if you change the memory size or some  in `local.conf`)
* **`vagrant destroy`** - completely remove the virtual machine with all user data (when you run `vagrant up` again your VM will be completely fresh)
* **`vagrant box update`** - update the box for the current Vagrant environment if there are updates available.

The description of all Vagrant commands are located here: [https://www.vagrantup.com/docs/cli](https://www.vagrantup.com/docs/cli/)
