# John's unrefined guide on setting up virtual clusters
Google Cloud Platform (GCP) is used for this activity.

Before you create and configure an instance, make sure that you have a nested-VM-enabled image on GCP first. GCP does not allow an instance to have nested VMs if the instance is not licensed to do so. The license is free anyway. To create a nested-VM-enabled image, follow this guide https://cloud.google.com/compute/docs/instances/enable-nested-virtualization-vm-instances. For this activity, we will spin off VMs based on Debian Stretch.

Make sure that your public domain is verified with Google.
https://www.google.com/webmasters/verification/home

Follow this guide for the installation of Proxmox VE and create a virtual bridge, https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_Stretch.

On Google Cloud Platform (GCP) set the firewall rule to allow tcp on port 8006 so that the Proxmox VE's user interface can be accessed. GCP's firewall settings is located under the menu tab NETWORKING > VPC network > Firewall rules.