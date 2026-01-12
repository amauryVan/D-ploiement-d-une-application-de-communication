# Création et configuration d'un serveur Synapse

## Installation de Synapse

Les insctruction sur [la page dédiée à l'installation sous Debian](https://matrix-org.github.io/synapse/latest/setup/installation.html#matrixorg-packages) disent d'utiliser la commande suivante pour installer Synapse sur la VM : 

```bash
sudo apt install -y lsb-release wget apt-transport-https
sudo wget -O /usr/share/keyrings/matrix-org-archive-keyring.gpg https://packages.matrix.org/debian/matrix-org-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/matrix-org-archive-keyring.gpg] https://packages.matrix.org/debian/ $(lsb_release -cs) main" |
    sudo tee /etc/apt/sources.list.d/matrix-org.list
sudo apt update
sudo apt install matrix-synapse-py3
```

Le gestionnaire de paquets demandera le nom de votre instance, indiquez `<machine-physique>.iutinfo.fr:8008` en remplacant `<machine-physique>` par le nom de la machine physique sur laquelle vous travaillez.

Installez ensuite `yamllint` avec la commande suivante. `yamllint` permets de vérifier la sytaxe d'un fichier `yaml`.

```bash
$ sudo apt-get install yamllint
```

Utilisez le ensuite pour vérifier la syntaxe du fichier de configuration à l'aide de la commande suivante :

```bash
$ yamllint /etc/matrix-synapse/homeserver.yaml
```

### Paramétrage de l'accès à distace :

Ouvrez le fichier `/etc/matrix-synapse/homeserver.yaml` à l'aide de la commande suivante :

```bash
user@vm$ sudo nano /etc/matrix-synapse/homeserver.yaml
```

Remplacez la ligne suivante : 

```
...
    bind_addresses : ['::1', '127.0.0.1']
...
```

par la ligne suivante (remplacez `xx` par votre adresse IP) :

```
...
    bind_addresses : ['::1', '127.0.0.1', , '10.42.xx.1']
...
```

Remplacez la derière lignes de ce fichier par :

```
trusted_key_servers : []
```

## Utilisation d'une base Postgres

Par défaut, Synapse utilise SQLite pour sa base de donnée, afin d'utilisaer PostgreSQL, il faut modifier la section `database` du fichier `/etc/matrix-synapse/homeserver.yaml`. Remplacez cette section par ce qui suit : 

```
...
database:
  name: psycopg2
  args:
    user: synapse-user
    password: synapse
    dbname: synapse
    host: localhost
    port: 5432
...
```

Comme toujours, redémarrez le service synapse à l'aide de la commande suivante : 

```bash
user@vm$ sudo systemctl restart matrix-synapse
```







[→ Prochaine procédure : Ajouter des utilisateurs à son serveur Synapse](ajout_utilisateurs.md)

[← Procédure précédente : Mise en place de l'accès à la VM en HTTP](configuration_acces_http.md)