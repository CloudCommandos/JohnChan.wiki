## Assumptions
* You will be running Ansible in an Ubuntu Focal VM.

## Prepare Packages
Start with an online VM that matches the specs of your target VM.

Install python3-pip
```bash
sudo apt update
sudo apt install python3-pip
sudo apt install sshpass
```

Install ansible via pip3
```bash
sudo pip3 install ansible
```

(Situational) Install other packages that your ansible playbooks may need
```bash
sudo pip3 install pyopenssl
sudo pip3 install pyvmomi
sudo pip3 install pywinrm
```

Install pipdeptree via pip3 (we will use this tool to get pip package dependency tree)
```bash
sudo pip3 install pipdeptree
```

Generate the requirements.txt file
```bash
sudo pipdeptree -fl --warn silence | grep -P '^[\w0-9\-=.]+' > requirements.txt
```


## Setup Offline VM
(Situational) You may need to add into ~/.ssh/config support for legacy algorithms for SSH
```bash
nano ~/.ssh/config
```
```yaml
Host x.x.x.x
    KexAlgorithms +diffie-hellman-group1-sha1
```