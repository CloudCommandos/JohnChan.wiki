Assume you want to run /root/myjob.sh every 3 hours.  

Install flock
```bash
apt install util-linux
```

```bash
crontab -e
```
```yaml
0 */3 * * * /usr/bin/flock -n /tmp/myjob.lockfile /bin/bash -c "cd /root;./myjob.sh > $(date '+%Y-%m-%d-%H_%M_%S').txt;"
```