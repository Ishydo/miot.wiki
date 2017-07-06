## 4.07.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-16:00 | Avancée dans le rapport. Rédaction du journal de travail qui n'était pas à jour. Création d'une page d'aide / à propos avec des informations détaillées sur le concept et comment l'utiliser.  | - |

## 3.07.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-16:00 | Ajout du bouton de logout sur le dashboard, ajout du lien de passage de map mode sur la page de découverte.   | - |

## 30.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-16:00 | Suppression du plugin de tag sur l'input concerné de l'ajout d'un point d'intérêt. Avancée dans le rapport, description des technologies utilisées et état de l'art. Déploiement d'une version fonctionnelle basique de l'application. Placement d'un beacon dans l'atelier diffusant un lien d'informations à propos des projets de bachelor. | - |

## 29.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-16:00 | Ajout d'éléments au dashboard, retravail du style et des éléments visuels pour une meilleure homogénéité. | Le dashboard est gentiment utilisable et intuitif pour un grand public. |

## 28.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-16:00 | Retravail de la gestion de récupération des beacons et correction de l'issue #5 (erreur lors de la sauvegarde). | Les deux issues précédemment ouvertes (#4 et #5) sont maintenant fermées et corrigées. |

## 27.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-16:00 | Correction de l'issue #4 en testant l'existence de beacons à l'affichage. Ajout de cases interactives en cas de listes vides sur le dashboard (premières utilisations). Ajout de page de statistiques vides. | - |

**Bugs et problèmes**

* Erreur sur le dashboard lorsqu'aucun beacon n'est récupéré (Issue #4)
* Erreur de name (success message) sur l'update des identifiants d'application estimote (Issue #5)

## 27.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-16:00 | Correction mineures sur les templates. Footer sur le dashboard. Nettoyage du code est des fichiers inutiles (discover.html), ajout de la page de recherche sous forme de map interactive. Ajout des clusters de markers lorsque plusieurs se superposent sur la carte suivant le zoom.  | - |

**Bugs et problèmes**

* Erreur sur le dashboard lorsqu'aucun beacon n'est récupéré (Issue #4)
* Erreur de name (success message) sur l'update des identifiants d'application estimote

------------

## 26.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-12:00 | Correction du bug lorsqu'aucun beacon n'est récupéré. Recherche et lutte avec un plugin comme bootstrap tour pour expliquer l'interface aux utilisateurs. Finalement opté pour un modal avec quelques infos et boutons. | - |
| 13:00-16:00 | Améliorations mineures sur l'interface d'administration. Correction de bug de modification de profil, ajout de page de gestion es beacons (seule).| - |

--------

## 23.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-16:00 | Administration: rédaction du rapport, ajout des chapitres d'introduction et éléments d'informations par rapport à certains éléments de réalisation (utilisation des beacons). | - |

## 22.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-16:00 | Administration: Avancée dans le rapport, squelette, titres et premières informations à propos des technologies.  | - |

## 16.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-12:30 | Mise en place de la fonctionnalité de recherche de base (mots clés en fonction du nom du poi et des tags).  | - |

--------------------

## 15.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 13:30-15:00 | Début de la mise en page de la fonctionnalité de recherche avec refactoriation du code pour n'utiliser qu'une seule vue et template sur /discover. | - |

--------------------

## 14.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-12:30 | Récupération des points d'intérêts sur la page de découverte en fonction de leur distance à l'utilisateur actif.  | - |
| 13:30-15:00 | Mise en place d'un système de clusters automatisé de markers sur google map. | - |

--------------------

## 13.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-12:30 | Refactorisation du code de certaines templates, suppression des div inutiles et des espaces. Amélioration de la mise en page.  | - |
| 13:30-15:00 | Ajout d'un footer à la template de base. Début de l'ajout de la récupération des points d'intérêts en fonction de la position de l'utilisateur. | - |

-----------------

## 12.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-12:30 | Finition du layout de la page discover. Mise en page des templates d'inscription et de connexion avec des boutons de connexion vers les réseaux sociaux personnalisés.  | - |
| 13:30-15:00 | Ajout d'un footer à la template de base. Début de l'ajout de la récupération des points d'intérêts en fonction de la position de l'utilisateur. | - |

-------

## 09.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-12:30 | Mise en page de la page par défaut de recherche appelée "Discover" avec liste sous forme de cartes pour les poi les plus visités, les poi les plus proches ainsi que d'autres poi au hasard et une liste de tags utilisés.  | - |
| 13:30-17:00 | Correction du bug de l'URL de la page par défaut d'un poi sur la page de détails de ce dernier. Recherche sur la détection des beacons et API. | - |

**Quelques liens trouvés**

* https://developers.google.com/web/updates/2015/07/interact-with-ble-devices-on-the-web
* https://github.com/WebBluetoothCG/web-bluetooth/tree/gh-pages
* https://community.estimote.com/hc/en-us/articles/204233183-Is-there-a-RESTful-API-for-Estimote-Cloud-
* https://developers.google.com/api-client-library/python/apis/proximitybeacon/v1beta1

-----------------------------------------------------

## 08.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-12:30 | Découpage et organisation des assets javascript et CSS dans des fichiers séparés via webpack pour une optimisation de l'affichage des pages du projet.  | - |
| 13:30-17:00 | Collecte d'informations sur la possibilité d'intéragir avec les beacons directement via l'interface web. Quelques liens ont été trouvés et seront approfondis pour tenter de mettre en place un prototype. Mise en page de la page d'accueil pour terminer la journée.  | - |

-------

## 07.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-12:30 | Pages de gestion des pages et points d'intérêt pour un utilisateur (listes). Ajout du champ de catégorie pour les points d'intérêt pour permettre un meilleur filtrage.  | - |
| 13:30-17:00 | Ajout du système fonctionnel de templates pour les pages.  | - |

-------

## 06.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 8:00-12:30 | Mise en page de pages statiques comme la page d'accueil pour donner des infos de base sur le concept et le but de la plateforme.  | - |
| 13:30-17:00 | Ajout de la possibilité de trier l'ordre des pages d'un point d'intérêt à l'aide du plugin Sortable javascript. | - |

-----

## 05.06.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 18:00-20:30 | Ajustements sur l'affichage des poits d'intérêts sur la map du dashboard.  | - |

---------

## 31.05.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 08:00-12:30 | Apprentissage et mise en place d'un docker de base pour permettre le déploiement facilité de l'application. Configuration effectuée et testée avec une image postgis et un script effectuant les migrations django automatiquement.  | **Appris** : les bases de docker & docker-compose |
| 13:30-16:00 | Retouche du formulaire d'ajout d'un point d'intérêt. Reconfiguration de webpack. Configuration des comptes sociaux pour la connexion via Twitter, Facebbok, Google & Twitter. | - |

**Liens utiles**

* [Compose and Django](https://docs.docker.com/compose/django/)
* https://hub.docker.com/r/mdillon/postgis/

**Problèmes rencontrés**

* jQuery non reconnnu par certains médias de templates comme les formulaires. Il a fallu l'exposer avec [expose-loader de npm](https://github.com/webpack-contrib/expose-loader)

----------

## 31.05.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 08:00-12:30 | Mise en page correcte du formulaire d'ajout d'un point d'intérêt avec le dashboard d'administration comme template de base. Pour une meilleure gestion des assets et des plugins, je m'informe sur npm et webpack. Il est possible des les utiliser facilement dans django grâce au package django-webpack-loader.  | **Appris** : À quoi servent et comment s'utilisent les outils npm et webpack. |
| 13:30-16:30 | Mise en place de webpack et npm dans le projet existant. Consiste à rassembler les assets dans un dossier et configurer webpack pour qu'il en fasse un fichier unique (pour le JS et CSS).  | **Appris** : Inclusion de webpack dans un projet django. |
| 18:00-20:00 | Mise en place et configuration de travis pour permettre les tests unitaires. | **Appris** : travis parfaitement compatible avec un projet django quand la configuration est bien faite. |

**Nouveaux outils utilisés**

* npm : https://www.npmjs.com/
* webpack : http://webpack.github.io/docs/
* travis : https://travis-ci.com/

**Problèmes rencontrés**

* [Permission denied for django to create test database](https://stackoverflow.com/questions/14186055/django-test-app-error-got-an-error-creating-the-test-database-permission-deni)
* [Django cannot create extension postgis without superuser](https://stackoverflow.com/questions/16527806/cannot-create-extension-without-superuser-role)
* Le nom de l'extension dans INSTALLED_APPS est django_webpack et non django-webpack !

**Liens utiles**

* [Django tests best practices](https://realpython.com/blog/python/testing-in-django-part-1-best-practices-and-examples/)

-----------

## 30.05.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 08:00-12:30 | Création des formulaires basiques (sans confort) pour l'ajout d'un point d'intérêt et pour une nouvelle page. Utilisation du système de redirection en cas de succès et du framework messages de Django pour les retours utilisateurs. Utilisation de _LoginRequiredMixin_ pour limiter l'accès aux vues réservées aux utilisateurs inscrits. Ajout de la possibilité de suppression de la part de l'utilisateur (avec confirmation) pour les poi et pages.  | **Appris** : Les formulaires complexes avec champs spécifiques peuvent avoir besoin de ```{{form.media}}``` pour fonctionner correctement. |
| 13:30-17:00 | Rassemblement des données de récpapitulation sur la vue du dashboard et mise en page de celui-ci pour une meilleure compréhension visuelle et permettre de continuer plus facilement l'ajout de fonctionnalités.  | - |

--------

## 29.05.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 08:00-12:30 | Passage du projet et des champs de positon à postgis. Ajout du django-map-widget pour le champ de choix de position. Création d'une fixture pour les templates et création des templates de base pour les vues statiques, points d'intérêt et page. | - |
| 13:30-16:30 | Création d'un modèle de profile pour étendre l'utilisateur pour faciliter la récupération des données liées. Retouches sur les modèles. Configuration de allauth pour les opérations d'authentification des utilisateurs.  | **Appris**: Avec le dossier template dans l'app, il faut ajouter une ligne dans le DIR de TEMPLATE dans les settings avec le chemin. |

Liens utiles : 

* http://www.paulshapley.com/2016/04/how-to-install-postgresql-95-and.html
* http://www.sarahhagstrom.com/2013/09/the-missing-django-allauth-tutorial/
* https://github.com/pennersr/django-allauth/tree/master/allauth/templates/account

-------

## 23.05.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 08:00-12:30 | Mise au propre des schémas d'utilisation et ajout du schéma général de concept. Mise en place du système de base et environnement de développement. Création d'une première version des modèles. | - |
| 13:30-16:30 | Création d'un seed des catégories selon les catégories de lieux listées par Google. Premiers essais d'ajouts d'entités. Développement d'un script personnalisé générant le JSON approprié.  | **Appris :** Attention aux dumpdatatas après une nouvelle migration! Il faut ajouter localhost aux _sites_ lorsqu'on utilise allauth. |


---------

## 22.05.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 08:00-12:30 | Rédaction d'un squelette de rapport, mise au propre du choix des technologies, réflexion sur les modèles de base de données  | - |
| 13:30-16:00 | Création des use case d'un créateur et d'un utilisateur.  | - |

Before exam period after here

---------


## 09.03.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 08:00-10:30 | Récupération des beacons, tests basiques de fonctionnement, ajout des objectifs dans le wiki du git, début de la création de schéma de base de donnée | - |

## 23.02.2017

| Time        | Task          | Comment  |
| ------------- |-------------| -----|
| 08:00-10:30 | Création du git, début de la phase de conception et d'analyse, lectures à propos de l'IoT, brainstorming.| - |

---------

**Les jours manquants sont sur papiers et doivent encore être retranscrits.**



