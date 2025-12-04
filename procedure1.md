# Procédure de setup d'une VM truc truc

## Connexion à la machine de virtualisation

On peut se connecter à la machine de virtualisation à l'aide de la commande suivante :

```bash
login@phys $ ssh -X dattier.iutinfo.fr
```

> [!IMPORTANT]
> Si c'est la première connexion à la machine, il faut vérifier l'authenticité de la clé en la comparant à ce tableau :
> 
> | Fingerprint | Machine | Algo |
> |-------------|---------|------|
> | 3072 SHA256:mPCb5nJD8F6YOg/aDCRjqF/ZW3Ei9iLpzXw5UDCIH8g | dattier.iut-infobio.priv.univ-lille1.fr | (RSA) |
> | 256 SHA256:+XNYpzmoYKDnwaB1xqCA2Yu7mBZEK5zvtfXYw1zDO1Y | dattier.iut-infobio.priv.univ-lille1.fr | (ECDSA) |
> | 256 SHA256:QynRpdPucTVcwhMrD3824pqUviVFCgPwxwhkDyGyVSg | dattier.iut-infobio.priv.univ-lille1.fr | (ED25519) |
>
> Si la clé est authentique, répondez `yes`, répondez `no` sinon.

### Créer une paire de clé pour simplifier la connexion à la machine (Optionnel)

Il faut d'abord créer une clé à l'aide de la commande suivante :

```bash
login@phys $ ssh-keygen
```

Ensuite, il faut transmettre la clé publique à la machine de virtualisation à l'aide de la commande suivante :

```bash
login@phys $ ssh-copy-id dattier.iutinfo.fr
```

## Créer la machine virtuelle

Il est possible de créer une machine virtuelle depuis la machine de virtualisation à l'aide de cette commande :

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

Récuperez *l'adresse IP* affichée en executant la commande suivante : 

```bash
$ vmiut info <nom-machine>
```

Connectez vous ensuite à cette machine avec la commande suivante : 

```bash
login@virtu$ vmiut console <nom-machine>
```

### Configuration de l'adresse IP de la machine

Coupez l'interface réseau de la machine à l'aide de la commande suivante (remplacer `enp0s3` par le bon nom d'interface)

```bash
root@vm$ ifdown enp0s3
```

Modifier les fichiers `/etc/network/interfaces`et `etc/resolv.conf` (en remplacant `yy` par l'adresse que nous voulons utiliser) : 

`/etc/network/interfaces`
```
iface enp0s3 inet static
    pre-up /usr/bin/sleep 5
    address 10.42.109.yy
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

Pour ajouter un nom de domaine à votre VM, utilisez la commande suivante :

```bash
login@vm$ hostname -b <nom-domaine>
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