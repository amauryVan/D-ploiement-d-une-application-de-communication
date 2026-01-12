# Connexion à la machine de virtualisation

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

## Créer une paire de clé pour simplifier la connexion à la machine (Optionnel)

Il faut d'abord créer une clé à l'aide de la commande suivante :

```bash
login@phys $ ssh-keygen
```

Ensuite, il faut transmettre la clé publique à la machine de virtualisation à l'aide de la commande suivante :

```bash
login@phys $ ssh-copy-id dattier.iutinfo.fr
```

## Créer un alias de connexion SSH

Il est possible de créer des alias de connexion SSH afin de simplifier la connexion SSH à votre machine de virtualisation.

Ajoutez au fichier `~/.ssh/config` les lignes suivantes :

```
Host virt
    HostName dattier.iutinfo.fr
    User edi.hamiti.etu
    ForwardAgent yes
```


Il est maintenant possible de vous connecter à la machine de virtualisation en utilisant cette commande :

```bash
login@phys$ ssh virt
```

[→ Prochaine procédure : Création et configuration du serveur de base de données pour Synapse](setup_bdd_procedure.md)

[← Retour au README](README.md)
