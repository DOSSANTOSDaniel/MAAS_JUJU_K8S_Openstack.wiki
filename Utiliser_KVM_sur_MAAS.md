# Connection de KVM sur MAAS

## Informations systéme et réseau

```
+-------|Proxmox|--------------+
|                              |
| |VM MAAS(JUJU client)|>......|......
|                          .   |     .
| |VM PostgreSQL|>..........   |     .
|                              |     .
+------------------------------+     .
                                     .
+---|KVM Hyperviseur|----+           .
|                        |           .
| |VM JUJU controller|>..|............
|                        |           .
| |VM Xn|>...............|............
+------------------------+
```

|Machine   |IP              |Version|
|:---------|:---------------|:------|
|Proxmox   | 192.168.0.21-23|6.2-8  |
|KVM       | 192.168.0.24   |4.2.0-7|
|MAAS      | 192.168.0.100  |2.8    |
|PostgreSQL| 192.168.0.103  |12.2   |

Installation de Virsh pour tester la connexion sur l'hyperviseur KVM

`sudo apt install libvirt-clients`

Test de la connection de la machine MAAS vers l'hyperviseur KVM.

`virsh -c qemu+ssh://daniel@192.168.0.24/system list --all`

Connecter l'hyperviseur KVM sur MAAS

Appuyer sur l'onglet "KVM" puis sur "add KVM"

![MAAS_KVM](https://github.com/DOSSANTOSDaniel/Cours_22_06_2020/blob/master/Images/MAAS/MAAS_KVM.png)

Adresse de connection : "qemu+ssh://daniel@192.168.0.24/system".

Password : c'est le mot de passe de l'utilisateur courent sur la machine hyperviseur KVM.

Appuyer maintenant sur "Save KVM"

![MAAS_add_KVM](https://github.com/DOSSANTOSDaniel/Cours_22_06_2020/blob/master/Images/MAAS/MAAS_add_KVM.png)

Voici l'affichage de l'hyperviseur.

Pour que le "comissionning" fonctionne il faut désactiver le DHCP de la box FAI de chez nous.

Commissioning des machines.

![MAAS_commi2](https://github.com/DOSSANTOSDaniel/Cours_22_06_2020/blob/master/Images/MAAS/MAAS_commi.png)

Sur l'hyperviseur KVM on va créer quelques machines virtuelles, on va configurer ces machines pour quelles démarrent sur le réseau (PXE).

On va sur l'interface web de MAAS et on commisionne toutes les machines pour récupérer les informations du CPU, de la mémoire et du stockage.

![KVM_PXE](https://github.com/DOSSANTOSDaniel/Cours_22_06_2020/blob/master/Images/KVM/KVM_PXE.png)

Voici les machines qui démarrent par le réseau (PXE).
