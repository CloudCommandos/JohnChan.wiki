## What a Container Orchestrator does that Docker Engine doesn't
A container Orchestrator can manage containers with awareness across multiple nodes while an instance of Docker can only manage containers residing on the same host as it. A container orchestrator handles higher level tasks inclusive of service-discovery, load balancing, container scheduling, and network policies while Docker Engine handles the actual operation execution on containers.

## Orchestrators in the Wild
| Orchestrator | Description |
| --- | --- |
| Kubernetes |  |
| Docker Swarm | Can handle up to 30,000 containers and clusters of up to 1,000 nodes |
| Marathon |  |
| Amazon ECS |  |
| Azure Container Service |  |
| HashiCorp Nomad |  |

## How K8s Controllers Work
For a cluster of Kubernetes nodes, there are master nodes (at least one) and worker nodes. The master node is where the controller of the cluster resides in. The master node will not be hosting any container, that is the job of the worker nodes. The master node communicates with the worker nodes through the node agents called kubelets on each worker node. The pod specifications are communicated from the master node to the kubelets and the kubelets will instruct Docker accordingly to manage the containers of the pods.

When using root user to run kubectl commands
```bash
export KUBECONFIG=/etc/kubernetes/admin.conf
```

Helpful Links:  
[How does Kubernetes work?](https://blog.octo.com/en/how-does-it-work-kubernetes-episode-1-kubernetes-general-architecture/)  
[How to Install Kubernetes on Ubuntu 16](https://www.alibabacloud.com/blog/how-to-install-and-deploy-kubernetes-on-ubuntu-1604_592719?utm_content=se_1000402865&gclid=Cj0KCQiArqPgBRCRARIsAPwlHoWMMutPCNBM1ugDpoIvy0JTpfO7j4NjzgkBiVmHOAFEqikWlFei2mAaAggFEALw_wcB)  
[Creating a Cluster on Kubernetes](https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/)