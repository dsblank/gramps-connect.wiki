<!-- translated-from-sha: cc9ab0f05462 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Gramplets) · [Deutsch](Gramplets.de) · [Español](Gramplets.es) · [Nederlands](Gramplets.nl) · [简体中文](Gramplets.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gramplets et la boutique d'extensions

Les Gramplets sont les extensions de Gramps Connect : de petits programmes
Python qui interrogent l'arbre et affichent un résultat, comme un tableau,
un diagramme, du texte brut ou du HTML. Pour écrire les vôtres, voir
[Écrire des Gramplets](Writing-Gramplets.fr).

![Installer le Gramplet « Age at Death by Decade » depuis le « Gramplet Store », puis le lancer depuis le menu « Gramplets » : il s’ouvre dans sa propre fenêtre et dessine son graphique](images/gramplets.gif)

## Deux sortes de Gramplets <a id="two-kinds-of-gramplet"></a>

- Les **Gramplets** s'exécutent depuis le menu **Gramplets**, dans leur
  propre fenêtre.
- Les **Gramplets de vue** se trouvent dans un panneau sous une liste
  (Personnes, Familles ou tout autre type d'enregistrement) et suivent ce
  que vous y sélectionnez.

## Du vrai Python, dans votre navigateur <a id="real-python-in-your-browser"></a>

Chaque Gramplet est du vrai Python, exécuté directement dans l'onglet de
votre navigateur avec [Pyodide](https://pyodide.org/) (CPython compilé en
WebAssembly), sur des wheels compilés localement du propre modèle de
données de Gramps, `gramps.gen.lib`. Rien n'est installé sur votre machine
et rien ne s'exécute sur un serveur. Voir
[Architecture](Architecture.fr#add-ons-run-python-in-the-browser).

Cela veut aussi dire que chaque Gramplet est modifiable. Ouvrez-en un dans
l'éditeur de Gramplets de l'application et vous voyez son vrai code
source, que vous pouvez changer : l'aspect d'un diagramme, ce que cherche
une recherche, ou un nouveau Gramplet de zéro, le tout sans quitter
l'application.

## Qui peut utiliser les Gramplets <a id="who-can-use-gramplets"></a>

Toute personne connectée à l'arbre peut **exécuter** ses Gramplets. Seul
le **propriétaire** de l'arbre ou un **administrateur** du site peut les
**écrire** : en créer un, modifier son code, ou en installer, mettre à
jour ou supprimer un via la boutique. Pour les autres, la boutique,
**Nouveau Gramplet…** et les crayons de modification n'apparaissent pas.

| Rôle | Exécuter des Gramplets | Écrire / installer des Gramplets |
|---|---|---|
| Invité | ✓ (sauf les privés) | — |
| Membre | ✓ | — |
| Contributeur | ✓ | — |
| Éditeur | ✓ | — |
| Propriétaire | ✓ | ✓ |
| Admin | ✓ | ✓ |

### Pourquoi écrire demande des droits de propriétaire <a id="why-writing-needs-owner-rights"></a>

Le code d'un Gramplet s'exécute dans le navigateur de tous ceux qui
l'utilisent, donc le modifier affecte l'arbre de tout le monde, pas
seulement vos propres modifications. Cela demande plus que les droits
habituels d'un éditeur.

### Gramplets privés <a id="private-gramplets"></a>

Un Gramplet est stocké comme un objet média ordinaire étiqueté
*Gramplet*, les règles de confidentialité habituelles s'appliquent donc :
s'il est marqué privé, les invités ne le voient pas.

### Gramplets qui modifient des données <a id="gramplets-that-change-data"></a>

Seul un propriétaire ou un administrateur peut activer **Autoriser les
modifications de données** pour un Gramplet (voir
[Modifier des données](#changing-data)). Tout le monde peut faire un
**essai à blanc** d'un tel Gramplet, qui n'enregistre rien.
**Enregistrer** ses modifications demande des droits d'**éditeur** ou
plus (les propres droits d'ajout, de modification et de suppression du
serveur) ; pour les invités, membres et contributeurs, le bouton
**Exécuter** est donc désactivé.

## La boutique de Gramplets <a id="the-gramplet-store"></a>

La boutique est un catalogue dans l'application : ouvrez-la depuis
**Gramplets → Boutique de Gramplets…**. Elle a deux onglets, **Gramplets**
et **Gramplets de vue**. Installez, mettez à jour ou supprimez n'importe
quelle entrée en un clic.

### Après l'installation <a id="after-installing"></a>

- Un Gramplet installé apparaît aussitôt dans le menu Gramplets, regroupé
  par catégorie.
- Un Gramplet de vue installé s'ajoute à une liste avec le **+** du
  panneau Gramplets de vue de cette liste.

### De nouveaux Gramplets sans mise à jour <a id="new-gramplets-without-upgrading"></a>

La boutique est publiée indépendamment des versions de Gramps Connect. Le
catalogue est un contenu statique
([`gramplet-store/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet-store)
dans le dépôt) que l'application télécharge pendant qu'elle tourne, et non
une partie de sa compilation ; de nouveaux Gramplets peuvent donc
apparaître sans que personne ne mette Gramps Connect à jour.

### Gramplets de la boutique <a id="gramplets-in-the-store"></a>

Ceux-ci s'exécutent depuis le menu Gramplets :

| Gramplet | Ce qu'il fait |
|---|---|
| Age at Death by Decade | Diagramme de l'âge médian au décès pour chaque décennie de naissance ou de décès |
| Mark Unsourced People Private | Marque comme privées toutes les personnes sans aucune source — modifie des données, donc l'ouvrir fait un essai à blanc qui liste qui changerait, et **Exécuter** l'enregistre (voir [Modifier des données](#changing-data)) |
| People Without Sources | Toutes les personnes sans citation sur elles-mêmes ni sur aucun de leurs événements (un parcours de tout l'arbre avec barre de progression) |
| Possible Duplicate People | Personnes de même nom nées à quelques années d'écart, à vérifier et fusionner |
| Tag People | Ajoute une étiquette choisie dans une liste à toutes les personnes du filtre Personnes actuel — modifie des données, donc c'est un essai à blanc jusqu'à ce que vous cliquiez sur **Exécuter** |

### Gramplets de vue de la boutique <a id="view-gramplets-in-the-store"></a>

Ceux-ci se placent sous une liste :

| Gramplet de vue | Ce qu'il fait |
|---|---|
| Age-at-Death Histogram | Histogramme plotly interactif de l'âge au décès sur tout l'arbre (ou la liste actuellement filtrée) |
| All Relationships to Home Person | Toutes les façons dont la personne sélectionnée est apparentée à votre personne de référence, avec les ancêtres communs par lesquels passe chacune |
| Attributes / Backlinks / Children / Citations / Coordinates / Events / Gallery / Notes | Panneaux de détail dans le style des Gramplets de bureau pour la fiche sélectionnée |
| Born In | Recherche par lieu de naissance |
| Crossing Relationships | Des requêtes qui croisent les enregistrements : personnes nées et décédées au même endroit, personnes bien sourcées sans notes, familles de plus de 4 enfants |
| GOQL Query | Taper une clause where GOQL brute, et choisir des expressions de champs comme colonnes |
| Hello Table | L'exemple de départ minimal |
| People Search | Une recherche d'Individus en direct, au fil de la frappe, par nom, sexe et date de décès |
| Phonebook Surname Sort | Tri des noms de famille insensible aux accents (par ex. « Müller » se trie à côté de « Muller ») |
| Relationship to Home Person | Comment la personne sélectionnée est apparentée à votre personne de référence, avec un diagramme des personnes entre les deux (voir plus bas) |
| Selected Record | Réagit à la fiche actuellement ouverte |
| To-Do / Todo Tracker | Suit les tâches de recherche à faire sur tout l'arbre |
| Tree Statistics | Un tableau de bord des comptes de fiches et pourcentages dérivés |

### Le diagramme de parenté <a id="the-relationship-chart"></a>

**Relationship to Home Person** indique comment la personne sélectionnée
est apparentée à votre personne de référence, avec les mêmes mots que la
barre d'état de Gramps de bureau (« cousin issu de germains »). En
dessous, il dessine les personnes par lesquelles passe la parenté.

Le diagramme est le « V renversé » habituel en généalogie. L'ancêtre
commun est en haut, ou le couple d'ancêtres côte à côte. La lignée de
votre personne de référence descend à gauche et celle de la personne
sélectionnée à droite, une ligne par génération. Dans une parenté à
générations décalées, un côté a simplement une ligne de plus. Chaque carte
montre le nom de la personne (dans le format de nom de votre arbre), ses
années et sa parenté avec votre personne de référence ; survolez une carte
pour voir ses dates complètes. Cliquez sur une carte pour les mêmes choix
qu'avec une personne dans un tableau de Gramplet : l'ouvrir dans
Personnes, ou la montrer sur la Carte, la Chronologie ou l'Arbre.

Un conjoint apparaît sous forme de deux cartes jointes côte à côte, et un
ancêtre ou descendant direct forme une seule colonne.

### Belle-famille <a id="in-laws"></a>

Le calculateur de parenté de Gramps, auquel gramps-connect demande la
formulation, ne donne que les parents par le sang (y compris les
demi-parentés et les parentés par remariage) et les conjoints, si bien que
la barre d'état de Gramps de bureau n'affiche rien pour le père de votre
épouse. Gramps de bureau ne trouve la belle-famille que dans sa vue rapide
**Toutes les relations**.

Le diagramme la trouve de la même façon : quand il n'y a pas de parenté
par le sang, il cherche à travers un mariage à une extrémité ou aux deux.
Cela couvre les parents de votre conjoint (« père de l'épouse »), les
conjoints de vos parents (« épouse du frère ») et les conjoints des parents
de votre conjoint (« épouse du frère de l'épouse »). Chaque personne entrée
par mariage est placée à côté de son conjoint, reliée par des anneaux, et
les cartes au-delà d'un mariage disent comment elles sont apparentées par
ce mariage.

### Des diagrammes de parenté dans vos propres Gramplets <a id="relationship-charts-in-your-own-gramplets"></a>

Le diagramme fait partie de l'application, il n'est pas dessiné par le
Gramplet, donc n'importe quel Gramplet peut en afficher un.
`db.get_relationship_paths()` trouve les personnes entre deux personnes,
chacune étiquetée avec sa parenté avec la première, et
`relationship_chart(path)` dessine l'un de ces chemins. Un chemin est une
simple donnée, donc un Gramplet peut d'abord changer l'étiquette de
n'importe quelle carte, ou construire son propre chemin. Voir l'aide
**Writing a Gramplet** de l'éditeur.

## Le panneau Gramplets de vue <a id="the-view-gramplets-panel"></a>

Sur chaque liste (Personnes, Familles, Événements, …), les Gramplets de
vue que vous avez ajoutés apparaissent comme onglets dans un panneau
repliable **Gramplets de vue** sous le tableau.

Le panneau est replié au départ, et un Gramplet de vue ne s'exécute que
lorsque le panneau est ouvert : le déplier exécute l'onglet sélectionné.
Garder le panneau replié ne coûte rien, car aucun Python n'est chargé
avant que vous l'ouvriez.

La première exécution d'une session charge aussi l'environnement Python
du navigateur, elle peut donc prendre quelques secondes. Les suivantes
sont rapides.

## Gramplets dans leur propre fenêtre <a id="gramplets-in-their-own-window"></a>

Un Gramplet (par opposition à un Gramplet de vue) n'est lié à aucune
liste. Choisissez-en un dans le menu **Gramplets**, regroupé en
sous-menus par catégorie dès qu'il y en a plusieurs, et il s'ouvre dans
une fenêtre flottante.

### Exécution <a id="running"></a>

Un Gramplet s'exécute dès que sa fenêtre s'ouvre. Celui qui a d'abord
besoin d'une saisie, comme un nom de famille ou un nombre de générations,
dessine ses propres champs et un bouton **Exécuter**, les mêmes widgets
que ceux des Gramplets de vue.

Les Gramplets qui modifient des données (marqués ✎ dans le menu) font un
essai à blanc à l'ouverture, et ont des boutons **Essai à blanc** /
**Exécuter** et **Annuler**. Voir [Modifier des données](#changing-data).

### La liste derrière lui <a id="the-list-behind-it"></a>

Si une liste est ouverte dans la vue principale, le Gramplet voit son
enregistrement sélectionné et son filtre actuel, tels qu'ils étaient au
début de l'exécution. Naviguer ailleurs ensuite ne change pas une
exécution en cours.

### Progression et Arrêter <a id="progress-and-cancel"></a>

Un Gramplet plus long affiche une barre de progression pendant qu'il
travaille. **Arrêter** l'interrompt aussitôt et garde ce qu'il avait
produit jusque-là.

### Travailler pendant qu'il s'exécute <a id="working-while-it-runs"></a>

Réduisez une fenêtre (▾) et elle devient une petite puce en bas de
l'écran indiquant son avancement ; l'exécution continue. Quand un
Gramplet réduit a fini, vous recevez une notification avec un bouton
**Afficher**.

Plusieurs Gramplets peuvent s'exécuter en même temps (jusqu'à cinq
fenêtres), chacun indépendamment, et ils restent ouverts pendant que vous
passez d'une vue à l'autre.

### Déplacer et redimensionner <a id="moving-and-resizing"></a>

Faites glisser une fenêtre par sa barre de titre, redimensionnez-la par
son coin, ou agrandissez-la (⤢, ou double-clic sur le titre). Chaque
Gramplet se souvient de la taille et de la position de sa fenêtre dans
votre navigateur.

### Modifier son code <a id="editing-its-code"></a>

Pour le propriétaire de l'arbre ou un administrateur du site, la barre de
titre de la fenêtre a un crayon (✎) qui ouvre l'éditeur de Gramplets.
Enregistrer redémarre la fenêtre avec vos modifications.

### Fermeture <a id="closing"></a>

Pour réexécuter un Gramplet depuis le début, fermez sa fenêtre et
choisissez-le à nouveau dans le menu. Fermer une fenêtre encore en cours
d'exécution demande confirmation, tout comme quitter ou recharger la page.
Fermer l'onglet du navigateur arrête toutes les exécutions.

Les résultats ne s'affichent que dans la fenêtre ; ils ne sont encore
enregistrés nulle part.

## Modifier des données <a id="changing-data"></a>

Un Gramplet (jamais un Gramplet de vue) peut modifier et supprimer des
enregistrements une fois **Autoriser les modifications de données**
activé pour lui. Ces Gramplets sont marqués ✎ dans le menu, et rien de ce
qu'ils font n'est enregistré avant que vous le demandiez.

### D'abord un essai à blanc <a id="dry-run-first"></a>

Ouvrir la fenêtre fait un essai à blanc. Rien n'est enregistré ; sous la
sortie, un encadré jaune **Essai à blanc** liste chaque enregistrement qui
changerait, avec l'ancienne et la nouvelle valeur de chaque champ modifié,
et chaque enregistrement qui serait supprimé, avec le nombre d'autres
enregistrements qui y font encore référence.

### Ensuite, Exécuter <a id="then-run"></a>

**Exécuter** enregistre les modifications, chaque groupe comme une
transaction, qui apparaît donc comme une seule entrée dans l'historique de
l'arbre. Tant que le résultat d'une vraie exécution est affiché, la barre
de titre indique **Enregistrement des modifications**, et l'encadré sous
la sortie devient vert et marque chaque groupe comme *enregistré*.

Si le serveur refuse un groupe, le plus souvent parce que quelqu'un
d'autre a modifié l'un de ses enregistrements après que le Gramplet l'a
lu, rien de ce groupe n'est enregistré, l'exécution s'arrête avec une
erreur, et les groupes enregistrés avant restent enregistrés.

### Annuler <a id="undo"></a>

Après une vraie exécution, la fenêtre indique combien de groupes ont été
enregistrés et affiche un bouton **Annuler**, qui les défait, en
commençant par le dernier. Annuler refuse un groupe dont les
enregistrements ont été modifiés depuis par quelqu'un, plutôt que
d'écraser ces modifications. Il n'est proposé que pour le résultat actuel
de la fenêtre : réexécuter le Gramplet, ou fermer sa fenêtre, y met fin.

Pour écrire un Gramplet qui modifie des données, voir
[Écrire des Gramplets](Writing-Gramplets.fr#changing-data-from-code).

## Ce que les Gramplets ne savent pas encore faire <a id="what-gramplets-cant-do-yet"></a>

Les Gramplets peuvent modifier et supprimer des enregistrements, mais pas
encore en créer. Il n'existe pas non plus encore d'équivalent pour les
autres types d'extensions Gramps (outils, rapports). Voir
[Feuille de route et limitations connues](Roadmap.fr) pour l'état actuel.
