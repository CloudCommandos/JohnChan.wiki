## Assumptions
* Ubuntu 18.04

## Install Chef Inspec
```bash
wget https://packages.chef.io/files/stable/inspec/4.18.85/ubuntu/18.04/inspec_4.18.85-1_amd64.deb
apt install ./inspec_4.18.85-1_amd64.deb

inspec detect
```

## Use Inspec Market
List Inspec supermarket profiles
```bash
inspec supermarket profiles
```

Use supermarket profile, e.g. dev-sec/linux-baseline
```bash
inspec supermarket exec dev-sec/linux-baseline --key-files /root/.ssh/id_rsa -t ssh://john@pve0
# or
inspec supermarket exec dev-sec/linux-baseline -t ssh://john:password@pve0
```