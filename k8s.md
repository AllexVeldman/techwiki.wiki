## Statefullset resize volume
Statefullsets don't update the existing PVC if you change the template.

https://github.com/kubernetes/enhancements/pull/4651

To actually resize the PVC (and as an effect the PV):
- Change the size in the statefullset template.\
    This won't change anything but will ensure the state is consistant later.
- Scale down the operator owning the statefullset (prometheus-operator, postgres-operator, ...).\
    This is so the statefullset won't be immediately recreated.
- Delete the statefullset with propagation `orphan`.\
    This will keep the Pod running while we do the next step
- Edit the PVC to match the statefullset template size.\
    This will trigger the resize, if the StorageClass supports it.
- Scale up the operator owning the statefullset.\
    This will recreate the statefullset, which will take ownership of the orphaned Pod and PVC.
    