# Installation et mise en place d'un client Element

## Installation d'Element

La documentation officielle d'Element nous fournis les commandes suivantes pour l'installation :

```bash
sudo apt install -y wget apt-transport-https
sudo wget -O /usr/share/keyrings/element-io-archive-keyring.gpg https://packages.element.io/debian/element-io-archive-keyring.gpg  
echo "deb [signed-by=/usr/share/keyrings/element-io-archive-keyring.gpg] https://packages.element.io/debian/ default main" | sudo tee /etc/apt/sources.list.d/element-io.list  
sudo apt update  
sudo apt install element-web
```

## Configuration de nginx

Maintenant que nous avons installé Element, il faut maintenant le rendre accessible sur le port `8080` de la machine virtuelle, en reliant `element-web` au serveur `nginx`.

Pour faire en sorte que nginx écoute le port 8080, et fournisse l'application Element aux requêtes entrantes sur ce port, on modifie le fichier de configuration de nginx `/etc/nginx/nginx.conf`.
On y ajoute dans la partie `http` :

```conf
server {
    listen 8080;
    root /usr/share/element-web;
}
```

Ensuite, il faut ajouter cette ligne à votre config ssh :

```
LocalForward 0.0.0.0:8080 127.0.0.1:8080
```

Il est maintenant possible d'accéder à votre instance Element en tapant l'adresse `http://localhost:8080`.

[→ Prochaine procédure : Création et configuration d'un reverse proxy](setup_reverse_proxy.md)

[← Procédure précédente : Ajouter des utilisateurs à son serveur Synapse](installation_synapse/ajout_utilisateurs.md)
