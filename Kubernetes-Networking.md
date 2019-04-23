All Pods:
* Pod IP: 10.244.2.135
* Namespace: my-namespace
* Pod DNS A Record: 10-244-2-135.my-namespace.pod.cluster.local

Pods with Hostname and Subdomain configured:
* Hostname: hostname
* Subdomain : svc-1 (must have Service object with the same name)
* Namespace: my-namespace
* Pod DNS A Record: hostname.svc-1.my-namespace.svc.cluster.local

Pods under Deployments with Hostname and Subdomain configured:
* Hostname: hostname
* Subdomain : svc-1 (must have Service object with the same name)
* Namespace: my-namespace
* Pod DNS A Record: hostname.svc-1.my-namespace.svc.cluster.local

Pods under Stateful Sets:
* Stateful Set metadata name: stateful
* Namespace: my-namespace
* Pod DNS A Record: stateful-0.stateful.my-namespace.svc.cluster.local

Useful links:  
[kubernetes-dns default ndots may affect performance](https://pracucci.com/kubernetes-dns-resolution-ndots-options-and-why-it-may-affect-application-performances.html)