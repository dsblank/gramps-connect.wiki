<!-- translated-from-sha: 54717b9cebd7 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Overview) · [Deutsch](Overview.de) · [Español](Overview.es) · [Nederlands](Overview.nl) · [简体中文](Overview.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Aperçu

Gramps Connect est une manière basée sur le HTML de travailler sur un
arbre familial construit avec [Gramps](https://gramps-project.org/),
le logiciel libre de généalogie. Il suit la même disposition et le même
vocabulaire que Gramps lui-même, donc si vous avez déjà utilisé Gramps,
cela devrait vous sembler familier plutôt que comme un programme
différent à réapprendre. Deux choses le distinguent : il reste rapide
même sur de très grands arbres, et il est conçu pour que plusieurs
personnes travaillent en même temps sur le même arbre.

Il existe sous deux formes. Une version autonome fonctionne entièrement
sur votre propre ordinateur : une véritable alternative à Gramps sur ordinateur
pour le travail quotidien sur votre propre arbre, pas un aperçu limité
d'autre chose, et rien de ce que vous y faites n'est envoyé où que ce
soit (voir [Installation](Installing.fr)). Une version partagée et hébergée
permet à toute une famille de se connecter et de travailler ensemble sur
un même arbre, c'est là que les fonctionnalités de collaboration en
direct décrites ci-dessous prennent tout leur sens (voir
[Déploiement](Deploying.fr)). Dans les deux cas, l'interface est la même : la seule différence est de savoir si quelqu'un d'autre se trouve dans
l'arbre avec vous.

## Travailler ensemble <a id="working-together"></a>

Plusieurs personnes peuvent travailler sur un arbre en même temps. Vous
voyez les changements des autres au moment où ils se produisent, chaque
enregistrement garde un historique de qui a changé quoi, et les
discussions peuvent être rattachées aux enregistrements qu'elles
concernent.

Voir [Travailler ensemble](Working-Together.fr) et [Messagerie](Messaging.fr).

## Raconter l'histoire <a id="telling-the-story"></a>

Générez un récit de vie modifiable pour toute personne ou famille, tenez
un blog familial, comparez deux photos, et étiquetez les personnes d'une
photo pour qu'un clic vous mène à elles.

Voir [Récits et photos](Stories-and-Photos.fr).

## Travailler sur une question de recherche <a id="working-on-a-research-question"></a>

Le tableau des preuves est le panneau de liège d'un détective pour une seule question, comme « Qui étaient les parents de Ruth Carter ? ». Épinglez-y les individus et les enregistrements concernés, reliez-les par des fils, transformez une photo ou un document en enregistrements qui le citent, et enregistrez quand le dossier tient debout. Rien ne passe dans l'arbre avant cela.

Voir [Tableau des preuves](Evidence-Board.fr).

## Explorer votre arbre <a id="exploring-your-tree"></a>

- **Parcourir et rechercher.** Partez d'une liste vers tout ce qui se
  rapporte à un enregistrement sans perdre votre place, cherchez dans tout
  l'arbre à la fois, et créez des filtres en choisissant des règles dans
  une liste au lieu d'écrire des requêtes. Voir [Recherche et filtres](Search-and-Filters.fr),
  et [GOQL](GOQL.fr) pour le langage de requête qui est derrière.
- **Diagrammes.** Diagrammes d'ascendants et de descendants, un diagramme
  en éventail que l'on peut colorer selon la durée de vie et faire
  pivoter, et un diagramme Générations qui montre des fratries entières.
  Exportez-les en PNG, JPEG, SVG ou PDF. Voir [Diagrammes](Charts.fr).
- **Cartes.** Voyez où les évènements ont eu lieu, passez à une carte
  historique, dessinez des limites et des itinéraires, posez d'anciennes
  cartes sur le terrain, et recherchez des lieux sur Wikidata. Voir
  [Cartes](Maps.fr).

## Réglages et administration <a id="settings-and-administration"></a>

Le propriétaire d'un arbre définit comment les dates, les noms et les
lieux sont écrits pour tous, gère les utilisateurs et choisit les formats
d'ID Gramps ; les réglages peuvent être importés depuis Gramps sur ordinateur.
Vous pouvez aussi créer des clés d'API pour d'autres programmes, et le
menu Aide propose des informations système pour les rapports de bogue
ainsi que ce wiki.

Voir [Administration et réglages](Administration-and-Settings.fr).

## Édition <a id="editing"></a>

### Formulaires d'édition complets <a id="full-editing-forms"></a>

Cliquer sur le bouton d'édition d'un enregistrement ouvre son formulaire
d'édition complet : une personne, une famille, un évènement, etc.
Utilisez-le pour modifier les informations propres de l'enregistrement
(un nom, une date, une description) ou ses liens avec d'autres
enregistrements, comme la relation exacte d'un enfant avec ses parents.

### Créer de nouveaux enregistrements <a id="creating-new-records"></a>

Le bouton pour créer un nouvel enregistrement du type que vous parcourez
(une nouvelle personne, un nouveau lieu, etc.) se trouve juste à côté des
boutons Modifier/Supprimer de l'enregistrement, pour qu'ajouter et agir
sur celui que vous regardez se fassent au même endroit.

### Ajouter des médias <a id="adding-media"></a>

Un nouvel objet média part toujours d'un fichier. Le bouton **Ajouter un
média** de la liste Médias, ou **Ajouter → Ajouter un média…** depuis
n'importe où, ouvre le sélecteur de fichiers de votre ordinateur, et
chaque fichier choisi (vous pouvez en choisir plusieurs) devient son
propre objet média.

Vous pouvez aussi déposer des fichiers n'importe où dans l'application.
Ils sont rattachés à l'enregistrement ouvert ou sélectionné, ou rejoignent
la liste Médias s'il n'y en a pas.

### Liens rapides avec « + » et « − » <a id="quick-links-with--and-"></a>

Pour les petits changements du quotidien, les boutons « + » et « − » rattachent une citation, une photo ou un individu sans ouvrir de formulaire complet, ou en retirent un déjà lié. « + » peut rattacher un enregistrement existant ou en créer un nouveau. Dans les deux cas, cela ne change pas les informations propres à l'enregistrement, seulement ce à quoi il est relié.

Le « + » de chaque section se trouve à côté de son titre (survolez-le pour
voir ce qu'il ajoute, par exemple « Ajouter un enfant »), si bien qu'un
enregistrement aux sections presque vides reste compact. Les étiquettes
sont aussi affichées sur la ligne de leur titre, à côté de leur propre
« + ».

### Fusionner les doublons <a id="merging-duplicates"></a>

Sélectionnez deux enregistrements du même type et choisissez Fusionner.
Voir
[Modèle de données et édition](Data-Model-and-Editing.fr#merging-duplicate-records)
pour la gestion des conflits.

Tous les champs de tous les types d'enregistrement ne sont pas encore
modifiables. Voir [Modèle de données et édition](Data-Model-and-Editing.fr)
pour savoir exactement ce qui est couvert aujourd'hui.

## Extensions de la communauté, écrites et modifiables en Python <a id="community-add-ons-written-and-editable-in-python"></a>

À côté des fonctions intégrées se trouve un catalogue de petits outils
écrits et partagés par d'autres : calculateurs de parenté, statistiques,
recherches personnalisées et plus encore. Parcourez-le depuis
l'application, et installez, mettez à jour ou supprimez n'importe lequel
en un clic.

Chaque extension est un vrai programme Python qui s'exécute directement
dans votre navigateur, sans rien installer et sans serveur. Vous pouvez
ouvrir le code de n'importe quelle extension dans l'application et le
modifier, ou en écrire une nouvelle de zéro.

Certaines se trouvent dans un panneau sous une liste et suivent ce que
vous y sélectionnez ; d'autres s'exécutent depuis le menu **Gramplets**
dans leur propre fenêtre, et peuvent continuer réduites pendant que vous
travaillez. Voir [Gramplets](Gramplets.fr), et
[Écrire des Gramplets](Writing-Gramplets.fr) pour créer les vôtres.

## Vitesse <a id="speed"></a>

Dès que vous avez consulté une partie de votre arbre, l'application s'en
souvient, si bien que parcourir, trier et rechercher deviennent
instantanés, même sur des arbres de dizaines de milliers de personnes.
Voir [Architecture](Architecture.fr#local-first-cache) pour la façon dont le
cache local le permet.

## Encore en croissance <a id="still-growing"></a>

Gramps Connect est en développement actif, et certaines choses n'existent
pas encore. Voir [Feuille de route et limitations connues](Roadmap.fr) pour
une vue plus complète.

## Partie de la famille Gramps <a id="part-of-the-gramps-family"></a>

Gramps Connect lit et écrit les mêmes formats de fichiers que Gramps
Desktop et gramps-web (GEDCOM et Gramps XML), un arbre peut donc
circuler librement entre les trois.

![L'écosystème Gramps](images/gramps-repo-map.svg)
