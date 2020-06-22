# Deployer Kubernetes

Demarrage de JUJU controller sur MAAS.

Affiche les controllers de juju.

`juju controllers`

Création d'un nouveau model

`juju add-model kubernetes`

Ajouter le bundle de kubernetes
charm pull cs:bundle/canonical-kubernetes ~/canonical-kubernetes

cd canonical-kubernetes/

Deployer Kubernetes

`juju deploy ./bundle.yaml`

Afficher l'avancement du deploiement

`juju status`

`watch -cd -n 1 juju status --color`

`mkdir -p ~/.kube`

Transfert du fichier de la machine kubernetes-master/0 vers la machine MAAS

`juju scp kubernetes-master/0:config ~/.kube/config`

Connection sur un marter du cluster Kubernetes

`juju ssh kubernetes-master/0`

Informations sur le clusteur Kubernetes

`kubectl cluster-info`



