# Déploiement d'une baie de stockage évolutive avec CEPH

Ajouter le model

`juju add-model ceph-base`

Ajouter le charm

```
charm pull cs:~openstack-charmers/bundle/ceph-base-9 ~/ceph-base
cd ceph-base/
```

Déployer CEPH

` juju deploy ./bundle.yaml`

Voir l'avancée du déploiement

`juju status`

![juju_status_ceph](https://github.com/DOSSANTOSDaniel/MAAS_JUJU_K8S_Openstack/blob/master/Images/Ceph/juju_status_ceph.png)

Installation du mgr sur chaque noeud moniteurs

`sudo apt -y install ceph-mgr-dashboard`

## Interface web mgr

Identifier la machine qui contient le mgr puis se connecter dessus, on obtient cette information avec la commande :

`sudo ceph -s`

Activer l'interface web mgr

```
sudo su

ceph mgr module enable dashboard
```

Création de certificats

```
sudo su
ceph dashboard create-self-signed-cert
```

Création des identifiants pour la connexion au dashboard

```
sudo su
ceph dashboard ac-user-create moula mou68mama administrator
```
Résultat:

`{"username": "moula", "password": "$2b$12$ywniePj8S/rgIHn/LlTfz.FEqoCHh6Yyh1tQi3Y5bDJJXc/z2AK/6", "roles": ["administrator"], "name": null, "email": null, "lastUpdate": 1592904033, "enabled": true, "pwdExpirationDate": null, "pwdUpdateRequired": false}`

Se connecter sur l'interface web

**Identifier l'adresse ip du leader !!!!!!**

`sudo ceph -s`

![ceph_cluster](https://github.com/DOSSANTOSDaniel/MAAS_JUJU_K8S_Openstack/blob/master/Images/Ceph/ceph_cluster.png)

https://IP:8443/#/login

Le dashboard de Ceph utilise le port 8443.

![ceph_dashboard](https://github.com/DOSSANTOSDaniel/MAAS_JUJU_K8S_Openstack/blob/master/Images/Ceph/ceph_dashboard.png)

## Ajout d'un nouveau OSD

Changer le bundle.yaml pour ajouter un nouveau OSD puis relancer la commande deploy !!

```
cd ceph-base/
vim bundle.yaml
juju deploy ./bundle.yaml
```

Voici un exemple de code qui a été modifié pour ajouter un nouveau OSD

```
applications:
  ceph-mon:
    annotations:
      gui-x: '750'
      gui-y: '500'
    charm: cs:ceph-mon-48
    num_units: 5
    options:
      expected-osd-count: 5
      source: distro
    to:
    - lxd:0
    - lxd:1
    - lxd:2
    - lxd:3
    - lxd:4
  ceph-osd:
    annotations:
      gui-x: '1000'
      gui-y: '500'
    charm: cs:ceph-osd-303
    num_units: 5
    options:
      osd-devices: /dev/sdb
      source: distro
    to:
    - '0'
    - '1'
    - '2'
    - '3'
machines:
  '0':
    series: focal
  '1':
    series: focal
  '2':
    series: focal
  '3':
    series: focal
  '4':
    series: focal
relations:
- - ceph-osd:mon
  - ceph-mon:osd
series: focal
```
