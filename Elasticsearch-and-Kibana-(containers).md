Photon3.0 Minimal


`/etc/security/limits.conf`
```yaml
# ...
# allow user 'elasticsearch' mlockall
elasticsearch soft memlock unlimited
elasticsearch hard memlock unlimited
```