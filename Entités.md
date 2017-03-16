## PointOfInterest

Représente un point d'intérêt. Peut-être un lieu ou objet auquel on souhaite attribuer un certain contenu orienté IoT / Physical Web. Ces éléments sont le coeur même du projet et sont donc importants.

| Champ        | Type          | Description  |
| ------------- |-------------| -----|
| name | varchar(50)  | Le nom du point d'intérêt |
| slug | varcher(50) | Le slug représentatif |
| description | varchar(140) | La description courte du point d'intérêt |
| image | image  | Image de description |
| pages | relation(Page) | Les pages assignées |
| category | relation(Type) | Le type de point d'intérêt |
| position | geoposition | La position / endroit où se trouve le poi |
| active | boolean | Défini si oui ou non le point d'intérêt est disponible |
| tags | tags | Les tags associés pour le filtrage / recherche |


## Category

Les types de point d'intérêt. Ceux-ci sont fixes et il n'y en a que deux pour le moment.

| Champ        | Type          | Description  |
| ------------- |-------------| -----|
| name | varchar(50)  | Le nom du point d'intérêt |
| description | varchar(140) | La description courte du point d'intérêt |
| icon | image | L'icône représentative du point d'intérêt |
| parent | relation(category) | Y'a-t-il une catégorie parente |

Les deux catégories de base sont

 * Lieu
 * Objet


## Page


| Champ        | Type          | Description  |
| ------------- |-------------| -----|
| name | varchar(50)  | Le nom de la page |
| content | text | Le contenu de la page |
| active | boolean | Page is active or not |
