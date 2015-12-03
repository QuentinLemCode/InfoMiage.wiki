L'interface d'administration permet comme son nom l'indique d'effectuer des tâches d'administration impactant le contenu et la forme du site InfoMiage.

Pour accéder à cette interface, il est nécessaire de rajouter '/admin' après l'URL du site.

Le site est accessible après authentification aux administrateurs du site. Pour disposer d'un compte administrateur, il est nécessaire de contacter un autre administrateur pour qu'il procède à la création ou bien le super-administrateur le cas échéant.

## Connexion au site d'administration

Pour accéder aux fonctionnalités d'administration, il faut donc passer par la page de connexion ('/admin/login') visible sur la capture d'écran ci-dessous.

![](https://github.com/Worlor/InfoMiage/blob/master/wiki/Back%20office/Connexion.png)

Il faut donc saisir son nom d'utilisateur suivi du mot de passe correspondant, puis cliquer sur le bouton 'Connexion'. L'application vérifiera si la combinaison utilisateur / mot de passe est valide et présente en base de données. Si c'est le cas, l'administrateur sera redirigé vers la page d'accueil de l'interface d'administration ('/admin/dashboard'), que vous pouvez voir sur l'image suivante.

![](https://github.com/Worlor/InfoMiage/blob/master/wiki/Back%20office/Page%20d'accueil%20(dashboard).png)

## Gestion des comptes administrateurs/auteurs d'articles

Cette gestion est possible en cliquant sur l'onglet 'Utilisateur' dans la barre de navigation. Cet onglet affiche la liste des utilisateurs présents en base de données et permet de créer de nouveaux utilisateurs. 

_AJOUTER SCREEN LISTE USERS_

Si l'on souhaite créer un nouvel utilisateur, il faut cliquer sur le bouton 'Ajouter', ce qui nous redirige vers une page contenant un formulaire de création utilisateur. 

Lors de cette création, il faut indiquer au minimum les informations suivantes (voir image ci-dessous) :
- Nom d'utilisateur
- Adresse mail
- Mot de passe
- Civilité

![](https://github.com/Worlor/InfoMiage/blob/master/wiki/Back%20office/Cr%C3%A9ation%20utilisateur.png)

Enfin, l'onglet 'Sécurité' permet l'attribution des droits en fonction du type d'utilisateur et un paramétrage avancé.

_AJOUTER SCREEN SECURITE_

## Gestion des articles et publications

Cette partie correspond à la gestion du contenu du site InfoMiage. Pour y accéder, il faut cliquer sur l'onglet 'Blog' et la sous-partie 'Articles'. Cet onglet affiche ainsi la liste des articles (voir image ci-dessous) précédemment créés et permet également la création d'un nouveau ou la modification des article existants.

![](https://github.com/Worlor/InfoMiage/blob/master/wiki/Back%20office/Liste%20articles.png)

Des informations telles que la présence de commentaires sur chaque article, la date de publication et l'auteur sont visibles.

Pour créer un nouvel article, il faut cliquer sur le bouton 'Ajouter', ce qui redirige l'utilisateur sur la page de création d'article (voir image ci-dessous) contenant un formulaire de création.

![](https://github.com/Worlor/InfoMiage/blob/master/wiki/Back%20office/Cr%C3%A9ation%20article.png)

Cette page est divisée en deux blocs, à savoir 'Article' et 'Statut'. Le premier permet de saisir le contenu de l'article, c'est à dire le titre, un extrait, le contenu et l'auteur de l'article dans une liste. Il faut également noter que la zone de texte permettant la saisie du contenu utilise l'éditeur WYSIWYG ('What You See Is What You Get') CKEditor. 

Enfin, le second bloc permet le paramétrage de l'article, c'est à dire s'il sera actif ou non, l'ajout d'une image par défaut, la date de publication, l'activation ou non des commentaires, leur mode de gestion le cas échéant (modération, validés automatique...).

## Modération des commentaires

La gestion des commentaires est accessible en cliquant sur l'onglet 'Blog' puis sur la sous-partie 'Commentaires'. Cela dirige l'administrateur sur la page (voir image ci-dessous) contenant la liste des commentaires sur l'ensemble des articles du site InfoMiage.

![](https://github.com/Worlor/InfoMiage/blob/master/wiki/Back%20office/Liste%20commentaires.png)

En cliquant sur un commentaire, il est possible de modérer ce dernier en modifiant les informations présentes dans l'image ci-dessous ou en le supprimant / désactivant.

![](https://github.com/Worlor/InfoMiage/blob/master/wiki/Back%20office/Mod%C3%A9ration%20commentaires.png)


