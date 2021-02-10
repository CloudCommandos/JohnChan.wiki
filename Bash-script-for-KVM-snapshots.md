Bash script to create snapshots for all KVM virtual machines hosted using Virt-Manager.

```bash
#/bin/bash

vms=( $(virsh list --all --name) )
for (( i=0; i<${#vms[@]}; i++ ));
do
  timenow=$(date '+%d%b%Y')
  snapshot_name="cronjob_${timenow}"
  echo -e "\nCreating snapshot for ${vms[$i]}..."
  virsh snapshot-create-as --domain ${vms[$i]} --name "${snapshot_name}"
done
```