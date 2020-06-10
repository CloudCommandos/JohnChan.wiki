Install prerequisites
```bash
sudo apt install ca-certificates curl openssh-server postfix
```
For Postfix installation, select "Internet Site".

Download the repository script
```bash
cd /tmp
curl -LO https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh
```

Run the script
```bash
sudo bash /tmp/script.deb.sh
```

Install Gitlab CE
```bash
sudo apt install gitlab-ce
```

Configure Gitlan
```bash
nano /etc/gitlab/gitlab.rb
```

Restart Gitlab
```bash
sudo gitlab-ctl reconfigure
```
```