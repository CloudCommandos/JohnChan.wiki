Run the following command to test sshd and see what the problem is
```bash
sshd -t
```

If the problem is unable to load the keys in /etc/ssh/, regenerate the keys
```bash
ssh-keygen -A
```

Restart sshd.service
```bash
systemctl restart sshd.service
```

Check sshd.service
```bash
systemctl status sshd.service
```