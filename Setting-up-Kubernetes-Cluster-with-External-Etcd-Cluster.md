## Prerequisites
* Disable swap for all nodes. (run `swapoff -a` and modify /etc/fstab)
* One K8s master node should have SSH access to all nodes for this setup process. ()
* One etcd node should have SSH access to all etcd nodes for this setup process. (SSH key access is recommended)

## Setup Etcd Cluster
Run the following bash script on the etcd node that has SSH access to all