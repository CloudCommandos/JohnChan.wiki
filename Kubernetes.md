# Kubernetes Overview
## What a Container Orchestrator does that Docker Engine doesn't
A container Orchestrator can manage containers with awareness across multiple nodes while an instance of Docker can only manage containers residing on the same host as it. A container orchestrator handles higher level tasks inclusive of service-discovery, load balancing, container scheduling, and network policies while Docker Engine handles the actual operation execution on containers.

## Orchestrators in the Wild
| Orchestrator | Description |
| --- | --- |
| Kubernetes | No more than 5000 nodes, no more than 150000 total pods, no more than 300000 total containers, no more than 100 pods per node |
| Docker Swarm | Can handle up to 30,000 containers and clusters of up to 1,000 nodes |
| Marathon |  |
| Amazon ECS |  |
| Azure Container Service |  |
| HashiCorp Nomad |  |

## How K8s Controllers Work
For a cluster of Kubernetes nodes, there are master nodes (at least one) and worker nodes. The master node is where the controller of the cluster resides in. The master node will not be hosting any container by default, that is the job of the worker nodes. The master node communicates with the worker nodes through the node agents called kubelets on each worker node. The pod specifications are communicated from the master node to the kubelets and the kubelets will instruct Docker accordingly to manage the containers of the pods.  

---
# Kubernetes Workload - WordPress and MariaDB
## Set up Ceph Cluster
A persistent volume of type "local" is active on one worker node at a time, therefore data synchronization across pods on different nodes or during node migration is not possible without the use of 3rd party storage syncing solutions.
There are many available options but for this task we will use Ceph. You'll need at least 3 OSDs for Ceph to report a healthy status. Make sure that all your nodes can be accessed via ssh from the admin-node.  

On your Ceph Admin Node:  
Install Ceph-Deploy. Change 'jewel' to your Ceph release.
```bash
wget -q -O- 'https://download.ceph.com/keys/release.asc' | sudo apt-key add -
echo deb https://download.ceph.com/debian-jewel/ $(lsb_release -sc) main | sudo tee /etc/apt/sources.list.d/ceph.list
sudo apt update
sudo apt install ceph-deploy
```
Create Ceph-Cluster directory
```bash
mkdir my-ceph
cd my-ceph
```
Create the Ceph cluster
```bash
ceph-deploy new admin-node
```
Edit ceph.conf file and add in the ceph network
```bash
vim ceph.conf

public network = 10.142.10.0/24
```
Install Ceph packages on your Ceph cluster nodes
```bash
ceph-deploy install admin-node ceph-node-2 ceph-node-3
```
Deploy initial monitors and create Ceph keys
```bash
ceph-deploy mon create-initial
```
Copy configuration files and keys to the nodes
```bash
ceph-deploy admin admin-node ceph-node-2 ceph-node-3
```
Create OSDs. Make sure that the disks are at least 6GB.
```bash
ceph-deploy osd create admin-node:/dev/sdb
ceph-deploy osd create ceph-node-2:/dev/sdb
ceph-deploy osd create ceph-node-3:/dev/sdb
```
Create Meta-data server for CephFS
```bash
ceph-deploy mds create admin-node
```
Add Monitors
```bash
ceph-deploy mon add ceph-node-2
ceph-deploy mon add ceph-node-3
```
Check the Ceph Cluster
```bash
ceph quorum_status --format json-pretty
```

## Create CephFS
Create two storage pools
```bash
ceph osd pool create cephfs_data 128
ceph osd pool create cephfs_metadata 128
```
Create CephFS using the two pools
```bash
ceph fs new cephfs cephfs_metadata cephfs_data
```
Check that CephFS is up
```bash
ceph mds stat

#e10: 1/1/1 up {0=admin-node=up:active}
```

Obtain the ceph admin key from the admin-node. Copy only the key.
```bash
ceph auth get client.admin
```
When using root user to run kubectl commands
```bash
export KUBECONFIG=/etc/kubernetes/admin.conf
```  
Store your CephFS password
```bash
kubectl create secret generic cephfs-pass --from-literal=key=YOUR_KEY
```  

## Deploy Nginx for reverse proxy
Work in a new directory
```bash
mkdir ~/kubeproj
cd ~/kubeproj
```

Create Nginx configuration file nodeapp.conf. Change the server IPs into your worker node IPs. Change the server_name into your sub domain for WordPress.
```bash
vim nodeapp.conf

upstream backend {
    server 35.231.122.18:23607;
    server 35.185.6.214:23607;
}

server {
  listen 80;

  server_name subdomain1.commandocloudlet.com;

  location / {
      proxy_pass http://backend;
  }
}
```
Create configmap to transfer configuration into Nginx pods
```bash
kubectl create configmap nginx-wordpress --from-file=to_wordpress_config=nodeapp.conf
```

Create NginxDeployment File deployNginx.yml
```bash

```

## Deploy WordPress and MariaDB in Separate Pods
Store your MariabDB and WordPress passwords
```bash
kubectl create secret generic mariadb-pass --from-literal=password=YOUR_PASSWORD
kubectl create secret generic wordpress-pass --from-literal=password=YOUR_PASSWORD
```  

Create MariaDB Deployment File deployMariaDB.yml
```bash
apiVersion: v1
kind: Service
metadata:
  name: wordpress-mariadb
  labels:
    app: wordpress
spec:
  ports:
    - port: 3306
  selector:
    app: wordpress
    tier: mariadb
  clusterIP: None
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: wordpress-mariadb-network-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: wordpress
      tier: mariadb
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - ipBlock:
        cidr: 10.244.0.0/16
    - podSelector:
        matchLabels:
          app: wordpress
          tier: frontend
    ports:
    - protocol: TCP
      port: 3306
  egress:
  - to:
    - ipBlock:
        cidr: 10.244.0.0/16
    ports:
    - protocol: TCP
      port: 3306
---
apiVersion: apps/v1 # for versions before 1.9.0 use apps/v1beta2
kind: Deployment
metadata:
  name: wordpress-mariadb
  labels:
    app: wordpress
spec:
  selector:
    matchLabels:
      app: wordpress
      tier: mariadb
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: wordpress
        tier: mariadb
    spec:
      containers:
      - image: mariadb:latest
        name: mariadb
        env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mariadb-pass
              key: password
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
            - 10.142.10.1:6789
            - 10.142.10.2:6789
            - 10.142.10.3:6789
          user: admin
          secretRef:
            name: cephfs-pass
          readOnly: false
          path: "/"
```  

Create WordPress Deployment File deployWordPress.yml
```bash
apiVersion: v1
kind: Service
metadata:
  name: wordpress
  labels:
    app: wordpress
spec:
  ports:
    - port: 80
      nodePort: 32607 #you can choose any port between 30000 - 32767
  selector:
    app: wordpress
    tier: frontend
  type: NodePort
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wordpress
  labels:
    app: wordpress
spec:
  selector:
    matchLabels:
      app: wordpress
      tier: frontend
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: wordpress
        tier: frontend
    spec:
      containers:
      - image: wordpress:4.8-apache
        name: wordpress
        env:
        - name: WORDPRESS_DB_HOST
          value: wordpress-mariadb
        - name: WORDPRESS_DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: wordpress-pass
              key: password
        ports:
        - containerPort: 80
          name: wordpress
        volumeMounts:
        - name: wordpress-persistent-storage
          mountPath: /var/www/html
      volumes:
      - name: wordpress-persistent-storage
        cephfs:
          monitors:
          - 10.142.10.1:6789
          - 10.142.10.2:6789
          - 10.142.10.3:6789
          user: admin
          secretRef:
            name: cephfs-pass
          readOnly: false
          path: "/"
```  

Reboot all your nodes
```bash
sudo reboot
```

Deploy MariaDB and WordPress
```bash
cd ~/kubeproj
kubectl create -f deployMariaDB.yml
kubectl create -f deployWordPress.yml
```

You can now access your WordPress website via your domain/public IP with specified port 32607 (or the node port of your choice) http://yourdomain:32607.


Helpful Links:  
[How does Kubernetes work?](https://blog.octo.com/en/how-does-it-work-kubernetes-episode-1-kubernetes-general-architecture/)  
[Installing Kubeadm](https://kubernetes.io/docs/setup/independent/install-kubeadm/)  
[Creating a Single Master Cluster on Kubernetes](https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/)  
[Creating MySQL and WordPress with Persistent Volume](https://kubernetes.io/docs/tutorials/stateful-application/mysql-wordpress-persistent-volume/)  
[Ceph-deploy Installation](http://docs.ceph.com/docs/mimic/start/quick-ceph-deploy/)  
[Setting up CephFS](https://blog.kingj.net/2017/04/15/how-to/using-ceph-fs-persistent-volumes-with-kubernetes-containers/)  
[Kube-deploy issues with CephFS](https://github.com/kubernetes/kube-deploy/issues/264)  
[Install Calico for Policy and Flannel for Networking](https://docs.projectcalico.org/v3.3/getting-started/kubernetes/installation/flannel)  