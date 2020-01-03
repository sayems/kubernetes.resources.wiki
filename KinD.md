&nbsp;

Instructions for installing [KinD](https://github.com/kubernetes-sigs/kind) (Kubernetes in Docker) on macOS

&nbsp;

## Go

Start by installing [Go](https://golang.org/doc/install), if you don't already have it.

If you’re on a Mac, the quickest way to install Go is with Homebrew:
```bash
$ brew update
$ brew install go --cross-compile-common
```
Once installed, create a workspace, configure the [GOPATH](https://github.com/golang/go/wiki/GOPATH) and add the workspace's bin folder to your system path:

```bash
$ mkdir $HOME/go
$ export GOPATH=$HOME/go
$ export GOROOT=/usr/local/opt/go/libexec
$ export PATH=$PATH:$GOPATH/bin
$ export PATH=$PATH:$GOROOT/bin
```

Go Dependencies via [Godep](https://github.com/tools/godep)

```bash
$ go get github.com/tools/godep
```


&nbsp;


## Docker

Install [Docker](https://docs.docker.com/install/) if you don't have it already.

```bash
brew cask install docker
```

&nbsp;

## Kubectl

[https://kubernetes.io/docs/reference/kubectl/overview/](https://kubernetes.io/docs/reference/kubectl/overview/)

Install with brew:
```bash
$ brew install kubernetes-cli
```


&nbsp;


## [KiND](https://kind.sigs.k8s.io/docs/user/quick-start/)

Install via Homebrew:
```bash
brew install kind
```


Create a cluster and switch the context of Kubectl:

```bash
$ kind create cluster --name sample
$ export KUBECONFIG="$(kind get kubeconfig-path --name="sample")"
$ kubectl cluster-info
```
