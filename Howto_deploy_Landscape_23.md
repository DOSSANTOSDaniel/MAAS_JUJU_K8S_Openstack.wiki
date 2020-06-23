# Déployer landscape avec une machine


Ajouter le model

`juju add-model landscape-dense`

Télécharger le charm

```
charm pull cs:bundle/landscape-dense ~/landscape-dense

cd landscape-dense
```

Lancer le déploiement

`juju deploy ./bundle.yaml`


# Deployer un cluster landscape avec 4 machines

Ajouter le model

`juju add-model landscape`

Télécharger le charm

```
 charm pull  cs:bundle/landscape-scalable-7 ~/landscape
 
 cd landscape 
```

Déployer Landscape
 
`juju deploy ./bundle.yaml`

---

# A faire !

 juju status haproxy
 https://ip-haproxy
 juju add-model landscape
 

 ##landscape dense : 1 machine physique #######
 charm pull  cs:bundle/landscape-dense ~/landscape
 
 **** préciser la machine : 
 juju deploy landscape-dense-maas --map-machines=existing,0=0
 cd landscape
 juju deploy ./bundle.yaml 
  juju status haproxy
  http://ip-haproxy
