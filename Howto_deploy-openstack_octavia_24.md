# Déployer Openstack Octavia

## Dépploiement des models

Création du model

`juju add-model openstack-octavia`

Téléchargement du charm

```
charm pull cs:bundle/openstack-base ~/openstack-octavia

cd openstack-octavia/
```

Modifier le nom de l'interface réseau eno2 en enp4s0f1 (Deuxième carte sur la machine MAAS) 

`vim bundle.yaml `

Téléchargement d'octavia 

```
curl https://raw.githubusercontent.com/openstack-charmers/openstack-bundles/master/stable/overlays/loadbalancer-octavia.yaml -o loadbalancer-octavia.yaml 
```

Modifier le fichier

`vim  loadbalancer-octavia.yaml`

Déployer Openstack avec Octavia

`juju deploy ./bundle.yaml --overlay loadbalancer-octavia.yaml`

Suivre l'avancement du déploiement du model

```
watch -cd juju status --color

juju status
```

## Configuration d'Octavia

Création des certificats

```
mkdir -p demoCA/newcerts
touch demoCA/index.txt
touch demoCA/index.txt.attr
openssl genrsa -passout pass:****** -des3 -out issuing_ca_key.pem 2048
openssl req -x509 -passin pass:****** -new -nodes -key issuing_ca_key.pem \
    -config /etc/ssl/openssl.cnf \
    -subj "/C=FR/ST=Paris/O=Wf/CN=www.tychecloud.wf" \
    -days 365 \
    -out issuing_ca.pem
openssl genrsa -passout pass:****** -des3 -out controller_ca_key.pem 2048
openssl req -x509 -passin pass:****** -new -nodes \
    -key controller_ca_key.pem \
    -config /etc/ssl/openssl.cnf \
    -subj "/C=FR/ST=Paris/O=Wf/CN=www.tychecloud.wf" \
    -days 365 \
    -out controller_ca.pem
openssl req \
    -newkey rsa:2048 -nodes -keyout controller_key.pem \
    -subj "/C=FR/ST=Paris/O=Wf/CN=www.tychecloud.wf" \
    -out controller.csr
openssl ca -passin pass:****** -config /etc/ssl/openssl.cnf \
    -cert controller_ca.pem -keyfile controller_ca_key.pem \
    -create_serial -batch \
    -in controller.csr -days 365 -out controller_cert.pem
cat controller_cert.pem controller_key.pem > controller_cert_bundle.pem
```

Appliquer les certificats

```
juju config octavia \
    lb-mgmt-issuing-cacert="$(base64 controller_ca.pem)" \
    lb-mgmt-issuing-ca-private-key="$(base64 controller_ca_key.pem)" \
    lb-mgmt-issuing-ca-key-passphrase=mou68mama \
    lb-mgmt-controller-cacert="$(base64 controller_ca.pem)" \
    lb-mgmt-controller-cert="$(base64 controller_cert_bundle.pem)"
```

Configuer les sources du cloud openstack  avec octavia

`juju run-action --wait octavia/0 configure-resources`



