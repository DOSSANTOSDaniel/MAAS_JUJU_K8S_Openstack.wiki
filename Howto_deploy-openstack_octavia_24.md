# Déployer Openstack Octavia

Création du model

`juju add-model openstack-octavia`

Téléchargement du charm

```
charm pull cs:bundle/openstack-base ~/openstack-octavia

cd openstack-octavia/
```

Modifier l'interface

`vim bundle.yaml `

Téléchargement d'octavia 

```
curl https://raw.githubusercontent.com/openstack-charmers/openstack-bundles/master/stable/overlays/loadbalancer-octavia.yaml -o loadbalancer-octavia.yaml 
```

Déployer Openstack avec Octavia

`juju deploy ./bundle.yaml --overlay loadbalancer-octavia.yaml`