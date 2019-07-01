## Issue:
By default, Kubelet requires swap to be disabled. This will result in conditional fatal errors when the VM is running on a zfs file system host. zfs file system will use up memory space allocated to a VM, but the memory usage is not visible to the VM. This may result in memory shortages that forces the VM to reboot.

## Solution:
If your K8s cluster is setup using kubeadm, create the file `/etc/default/kubelet` with the content:
```yaml
KUBELET_EXTRA_ARGS="--fail-swap-on=false"
```

If your K8s cluster is setup using your own bootstrapping method, put the `--fail-swap-on=false` flag as part of the config in the `/etc/systemd/system/kubelet.service` file