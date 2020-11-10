On your vCenter instance, run the following command to change the default shell to bash
```shell
chsh -s /bin/bash
```

Then from your host, run ssh-copy-id command to copy the SSH keys to the vCenter instance
```bash
ssh-copy-id root@your-vcenter
```

Password-less SSH should now work as expected