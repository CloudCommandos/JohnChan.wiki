## Assumptions
* Ubuntu 18.04 VM

## Setup Python3 Virtual Environment
Install pip3 venv
```bash
apt-get update
apt-get install python3-pip
pip3 install venv
```

Create virtual environment
```bash
python3 -m venv /opt/virtualenv
```

Activate virtual environment
```bash
source /opt/virtualenv/bin/activate
```

Install Ansible inside virtual environment
```bash
pip3 install ansible
```