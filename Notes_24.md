# Notes

Le projet **Ceilometer** est un service qui permet de collecter des métriques sur les composants d'openstack, par la suite avec ces données on peut faire un suivie de facturations pour un client on peut par exemple créer des graphes …

Le projet **Octavia** apporte l’équilibrage de charges à Openstack.(comme Haproxy)

Le Role-Based Access Control (**RBAC**) permet aux opérateurs et aux utilisateurs d'accorder l'accès aux ressources pour des projets spécifiques.

Dans Openstack une  **flavor** ou aussi nomée gabarit désigne des ressources de calcul, et stockage.
une **flavor** est une configuration matérielle applicable à une instance, elle va permettre de définir les ressources qui vont êtres allouées à un serveur virtuel donné.

_Tableau des gabarits par défaut_
| Flavor | VCPUs | Disk | RAM |
|:--|--|--|--:|
|m1.tiny |1 |1 |512|
|m1.small |1 |20 |2|
|m1.medium |2 |40 |4|
|m1.large |4 |80 |8|
|m1.xlarge |8 |160 |16|

_Source: https://docs.openstack.org/nova/rocky/admin/flavors.html_

Où trouver des images cloud pour Openstack

https://docs.openstack.org/image-guide/obtain-images.html

**Packer** est un outil open source supporté par Hashicorp.

**Packer** permet de créer des images machine sur mesure pour plusieurs plateformes, il fonctionne sur la plupart des systèmes d’exploitation.

_Site web du projet : https://www.packer.io/_

### Sites web utiles

* https://www.packer.io/intro
* https://www.smile.eu/en
* https://www.server-world.info/en/note?os=CentOS_8&p=openstack_ussuri&f=14
* https://www.hashicorp.com/
