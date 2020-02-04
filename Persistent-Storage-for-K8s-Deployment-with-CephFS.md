This tutorial uses Ceph's admin key and should not be used for production setups.  

Obtain the ceph admin key from the ceph-node. Copy only the key.
```bash
ceph auth get client.admin
```
Store your CephFS password
```bash
kubectl create secret generic cephfs-pass -n YOUR_NAME_SPACE --from-literal=key=<THE_COPIED_KEY>
```

Mount the CephFS root directory first and create a directory for your deployment's persistent storage
```bash
mkdir /mnt/temp_cephfs
mount -t ceph 10.1.1.1:6789:/ /mnt/temp_cephfs -o name=admin,secret=<THE_COPIED_KEY>
cd /mnt/temp_cephfs
mkdir -p directory/in/cephfs_root
```
Optional: Unmount
```bash
cd /mnt
umount /mnt/temp_cephfs
```

Here is an example of what your k8s deployment would look like:
```yaml
apiVersion: apps/v1 # for versions before 1.9.0 use apps/v1beta2
kind: Deployment
metadata:
  name: mariadb
  labels:
    app: mariadb
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mariadb
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: mariadb
    spec:
      containers:
      - image: mariadb:latest
        name: mariadb
        env:
        # ...
        ports:
        - containerPort: 3306
          name: mariadb
        volumeMounts:
        - name: mariadb-persistent-storage
          mountPath: /var/lib/mysql
      volumes:
      - name: mariadb-persistent-storage
        cephfs:
          monitors:
            - 10.1.1.1:6789
            - 10.1.1.2:6789
            - 10.1.1.3:6789
          user: admin
          secretRef:
            name: cephfs-pass
          readOnly: false
          path: "/directory/in/cephfs_root/"
```