# VLAN
## guest
To assign VMs/containers to a VLAN, in the network setting of the node mark the bridge you a using (`vmbr0`) as "VLAN-aware".

Then in either the hardware settings of the VM or the network settings of the container, add the VLAN tag.

## host
Once you switch the port on your switch to 'tagged', you'll lose access to the management UI, if you are accessing proxmox from a VLAN, since it is on the default VLAN 1.
To retain access, add a Linux VLAN with the name `vmbr0.<vlan id>` and assign it an IP.