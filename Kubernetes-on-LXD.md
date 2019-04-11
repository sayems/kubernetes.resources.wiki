> In progress....


The best way to create a Kubernetes cluster is to use Vagrant with LXC 

&nbsp;

Table of contents
--
- [Prerequisite](#prerequisite)
- [Installation](#Installation)
  - [Install Vagrant](#install-vagrant)
  - [Install Ansible](#install-ansible)


&nbsp;

[top](#table-of-contents)

&nbsp;


Prerequisite
--
- Ubuntu 18.04+
- LXC 2.1+
- Ansible 2.6+
- Vagrant 2.2.4+
  - Vagrant-lxc plugin
- Kubernetes CLI


&nbsp;

[top](#table-of-contents)

&nbsp;



Installation
--

If you’re in a hurry, you can just copy and paste the following commands into your terminal:
```
sudo apt-get -y purge vagrant && \
wget https://releases.hashicorp.com/vagrant/2.2.4/vagrant_2.2.4_x86_64.deb && \
sudo dpkg -i vagrant*.deb && \
sudo apt-get -y install build-essential git ruby lxc lxc-templates cgroup-lite redir && \
vagrant plugin install vagrant-lxc && \
vagrant lxc sudoers
```

For a step-by-step explanation, read on.

&nbsp;

### Install Vagrant


For Ubuntu 18.04 Bionic or newer, you can just install from apt:
```
sudo apt install vagrant
```
For Ubuntu 16.04 Xenial and 14.04 Trusty, you’ll need a more recent version of Vagrant than what’s available in the official Ubuntu repositories.

First uninstall any vagrant package you may have installed from the Ubuntu repository:
```
sudo apt-get purge vagrant
```

Now download and install the .deb package for [Vagrant](https://www.vagrantup.com/downloads.html). E.g.:
```
wget https://releases.hashicorp.com/vagrant/2.2.4/vagrant_2.2.4_x86_64.deb
sudo dpkg -i vagrant*.deb
```
### Install remaining dependencies
Now install git and lxc-related packages:
```
sudo apt-get install build-essential git ruby lxc lxc-templates cgroup-lite redir
```

### Install the vagrant lxc plugin
```
vagrant plugin install vagrant-lxc
```

### Configure sudo to be passwordless
Finally, [configure sudo to be passwordless when using Vagrant LXC](https://github.com/fgrehm/vagrant-lxc#avoiding-sudo-passwords):
```
vagrant lxc sudoers
```

&nbsp;

### Install Ansible
```
apt-get update
apt-get install -y software-properties-common
apt-add-repository ppa:ansible/ansible	#回车确认
apt-get update
apt-get install ansible 
```


