Instructions for installing [KinD](https://github.com/kubernetes-sigs/kind) (Kubernetes in Docker) on macOS

&nbsp;

Table of contents
--
- [Configuring kind Cluster](https://kind.sigs.k8s.io/docs/user/quick-start/#configuring-your-kind-cluster)
   - [Multi-node clusters](#multi-node-clusters)

&nbsp;

## Go

Start by installing [Go](https://golang.org/doc/install), if you don't already have it.

If you’re on a Mac, the quickest way to install Go is with Homebrew:
```bash
$ brew update
$ brew install go --cross-compile-common
```
Once installed, configure the [GOPATH](https://github.com/golang/go/wiki/GOPATH) with [Godep](https://github.com/tools/godep)

```bash
$ go get github.com/tools/godep
```

Now add the following to your `~/.zshrc` or `~/.bash_profile`
```zsh
export GOPATH=$HOME/go
export GOROOT=/usr/local/opt/go/libexec
export PATH=$PATH:$GOPATH/bin
export PATH=$PATH:$GOROOT/bin

```


&nbsp;


## Docker

Install [Docker](https://hub.docker.com/editions/community/docker-ce-desktop-mac) if you don't have it already.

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

### Multi-node clusters

Create a `kind.yaml` file in your `~` directory

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
```
Now, run the following command:
```
cd ~
kind create cluster --config ~/kind.yaml
```