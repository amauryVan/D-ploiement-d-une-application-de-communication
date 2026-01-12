# Mise en place de l'accès à la VM en HTTP

Par défaut, il n'est pas possible d'accéder d'accéder aux services installés sur la machine virtuelle depuis la machine physique car la machine virtuelle fait partie d'un réseau privé interne au réseaux de virtualisation. Notre machine physique est sur un autre réseau et ne possède pas de route pour atteindre le réseau de la machine virtuelle.
Durant cette procédure, nous allons mettre en place un service ainsi qu'un tunnel SSH pour y accéder depuis notre machine physique.

## Installation d'un premier service

Pour être sûr que l'environnement est prêt avant de passer à la suite, il est nécessaire d'installer `nginx` en éxécutant les commandes suivantes sur la VM :

```bash
user@vm $ sudo apt update
user@vm $ sudo apt install nginx
```

Vérifiez maintenant que `nginx` est installé et allumé :

```bash
user@matrix $ sudo systemctl status nginx
```

Si le service n’est pas démarré, lancez-le avec :

```bash
user@matrix $ sudo systemctl start nginx
```

Il est maintenant possible de tester l'installation en utilisant curl :

Installez `curl` avec la commande suivante :

```bash
user@vm $ sudo apt install curl
```

Et ensuite, utilisez curl pour tester l'installation à l'aide de la commande suivante :

```bash
user@vm $ curl http://localhost
```

Si tout fonctionne correctement, vous verrez apparaître le contenu de la page par défaut de nginx.

## Mise en place d'un tunnel SSH

Modifiez votre fichier `~/.ssh/config` et ajoutez la ligne `LocalForward` :

```
Host vm
	Hostname 10.42.x.1
	User user
	ProxyJump virt
    LocalForward 0.0.0.0:8080 localhost:8080
```

Sauvegardez et quittez le fichier et connectez-voud en SSH à la vm :

```bash
user@phys$ ssh vm
```

Vous pouvez maintenant accéder au serveur nginx de la machine virtuelle en tapant `http://localhost:8080/` sur votre navigateur.


[→ Prochaine procédure : Installation d'un serveur Synapse](install_synapse.md)

[← Procédure précédente : Installation et configuration du serveur de base de données pour Synapse](setup_bdd_procedure.md)