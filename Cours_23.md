# Cours 23/06/2020

Landscape : c'est comme Puppet

Avec JUJU on peut choisir sur quelles machines du MAAS deployer un service.

Landscape est limité à l'utilisation de 60 machies au dela on doit payer.

Afficher les informations sur une machine

`juju show-machine <nom machine>`

LXD c'est un orchestrateur de LXC.

Le quorum : permet de gérer le minimum de machines sur un cluster.

Sur un cluster Ceph, on se connecte sur le mon leader
Afficher des informations concernant le cluster Ceph

```
sudo ceph -s 
sudo ceph -w
```

Voir si le cluster répond

`sudo ceph health`