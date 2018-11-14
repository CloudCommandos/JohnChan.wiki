### Differences between a VM and a Container
| VM | Container |
| ---- | ---- |
| Memory is allocated on setup | Memory is utilized on demand |
| Isolation is at hardware level (more secure) | Isolation is at virtual memory level (less secure) |
| Has individual OS libraries and kernel | Shares Host's OS libraries and kernel |
| Slower to run due to hardware emulation | Faster to run because they run directly on the host server |
| Does not have direct access to host's hardware | Has direct access to host's hardware |
| OS updates are done on each VM | OS updates are done on host |

### Pros and cons of using a Container vs a VM

### Different types of Containers in the wild
| Type | Description |
| ---- | ---- |
| Linux Containers (LXC) |  |
| Docker |  |

## Install Docker on Debian 9
Install the necessary packages for apt to be able to download packages over https.
```bash
sudo apt install apt-transport-https ca-certificates curl gnupg2 software-properties-common
```
Add GPG key for Docker repository
```bash
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -
```
Add Docker repository
```bash
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/debian $(lsb_release -cs) stable"
```
Run update with the new repository
```bash
sudo apt update
```
Install Docker
```bash
sudo apt install docker-ce
```

## Install Docker Compose
Install Docker Compose with curl.
```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.23.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```
Give execute permission to the docker-compose binary.
```bash
sudo chmod +x /usr/local/bin/docker-compose
```

Useful Links: 
[How to Install and Use Docker on Debian 9](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-debian-9)
