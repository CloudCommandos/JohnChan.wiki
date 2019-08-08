This guide walks you through the steps required to set up Kubernetes Operator SDK.

---
## Install Dependencies
Install Dep
```bash
curl https://raw.githubusercontent.com/golang/dep/master/install.sh | sh
```

Install Golang
```bash
wget https://dl.google.com/go/go1.12.7.linux-amd64.tar.gz
tar -C $HOME -xzf /home/nikhita/Downloads/go1.12.7.linux-amd64.tar.gz
```
Modify environment variables using your user's '.profile'
```bash
nano $HOME/.profile
#  export GOPATH=$HOME/go
#  export PATH=$PATH:$(go env GOPATH)/bin
```


Clone Kubernetes Operator SDK Repository
```bash
mkdir -p $GOPATH/src/github.com/operator-framework
git clone https://github.com/operator-framework/operator-sdk $GOPATH/src/github.com/operator-framework
```


Clone Kubernetes Repository
```bash
mkdir -p $GOPATH/src/k8s.io
git clone git://github.com/kubernetes/kubernetes $GOPATH/src/k8s.io/kubernetes
```