Photon3.0 Minimal


insert into `/etc/sysctl.conf`
```bash
vi /etc/sysctl.conf
```
```yaml
# ...
vm.max_map_count=262144
```

Edit containerd.service
```bash
systemctl edit containerd.service
```
```yaml
[Service]
LimitMEMLOCK=infinity
```

