# Cours 23/06/2020

Landscape c'est comme Puppet.

Avec JUJU on peut choisir sur quelles machines du MAAS déployer un service.

Landscape est limité à l'utilisation de 60 machines au delà on doit payer.

Afficher les informations sur une machine

`juju show-machine <nom machine>`

LXD c'est un orchestrateur de LXC.

Le quorum permet de gérer le minimum de machines sur un cluster.

Sur un cluster Ceph, on se connecte sur le mon leader
pour afficher les informations concernant le cluster Ceph

```
sudo ceph -s
sudo ceph -w
```

Voir si le cluster répond

`sudo ceph health`

Sans CephFS pas de haute disponibilitée.

Block storage sur Openstack c'est Cinder et c'est compatible S3 (Amazon).

Le projet qui permet de faire tourner Kubernetes sur une seule machine est Minikube.

Le cloud hybride c'est la combinaison d'un cloud public et un cloud privé sur plusieurs régions.

Il faut obligatoirement une deuxième carte réseau pour pouvoir déployer Openstack

Load balancer sur Openstack -----> Octavia

# A faire / a voir

```
object storage
block storage
Chaque image a son propre disque
Vault
```

