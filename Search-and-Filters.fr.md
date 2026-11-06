<!-- translated-from-sha: cd5b671ae5cc -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Search-and-Filters) · [Deutsch](Search-and-Filters.de) · [Español](Search-and-Filters.es) · [Nederlands](Search-and-Filters.nl) · [简体中文](Search-and-Filters.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Recherche et filtres

Comment trouver des choses dans votre arbre : parcourir les
enregistrements liés, chercher, et créer des filtres sans apprendre de
langage de requête.

## Aller dans le détail sans perdre sa place <a id="drilling-down-without-losing-your-place"></a>

Choisissez une personne (ou une famille, un lieu, un événement...) dans
une liste, et tout ce qui s'y rapporte apparaît à côté : ses événements,
sa famille, ses photos, ses notes et ses sources. Cliquez sur l'un d'eux et
ses propres détails s'ouvrent en dessous, tandis que la liste et votre
sélection d'origine restent exactement où elles étaient, aussi loin que
vous alliez.

### Précédent et Suivant <a id="back-and-forward"></a>

Les deux flèches à côté du nom Gramps Connect en haut de chaque page
reviennent en arrière et avancent parmi les endroits où vous êtes passé :
chaque enregistrement choisi, chaque liste vers laquelle vous êtes passé,
et chaque carte, chronologie, diagramme ou page de recherche ouverts.
Elles sont grisées quand il n'y a nulle part où aller.

Elles suivent le même historique que les boutons Précédent et Suivant du
navigateur, donc l'un ou l'autre fonctionne. La différence, c'est que la
flèche Précédent de l'application s'arrête à la première page ouverte
dans Gramps Connect au lieu de vous faire quitter le site. Dans
l'application de bureau, qui n'a pas de barre d'outils de navigateur, ces
flèches sont le moyen de revenir en arrière.

## Rechercher dans tout l'arbre <a id="searching-the-whole-tree"></a>

Un seul champ de recherche parcourt tous les types d'enregistrement
(personnes, familles, événements, lieux, sources) à la fois. Les résultats
sont présentés comme ceux d'un moteur de recherche, classés selon leur
pertinence, avec un extrait de contexte.

### Le menu Affichage <a id="the-view-menu"></a>

**Affichage → Tout rechercher** est le premier élément du menu
Affichage. En dessous se trouvent les moyens de revenir à des
enregistrements que vous connaissez déjà : **Signets**, **Visités** et
**Journal des modifications**.

Après un séparateur viennent les vues de l'arbre entier. **Tout sur la
carte** et **Tout sur la chronologie** montrent tous les
enregistrements, contrairement aux boutons Carte et Chronologie d'un
enregistrement, qui ne montrent que celui-là. **Diagrammes, personne de
référence** ouvre les diagrammes de l'arbre sur votre
[personne de référence](#the-home-person), ou vous demande de choisir
quelqu'un si vous n'en avez pas défini.

Un dernier groupe, après un autre séparateur, ouvre les listes propres à
l'application : **Sortie**, **Discussions**, **Récits** et **Blog**, les
mêmes listes que dans la barre latérale.

### Les meilleures correspondances d'abord <a id="best-matches-first"></a>

La correspondance la plus proche est toujours en haut. Gramps Web API
3.25.0 a changé la façon dont il note les résultats de recherche, et
l'application lit les deux types de note, donc l'ordre est le même quelle
que soit la version de votre serveur.

### Rechercher dans votre langue <a id="searching-in-your-language"></a>

La recherche utilise la langue que vous avez choisie pour l'application.
Les détails sous chaque résultat (dates, types d'événement) sont écrits
dans cette langue. Avec Gramps Web API 3.25.0 ou ultérieur, vous pouvez
aussi rechercher les types standard par leur nom dans votre langue : avec
l'application en français, « Baptême » trouve les baptêmes.

### Quand l'index de recherche n'est pas encore construit <a id="when-the-search-index-isnt-built-yet"></a>

La recherche dans tout l'arbre a besoin de l'index de recherche du
serveur, construit séparément de l'arbre lui-même. Un serveur doté d'une
file de tâches de fond le construit tout seul. Sans elle, il reste vide
jusqu'à ce que quelqu'un le construise, par exemple après la mise à jour
vers Gramps Web API 3.25.0, qui a remplacé l'ancien index par un nouveau.

Quand l'index est vide, la page de recherche le dit au lieu de simplement
ne rien trouver. Les propriétaires de l'arbre et les administrateurs ont
un bouton **Construire l'index de recherche** juste là ; une fois terminé,
la recherche que vous avez tapée est relancée. Les autres sont invités à
demander au propriétaire de l'arbre, qui peut aussi le construire depuis
**Outils → Reconstruire l'index de recherche**. Pendant que le serveur
construit l'index tout seul, la page le dit aussi et vous demande de
réessayer dans quelques minutes.

### Enregistrements modifiés récemment <a id="recently-changed-records"></a>

**Affichage → Journal des modifications** liste tous les enregistrements
de l'arbre, le plus récemment modifié en premier, quel que soit l'auteur
de la modification, regroupés sous Aujourd'hui, Hier, 7 derniers jours,
30 derniers jours et Plus ancien. Chacun ressemble à un résultat de
recherche, avec une vignette et une ligne de détail, et un clic l'ouvre.
Les onglets en haut limitent la liste à un type d'enregistrement, par
exemple seulement les personnes ou seulement les lieux.

Trois colonnes à droite de chaque enregistrement en disent plus sur sa
dernière modification :

- **Quand :** la date et l'heure, et il y a combien de temps.
- **Qui :** la personne qui l'a faite.
- **Quoi :** si l'enregistrement a été ajouté ou mis à jour, quels champs
  ont changé, et combien de modifications il a eues en tout.

Les colonnes Qui et Quoi viennent de l'historique des modifications de
l'enregistrement, le même que montre son bouton **Historique**. Un
enregistrement modifié pour la dernière fois avant que le serveur ne
tienne un historique, ou seulement depuis Gramps de bureau, affiche
« Non enregistré » à cet endroit. Dans une fenêtre étroite, les colonnes
passent sous chaque enregistrement.

La page en montre vingt à la fois ; **Charger plus** en bas apporte les
vingt suivants. Les discussions, récits et messages de chat sont laissés
de côté, puisqu'ils ont leurs propres pages. C'est la version complète de
la carte **Journal des modifications** de la page d'accueil, dont le lien
**Voir toutes les modifications** l'ouvre.

Elle lit le même index de recherche que la recherche dans tout l'arbre,
donc elle affiche le même avis et le même bouton **Construire l'index de
recherche** quand l'index n'a pas été construit.

### Enregistrements que vous avez visités <a id="records-youve-visited"></a>

**Affichage → Visités** liste les enregistrements que vous avez ouverts,
le plus récent en premier, regroupés sous Aujourd'hui, Hier, 7 derniers
jours, 30 derniers jours et Plus ancien. Chacun ressemble à un résultat
de recherche et indique quand vous l'avez ouvert pour la dernière fois et
quand il a changé pour la dernière fois. Rouvrir un enregistrement le
remonte en haut au lieu de le lister deux fois. Les onglets en haut
limitent la liste à un type d'enregistrement.

Un enregistrement compte comme visité quand vous le choisissez dans une
liste et y restez une seconde, pour que parcourir vite une liste avec les
flèches du clavier ne remplisse pas la page. Suivre un lien vers un
enregistrement, un résultat de recherche, ou Précédent et Suivant compte
aussi. Le premier enregistrement qu'une liste sélectionne d'elle-même à
l'ouverture ne compte pas.

La liste est conservée dans votre navigateur, pas sur le serveur : elle
n'appartient qu'à vous et seulement sur cet ordinateur. L'application de
bureau et un navigateur web gardent chacun la leur. Elle contient vos 200
derniers enregistrements, avec une liste séparée pour chaque arbre et
chaque personne connectée. Les enregistrements supprimés depuis votre
visite disparaissent de la liste. **Effacer l'historique** en haut la
vide.

La carte **Visités récemment** de la page d'accueil montre vos huit
derniers, avec **Voir tous les visités** pour ouvrir cette page.

### Signets <a id="bookmarks"></a>

L'étoile à côté du nom d'un enregistrement dans ses détails le marque
comme signet ; cliquez à nouveau pour retirer le signet. **Affichage →
Signets** les liste tous, avec une section par type d'enregistrement
(personnes, familles, lieux, etc.) dans l'ordre où ils ont été ajoutés, et
la date de dernière modification de chaque enregistrement. Les onglets en
haut n'en montrent qu'un type.

Ce sont les signets de Gramps lui-même, conservés dans l'arbre, donc tous
ceux qui travaillent sur l'arbre voient la même liste, et Gramps de bureau
aussi s'il ouvre la même base de données. En ajouter ou en retirer
nécessite la permission de modifier l'arbre. Les autres ne voient
l'étoile que sur les enregistrements déjà en signet, et ne peuvent pas la
changer. Les étiquettes ne peuvent pas être mises en signet, puisque
Gramps n'a pas de signets pour elles.

La page recharge la liste chaque fois que vous l'ouvrez, pour prendre en
compte les signets ajoutés entre-temps par d'autres. Un signet dont
l'enregistrement a été supprimé n'est pas affiché, mais reste dans la
liste partagée ; la ligne en bas de la page en donne le nombre.

La carte **Signets** de la page d'accueil montre les huit premiers, avec
**Voir tous les signets** pour ouvrir cette page.

### Anniversaires <a id="anniversaries"></a>

La carte **Anniversaires** de la page d'accueil montre les naissances,
mariages et décès dont le jour et le mois tombent dans les 7 prochains
jours, les plus proches d'abord, avec la période couverte (« 4 – 10
nov. ») dans le coin de la carte. Chaque ligne montre l'événement et à
qui il appartient, la date d'origine, le nombre d'années qu'il marque, et
dans combien de temps : « aujourd'hui », « demain », « dans 5 jours ».
Cliquez sur une ligne pour ouvrir cette personne, ou le couple pour un
mariage.

### Les événements récents l'emportent dans une semaine chargée <a id="recent-events-win-a-busy-week"></a>

La carte en montre huit. Quand la semaine en compte davantage, les
événements les plus récents prennent les places : le 14e anniversaire de
mariage d'une sœur l'emporte sur le décès d'un arrière-arrière-grand-père
en 1890, et une date sans année passe en dernier. Ces huit restent
classés du plus proche au plus lointain (le même jour, le plus récent
d'abord), et une ligne en dessous indique combien d'autres la semaine
contient.

### Anniversaires précédents et suivants <a id="earlier-and-later-anniversaries"></a>

Les flèches **‹** et **›** font reculer ou avancer la carte d'une semaine
à la fois. **‹** depuis le début montre la semaine que vous venez de
manquer, avec « hier » ou « il y a 5 jours » et les années que chacun
marquait alors. Les flèches vont jusqu'à un an dans chaque sens.

Les périodes déjà vues reviennent tout de suite. Une nouvelle montre la
liste actuelle estompée, avec une petite roue de chargement près des
flèches, jusqu'à son arrivée.

### Vivants seulement <a id="only-living"></a>

Cochez **Vivants seulement** sous le titre de la carte pour laisser de
côté toute personne décédée. Les décès disparaissent, une naissance ne
s'affiche que si la personne est vivante, et un mariage que si les deux
conjoints le sont. Un événement rattaché à personne est aussi laissé de
côté.

Une personne compte comme décédée quand un décès est enregistré pour elle
(une inhumation ou une crémation compte aussi), ou quand elle est née il
y a plus longtemps que l'**Âge limite des vivants** de l'arbre, 110 ans
sauf modification dans les
[Préférences](Administration-and-Settings.fr#living-age-limit). Un baptême
tient lieu de naissance manquante. Une personne sans décès ni année de
naissance enregistrés compte comme vivante.

La même limite s'applique à l'événement lui-même : un mariage plus ancien
que l'âge limite des vivants est laissé de côté même si ni la naissance
ni le décès des conjoints ne sont enregistrés, puisqu'ils ne peuvent pas
être tous deux encore en vie.

La case est mémorisée dans ce navigateur. Quand elle est cochée, la carte
peut indiquer « …et peut-être plus » au lieu d'un nombre exact, puisqu'elle
arrête de vérifier dès qu'elle en a huit.

### Quelles dates comptent <a id="which-dates-count"></a>

Seules les dates exactes comptent. Une date marquée vers, avant, après ou
estimée, un intervalle ou une période, une date sans jour ou sans mois,
ou une date dans un autre calendrier que le grégorien est laissée de
côté. Une date avec un jour et un mois mais sans année est incluse, simplement
sans le nombre d'années.

La carte couvre tout le monde dans l'arbre, vivant ou non. Les événements
privés ne s'affichent que pour les personnes autorisées à voir les
enregistrements privés.

La carte se charge séparément du reste de la page d'accueil et affiche
« Recherche des anniversaires… » jusqu'à l'arrivée de sa liste, pour que
les autres cartes ne l'attendent pas. Sur un très grand arbre, cela peut
prendre plusieurs secondes pour une personne connectée en tant
qu'invité.

## Rechercher dans une liste <a id="searching-one-list"></a>

Chaque liste a aussi son propre champ de recherche.

### Recherche en texte simple <a id="plain-text-search"></a>

Par défaut, le champ fait une recherche rapide en texte simple dans les
champs courants de ce type d'enregistrement.

### Recherche GOQL <a id="goql-search"></a>

Une case à cocher à côté du champ le fait passer en [GOQL](GOQL.fr), un petit
langage de requête pour des questions beaucoup plus précises : toutes les
personnes portant un nom donné nées à un certain endroit avant une
certaine année, par exemple, ou toutes les familles où la mère est morte
avant le père.

### Votre sélection ne bouge pas <a id="your-selection-stays-put"></a>

Saisir une nouvelle recherche, l'effacer, appliquer un filtre ou cliquer
sur un en-tête de colonne pour trier conservent tous l'enregistrement que
vous aviez sélectionné, tant qu'il figure encore dans les résultats. Sinon,
la sélection passe à la première ligne de ce qui est maintenant affiché.

## Filtres <a id="filters"></a>

Un bouton **Filtres** à côté du titre de chaque liste principale
(Personnes, Familles, Événements, Lieux, Dépôts, Sources, Citations,
Médias, Notes ; toutes les listes sauf Étiquettes) ouvre une boîte de
dialogue pour choisir un filtre enregistré ou créer le vôtre.

![Construire un filtre sur la liste des Personnes à partir de deux règles, « Females » et « People with media » : appliqué, il réduit la liste à 34 personnes et l’en-tête nomme le filtre ; une fois retiré, la liste complète revient](images/filters.gif)

### Choisir un filtre enregistré <a id="picking-a-saved-filter"></a>

**Charger un filtre enregistré…** recharge un filtre nommé que vous avez
enregistré auparavant. Sa première entrée, vide, repart de zéro.

Le reste de la boîte de dialogue est caché derrière un interrupteur replié
**▸ Modifier les options**, de sorte que choisir un filtre enregistré et
appuyer sur Appliquer prend deux clics, avec l'éditeur complet à un clic.

### Créer un filtre <a id="building-a-filter"></a>

Ouvrir **Modifier les options** fait apparaître le bouton **Règles
personnalisées** et, sous un petit titre « Constructeur de filtre », un
éditeur de règles.

#### Règles intégrées <a id="built-in-rules"></a>

**+ Ajouter une règle** ouvre une liste de règles courantes, avec
recherche, regroupées par catégorie ; cliquez sur une règle pour
l'ajouter. Quand le filtre est vide, la liste
est déjà ouverte, si bien qu'appliquer une seule règle ne demande aucun
clic de plus. Exemples :

- Femmes / Hommes
- pas de date de naissance enregistrée
- parents manquants
- a des médias
- étiqueté avec un nom que vous saisissez (n'importe quelle étiquette de
  l'arbre)
- né ou décédé entre deux dates que vous saisissez (toute date que Gramps
  comprend, pas seulement une année)

Il y en a des dizaines d'autres, correspondant aux règles de filtres
personnalisés de l'application de bureau. La liste intégrée couvre pour
l'instant Personnes et Familles, comme le propre jeu de règles de
l'application de bureau. Les autres listes ont tout de même la boîte de
dialogue complète, avec vos propres règles et l'enregistrement et le
chargement de filtres, simplement avec une liste intégrée vide au départ.

#### Combiner les règles : ET, OU et PAS <a id="combining-rules-and-or-and-not"></a>

Combinez plusieurs règles avec ET ou OU, et imbriquez un groupe de règles
dans un autre pour mélanger les deux. Inversez n'importe quelle règle ou
tout un groupe avec sa propre case à cocher. Pas besoin de créer un filtre
« pas » séparé, contrairement à l'application de bureau.

En coulisse, la boîte de dialogue construit le même GOQL que le mode GOQL
du champ de recherche, affiché en lecture seule en dessous, dans Modifier
les options.

### Modifier un filtre enregistré <a id="changing-a-saved-filter"></a>

Pour modifier un filtre enregistré, chargez-le et modifiez ses règles dans
Modifier les options. Une note « Modifications non enregistrées »
apparaît alors à côté de la liste déroulante.

Passer à un autre filtre enregistré (ou revenir au vide) pendant que cette
note est affichée demande d'abord confirmation, de sorte qu'une
modification en cours n'est jamais perdue en choisissant autre chose dans
la liste.

### Enregistrer un filtre <a id="saving-a-filter"></a>

- **Enregistrer** (actif dès que vous avez changé quelque chose)
  enregistre vos modifications dans le filtre chargé.
- **Copier…** laisse l'original intact et crée un filtre distinct, nommé
  au départ « nom de ce filtre (copie) ».
- **Enregistrer…** (quand rien n'est chargé) nomme un nouveau filtre pour
  la première fois.

Copier et Enregistrer refusent un nom déjà utilisé par un autre filtre
enregistré de la même liste, directement dans la boîte de dialogue de
nommage, pour qu'un second filtre ne puisse pas masquer le premier.

### Supprimer un filtre <a id="deleting-a-filter"></a>

**Supprimer** retire le filtre enregistré chargé et vide le Constructeur
de filtre. Il se trouve dans la rangée de boutons du bas, à côté
d'Effacer, Enregistrer et Appliquer, et il est désactivé quand rien n'est
chargé (« Nouveau filtre »).

### Fermer sans enregistrer <a id="closing-without-saving"></a>

Il n'y a pas de bouton Annuler. La boîte de dialogue n'écrit rien tant que
vous ne cliquez pas sur Appliquer, Enregistrer ou Copier ; la fermer de
toute autre façon (le × ou un clic à côté) annule donc déjà.

### Règles personnalisées <a id="custom-rules"></a>

Besoin d'une règle absente de la liste intégrée ? **Règles
personnalisées**, dans Modifier les options, ouvre un petit gestionnaire
où vous nommez et enregistrez un extrait GOQL brut. C'est le seul endroit
des Filtres qui accepte du texte de requête brut. Un « i » cerclé à côté
ouvre la même référence de syntaxe GOQL que le champ de recherche.

L'extrait est exécuté sur votre arbre en arrière-plan pendant la saisie,
si bien que **Créer** et **Enregistrer** ne s'activent qu'une fois qu'il
est valide. Une faute de frappe est repérée tout de suite, pas à la
prochaine utilisation de la règle.

Modifiez ou supprimez toute règle que vous avez créée. Chacune apparaît
ensuite comme une règle ordinaire et réutilisable dans **+ Ajouter une
règle**.

#### Règles avec paramètres <a id="rules-with-parameters"></a>

Une règle personnalisée peut avoir ses propres paramètres nommés et typés,
comme les règles intégrées d'étiquette et de date. Ajoutez un ou plusieurs
paramètres (Texte ou Entier) et référencez chacun par `{name}` dans le
GOQL. Une fois enregistrée, la règle affiche un champ à remplir dans
**+ Ajouter une règle**.

### Voir le filtre actif <a id="seeing-the-active-filter"></a>

Quand un filtre est actif, l'en-tête de la liste affiche un résumé en
langage clair à côté du bouton Filtres et de son bouton d'effacement (×),
par exemple « Femmes ET PAS (Veuve OU Divorcée) », pour que vous sachiez ce
qui est appliqué sans ouvrir la boîte de dialogue.

### Agir sur tout ce que trouve un filtre <a id="acting-on-everything-a-filter-finds"></a>

Pour supprimer ou étiqueter tous les enregistrements que trouve un filtre
ou une recherche, appuyez sur Ctrl/Cmd+A dans la liste pour les
sélectionner tous, puis utilisez Supprimer ou Étiquette. Voir
[Sélectionner tout ce qu'affiche une liste](Data-Model-and-Editing.fr#selecting-everything-a-list-shows).

## La personne de référence <a id="the-home-person"></a>

Définissez une personne comme votre propre point de référence dans
l'arbre. La page d'Accueil et certaines extensions de la communauté s'en
servent.

Lorsque vous ouvrez la liste des Personnes pour la première fois dans une
session, la personne de référence est sélectionnée au lieu de la première
ligne, sauf si vous arrivez avec une personne précise déjà choisie.
