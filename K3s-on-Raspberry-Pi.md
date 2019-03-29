Learn how you can build your own Kubernetes cluster on Raspberry Pi. In this post, I will explains how to install Raspbian Stretch Lite image on an SD card. You will need another computer with an SD card reader to install the image.

&nbsp;

Table of contents
--
- Raspberry Pi
  - [Step 1: Materials](https://github.com/sayems/kubernetes.resources/wiki/K3s-on-Raspberry-Pi#step-1-materials)
  - [Step 2: Download the image](https://github.com/sayems/kubernetes.resources/wiki/K3s-on-Raspberry-Pi#step-2-download-the-image)
  - [Step 3: Burn Your Image on Sd](https://github.com/sayems/kubernetes.resources/wiki/K3s-on-Raspberry-Pi#step-3-burn-your-image-on-sd)
  - [Step 4: Enable SSH & WiFi](https://github.com/sayems/kubernetes.resources/wiki/K3s-on-Raspberry-Pi#step-4-enable-ssh--wifi)
  - [Step 5: Securing a Raspberry Pi](https://github.com/sayems/kubernetes.resources/wiki/K3s-on-Raspberry-Pi#securing-a-raspberry-pi)
  - [Step 6: Password-less SSH Login](https://github.com/sayems/kubernetes.resources/wiki/K3s-on-Raspberry-Pi#password-less-ssh-login)
  - [Step 7: Change hostname, (ex. k8s-master)](https://github.com/sayems/kubernetes.resources/wiki/K3s-on-Raspberry-Pi#change-hostname--ex-k8s-master)
- Docker & Kubernetes
  - [Install Docker](https://github.com/sayems/kubernetes.resources/wiki/K3s-on-Raspberry-Pi#install-docker)
  - [Install Kubernetes tools](https://github.com/sayems/kubernetes.resources/wiki/K3s-on-Raspberry-Pi#install-kubernetes-tools)
    - [Master Node Setup](https://github.com/sayems/kubernetes.resources/wiki/K3s-on-Raspberry-Pi#master-node-setup)
    - [Join a worker](https://github.com/sayems/kubernetes.resources/wiki/K3s-on-Raspberry-Pi#join-a-worker)
    - [Deployment](https://github.com/sayems/kubernetes.resources/wiki/K3s-on-Raspberry-Pi#deployment)

[top](#table-of-contents)
&nbsp;


## Step 1: Materials
- [4 x Raspberry Pi 3 B+](https://www.amazon.com/ELEMENT-Element14-Raspberry-Pi-Motherboard/dp/B07BDR5PDW/ref=sr_1_6?s=electronics&ie=UTF8&qid=1531014757&sr=1-6&keywords=raspberry+pi+3+b%2B)
- [5 x MicroSD cards](https://www.bestbuy.com/site/sandisk-pixtor-32gb-microsdhc-uhs-i-memory-card/1300086.p?skuId=1300086)
- [4 x 1ft Micro USB cables](https://www.amazon.com/gp/product/B079FL6Y9Z/ref=oh_aui_detailpage_o03_s00?ie=UTF8&psc=1)
- [4 x 1ft Cat cables](https://www.amazon.com/gp/product/B00E5I7T9I/ref=oh_aui_detailpage_o02_s00?ie=UTF8&psc=1)
- [1 x Multi-Pi Stackable Case](https://www.amazon.com/gp/product/B01LVUVVOQ/ref=oh_aui_detailpage_o03_s00?ie=UTF8&psc=1)
- [1 x Desktop USB Port Charger](https://www.amazon.com/gp/product/B00P936188/ref=oh_aui_detailpage_o01_s00?ie=UTF8&psc=1)
- [1 x 8-Port Network Switch](https://www.amazon.com/gp/product/B00KFD0SEA/ref=oh_aui_detailpage_o02_s00?ie=UTF8&psc=1)

[top](#table-of-contents)
&nbsp;

## Step 2: Download the image
Official images for Raspbian Stretch Lite is available to download from the Raspberry Pi website [Downloads page](https://www.raspberrypi.org/downloads/raspbian/).

[top](#table-of-contents)
&nbsp;

## Step 3: Burn Your Image on Sd
You will need to use an image writing tool to install the image you have downloaded on your SD card.

[Etcher](https://etcher.io/) is a graphical SD card writing tool that works on Mac OS, Linux and Windows, and is the easiest option for most users. Etcher also supports writing images directly from the zip file, without any unzipping required. To write your image with Etcher:

- Download Etcher and install it.
- Connect an SD card reader with the SD card inside.
- Open Etcher and select from your hard drive the Raspberry Pi .img or  .zip file you wish to write to the SD card.
- Select the SD card you wish to write your image to.
- Review your selections and click 'Flash!' to begin writing data to the SD card.

[top](#table-of-contents)
&nbsp;

## Step 4: Enable SSH & WiFi

Etcher automatically ejects the drive when the flashing procedure is completed, so you may have to remove and reinsert the microSD card in your computer.

- to enable SSH access, create an empty file called “ssh” (no file extension!) and put it on the microSD card (/boot)
- to enable WiFi, create a file called “wpa_supplicant.conf” with following content, on the microSD card (/boot):

```bash
country=US
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
  ssid="<your_ssid>"
  psk="<your_password>"
  key_mgmt=WPA-PSK
}
```
More information on [How to Setup Wi-Fi On Your Raspberry Pi via the Command Line](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md)

[top](#table-of-contents)
&nbsp;

### Securing a Raspberry Pi
The security of your Raspberry Pi is important. Gaps in security leave your Raspberry Pi open to hackers who can then use it without your permission.

###### Change your default password

```bash
passwd
```

###### Changing your username

To add a new user, enter:
```bash
sudo adduser sayem
```

To add them to the sudo group to give them sudo permissions:
```bash
sudo adduser sayem sudo
```

Force sudo to require a password, enter:
```bash
sudo nano /etc/sudoers.d/010_pi-nopasswd
```

and change the pi entry (or whichever usernames have superuser rights) to:
```bash
sayem ALL=(ALL) PASSWD: ALL
```

More information on [Securing your Raspberry Pi](https://www.raspberrypi.org/documentation/configuration/security.md)

[top](#table-of-contents)
&nbsp;

### Password-less SSH Login

It is possible to configure your Raspberry Pi to allow your computer to access it without providing a password each time you try to connect. To do this you need to generate an SSH key:

###### Check for existing SSH keys
```bash
ls ~/.ssh
```

###### Generate a new SSH key

If you don't have an existing SSH key, you can [Generate a new SSH key and adding it to the ssh-agent](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)

##### Copy your public key to your Raspberry Pi
```bash
ssh-copy-id <USERNAME>@<IP-ADDRESS>
```
Alternatively, if the ssh-copy-id is not available on your system, you can copy the file manually over SSH:

```bash
cat ~/.ssh/id_rsa.pub | ssh <USERNAME>@<IP-ADDRESS> 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'
```

Now try ```ssh <USER>@<IP-ADDRESS>``` and you should connect without a password prompt.

More information on [Passwordless SSH access](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md)
  

[top](#table-of-contents)
&nbsp;


### Change hostname,  (ex. k8s-master)
```bash
sudo raspi-config
```

###### Change hostname
- Select Network Options
- Select ```N1 Hostname``` to change hostname 

###### Change Localisation 
Go back to main menu
- Select option ```4 Localisation Options```
- Select ```T1 Change Locale``` to change Locale

###### Change Timezone
Go back to Change Localisation menu
- Select ```Change Timezone``` to change your Timezone

###### Change Wi-fi country
Go back to Change Localisation menu
- Select ```I4 Change Wi-fi Country``` to your country

### Restart your Raspberry Pi
```bash
sudo reboot
```

[top](#table-of-contents)
&nbsp;

## Install Docker:

It’s not required to install Docker since K3s uses containerd, but it's useful to be able to verify that the pods are actually running. Docker can be installed quickly by running the following command:

```bash
curl -sSL get.docker.com | sh && \
sudo usermod -aG docker sayem \
newgrp docker
```

[top](#table-of-contents)
&nbsp;

### We need to then disable swap. Kubernetes requires swap to be disabled. 
```bash
sudo dphys-swapfile swapoff && \
  sudo dphys-swapfile uninstall && \
  sudo update-rc.d dphys-swapfile remove
```

[top](#table-of-contents)
&nbsp;

### Enable container features

We need to enable container features in the kernel, edit ```/boot/cmdline.txt``` and add the following to the end of the line:

```bash
cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory
```

[top](#table-of-contents)
&nbsp;

### Restart your Raspberry Pi
```bash
sudo reboot
```

[top](#table-of-contents)
&nbsp;

## Install Kubernetes tools:
The current version of k3s is v0.2.0, but you can always visit the [releases page](https://github.com/rancher/k3s/releases) to check for a newer version.


On one of the nodes log in and do the following:

```bash
wget https://github.com/rancher/k3s/releases/download/v0.2.0/k3s-armhf && \
  chmod +x k3s-armhf && \
  sudo mv k3s-armhf /usr/local/bin/k3s
```

[top](#table-of-contents)
&nbsp;

## Master Node Setup

```bash
sudo k3s server &
```

Wait for k3s to start and to download the required images from the Kubernetes registry. This may take a few minutes.



###### You should get an output similar to
```bash
sayem@raspi1:~ $ INFO[2019-03-14T01:08:42.601602978-04:00] Starting k3s v0.2.0 (2771ae1) 
```

Now, press ```Enter``` and run the following command:
```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```
###### Grab the join key:
```
K1089729d4ab5e51a44b1871768c7c04ad80bc6319d7bef5d94c7caaf9b0bd29efc::node:1fcdc14840494f3ebdcad635c7b7a9b7
```

[top](#table-of-contents)
&nbsp;

### Troubleshooting
If you get an error like the one below, you might need to ```reboot``` your Raspberry Pi.
```bash
ERRO[2019-03-14T01:00:25.214592577-04:00] Failed to find memory cgroup, you may need to add "cgroup_memory=1 cgroup_enable=memory" to your linux cmdline (/boot/cmdline.txt on a Raspberry Pi)
```

[top](#table-of-contents)
&nbsp;

Join a worker
--

Now log into another Raspberry Pi like ```raspi2```, ```raspi3```, ```raspi4``` and download the binary if you haven't already done so.

You can download it by running the following command:
```bash
wget https://github.com/rancher/k3s/releases/download/v0.2.0/k3s-armhf && \
  chmod +x k3s-armhf && \
  sudo mv k3s-armhf /usr/local/bin/k3s
```


Now join the worker to the ```server``` with the following:
```bash
$ export NODE_TOKEN="Paste The Join Key here"
$ export SERVER_IP="https://192.168.1.6:6443"
$ sudo -E k3s agent -s ${SERVER_IP} -t ${NODE_TOKEN} &
```

That's it.

&nbsp;

### List your nodes

Now **go back** to ```server``` terminal and run the following command:

```bash
sudo k3s kubectl get node -o wide
```
```bash
NAME     STATUS   ROLES    AGE     VERSION
raspi1   Ready    <none>   6m59s   v1.13.4-k3s.1
raspi2   Ready    <none>   2m15s   v1.13.4-k3s.1
```

[top](#table-of-contents)
&nbsp;

### Deployment


[top](#table-of-contents)
&nbsp;