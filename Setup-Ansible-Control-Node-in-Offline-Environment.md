## Assumptions
* You will be running Ansible in an Ubuntu Focal VM.

## Prepare Packages
Start with an online VM that matches the specs of your target VM.

Install python3-pip
```bash
sudo apt update
sudo apt install python3-pip
```

Install ansible via pip3
```bash
sudo pip3 install ansible
```

Install pipdeptree via pip3 (we will use this tool to get pip package dependency tree)
```bash
sudo pip3 install pipdeptree
```

