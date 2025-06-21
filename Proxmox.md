# VLAN
First [setup VLAN](../OpenWrt#vlan) for the rest of the network.

Leave the port connected to the proxmox node as 'untagged' and ensure there is a primary VLAN.

## guest
To assign VMs/containers to a VLAN, in the network setting of the node mark the bridge you a using (`vmbr0`) as "VLAN-aware".

Then in either the hardware settings of the VM or the network settings of the container, add the VLAN tag.

Since the port on the switch is still 'untagged' this will remove access to your guests.

## host
Once you switch the port on your switch to 'tagged', you'll regain access to the guests, but you'll lose access to the management UI, if you are accessing proxmox from a VLAN, since it is on the default VLAN 1.

To retain access, add a Linux VLAN with the name `vmbr0.<vlan id>` and assign it an IP before switching to 'tagged'.