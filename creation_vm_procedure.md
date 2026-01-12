# Créer une machine virtuelle sur la machine de virtualisation

> [!IMPORTANT]
>
> Pour suivre cette procédure, il est nécessaire d'être connecté sur la machine de virtualisation. Suivez [cette procédure](connexion_machine_virtu_procedure.md) si ce n'est pas le cas.

## Créer la machine virtuelle

Utilisez la commande suivante pour créer la machine virtuelle en remplacant `<nom-machine>` par le nom que vous souhaitez donner à la machine :

```bash
login@virt$ vmiut creer <nom-machine>
```

> [!NOTE]
> Il est possible d'afficher la liste des machines virtuelles créés avec la commande suivante :
> ```bash
> vmiut lister
> ``` 
> output (exemple):
> ```bash
> "matrix" {903447fe-d6ca-4f2f-9272-3f465a026540}
> ```

## Démarrer la machine virtuelle

Il est ensuite nécessaire de démarrer la machine virtuelle à l'aide de la commande suivante :

```bash
login@virt$ vmiut demarrer <nom-machine>
```

> [!NOTE]
> Vous pouvez arrêter une machine avec la commande suivante :
>
> ```bash
> vmiut arreter <nom-machine>
> ```
>
> Vous pouvez supprimer une machine avec la commande suivante :
>
> ```bash
> vmiut supprimer matrix
> ```

## Configurer la machine virtuelle

Pour pouvoir configurer la machie virtuelle, il est d'abord nécessaire de s'y connecter. Cela peut être fait avec la commande suivante :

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
ifup enp0s3
```

Vérifiez que la configuration est réussie en redémarrant la machine et vérifiant si l'adresse IP est correcte à l'aide de la commande suivante : 

```bash
ip a
```

### Mettre à jour et installer des outils

Après être passé en `root` à l'aide de la commande `su`, utilisez la commande suivante pour mettre à jour tout : 

```bash
apt update && apt full-upgrade
```

suivi par

```bash
reboot
````

> [!NOTE]
>
> Il est recommandé d'installer `vim`, `less`, `tree` et `rsync` grâce à cette commande 
>
> ```bash
> $ apt-get install vim less tree rsync
> ```

### Ajout d'un nom de domaine

Pour ajouter un nom de domaine à votre VM, utilisez les commandes suivantes :

```bash
root@vm$ hostname -b <nom-de-domaine>
```

```bash
login@vm$ hostnamectl set-hostname <nom-de-domaine>
```

Ensuite, modifiez le fichier `/etc/hosts` en remplacant la ligne suivante

```
127.0.1.1 debian
```

par

```
127.0.1.1 <nom-domaine>
```

Il est ensuite nécessaire de redémarrer la machine :

```bash
root@vm$ reboot
```

### Ajouter l'utilisateur dans le groupe sudo

La commande suivante ajoute `<user>` dans le groupe sudo :

```bash
root@vm$ usermod -aG sudo <user>
```

Ensuite, `user` peut utiliser la commande `sudo` pour exécuter des commandes en tant que super utilisateur.

## Créer un alias de connexion SSH

Il est possible de créer des alias de connexion SSH afin de simplifier la connexion SSH à votre machine virtuelle.

Ajoutez au fichier `~/.ssh/config` les lignes suivantes en remplacant `<alias>` par l'alias que vous souhaitez donner et `<adresse-ip>` par l'adresse IP que vous avez assigné à la machine virtuelle précédemment :

```
Host <alias>
    HostName <adresse-ip>
    ProxyJump virt
    User user
    ForwardAgent yes
```

Il est maintenant possible de vous connecter à cette machine virtuelle en utilisant cette commande :

```bash
login@phys$ ssh <alias>
```

## Copie de la clé SSH

Copier sa clé SSH sur la machine virtuelle rends la connexion en SSH plus simple. Utilisez la commande suivante pour le fair en remplacant `<alias>` par l'alias choisi plus tôt

```bash
login@phys$ ssh-sopy-id <alias>
```
