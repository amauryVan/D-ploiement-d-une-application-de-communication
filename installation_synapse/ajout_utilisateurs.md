# Ajouter des utilisateurs à son serveur Synapse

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

Il et maintenant possible d'utiliser le nouvel utilisateur pour se connecter et commencer à discuter. Pour savoir comment se connecter à votre compte en utilisant Element, consultez [cette procédure](TODO.md) #TOHDFOIFGDOUHGFDJKHGKDJHGKFJDHGJKDGHDKJGHDFKJGHDKJJGDFOHGJREH(UPEHDBILSJKFHQIJLHEOUIDHGPAROUEHBLCJKHPURHQDFUHERQPGLJKHXWJKQHPÇRURGAIEHOGLHDFSBKJVCNWMJKOAEHOKJGHQDLFJHNBVQKJLRJGHIJLFDQHGKLJQDHGLQDJKHGLJKDQHBOVHREKJQGHFDOJKGHQDMRHGFDQJHGLKDJQBHVJKCHVNDXCV,;NVCRPUEQHGJGHQDFGHGKJLFDQHGLKJGHROIEJDFSQKDLJFKJEIZ^qfdjfghjgkdhfqkglh)

> [!NOTE]
>
> Il n'est pas possible de discuter avec un utilisateur sur un autre serveur matrix. Cela est dû au manque de chiffrement.

## Activation de l'enregistrement des utilisateurs

Pour l'instant, le serveur n'accepte pas les nouvelles inscriptions depuis la page de connexion, il est nécessaire que vous créez les utilisateurs en utilisant la commade `register_new_matrix_user`. Nous pouvons active l'enregistrement en ajoutant les deux lignes suivantes à votre fichier `/etc/matrix-synapse/homeserver.yaml` :

```yaml
enable_registration: true
enable_registration_without_verification: true
```

Redémarrez le service :

```bash
user@vm $ sudo systemctl restart matrix-synapse
```

Vous pouvez maintenant créer des comptes directement depuis la page de connexion d'Element.



[→ Prochaine procédure : Installation et mise en place de Element](../setup_element.md)

[← Procédure précédente : Mise en place de l'accès à la VM en HTTP](configuration_acces_http.md)
