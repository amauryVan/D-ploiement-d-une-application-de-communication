# Installation et configuration du serveur de base de données pour Synapse

## Création d'une machine virtuelle

Veuillez suivre [la procédure de création d'une machine virtuelle](creation_vm_procedure.md) et connectez vous à cette machine virtuelle.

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

## Création d'un utilisateur et d'une base de donnée pour Matrix

Il est ensuite nécessaire de créer un utilisateur avec son mot de passe. La commande suivante demandera un mot de passe, précisez `synapse` :

```bash
user@vm $ sudo -u postgres createuser --pwprompt synapse_user
Enter password for new role: synapse
Enter it again: <mot-de-passe>
...
```

Ensuite, créez une base de données en précisant le propriétaire voulu avec la commande suivante : 

```bash
user@vm $ sudo -u postgres createdb --encoding=UTF8 --locale=C --template=template0 --owner=synapse_user synapse
```


[→ Prochaine procédure : Mise en place de l'accès à la VM en HTTP](installation_synapse/configuration_acces_http.md)

[← Procédure précédente : Connexion à la machine de virtualisation](connexion_machine_virtu_procedure.md)
