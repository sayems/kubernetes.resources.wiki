This is a step-by-step guide to installing and running Kubernetes on your Mac so that you can develop applications locally.

&nbsp;

Table of contents
--
- [Pre-requisite](https://github.com/sayems/kubernetes.resources/wiki/Kubernetes-Cluster-with-Docker-for-Mac/#pre-requisite)
- Get started with Docker for Mac 
   - [Requirements](https://github.com/sayems/kubernetes.resources/wiki/Kubernetes-Cluster-with-Docker-for-Mac/#requirements)
   - [Install Docker for Mac (Manually)](https://github.com/sayems/kubernetes.resources/wiki/Kubernetes-Cluster-with-Docker-for-Mac/#install-docker-for-mac-manually)
   - [Install Docker Toolbox](https://github.com/sayems/kubernetes.resources/wiki/Kubernetes-Cluster-with-Docker-for-Mac/#install-docker-toolbox)
   - [Starting Docker](https://github.com/sayems/kubernetes.resources/wiki/Kubernetes-Cluster-with-Docker-for-Mac/#starting-docker)
   - [Troubleshooting](https://github.com/sayems/kubernetes.resources/wiki/Kubernetes-Cluster-with-Docker-for-Mac/#troubleshooting)
   - [Enabling on startup](https://github.com/sayems/kubernetes.resources/wiki/Kubernetes-Cluster-with-Docker-for-Mac/#enabling-on-startup)
   - [Docker Toolbox Quick Start](https://github.com/sayems/kubernetes.resources/wiki/Kubernetes-Cluster-with-Docker-for-Mac/#docker-toolbox-quick-start)
- [Enable Kubernetes in Docker for Mac](https://github.com/sayems/kubernetes.resources/wiki/Kubernetes-Cluster-with-Docker-for-Mac/#enable-kubernetes-in-docker-for-mac)

&nbsp;

Pre-requisite
--

The only pre-requisite for this guide is that you have [Homebrew](https://brew.sh/) installed. Homebrew is a package manager for the Mac. You’ll also need [Homebrew Cask](https://caskroom.github.io/), which you can install after Homebrew by running ```brew tap caskroom/cask``` in your Terminal.

&nbsp;


Requirements
--
Docker for Mac is the current release of Docker for OSX. Requirements:

- Mac must be 2010 or new model with Intel's hardare support for memory management unit (MMU, virtualization, and Unrestricted mode.
- OSX El Capital 10.11 and newer releases are supported.
- Virtualbox prior to version 4.3.30 must NOT be installed. It is incompatiable. Use a newer version.

&nbsp;

Install Docker for Mac (Manually)
--

Docker for Mac can be downloaded [here](https://hub.docker.com/editions/community/docker-ce-desktop-mac).


&nbsp;

Install Docker Toolbox
--
You can use Homebrew and Homebrew Cask to install ```Docker Toolbox``` which is a collection of useful docker tools such as ```docker-compose```, ```docker-machine``` and ```Kitematic```.
```
$ brew cask install docker       # Install Docker
$ open /Applications/Docker.app  # Start Docker
```

You can find more about docker follow the [documentation here](https://docs.docker.com/).

&nbsp;

Starting Docker
--
If everything works, you should have the following commands available:
```
$ docker info
Containers: 0
Running: 0
Paused: 0
...
```
```
$ docker-compose --version
docker-compose version 1.23.2, build 1110ad01
```
```
docker-machine --version
docker-machine version 0.16.1, build cce350d7
```
&nbsp;

Troubleshooting
--
If you get an error like the one below, you might need to start the Docker daemon.
```
$ docker info
Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?
```

To start the Docker daemon, it probably needs one of these commands
```
open /Applications/Docker.app  # macOS
sudo systemctl start docker    # Arch, Ubuntu, CentOS
```

&nbsp;

Enabling on startup
--
For Arch Linux, Ubuntu and CentOS, this will enable auto-starting of the Docker service:
```
sudo systemctl enable docker
```

&nbsp;

Docker Toolbox Quick Start
--
For quick start find the Docker Quickstart Terminal and double click to launch it. Then you start the hello world container using:
```
$ docker run hello-world
```

[top](#table-of-contents)
&nbsp;


Enable Kubernetes in Docker for Mac
--
Kubernetes is not enabled by default. To enable it, click on the Docker icon, go to ```Preferences | Kubernetes```, select the Enable Kubernetes checkbox and hit ```Apply```.

After a few minutes, Kubernetes will be enabled, as reflected by the green statuses at the bottom of the preferences dialog.

[top](#table-of-contents)
&nbsp;