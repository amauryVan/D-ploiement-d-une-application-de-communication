# Procédure de création et configuration de la VM matrix

## Créer la machine virtuelle

Il est possible de créer une machine virtuelle depuis la machine de virtualisation (il faut donc y être connecté, voir la [procédure de connexion à la machine de virtualisation](connexion_machine_virtu_procedure.md)) à l'aide de cette commande :

```bash
login@virt$ vmiut creer <nom-machine>
```

> [!NOTE]
> Il est possible d'afficher la liste des machines virtuelles créés avec la commande suivante :
> ```bash
> $ vmiut lister
> ``` 
> output:
> ```bash
> "matrix" {903447fe-d6ca-4f2f-9272-3f465a026540}
> ```

## Démarrer une machine virtuelle

Il est possible de démarrer une machine virtuelle à l'aide de la commande suivante :

```bash
$ vmiut demarrer <nom-machine>
```

> [!NOTE]
> Vous pouvez arrêter une machine avec la commande suivante :
> 
> ```bash
> $ vmiut arreter <nom-machine>
> ```
> 
> Vous pouvez supprimer une machine avec la commande suivante :
> 
> ```bash
> $ vmiut supprimer matrix
> ```

## Configurer la machine virtuelle

Connectez vous ensuite à cette machine avec la commande suivante : 

```bash
login@virtu$ vmiut console <nom-machine>
```

### Configuration de l'adresse IP de la machine

Coupez l'interface réseau de la machine à l'aide de la commande suivante (remplacer `enp0s3` par le bon nom d'interface)

```bash
root@vm$ ifdown enp0s3
```

Modifier les fichiers `/etc/network/interfaces`et `etc/resolv.conf` (en remplacant `xx` et `yy` par l'adresse que nous voulons utiliser (veuillez utiliser [ce fichier](https://moodle.univ-lille.fr/pluginfile.php/2793265/mod_resource/content/6/attribution-ips.html) pour déterminer l'adresse à utiliser)) : 

`/etc/network/interfaces`
```
iface enp0s3 inet static
    pre-up /usr/bin/sleep 5
    address 10.42.xx.yy
    gateway 10.42.0.1
    netmask 255.255.0.0
```

`etc/resolv.conf`
```
nameserver 10.42.0.1
```

Il faut ensuite finir la configuration avec la commande suivante :

```bash
$ ifup enp0s3
```

Vérifiez que la configuration est réussie en redémarrant la machine et vérifiant si l'adresse IP est correcte à l'aide de la commande suivante : 

```bash
$ ip a
```

### Mettre à jour et installer des outils

Après être passé en `root` à l'aide de la commande `su`, utilisez la commande suivante pour mettre à jour tout : 

```bash
$ apt update && apt full-upgrade
```

suivi par 

```bash
$ reboot
````

La commande suivante installera ces outils :

* vim
* less
* tree
* rsync

```bash
$ apt-get install vim less tree rsync
```

### Ajout d'un nom de domaine

Pour ajouter un nom de domaine à votre VM, utilisez les commandes suivante :

```bash
login@vm$ hostname -b <nom-domaine>
```

```bash
login@vm$ hostnamectl set-hostname matrix
```

Ensuite, modifiez le fichier /etc/hosts en remplacant la ligne suivante

```
127.0.1.1 debian
```

par

```
127.0.1.1 <nom-domaine>
```

Il est ensuite nécessaire de redémarrer la machine

### Ajouter l'utilisateur dans le groupe sudo

La commande suivante ajoute `<user>` dans le groupe sudo :

```bash
$sudo usermod -aG sudo <user>
```

Ensuite, le `user` peut utiliser la commande `sudo` pour exécuter des commandes.