# Installation et configuration basique d'un serveur de base de données

## Création d'une machine virtuelle

Veuillez suivre la procédure de création d'une machine virtuelle en choisissant, pour le nom de la machine virtuelle, `matrix` et `10.42.xx.1` comme adresse IP et ensuite connectez vous à cette machine virtuelle.

## Installation de PostgreSQL


Utilisez la commande suivante pour installer postgresql

```bash
user@vm$ sudo apt-get install postgresql
```

> [!NOTE]
> Il faut avoir ajouté l'utilisateur dans le groupe `sudo` pour pouvoir exeuter cette commande. Voir [la procédure de création d'une machine virtuelle](creation_vm_procedure.md)

Vérifiez ensuite que le service est bien activé et qu'il est démarré à l'aide de la commande suivante : 

```bash
systemctl status postgresql
```

>[!NOTE]
> Si le service n'est pas lancé, vous pouvez éxecuter les deux commandes suivantes pour le lancer et l'activer
> ```bash
> user@vm$ systemctl enable postgresql
> ```
> 
> ```bash
> user@vm$ systemctl start postgresql
> ```


Il est ensuite nécessaire de créer un utilisateur avec son mot de passe. La commande suivante demandera un nom d'utilisateur et un mot de passe :

```bash
sudo -u postgres createuser -P -s -e <nom-utilisateur>
Enter password for new role: <mot-de-passe>
Enter it again: <mot-de-passe>
...
```

Ensuite, créez une base de données en précisant le propriétaire voulu avec la commande suivante : 

```bash
sudo -u postgres createdb -O <nom-du-proprietaire> <nom-de-la-base>
```
