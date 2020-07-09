# Déployer landscape sur une machine


Ajouter le model

`juju add-model landscape-dense`

Télécharger le charm

```
charm pull cs:bundle/landscape-dense ~/landscape-dense

cd landscape-dense
```

Lancer le déploiement

`juju deploy ./bundle.yaml`


# Déployer un cluster landscape avec 4 machines

Ajouter le model

`juju add-model landscape`

Télécharger le charm

```
 charm pull  cs:bundle/landscape-scalable-7 ~/landscape

 cd landscape
```

Déployer Landscape

`juju deploy ./bundle.yaml`
