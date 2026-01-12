# Element Web

Que choisir entre apache et nginx?


On choisi nginx car c'est plus performant.

nginx est déjà installé

## Installation de element 

Le site d'element nous donne ces consignes :

```bash
sudo apt install -y wget apt-transport-https
sudo wget -O /usr/share/keyrings/element-io-archive-keyring.gpg https://packages.element.io/debian/element-io-archive-keyring.gpg  
echo "deb [signed-by=/usr/share/keyrings/element-io-archive-keyring.gpg] https://packages.element.io/debian/ default main" | sudo tee /etc/apt/sources.list.d/element-io.list  
sudo apt update  
sudo apt install element-web
```

## Modificaiton de la config de nginx

Pour faire en sorte que nginx écoute le port 8080, et fournisse l'application Element aux requêtes entrantes sur ce port, on modifie le fichier de configuration de nginx /etc/nginx/nginx.conf_.
On y ajoute dans la partie `http` :

```
server {
    listen 8080;
    root /usr/share/element-web;
}
```

ensuite ajouter cette ligne à votre config ssh:

```
LocalForward 0.0.0.0:8080 127.0.0.1:8080
```

essayez de vous connecter à votre instance element à l'adresse suivante:

```
http://localhost:8080
```