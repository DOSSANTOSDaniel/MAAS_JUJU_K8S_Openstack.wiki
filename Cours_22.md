# MAAS JUJU Openstack Kubernetes

Proxmox  ----> turnkey.
JUJU ----> charms.

**Ussuri** c’est la nouvelle version d’Openstack.

**JAAS** (juju as a service).

Un **bundle** c'est la combinaison de plusieurs charms pour créer un service donnée.
Le concept de models sur juju en ligne de commande c’est le même concept que Bundle:
Juju (models)------> bundle

Sur kubernetes Etcd est une unité de stockage distribuée persistante et légère de données clé-valeur développée par CoreOS.

Le SDN sur kubernetes c’est : Flannel

Sur Ubuntu, Cloud-init permet d’approvisionner des machines.

Juju permet de déployer des ensembles de services.

C’est l’équipe de CoreOS qui a développé le SDN Flannel.

Fedora Core Os c’est une distribution optimisée pour le cloud, elle se met à jour à chaque démarrage.

Initcloud c'est comme coreos.

Initcloud est aussi intégré à proxmox.

Initcloud permet de provisionner des machines sur le cloud.

L’infrastructure vue en cour est composée de MAAS et JUJU.

JUJU utilise LXD pour déployer des conteneurs.

Octavia permet la haute disponibilitée c'est un service d'Openstack (Load-balancing).

Vault permet de stocker en lieu sûre les secrets (certificats, passwd ...).

HPC (high performance computing), superordinateur spécialement conçu pour le calcul.

Le SDN OpenVswitch est utilisé sur Openstack et Proxmox.

MySQL InnoDB Cluster est la solution native de Haute disponibilité de MySQL.

Sur RedHat Openshift c'est à moitier l'équivalent de JUJU.

OVN OpenVSwitch network.

Ceilometer et Gnocchi sont des outils permettant de faire de la télémétrie sur Openstack.

Avec JUJU on fait du multi-cloud, chaque client va avoir son propre cloud, entre chaque cloud tout est isolés.

Sur ubuntu Landscape est l'équivalent de puppet, chef...


## Interfaces web

**JUJU**
https://tychecloud.wf:17070/dashboard/models

**kubernetes**
https://tychecloud.wf/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/#/node?namespace=default


## sites web

https://ubuntu.com/blog/ovhcloud-drives-flash-storage-strategy-with-lxd

https://github.com/openstack-charmers

https://www.server-world.info/en/note?os=CentOS_8&p=openstack_ussuri&f=5

https://jaas.ai/search?type=bundle

https://landscape.canonical.com/
