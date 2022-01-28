## Organisation du dépôt
<code>
├── banks
│   ├── .loaded_banks
│   └── [fichiers GIFT]
├── exams
│   └── .loaded_exam
├── lib
│   ├── vCards
│   │   ├── images
│   │   └── vCard_genere
│   ├── banks.js
│   ├── chart.js
│   ├── exam.js
│   ├── parser.js
│   ├── question.js
│   ├── utils.js
│   └── vCard.js
├── profiles
├── spec
└── makeexams.js
</code>
<p>
</br>

Le répertoire **banks** contient l'ensemble des données exploitables (des questions d'examen) par l'utilitaire. Chaque fichier GIFT contenu dans ce répertoire constitue une banque de questions, qui peut être chargé et utilisé par l'utilitaire. Un fichier GIFT correspond à une unité, une page et un thème de questions.

Le répertoire **exams** contiendra l'ensemble des examens créés et gérés par l'utilitaire.

Le répertoire **profiles** contiendra l'ensemble des graphiques au format SVG générés par l'utilitaire.

Le répertoire **spec** contient les tests unitaires ([détaillés ici](#tests-unitaires))

Le répertoire **lib** contient des modules javascript. Les modules **banks**, **question** et **exam** contiennent des classes js et consituent des objets qu contiendront les données parsées, de manière à ce que ces données soient plus facilement manipulables et exploitables. Le module **parser** est responsable de parser les données des fichiers gift, et de les mapper dans les objets précedemment cités Ce parser utilise la librairie [gift-pegjs](https://www.npmjs.com/package/gift-pegjs). Le module **utils** centralise un ensemble de fonctions utiles dans l'ensemble du projet, ce qui évite la redondance de code.

Le fichier **makeexam.js** contient le code principal, l'ensemble des commandes réalisables par l'utilitaire. La librairie [caporal](https://caporal.io/guide/#getting-started) est utilisée et constitue le squelette de ce fichier. Le programme est divisé en plusieurs sections :
- Les commandes relatives aux banques
- Les commandes relatives aux questions
- Les commandes relatives aux examens
- Les commandes relatives aux fichiers VCard

Chacune des commandes fait appels à des modules dans le répertoire **lib**.

</p>

## Persistance des données

Les fichiers **banks/.loaded_banks** et **exams/.loaded_exam** assurent un chargement persistant de banques et d'examens. Le contenu des fichiers est généré en **JSON**.

Plusieurs banques peuvent être chargées, ainsi l'utilitaire ira chercher les données dans le fichier .loaded_bank, au lieu de le chercher dans les fichiers GIFT.

Un seul examen peut être chargé à la fois, comme pour les banques, l'utilitaire ira chercher les données d'examen dans le fichier .loaded_exam .

## Tests unitaires

Des tests unitaires ont été réalisés à l'aide de la librairie [Jasmine](https://www.npmjs.com/package//jasmine)

Chaque fichier de test vise à vérifier le bon fonctionnement d'un module (banque, question, et examen). Pour chaque module, l'objectif est de couvrir la majorité des fonctions, ainsi chaque fonction ajoutée à un module doit être testée. Et les tests doivent être executés régulièrement dans le cas de modfications des fonctions déjà existantes.

Les tests sont executables via la commande `npm test`