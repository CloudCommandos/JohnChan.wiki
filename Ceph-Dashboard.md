SSH into one of the ceph nodes then run the following command:
```bash
ceph mgr module enable dashboard
```

The dashboard will be hosted on the ceph node whose ceph-manager daemon is active and on port 7000.  
E.g.  
```
curl pve3:7000
```