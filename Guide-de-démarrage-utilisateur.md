MakeExam offre plusieurs fonctionnalités pour gérer des examens GIFT. Voici les fonctionnalités essentielles et utiles à la prise en main de l'utilitaire. 

## Chargement de données

Vous pouvez lister l'intégralité des banques disponibles avec la commande ```node makeexam.js list banks```, vous pouvez en choisir une et la charger en mémoire avec la commande ```node makeexam.js load bank <bank>```. Il est également possible de décharger une banque avec la commande ```node makeexam.js unload bank <bank>```. Pour décharger la totalité des banques chargées, vous devrez entrer la commande ```node makeexam.js unload all banks```.

De même que pour les banques, un utilisateur a la possibilité de charger un examen en mémoire avec la commande ```node makeexam.js load exam <exam>```, et de décharger un examen avec la commande ```node makeexam.js unload exam <exam>```.

Pour décharger à la fois les banques et examens chargés précedemment par le logiciel, entrez la commande ```node makeexam.js reset```.

## Gestion et édition d'un examen GIFT

### 1. Création

Pour créer un nouvel examen, vous pouvez entrer la commande ```node makeexam.js new exam <exam-name> -a```, ainsi toutes les questions qui ont été chargées en mémoire depuis les banques seront inserées dans l'examen dès sa création.
Pour créer un examen il est également possible :
- d'y ajouter toutes les questions d'une unité, avec la commande ```node makeexam.js new exam -u <unit...>```, à condition que cette unité soit chargée en mémoire.
- d'y ajouter des questions identifiées par leur clé, avec la commande ```node makeexam.js new exam -q <questions...>```, à condition que ces questions soit chargée en mémoire.

**Note :** La clé d'une question peut être connue via la commande ```node makeexam.js list questions```

### 2. Modification
Vous pouvez **ajouter** une ou plusieurs questions à un examen déjà existant en entrant la commande ```edit exam add [exam] -q <questions...>``` en fournissant la ou les clés des questions que vous souhaitez ajouter (à condition que ces questions aient été chargées).<br />
Vous pouvez **supprimer** une ou plusieurs questions d'un examen déjà en entrant la commande ```edit exam remove [exam] -q <questions...>``` en fournissant la ou les clés des questions que vous souhaitez retirer, à condition que ces questions existent dans l'examen.

**Note :** La clé d'une question dans un examen peut être connue via la commande ```node makeexam.js show exam <exam>```


### 3. Suppression

Vous pouvez supprimer un examen à l'aide de la commande ```node makeexam.js remove exam <exam>```

## Visualisation d'un examen 

Pour visualiser l'apperçu des questions contenues dans examen, entrez la commande ```node makeexam.js show exam <exam-name>```. Pour connaître le nombre de questions de l'examen, entrez la commande ```node makeexam.js show exam <exam-name> -n```.

## Vérification de la conformité d'un examen

Vous pouvez vérifier qu'un examen est conforme aux critères de qualité, c'est-à-dire qu'il n’y a pas de doublons parmi les questions, et qu’il y a entre 15 et 20 questions, avec la commande ```node makeexam.js check exam <exam-name>```. Si le logiciel  détecte des doublons il vous proposera de les retirer.

## Recherche et visualisation de questions

Il est possible de lister l'intégralité des questions chargées en mémoire avec la commande ```node makeexam.js list questions```. On peut ajouter une option sur cette commande pour filtrer :
- par type de question: ```node makeexam.js list questions -t <type-question>```
- par description de question : ```node makeexam.js list questions -d <description>```
- par unité, pour visualiser toutes les questions d'une ou plusieurs unités : ```node makeexam.js list questions -u <unit-names...>```
- par page, pour visualiser toutes les questions d'une ou plusieurs pages : ```node makeexam.js list questions -p <page-numbers...>```


Il est également possible de visualiser les questions d'<ins>une banque qui n'est pas chargée</ins> à l'aide de la commande ```node makeexam.js list questions -b <bank-name>```.

## Génération de graphiques

Vous pouvez générer un graphique dans un fichier au format svg, représentant la répartition des types de questions dans un examen en executant la commande ```node makeexam.js chart exam <exam-name>```. Il est possible d'obtenir le même résultat relatif à une banque (qui ne doit pas nécessairement être chargé en mémoire) en executant la commande ```node makeexam.js chart bank <bank-name>```.

## Simulation du passage d'un examen

Vous pouvez simuler le passage d'un examen en ligne de commande en entrant ```node makeexam.js take exam <exam-name>```, pendant l'execution vous aurez le choix pour voir les réponses valides aux questions ou non. <br />
Vous pouvez aussi simuler seulement le passage d'une question en ligne de commande en entrant ```node makeexam.js test question <key>```

**Note :** La clé d'une question peut être connue via la commande ```node makeexam.js list questions```

## Génération de VCARD

Pour créer un fichier VCARD, entrez la commande ```node makeexam.js create vcard```. Toutes les informations requises vous seront ensuite demandées successivement.

## Pour finir...

Toutes les actions possibles n'ont pas été listées ci dessus. Pour découvrir l'intégralité des commandes, entrez la commande ```node makeexam.js --help```

