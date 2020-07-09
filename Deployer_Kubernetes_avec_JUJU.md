# Déployer Kubernetes

Démarrage de JUJU controller sur MAAS.

Afficher les controllers de juju.

`juju controllers`

Création d'un nouveau model

`juju add-model kubernetes`

Ajouter le bundle de kubernetes

```
charm pull cs:bundle/canonical-kubernetes ~/canonical-kubernetes

cd canonical-kubernetes/
```

Déployer Kubernetes

`juju deploy ./bundle.yaml`

Afficher l'avancement du déploiement

`juju status`

`watch -cd -n 1 juju status --color`

`mkdir -p ~/.kube`

Transfert du fichier de la machine kubernetes-master/0 vers la machine MAAS

`juju scp kubernetes-master/0:config ~/.kube/config`

Connection sur le master du cluster Kubernetes

`juju ssh kubernetes-master/0`

Informations sur le cluster Kubernetes

`kubectl cluster-info`

Afficher l'état du proxy de Kubernetes

`kubectl proxy`

`exit`

Configuration du dashboard

`juju config kubernetes-master dashboard-auth='basic'`

Connexion sur la machine kubernetes-master/0

`juju ssh kubernetes-master/0`

Afficher le login pour se connecter

`vim config`

`password: h62h7ocCRW2nzVyH8SuXKZNKbm8K8TFb`
`username: admin`

`juju status`

Connexion sur le dashboard de kubernetes

https://IP/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/#/login
 **( Ip de kubeapi-load-balancer )**

![Login kubernetes](https://github.com/DOSSANTOSDaniel/Cours_22_06_2020/blob/master/Images/K8S/K8S_dashboard.png)
