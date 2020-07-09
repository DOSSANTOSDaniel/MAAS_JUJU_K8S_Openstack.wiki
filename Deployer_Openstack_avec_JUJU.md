# Déployer Openstack

Démarrage de JUJU controller sur MAAS.

Création d'un nouveau model

`juju add-model openstack-base1`

Afficher les modèles

`juju models`

Ajouter le bundle de Openstack

`charm pull openstack-base ~/openstack-base1`

`cd openstack-base1/`

Modifier le nom de l'interface réseau sur le fichier bundle.yaml
Ici c'est la deuxième interface réseau de la machine MAAS

`vim bundle.yaml`

Déployer Openstack

`juju deploy ./bundle.yaml`

Afficher l'avancement du déploiement

`juju status`

`watch -cd -n 1 juju status --color`

Connection sur l'interface web

![Openstack_web](https://github.com/DOSSANTOSDaniel/MAAS_JUJU_K8S_Openstack/blob/master/Images/Openstack/Openstack_web.png)
