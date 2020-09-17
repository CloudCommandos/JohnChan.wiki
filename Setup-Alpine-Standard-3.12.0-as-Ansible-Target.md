Default login is root without password.

Change hostname
```bash
vi /etc/hostname
```
```yaml
my_hostname
```
```bash
hostname -F /etc/hostname
```

Configure networking
```bash
vi /etc/networking
```
```yaml
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
        address 192.168.3.159
        netmask 255.255.255.0
        gateway 192.168.3.1

auto eth1
iface eth1 inet static
        address 192.168.6.159
        netmask 255.255.255.0
```
Restart Networking
```bash
service networking restart
```

Add Repositories
```bash
vi /etc/apk/repositories
```
```yaml
http://dl-3.alpinelinux.org/alpine/v3.12/main
https://dl-3.alpinelinux.org/alpine/v3.12/main
ftp://dl-3.alpinelinux.org/alpine/v3.12/main
```

Install ssh
```bash
apk update
apk add openssh
rc-update add sshd
/etc/init.d/sshd start
```

