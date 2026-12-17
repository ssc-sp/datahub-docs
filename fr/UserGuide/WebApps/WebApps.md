# Hébergement d'applications Web sur DataHub

Le DataHub scientifique fédéral vous permet d'héberger des applications web sur la plateforme. Ce guide vous guidera à travers le processus de développement, de construction et de déploiement d'applications web sur le DataHub.

> **Note:** Cette fonctionnalité est destinée à un usage interne et expérimental par les utilisateurs de votre espace de travail uniquement. Les applications web ne sont accessibles qu'aux utilisateurs de votre espace de travail DataHub et uniquement au sein du réseau GC.

## Conditions préalables

**Image de votre application**

Votre application web s'exécute dans un seul conteneur, à partir d'une seule image de conteneur. Avant de pouvoir l'héberger sur le DataHub, vous devez construire votre application en une image de conteneur avec Docker et publier l'image dans un registre de conteneurs, comme GitHub Container Registry (`ghcr.io`), Docker Hub, Azure Container Registry ou Quay. Docker est une plateforme permettant de développer, d'expédier et d'exécuter des applications dans des conteneurs. Les conteneurs permettent à un développeur d'emballer une application avec toutes les parties dont elle a besoin, telles que les bibliothèques et autres dépendances, et de l'expédier en un seul paquet.

Pour construire et publier votre image, nous recommandons d'utiliser les GitHub Actions, afin qu'une nouvelle image soit publiée à chaque push. Pour commencer, créez un dossier appelé `.github` à l'intérieur de votre dépôt. Ensuite, ajoutez un dossier appelé `workflows` à l'intérieur du dossier `.github`. Vous pouvez maintenant créer un fichier `.yml` (par exemple, `build-image.yml`) à l'intérieur de ce dossier pour définir le flux de travail des GitHub Actions.

Un exemple de flux de travail GitHub Actions pour construire et pousser une image Docker vers un registre de conteneurs est [disponible ici](https://github.com/Sean-Stilwell/sample-dashapp/blob/master/.github/workflows/build-dash-app.yml). Vous devrez mettre à jour le nom de l'image pour qu'il corresponde à celui que vous souhaitez.

> **Note:** N'envoyez pas d'informations sensibles, telles que votre jeton GitHub, à votre dépôt. Les GitHub Actions peuvent récupérer de nombreux secrets automatiquement, comme le secret `GITHUB_TOKEN`. Vous pouvez également créer vos propres secrets dans les paramètres du dépôt et les utiliser dans vos flux de travail pour éviter d'exposer des informations sensibles.

Si vous n'êtes pas familier avec Docker ou GitHub Actions, vous pouvez contacter l'équipe de support de DataHub pour obtenir de l'aide dans la création d'une image Docker de votre application.

**App Service dans votre espace de travail**

Pour héberger des applications web sur le DataHub, vous devez disposer d'un App Service dans votre espace de travail. Vous pouvez provisionner un App Service dans la boîte à outils de votre espace de travail.

## Déploiement de votre application

**Un seul conteneur**

Votre application web s'exécute dans un seul conteneur, à partir d'une seule image. Les fichiers Docker Compose ne sont pas pris en charge. Si votre application a besoin de plusieurs services, comme un serveur web et une base de données, construisez le serveur web en une seule image et utilisez les autres outils de votre espace de travail pour le reste, par exemple la base de données PostgreSQL de l'espace de travail.

> **Note:** Les applications web configurées auparavant avec un fichier Docker Compose continuent de fonctionner. La page de l'application web les affiche comme **Docker Compose (à configurer de nouveau)**. Pour redéployer l'une d'elles, configurez-la de nouveau avec une image de conteneur.

**Configurer votre application web**

Pour déployer votre application sur le DataHub, vous devez configurer l'App Service dans votre espace de travail. Naviguez vers la page de l'application web de votre espace de travail et cliquez sur `Configurer`.

![Accès au menu de configuration du service d'application](/api/docs/UserGuide/WebApps/configure.png)

Dans le formulaire de configuration, vous devrez fournir les informations suivantes :

* **Image de conteneur** : L'image à exécuter, sans `https://`, par exemple `ghcr.io/my-org/my-app:latest`. Incluez le registre pour les images qui ne sont pas sur Docker Hub.
* **Port du conteneur** : Le port sur lequel votre application écoute dans le conteneur. La valeur par défaut est 80.
* **Accès à l’image** : Cochez **L’image se trouve dans un registre privé** si le registre exige des identifiants pour télécharger l'image. Voir **Images dans un registre privé** ci-dessous.

Cliquez sur `Prochain` pour vérifier vos informations, puis cliquez sur `Sauvegarder`. La sauvegarde de la configuration remplace la configuration actuelle et redémarre votre application web. L'application des changements peut prendre plusieurs minutes.

**Images dans un registre privé**

Pour une image dans un registre privé, cochez **L’image se trouve dans un registre privé** et saisissez :

* **Nom d’utilisateur du registre** : Le nom d'utilisateur de votre registre.
* **Mot de passe ou jeton d’accès du registre** : Un mot de passe ou un jeton d'accès qui peut télécharger l'image. Un accès en lecture seule suffit.

Les identifiants sont stockés dans le coffre de clés (Key Vault) de votre espace de travail en tant que variables d'environnement `DOCKER_REGISTRY_SERVER_USERNAME` et `DOCKER_REGISTRY_SERVER_PASSWORD`. Lorsque vous configurez de nouveau l'application web, laissez les champs vides pour conserver les valeurs enregistrées. Vous pouvez aussi les modifier dans le tableau des variables d'environnement de la page de l'application web, puis redémarrer votre application web.

Exemples d'identifiants pour les registres courants :

* **GitHub Container Registry (`ghcr.io`)** : votre nom d'utilisateur GitHub et un jeton d'accès personnel (classique) avec la portée `read:packages`.
* **Azure Container Registry** : un jeton ou un principal de service avec un accès en téléchargement (pull) au dépôt.
* **Quay** : un compte robot avec un accès en lecture au dépôt.

**Déployer une nouvelle version de votre image**

Pour déployer une nouvelle version de votre image avec la même étiquette (par exemple `latest`), cliquez sur `Redéployer` sur la page de l'application web. L'application web télécharge de nouveau l'image et redémarre.

## Variables d'environnement

Définissez les paramètres et les secrets de votre application dans le tableau des variables d'environnement de la page de l'application web, et non dans l'image. Cliquez sur `Gérer les variables d'environnement` pour ajouter une variable, ou sélectionnez une variable existante pour modifier sa valeur.

Les variables d'environnement sont stockées dans le coffre de clés (Key Vault) de votre espace de travail et sont mises à la disposition de votre application web en tant que variables d'environnement du système d'exploitation. Après avoir ajouté ou modifié une variable, redémarrez votre application web avec le bouton `Redémarrer` pour appliquer le changement.

> **Note:** Le stockage de votre espace de travail est monté dans le conteneur à `/datahub-blob` et `/datahub-fs`.

## Accéder à votre application

Une fois que votre application est déployée sur le DataHub, vous pouvez démarrer le service pour accéder à votre application web. Vous pouvez le faire en naviguant vers la page de l'application web de votre espace de travail et en cliquant sur `Démarrer`.

Une fois le service démarré, vous pouvez accéder à votre application web en cliquant sur `Accéder à l'application web` sur la page de l'application web.

![Accès à l'URL du proxy pour votre application web](/api/docs/UserGuide/WebApps/access.png)

> **Note:** Après avoir démarré le service, l'application peut prendre quelques minutes pour être accessible via l'URL du proxy. Si vous rencontrez des problèmes, consultez le [dépannage](/UserGuide/WebApps/Troubleshooting.md) (en anglais) ou contactez l'équipe de support de DataHub pour obtenir de l'aide.

**Réécriture d'URL**

Le proxy du DataHub modifie les adresses de votre site web. La plupart des sites web fonctionnent automatiquement avec ce changement. Certains outils, comme Python Dash, ont leurs propres paramètres d'adresse. Pour ces outils, désactivez **Activer la réécriture d'URL** dans les paramètres rapides de la page de l'application web, et définissez l'adresse du proxy comme URL de base dans l'outil.

## Applications de démonstration

L'équipe DataHub a créé quelques applications de démonstration pour vous aider à démarrer l'hébergement d'applications web sur la plateforme. Ces dépôts comprennent le fichier Docker utilisé pour construire l'image de l'application.

Ces applications sont disponibles sur GitHub :

* [Django (Python)](https://github.com/ssc-sp/datahub-demos/tree/main/docker/django-app)
* [Dash (Python)](https://github.com/Sean-Stilwell/sample-dashapp)

Construisez l'image à partir du fichier Docker, publiez-la dans un registre de conteneurs, puis configurez votre application web avec l'image. Les fichiers Docker Compose de ces dépôts peuvent encore servir à exécuter l'application sur votre propre ordinateur, mais pas sur le DataHub.

## Obtenir de l'aide

Si vous n'êtes pas familier avec Docker ou si vous avez besoin d'aide pour déployer votre application web sur le DataHub, veuillez contacter l'équipe d'assistance du DataHub pour obtenir de l'aide. Nous sommes là pour vous aider à démarrer l'hébergement d'applications web sur la plateforme.
