Many publicly available container images are configured to discover services by their service metadata names. 

Internally, all services are given a DNS A record in the format:
```
<service.metadata.name>.<namespace>.svc.cluster.local
```
Internally, all pods are given a DNS A record in the format:
```
<hostname>.<subdomainname>.<namespace>.pod.cluster.local
```

Pod A and Pod B can ping each other without knowing their IPs.
Enable the hostNetwork and set dnsPolicy according to the below example and Pod A and B can ping each other by their respective service.metadata.name.
e.g. Pod A pings Pod B with `ping pg-slave` and Pod B pings Pod A with `ping pg-master`.

Pod A yaml
```yaml
apiVersion: v1
kind: Service
metadata:
  name: pg-master
  labels:
    app: postgresql
spec:
  ports:
    - port: 5432
  selector:
    app: postgresql
    tier: db-master
  clusterIP: None
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: pg-master-network-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: postgresql
      tier: db-master
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - ipBlock:
        cidr: 10.244.0.0/16
  egress:
  - to:
    - ipBlock:
        cidr: 10.244.0.0/16
---
apiVersion: apps/v1 # for versions before 1.9.0 use apps/v1beta2
kind: StatefulSet
metadata:
  name: pg-master
  labels:
    app: postgresql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgresql
      tier: db-master
  serviceName: "postgres-master"
  template:
    metadata:
      labels:
        app: postgresql
        tier: db-master
    spec:
      containers:
      - image: johnn111/commandocloudlet:pg-master-v1
        name: pg-master
        env:
        - name: POSTGRES_USER
          value: postgres
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgresql-pass
              key: password
        - name: POSTGRES_DB
          value: postgres
        - name: PG_REP_USER
          value: rep
        - name: PG_REP_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgresql-pass
              key: password
        ports:
        - containerPort: 5432
          name: pg-master
        volumeMounts:
        - name: pg-master-persistent-storage
          mountPath: /var/lib/postgresql/data      
      hostNetwork: true
      dnsPolicy: ClusterFirstWithHostNet
      volumes:
      - name: pg-master-persistent-storage
        cephfs:
          monitors:
            - 10.142.10.1:6789
            - 10.142.10.2:6789
            - 10.142.10.3:6789
          user: admin
          secretRef:
            name: cephfs-pass
          readOnly: false
          path: "/data/postgresql/"
```

Pod B yaml
```yaml
apiVersion: v1
kind: Service
metadata:
  name: pg-slave
  labels:
    app: postgresql
spec:
  ports:
    - port: 5432
  selector:
    app: postgresql
    tier: db-slave
  clusterIP: None
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: pg-slave-network-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: postgresql
      tier: db-slave
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - ipBlock:
        cidr: 10.244.0.0/16
    ports:
    - protocol: TCP
      port: 5432
  egress:
  - to:
    - ipBlock:
        cidr: 10.244.0.0/16
    ports:
    - protocol: TCP
      port: 5432
---
apiVersion: apps/v1 # for versions before 1.9.0 use apps/v1beta2
kind: StatefulSet
metadata:
  name: pg-slave
  labels:
    app: postgresql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgresql
      tier: db-slave
  serviceName: "postgres-slave"
  template:
    metadata:
      labels:
        app: postgresql
        tier: db-slave
    spec:
      containers:
      - image: johnn111/commandocloudlet:pg-slave-v4
        name: pg-slave
        env:
        - name: POSTGRES_USER
          value: postgres
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgresql-pass
              key: password
        - name: POSTGRES_DB
          value: postgres
        - name: PG_REP_USER
          value: rep
        - name: PG_REP_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgresql-pass
              key: password
        ports:
        - containerPort: 5432
          name: pg-slave
      hostNetwork: true
      dnsPolicy: ClusterFirstWithHostNet
```

Useful Links:  
[K8s pod service DNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)  
[PostgreSQL Master Slave](https://medium.com/@2hamed/replicating-postgres-inside-docker-the-how-to-3244dc2305be)