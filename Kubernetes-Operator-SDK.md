This guide walks you through the steps required to set up Kubernetes Operator SDK.

---
## Install Dependencies
Install Dep
```bash
curl https://raw.githubusercontent.com/golang/dep/master/install.sh | sh
```
Install Golang
```bash
wget https://dl.google.com/go/go1.12.8.linux-amd64.tar.gz
tar -C $HOME -xzf go1.12.8.linux-amd64.tar.gz
```
Modify environment variables using your user's '.profile'
```bash
nano $HOME/.profile
#  export GOPATH=$HOME/go
#  export PATH=$PATH:$(/root/go/bin/go env GOPATH)/bin
```
Clone Kubernetes Operator SDK Repository
```bash
mkdir -p $GOPATH/src/github.com/operator-framework
git clone https://github.com/operator-framework/operator-sdk $GOPATH/src/github.com/operator-framework/operator-sdk
cd $GOPATH/src/github.com/operator-framework/operator-sdk
make install
```

---
## Create a New Operator
Create new project
```bash
cd $GOPATH/src
export GO111MODULE=on   #or make permanent with echo 'export GO111MODULE=on' >> $HOME/.profile
operator-sdk new --dep-manager=dep your-operator-project-name
```
```bash
operator-sdk add api --api-version=example.com/v1alpha1 --kind=Examplekind
operator-sdk add controller --api-version=example.com/v1alpha1 --kind=Examplekind
```
Build your operator
```bash
cd $GOPATH/src/your-operator-project-name
go mod vendor
operator-sdk build repository-name/image-name:image-version
```

DEBUG
If your building process runs into errors, the following are some fixes:
file: ./vendor/contrib.go.opencensus.io/exporter/ocagent/ocagent.go
Change `alwaysSample := csamp.Decision == true` to `alwaysSample := csamp.Decision == tracepb.ConstantSampler_ALWAYS_ON`