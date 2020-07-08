# Déploiement d’OpenStack sur une seule machine avec Packstack

_Procédure créé en suivant cette procédure : https://www.linuxtechi.com/install-openstack-centos-8-with-packstack/_

Packstack permet de déployer Openstack en utilisant des modules Puppet.

|Outils|Versions|
|:---|:---|
|CentOS (VM)|8.2.2004-x86_64-minimal|
|Packstack||
|Openstack|Ussuri|

Cette installation est à but éducatif, il ne faut pas utiliser cette configuration en production.

En production il est conseillé d’utiliser TripleO pour déployer Openstack ou de configurer Packstack pour qu'il déploie Openstack sur un cluster de machines.

## Configuration de la VM CentOS 8

Configuration de Hostname

```
hostnamectl set-hostname "openstack.tpdaniel.fr"
echo  "192.168.0.31    openstack.tpdaniel.fr    openstack" >> /etc/hosts
exec bash
```

Supprimer le firewall

```
systemctl disable firewalld
systemctl stop firewalld
```

Supprimer Network manager

CentOS 8 utilise par défaut "network manager" qui est incompatible avec l’utilisation d'Openstack.

```
systemctl disable NetworkManager
systemctl stop NetworkManager
```

Installation de network-scripts

`dnf install network-scripts -y`

Configuration de l'interface réseau

```
vi /etc/sysconfig/network-scripts/ifcfg-enp0s3

TYPE="Ethernet"
PROXY_METHOD="none"
BROWSER_ONLY="no"
BOOTPROTO="static"
DEFROUTE="yes"
IPV4_FAILURE_FATAL="no"
IPV6INIT="yes"
IPV6_AUTOCONF="yes"
IPV6_DEFROUTE="yes"
IPV6_FAILURE_FATAL="no"
IPV6_ADDR_GEN_MODE="stable-privacy"
NAME="enp0s3"
UUID="62d158fc-5004-4c68-82e4-c39a5b997d34"
DEVICE="enp0s3"
ONBOOT="yes"
IPADDR="192.168.0.31"
PREFIX="24"
GATEWAY="192.168.0.1"
DNS="8.8.8.8"
```

Activer le service network

```
systemctl enable network
systemctl start network
```

Activation du dépôt Openstack et installation de packstack

```
dnf config-manager --enable PowerTools
dnf install -y centos-release-openstack-ussuri
```

Mise à jour

```
dnf upgrade -y
reboot
```

Après le démarrage de la machine

```
dnf install -y openstack-packstack
```

Génération du fichier de configuration pour l’installation d’Openstack en utilisant Packstack

`packstack --gen-answer-file /root/openstack-answer.txt`

Éditer les paramètres suivants

```
vi /root/openstack-answer.txt

CONFIG_HEAT_INSTALL=y
CONFIG_PROVISION_DEMO=n
CONFIG_KEYSTONE_ADMIN_PW=digital
CONFIG_NEUTRON_OVN_BRIDGE_IFACES=br-ex:ens18
```

Ou si non on peut utiliser sed

```
sed -ir -e "s/CONFIG_HEAT_INSTALL=n/CONFIG_HEAT_INSTALL=y/g" /root/openstack-answer.txt

sed -ir -e "s/CONFIG_PROVISION_DEMO=y/CONFIG_PROVISION_DEMO=n/g" /root/openstack-answer.txt

sed -ir -e "s/CONFIG_KEYSTONE_ADMIN_PW=[[:digit:]]/CONFIG_KEYSTONE_ADMIN_PW=digital/g" /root/openstack-answer.txt

sed -ir -e "s/CONFIG_NEUTRON_OVN_BRIDGE_IFACES=/CONFIG_NEUTRON_OVN_BRIDGE_IFACES=br-ex:enp0s3/g" /root/openstack-answer.txt
```

Initialiser le déploiement

`packstack --answer-file /root/openstack-answer.txt`

Attendre 20 à 30 minutes selon les ressources de votre machine.

Accéder au dashboard Horizon

> http://192.168.0.31/dashboard

Utiliser les identifiants spécifiés dans le fichier keystonerc_admin

## Lancement d'une instance

Configuration du réseau : création d'un réseau externe

`source ~/keystonerc_admin`

En peut observer que notre prompte a changer `[root@openstack ~(keystone_admin)]#`

`neutron net-create external_network --provider:network_type flat --provider:physical_network extnet --router:external`

Maintenant on va ajouter un sous-réseau flat sur le réseau externe

`neutron subnet-create --name public_subnet --enable_dhcp=True --allocation-pool=start=192.168.0.210,end=192.168.0.230 --gateway=192.168.0.1 external_network 192.168.0.0/24`

Création d'un routeur et configuration de la gateway vers l'extérieur

```
neutron router-create dev-router
neutron router-gateway-set dev-router external_network
```

Création du réseau interne et configuration d'un sous réseau

```
neutron net-create pvt_net

neutron subnet-create --name pvt_subnet pvt_net 10.10.1.0/24
```

Connecter l'interface de pvt_net au router dev_router

`neutron router-interface-add dev-router  pvt_subnet`

Téléchargement de l'image Cirros puis l'integrer a glance

```
curl -L -O http://download.cirros-cloud.net/0.5.1/cirros-0.5.1-x86_64-disk.img

openstack image create --disk-format qcow2 --container-format bare --public --file cirros-0.5.1-x86_64-disk.img  cirros
```

Mettre à jour le groupe de sécurité par défaut

Ajouter la règle d'entrée icmp et ssh
