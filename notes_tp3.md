# Accès à un service HTTP sur la VM

## Un premier service pour tester

Installez `nginx` sur votre machine virtuelle à l'aide de la commande suivante :

```bash
user@vm$ sudo apt-get install nginx
```


Utilisez la commande suivante pour vérifier que le service est lancé :

```bash
user@vm$ systemctl status nginx
```

>[!NOTE]
> Si le service n'est pas lancé, vous pouvez éxecuter les deux commandes suivantes pour le lancer et l'activer
> ```bash
> user@vm$ systemctl enable nginx
> ```
>
> ```bash
> user@vm$ systemctl start nginx
> ```

Insallez ensuite `curl` sur votre machine virtuelle à l'aide de la commande suivante :

```bash
user@vm$ sudo apt-get install curl
```

Vérifiez ensuite, à l'aide de `curl` que le serveur `nginx` est accessible :

```bash
user@vm$ curl http://localhost
```

## Pourquoi on ne peut pas accéder à la machine virtuelle depuis notre machine physique ?

Ce n'est pas possible car la machine virtuelle fait partie d'un réseau privé interne au réseaux de virtualisation. Notre machine physique est sur un autre réseau et ne possède pas de route pour atteindre le réseau de la machine virtuelle

Pour accéder à nginx depuis la machine physique, utilisez la commande suivante :

```bash
login@phys $ ssh -L 9090:localhost:80 vm
```

Ensuite, en gardant cette commande ouverte accédez à `http://localhost:9090/` depuis votre navigateur sur la machine physique.

Pour automatiser cette procédure, il est possible de modifier le fichier `~/.ssh/config` ainsi :

```
Host vm
    HostName 10.42.xx.1
    User user
    ProxyJump virt
    LocalForward 9090 127.0.0.1:80
```

## Installation de synapse

Suivez les instructions sur [la page dédiée à l'installation sous Debian](https://matrix-org.github.io/synapse/latest/setup/installation.html#matrixorg-packages)

Le getionnaire de paquets demandera le nom de votre instance, indiquez `machine-physique.iutinfo.fr:8008` en remplacant `machine-physique` par le nom de votre machine physique.

Installez ensuite `yamllint` à l'aide de la commande suivante :

```bash
$ sudo apt-get install yamllint
```

Utilisez le ensuite pour vérifier la syntaxe du fichier de configuration à l'aide de la commande suivante :

```bash
$ yamllint /etc/matrix-synapse/homeserver.yaml
```

### Paramétrage de l'accès à distance :

```bash
sudo nano /etc/matric-synapse/homeserver.yaml
```

Modifier cette ligne :

```
...
    bind_addresses : ['::1', '127.0.0.1']
...
```

par ça (rajouter son adresse IP) :

```
...
    bind_addresses : ['::1', '127.0.0.1', , '10.42.xx.1']
...
```

Remplacez les derières lignes de ce fichier aussi par :

```
trusted_key_servers : []
```

### Utilisation d'une base Postgres

Droppez la table qu'on avait créé avant vu qu'elle n'a pas les bons paramètres :

```bash
user@vm $ sudo -u postgres dropdb matrix
```

ensuite créez un utilisateur synapse pour la future base de données :

```bash
user@vm $ sudo -u postgres createuser --pwprompt synapse_user
```

ensuite créez une nouvelle base de donnée avec le bon propriétaire

```bash
user@vm $ sudo -u postgres createdb --encoding=UTF8 --locale=C --template=template0 --owner=synapse_user synapse
```

Ensuite, modifiez la section `database` du fichier de config de matrix :

```
database:
  name: psycopg2
  args:
    user: <user>
    password: <pass>
    dbname: <db>
    host: <host>
```

# Création d'utilisateur

## Setup de la clé partagée d'enregistrement

Notre serveur n'accepte pas encore les inscriptions des utilisateurs, pour créer des nouveaux utilisateurs, il faut donc d'abord spécifier une clé d'enregistrement.

Ajoutez la ligne suivante à votre fichier de configuration synapse (`/etc/matric-synapse/homeserver.yaml`) en remplacant `[votre_secret_ici]` par une chaine de caractère que vous devez garder secret  :

```
registration_shared_secret: [votre_secret_ici]
```

Il est maintenant possible d'utiliser la commande `register_new_matrix_user` pour enregistrer un nouvel utilisateur en remplacant `username` et `PASSWORD` par ce que vous voulez (en précisant ou non si on veut qu'il soit admin quand c'est demandé) :

```bash
user@matrix $ sudo register_new_matrix_user -c /etc/matrix-synapse/homeserver.yaml -u "username" -p "PASSWORD"
```

N'oubliez pas de redémarrer le serveur :

```bash
user@vm $ sudo systemctl restart matrix-synapse
```


## Activation de l'enregistrement des utilisateurs

rajouter ces deux lignes à la fin du fichier homeserver.yaml:

```yaml
enable_registration: true
enable_registration_without_verification: true
```


# Reverse proxy

on choisi nginx

## installation du reverse proxy

blablabla