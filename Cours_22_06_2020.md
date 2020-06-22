Proxmox turnkey
JUJU charms

Ussuri nouvelle version de openstack

JAAS juju as a service

Un bundle c'est la combinaison de plusieurs charms pour créer un service donnée

Juju (models)------> bundle

etcd = armor

########################{#######

Flannel  SDN sur kubernetes

Cloud init approvisionner les machines

Juju permet de déployer des CAAS

################################

Connexion sur une machine
juju ssh  kubernetes-master/0


Information sur le cluster kubernetes
kubectl cluster-info

Information de connexion au dashboard
kubectl proxy

Affiche:
les nodes (c'est les masters)
kubectl get nodes

les pods
kubectl get pods

Les services
kubectl get services


affiche les controllers de juju
juju controllers
 
 affiche les models
juju models


changer de model
juju switch controller
juju switch kubernetes


########################################

Destruction d'un model
juju destroy-model kubernetes --force
rm -rf canonical-kubernetes/

Création d'un model
juju add-model kubernetes

Ajouter un bundle
charm pull cs:bundle/canonical-kubernetes ~/canonical-kubernetes
cd canonical-kubernetes/
ls

déployer le caas
juju deploy ./bundle.yaml

voir le statut
juju status

En temps réel
watch -c juju status --color

##############################################

############ En LOCAL
mkdir -p ~/.kube

transfert du fichier config vers la machine kubernetes-master/0
juju scp kubernetes-master/0:config ~/.kube/config

installation de kubectl
sudo snap install kubectl --classic

information sur le cluster
kubectl cluster-info

affiche l'adresse ip du dashboard
kubectl proxy

configuration du dashboard
juju config kubernetes-master dashboard-auth='basic'

connexion sur la machine kubernetes-master/0
juju ssh kubernetes-master/0

affiche le login pour se connecter
vim config

-------------
password: h62h7ocCRW2nzVyH8SuXKZNKbm8K8TFb
    username: admin
-------------

juju status

connexion sur le dashboard de kubernetes
https://192.168.1.207/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/#/login
 ( Ip de kubeapi-load-balancer )
 
 
kubectl proxy --address 192.168.1.150
kubectl get nodes
kubectl create -f example.yaml
kubectl get pods
kubectl get services

#########################
Interfaces web

JUJU
https://tychecloud.wf:17070/dashboard/models

kubernetes
https://tychecloud.wf/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/#/node?namespace=default

############################
sites web
----------
https://ubuntu.com/blog/ovhcloud-drives-flash-storage-strategy-with-lxd

https://github.com/openstack-charmers

https://www.server-world.info/en/note?os=CentOS_8&p=openstack_ussuri&f=5

https://jaas.ai/search?type=bundle
