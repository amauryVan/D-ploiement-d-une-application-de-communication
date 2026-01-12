# Création et configuration d'un reverse proxy

Il existe plusieurs logiciels capables d'agir en tant que reverse proxy, mais les plus connus sont Nginx, Apache, HAProxy ou encore Varnish.

Nous avons choisi d'utiliser nginx pour son éfficacité à servir du conteny statique, sa fiabilité et sa simplicité d'utilisation.

## Création d'une machine virtuelle pour le reverse proxy

Suivez [la procédure de création d'une machine virtuelle](connexion_machine_virtu_procedure.md) afin de créer une machine virtuelle nomée `rproxy` avec l'adresse IP `10.42.xx.2`.

## Installation et configuration de `nginx`

Utilisez la commande suivante pour installer `nginx` :

```bash
user@vm$ sudo apt-get install nginx
```

Pour configurer nginx, il faut modifier le fichier `/etc/nginx/nginx.conf`. La [documentation officielle de Nginx](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy) indique qu'il faut ajouter les lignes suivantes dans la partie html

```conf
    server {
        listen 80;
        server_name phys.iutinfo.fr

        location / {
            proxy_pass http://10.42.xx.2:8008;
            proxy_set_header Host $host;
            proxy_set_header X-Real_IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
```

Il est ensuite nécessaire de vérifier que le fichier de configuration ne comporte pas d'erreurs et est correct avec la commande suivante :

```bash
user@vm$ sudo nginx -t
```

Redémarrez ensuite nginx avec la commande suivante

```bash
user@vm$ sudo systemctl restart nginx
```

Il faut ensuite modifier le fichier `.ssh/config` de la machine physique

```
Host rproxy
    HostName 10.42.xx.2
    ProxyJump virt
    User user
    ForwardAgent yes
    LocalForward 0.0.0.0:9090 127.0.0.1:80
    LocalForward 0.0.0.0:8080 10.42.119.1:8080
```

Il faut ensuite vérifier, une fois la connexion SSH active, en accédant à `htts://localhost:8080` et `http://localhost:9090`, qui, respectivement, devrais retourner la page Element et la page de Matrix


[→ Prochaine procédure : Mise en place de l'architecture finale](architecture_finale.md)

[← Procédure précédente : Création et configuration d'un reverse proxy](setup_reverse_proxy.md)