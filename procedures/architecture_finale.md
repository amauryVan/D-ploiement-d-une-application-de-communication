# Mise en place de l'architecture finale

L'architecture de notre déploiement actuel regroupe tout les services sur une seule machine virtuelle. Bien que fonctionnel et simple, cette configuration a des limitations.a

1. Compatibilité des dépendances : Des conflits peuvent survenir si différents services nécessitent des versions incompatibles des mêmes dépendances.
2. Point unique de défaillance : Si la machine virtuelle hébergeant tous les services tombe en panne (panne matérielle, erreur logicielle...), l'intégralité des services devient indisponible.
3. Sécurité : Une faille exploitée dans un service peut exposer l'ensemble des autres services hébergés sur la même machine.

Nous allons donc migrer vers une architecture plus isolée et plus résiliente dont voici le schéma :

![Un schéma montrant quatre machines virtuelles (matrix, rproxy, db et element) connectées au serveur de virtualisation](../resources/schema_architecture_finale.svg "Schéma de l'architecture finale")

## Passage à l'architecture finale

Pour pouvoir mettre en place la nouvelle architecture, il faut d'abord créer ou récréer les machines (matrix, db et element).  
Pour ce faire, on lance `vmiut creer matrix db element` sur la machine de virtualisation.

## Configuration des machines

On suit ensuite les mêmes étapes que dans [Création et configuration d'une machine virtuelle](creation_vm_procedure.md) pour chaque machine (`matrix`, `db`, et `element`).
- Déploiement des clés ssh (ssh-copy-id)
- Modification du nom des machines (/etc/hostname)
- Installation et configuration de sudo
- Configuration du DNS local (/etc/hosts)

## Configuration de PostgreSQL

Sur la machine `db`, on installe postgresql avec `apt install postgresql`. [Installation et configuration du serveur de base de données pour Synapse](setup_bdd_procedure.md)

Ensuite, pour permettre les connexions entrantes depuis la machine matrix, on modifie le fichier de configuration de PostgreSQL `/etc/postgresql/15/main/postgresql.conf`, on décommente et change la ligne

```conf
#listen_addresses = "localhost"
```

par :  

```conf
listen_addresses = "*"
```

Ainsi, PSQL écoute à présent sur toutes les interfaces.

Actuellement, n'importe quelle machine peut accéder à notre base de données, ce qui n'est pas souhaitable d'un point de vue sécurité. C'est pourquoi nous ne devons accepter que les connexions provenant de la machine matrix, qui est la seule à avoir besoin de la base de données.

Pour cela il suffit d'aller ajouter dans le fichier `/etc/postgresql/15/main/pg_hba.conf` et y ajouter cette ligne tout en bas :

`host   matrix  synapse_user    10.42.xx.yy/32  scram-sha-256`

`xx.yy` qui doit être remplacé par votre adresse ip.

Cela va permettre à la machine ayant l'IP `10.42.xx.yy` (ici `matrix`), de se connecter à la base de données matrix en tant que l'utilisateur `synapse_user`.

On crée ensuite l'utilisateur synapse de la base de données avec 

```bash
user@db$ createuser --pwprompt synapse_user // On définit le mot de passe Synapse
```

Et enfin on crée la base de données pour Synapse avec

```bash
user@db$ sudo -u postgres createdb --encoding=UTF8 --locale=C --template=template0 --owner=synapse_user synapse
```
## Configuration de Synapse 

Sur la machine matrix, on installe Synapse avec :
```
sudo apt install -y lsb-release wget apt-transport-https
sudo wget -O /usr/share/keyrings/matrix-org-archive-keyring.gpg https://packages.matrix.org/debian/matrix-org-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/matrix-org-archive-keyring.gpg] https://packages.matrix.org/debian/ $(lsb_release -cs) main" |
    sudo tee /etc/apt/sources.list.d/matrix-org.list
sudo apt update
sudo apt install matrix-synapse-py3
```

Ici, le nom du serveur sera **matrix.phys.iutinfo.fr:9090** en remplaçant phys par la machine physique.  

On configure ensuite Synapse pour qu'il utilise la base de données postgreSQL sur la machine db en modifiant le fichier `/etc/matrix-synapse/homeserver.yaml_` avec les droits sudo.  

```
registration_shared_secret: "Cle"
enable_registration: true
enable_registration_without_verification: true

pid_file: "/var/run/matrix-synapse.pid"
listeners:
  - port: 8008
    tls: false
    type: http
    x_forwarded: true
    bind_addresses: ['::1', '127.0.0.1', '10.42.xx.yy']
    resources:
      - names: [client, federation]
        compress: false
database:
  name: psycopg2
  args:
    user: synapse_user
    password: synapse
    dbname: matrix
    host: db // Possible uniquement si db existe dans le fichier /etc/hosts de la machine matrix sinon mettre l'ip
```

`xx.yy` qui doit être remplacé par votre adresse ip.

On ajoute l'adresse **10.42.xx.yy** (qui est l'adresse IP de la machine matrix) dans _bind\_adresses_ afin que Synapse puise récupérer les requêtes qui viennent même de l'extérieur.

## Accès au reverse proxy

Pour que le reverse proxy soit accessible depuis la machine de virtualisation sur le port 9090, on met en place une redirection de port dans `~/.ssh/config` comme tel : 
```bash
Host tunnelMatrix
         Hostname 10.42.xx.yy
         ProxyJump virt
         User user
         ForwardAgent yes
         LocalForward 0.0.0.0:9090 127.0.0.1:80
         SessionType none
```

## Configuration du reverse proxy

Il ne nous reste plus qu'à configurer le reverse proxy afin de servir la bonne ressource en fonction de l'URL de la demande.  
On modifie donc le fichier `/etc/nginx/nginx.conf` et on y ajoute dans la partie `http`:  
```bash
server {
    listen 80;
        server_name matrix.phys.iutinfo.fr;

        location / {
            proxy_pass http://matrix:8008;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
}

server {
    listen 80;
        server_name element.phys.iutinfo.fr;
        
        location / {
            proxy_pass http://element:8080;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;                
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
}
```

Enfin, après avoir modifié la configuration de Nginx, on vérifie qu'il n'y a pas d'erreurs liées à celles-ci avec `sudo nginx -t`.  
S'il n'y a pas d'erreur on peut alors redémarrer nginx avec `sudo systemctl restart nginx`.

Chaque serveur écoute sur le même port, mais permet de répondre à des URL différentes, Nginx déterminera automatiquement vers quel serveur transmettre la requête en fonction de l'URL de celle-ci.  

Afin de tester le bon fonctionnement de notre application, on peut tester son accès via un navigateur ou curl avec 
````
curl http://matrix.phys.iutinfo.fr:9090
curl http://element.phys.iutinfo.fr:9090
````
On devrait alors obtenir les pages de Matrix et Element.
À présent, tout est fonctionnel et notre application est complétement déployée.  

[→ Vous avez fini! Revenez au README](../README.md)

[← Procédure précédente : Création et configuration d'un reverse proxy](setup_reverse_proxy.md)