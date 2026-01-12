# Se connecter à votre serveur Synapse avec l'Element de l'IUT

Element est un client web pour les serveurs Matrix. L'IUT en un déployé un à l'adresse http://element.iutinfo.fr:8888/. Nous pouvons l'utiliser pour tester notre serveur Synapse.a

Accédez à l'instance Element Web de l'IUT via l'URL: http://element.iutinfo.fr:8888.

Vous devriez voir un message vous avertissant que votre navigateur n'est pas supporté par Element. Ignorez cet avertissement en cliquant sur "**Continue anyway**".

Sur la page de connexion/enregistrement, cliquez sur "Sign in" (la création de compte n'est pas encore configurée).

![Une capture d'écran de la page de connexion d'Element](../../resources/screenshot_element.png)

Changez l'adresse de l'homeserver (par défaut: matrix.org) par http://localhost:8008 afin de se connecter à votre instance.

Une fois l'homeserver validé, connectez vous avec les identifiants du compte créé précédemment: vous devriez voir la page principale d'Element.