<!-- translated-from-sha: 023687ce4570 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Search-and-Filters) · [Deutsch](Search-and-Filters.de) · [Español](Search-and-Filters.es) · [Nederlands](Search-and-Filters.nl) · [简体中文](Search-and-Filters.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Recherche et filtres

Comment trouver des choses dans votre arbre : parcourir les
enregistrements liés, chercher, et créer des filtres sans apprendre de
langage de requête.

## Aller dans le détail sans perdre sa place <a id="drilling-down-without-losing-your-place"></a>

Choisissez une personne (ou une famille, un lieu, un évènement...) dans
une liste, et tout ce qui s'y rapporte apparaît à côté : ses évènements,
sa famille, ses photos, ses notes et ses sources. Cliquez sur l'un d'eux et
ses propres détails s'ouvrent en dessous, tandis que la liste et votre
sélection d'origine restent exactement où elles étaient, aussi loin que
vous alliez.

### Ce que propose le panneau du bas <a id="what-the-lower-pane-offers"></a>

Le panneau du bas montre un enregistrement que vous avez atteint en suivant un lien, donc il n'a pas de bouton **Ajouter**. Pour ajouter un nouvel individu, une famille, un évènement ou autre chose, utilisez le bouton d'ajout du panneau du haut ou le menu **Ajouter**. **Éditer**, **Supprimer** et les autres boutons de l'enregistrement sont toujours là.

### Précédent et Suivant <a id="back-and-forward"></a>

Les deux flèches à côté du nom Gramps Connect en haut de chaque page
reviennent en arrière et avancent parmi les endroits où vous êtes passé :
chaque enregistrement choisi, chaque liste vers laquelle vous êtes passé,
et chaque carte, graphique temporel, diagramme ou page de recherche ouverts.
Elles sont grisées quand il n'y a nulle part où aller.

Elles suivent le même historique que les boutons Précédent et Suivant du
navigateur, donc l'un ou l'autre fonctionne. La différence, c'est que la
flèche Précédent de l'application s'arrête à la première page ouverte
dans Gramps Connect au lieu de vous faire quitter le site. Dans
l'application de bureau, qui n'a pas de barre d'outils de navigateur, ces
flèches sont le moyen de revenir en arrière.

### Les liens nomment leur arbre <a id="links-name-their-tree"></a>

L'adresse de chaque page comprend l'arbre auquel elle appartient, sous la forme `#/t/<tree ID>/` avant le reste de l'adresse. Un lien que vous copiez et envoyez à quelqu'un pointe vers cet arbre, et non vers celui auquel la personne qui le lit se trouve être connectée. Les liens plus anciens sans arbre fonctionnent toujours : ils s'ouvrent dans votre arbre actuel, et l'arbre est ajouté à l'adresse.

Si vous ouvrez un lien fait dans un autre arbre, Gramps Connect ne le suit pas, car ses enregistrements n'existent pas dans l'arbre auquel vous êtes connecté. À la place, un message dit que le lien est pour un autre arbre. Un administrateur du site voit aussi le nom de celui-ci. **Rester ici** ferme le message. **Se connecter à cet arbre** vous déconnecte et garde le lien, pour qu'il s'ouvre une fois que vous vous connectez avec un compte de cet arbre.

## Rechercher dans tout l'arbre <a id="searching-the-whole-tree"></a>

Un seul champ de recherche parcourt tous les types d'enregistrement
(personnes, familles, évènements, lieux, sources) à la fois. Les résultats
sont présentés comme ceux d'un moteur de recherche, classés selon leur
pertinence, avec un extrait de contexte.

### Le champ de recherche en haut <a id="the-search-box-at-the-top"></a>

Un champ **Tout rechercher** se trouve en haut à droite de chaque page. Saisissez ce que vous cherchez et appuyez sur Entrée pour voir ce qui correspond dans tout l'arbre. C'est la même recherche qu'**Afficher > Tout rechercher**, et le champ est masqué sur cette page, qui a le sien.

Dans une fenêtre étroite, le champ n'est pas affiché ; utilisez-y **Afficher > Tout rechercher**.

### Le menu Afficher <a id="the-view-menu"></a>

**Afficher → Tout rechercher** est le premier élément du menu Afficher. En dessous se trouvent les moyens de revenir à des
enregistrements que vous connaissez déjà : **Signets**, **Consultés** et
**Journal des modifications**.

Après un séparateur viennent les vues de l'arbre entier. **Tout cartographier** et **Tout mettre sur la chronologie** montrent tous les
enregistrements, contrairement aux boutons Plan et Graphique temporel d'un
enregistrement, qui ne montrent que celui-là. **Graphiques, individu par défaut** ouvre les diagrammes de l'arbre sur votre
[individu par défaut](#the-home-person), ou vous demande de choisir
quelqu'un si vous n'en avez pas défini.

Un dernier groupe, après un autre séparateur, ouvre les listes propres à
l'application : **Sortie**, **Discussions**, **Récits** et **Blog**, les
mêmes listes que dans la barre latérale.

### Rechercher dans votre langue <a id="searching-in-your-language"></a>

La recherche utilise la langue que vous avez choisie pour l'application.
Les détails sous chaque résultat (dates, types d'évènement) sont écrits
dans cette langue. Avec Gramps Web API 3.25.0 ou ultérieur, vous pouvez
aussi rechercher les types standard par leur nom dans votre langue : avec
l'application en français, « Baptême » trouve les baptêmes.

### Quand l'index de recherche n'est pas encore construit <a id="when-the-search-index-isnt-built-yet"></a>

La recherche dans tout l'arbre a besoin de l'index de recherche du
serveur, construit séparément de l'arbre lui-même. Un serveur doté d'une
file de tâches de fond le construit tout seul. Sans elle, il reste vide
jusqu'à ce que quelqu'un le construise, par exemple après la mise à jour
vers Gramps Web API 3.25.0, qui a remplacé l'ancien index par un nouveau.

Quand l'index est vide, la page de recherche le dit au lieu de simplement
ne rien trouver. Les propriétaires de l'arbre et les administrateurs ont
un bouton **Construire l'index de recherche** juste là ; une fois terminé,
la recherche que vous avez tapée est relancée. Les autres sont invités à
demander au propriétaire de l'arbre, qui peut aussi le construire depuis
**Outils → Reconstruire l'index de recherche**. Pendant que le serveur
construit l'index tout seul, la page le dit aussi et vous demande de
réessayer dans quelques minutes.

### Quand la plupart des enregistrements manquent dans l'index <a id="when-the-search-index-is-missing-most-records"></a>

Un index peut aussi n'être rempli qu'en partie. Chaque enregistrement que vous enregistrez dans Gramps Connect est ajouté à l'index, même quand celui-ci n'a jamais été construit. Un arbre dont l'index n'est pas construit peut donc quand même contenir quelques enregistrements, comme un dossier enregistré sur le tableau des preuves. Les recherches trouvent alors ces quelques enregistrements et manquent tout le reste.

Quand l'index contient moins de la moitié des enregistrements de l'arbre, la page de recherche affiche un avis qui le dit. Les propriétaires et administrateurs de l'arbre y ont directement un bouton **Reconstruire l'index de recherche** ; les autres sont invités à demander au propriétaire de l'arbre. Le champ **Ajouter au tableau** du tableau des preuves et **Afficher > Journal des modifications** montrent le même avis.

### Enregistrements modifiés récemment <a id="recently-changed-records"></a>

**Afficher → Journal des modifications** liste tous les enregistrements
de l'arbre, le plus récemment modifié en premier, quel que soit l'auteur
de la modification, regroupés sous Aujourd'hui, Hier, 7 derniers jours,
30 derniers jours et Plus ancien. Chacun ressemble à un résultat de
recherche, avec une vignette et une ligne de détail, et un clic l'ouvre.
Les onglets en haut limitent la liste à un type d'enregistrement, par
exemple seulement les personnes ou seulement les lieux.

Trois colonnes à droite de chaque enregistrement en disent plus sur sa
dernière modification :

- **Quand :** la date et l'heure, et il y a combien de temps.
- **Qui :** la personne qui l'a faite.
- **Quoi :** si l'enregistrement a été ajouté ou mis à jour, quels champs
  ont changé, et combien de modifications il a eues en tout.

Les colonnes Qui et Quoi viennent de l'historique des modifications de
l'enregistrement, le même que montre son bouton **Historique**. Un
enregistrement modifié pour la dernière fois avant que le serveur ne
tienne un historique, ou seulement depuis Gramps sur ordinateur, affiche
« Non enregistré » à cet endroit. Dans une fenêtre étroite, les colonnes
passent sous chaque enregistrement.

La page en montre vingt à la fois ; **Charger plus** en bas apporte les
vingt suivants. Les discussions, récits et messages de chat sont laissés
de côté, puisqu'ils ont leurs propres pages. C'est la version complète de
la carte **Journal des modifications** de la page d'accueil, dont le lien
**Voir toutes les modifications** l'ouvre.

Elle lit le même index de recherche que la recherche dans tout l'arbre,
donc elle affiche le même avis et le même bouton **Construire l'index de
recherche** quand l'index n'a pas été construit.

### Enregistrements que vous avez consultés <a id="records-youve-visited"></a>

**Afficher → Consultés** liste les enregistrements que vous avez ouverts,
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

La liste est conservée dans votre navigateur, pas sur le serveur : elle
n'appartient qu'à vous et seulement sur cet ordinateur. L'application de
bureau et un navigateur web gardent chacun la leur. Elle contient vos 200
derniers enregistrements, avec une liste séparée pour chaque arbre et
chaque personne connectée. Les enregistrements supprimés depuis votre
visite disparaissent de la liste. **Effacer l'historique** en haut la
vide.

La carte **Consultés récemment** de la page d'accueil montre vos huit
derniers, avec **Voir tous les consultés** pour ouvrir cette page.

La liste ci-dessus est l'onglet **Enregistrements**. L'onglet **Activité**, à côté en haut de la page, montre plutôt vos recherches étape par étape.

### Votre activité de recherche <a id="your-research-activity"></a>

**Afficher > Consultés > Activité** liste chaque étape de vos recherches dans l'ordre où vous l'avez faite, la plus récente d'abord. Cela comprend les enregistrements que vous ouvrez, les listes, cartes, graphiques temporels et diagrammes que vous regardez, les recherches dans une liste ou dans Tout rechercher, les filtres que vous appliquez, les sites que vous ouvrez depuis Recherche externe, la fenêtre Relation, les rapports, les Gramplets et vos propres modifications. Contrairement à l'onglet Enregistrements, un enregistrement ouvert trois fois apparaît trois fois.

Les étapes sont groupées en séances. Une pause d'une demi-heure ou plus en commence une nouvelle. Le titre de chaque séance montre son jour, son heure de début et de fin, sa durée et son nombre d'étapes. Chaque étape montre l'heure où vous l'avez faite et, à droite, le temps que vous y avez passé à peu près : le temps jusqu'à l'étape suivante. Le temps où l'onglet de l'application était en arrière-plan n'est pas compté.

Cliquez sur une étape pour y revenir. Un enregistrement ou un diagramme se rouvre, une recherche se relance avec les mêmes mots, un filtre est appliqué de nouveau, et un site externe se rouvre avec la même recherche. Les rapports et les Gramplets sont listés mais ne peuvent pas être relancés d'ici. Un enregistrement supprimé depuis apparaît avec « (supprimé) ».

Plusieurs enregistrements du même genre ouverts à la suite se replient en une seule ligne, comme l'ouverture de 5 individus, de même que plusieurs modifications d'un même enregistrement, avec leur nombre. Cliquez sur la ligne pour voir chaque étape.

Vos étapes ne sont gardées que dans ce navigateur, comme l'onglet Enregistrements, avec une liste séparée par arbre et par personne connectée. Il garde vos 3000 dernières étapes. Vos modifications sont différentes : elles viennent de l'historique des changements de l'arbre lui-même, donc celles faites sur un autre ordinateur apparaissent ici aussi. Quelqu'un qui a le rôle Invité ne voit aucune modification. **Effacer l'activité** vide la liste des étapes mais laisse vos modifications dans l'historique de l'arbre.

La carte **Activité récente** de la page Accueil montre vos huit dernières étapes, chacune avec le temps écoulé depuis. Elle omet les enregistrements que vous avez ouverts, puisque la carte **Consultés récemment** les montre déjà. Cliquez sur l'une d'elles pour y revenir, comme sur cette page. **Voir toute l'activité** ouvre l'onglet Activité.

### Signets <a id="bookmarks"></a>

L'étoile à côté du nom d'un enregistrement dans ses détails le marque
comme signet ; cliquez à nouveau pour retirer le signet. **Afficher →
Signets** les liste tous, avec une section par type d'enregistrement
(personnes, familles, lieux, etc.) dans l'ordre où ils ont été ajoutés, et
la date de dernière modification de chaque enregistrement. Les onglets en
haut n'en montrent qu'un type.

Ce sont les signets de Gramps lui-même, conservés dans l'arbre, donc tous
ceux qui travaillent sur l'arbre voient la même liste, et Gramps sur ordinateur
aussi s'il ouvre la même base de données. En ajouter ou en retirer
nécessite la permission de modifier l'arbre. Les autres ne voient
l'étoile que sur les enregistrements déjà en signet, et ne peuvent pas la
changer. Les étiquettes ne peuvent pas être mises en signet, puisque
Gramps n'a pas de signets pour elles.

La page recharge la liste chaque fois que vous l'ouvrez, pour prendre en
compte les signets ajoutés entre-temps par d'autres. Un signet dont
l'enregistrement a été supprimé n'est pas affiché, mais reste dans la
liste partagée ; la ligne en bas de la page en donne le nombre.

La carte **Signets** de la page d'accueil montre les huit premiers, avec
**Voir tous les signets** pour ouvrir cette page.

### Anniversaires <a id="anniversaries"></a>

La carte **Anniversaires** de la page d'accueil montre les naissances,
mariages et décès dont le jour et le mois tombent dans les 7 prochains
jours, les plus proches d'abord, avec la période couverte (« 4 – 10
nov. ») dans le coin de la carte. Chaque ligne montre l'évènement et à
qui il appartient, la date d'origine, le nombre d'années qu'il marque, et
dans combien de temps : « aujourd'hui », « demain », « dans 5 jours ».
Cliquez sur une ligne pour ouvrir cette personne, ou le couple pour un
mariage.

### Anniversaires précédents et suivants <a id="earlier-and-later-anniversaries"></a>

Les flèches **‹** et **›** font reculer ou avancer la carte d'une semaine
à la fois. **‹** depuis le début montre la semaine que vous venez de
manquer, avec « hier » ou « il y a 5 jours » et les années que chacun
marquait alors. Les flèches vont jusqu'à un an dans chaque sens.

Les périodes déjà vues reviennent tout de suite. Une nouvelle montre la
liste actuelle estompée, avec une petite roue de chargement près des
flèches, jusqu'à son arrivée.

### Vivants seulement <a id="only-living"></a>

Cochez **Vivants seulement** sous le titre de la carte pour laisser de
côté toute personne décédée. Les décès disparaissent, une naissance ne
s'affiche que si la personne est vivante, et un mariage que si les deux
conjoints le sont. Un évènement rattaché à personne est aussi laissé de
côté.

Une personne compte comme décédée quand un décès est enregistré pour elle
(une inhumation ou une crémation compte aussi), ou quand elle est née il
y a plus longtemps que l'**Âge limite des vivants** de l'arbre, 110 ans
sauf modification dans les
[Préférences](Administration-and-Settings.fr#living-age-limit). Un baptême
tient lieu de naissance manquante. Une personne sans décès ni année de
naissance enregistrés compte comme vivante.

La même limite s'applique à l'évènement lui-même : un mariage plus ancien
que l'âge limite des vivants est laissé de côté même si ni la naissance
ni le décès des conjoints ne sont enregistrés, puisqu'ils ne peuvent pas
être tous deux encore en vie.

La case est mémorisée dans ce navigateur. Quand elle est cochée, la carte
peut indiquer « …et peut-être plus » au lieu d'un nombre exact, puisqu'elle
arrête de vérifier dès qu'elle en a huit.

### Quelles dates comptent <a id="which-dates-count"></a>

Seules les dates exactes comptent. Une date marquée vers, avant, après ou
estimée, un intervalle ou une période, une date sans jour ou sans mois,
ou une date dans un autre calendrier que le grégorien est laissée de
côté. Une date avec un jour et un mois mais sans année est incluse, simplement
sans le nombre d'années.

La carte couvre tout le monde dans l'arbre, vivant ou non. Les évènements
privés ne s'affichent que pour les personnes autorisées à voir les
enregistrements privés.

La carte se charge séparément du reste de la page d'accueil et affiche
« Recherche des anniversaires… » jusqu'à l'arrivée de sa liste, pour que
les autres cartes ne l'attendent pas. Sur un très grand arbre, cela peut
prendre plusieurs secondes pour une personne connectée en tant
qu'invité.

## Rechercher dans une liste <a id="searching-one-list"></a>

Chaque liste a aussi son propre champ de recherche.

### Recherche en texte simple <a id="plain-text-search"></a>

Par défaut, le champ fait une recherche rapide en texte simple dans les
champs courants de ce type d'enregistrement.

Dans la liste des individus, un mot correspond aussi au groupe d'un nom de famille, donc chercher « Smith » trouve un Smyth groupé sous Smith. Voir [Groupes de noms de famille](Administration-and-Settings.fr#surname-groups).

Dans la liste des évènements, un mot correspond au lieu de l'évènement par son titre ou par son propre nom. Les arbres qui utilisent le format automatique des lieux de Gramps laissent les titres de lieux vides, donc c'est le nom qui les trouve, comme dans la recherche de la liste des lieux. Seul le nom propre du lieu est comparé : chercher un état ne trouve pas les évènements des villes de cet état.

### Chercher par type <a id="searching-by-type"></a>

Dans les listes dont les enregistrements ont un type, le champ compare aussi ce type par son nom : Évènements (Recensement, Naissance), Lieux (Ville, Comté), Familles (Mariés, Union civile), Dépôts (Bibliothèque, Archives), Notes (Recherche, Transcription) et Médias (Image, Document, Gramplet, fichier de carte). Saisir « recensement » dans la liste des évènements trouve tous les recensements, ainsi que tout évènement dont la description ou le lieu contient ce mot.

Le type doit être nommé en mots entiers, en anglais ou dans la langue qu'affiche l'application : « mariage » trouve Mariage et les autres types qui contiennent ce mot, et « service » trouve le service militaire, mais « mar » ne correspond à aucun type. Ainsi, chercher un nom comme Margaret n'amène pas aussi toutes les familles dont le type commence par ces lettres.

Un type à vous (saisi dans Gramps au lieu d'être choisi dans sa liste, comme « Tax list ») est trouvé quand vous saisissez son nom entier, quelles que soient les majuscules.

Dans la liste des médias, les types sont ceux que montre sa colonne Type, donc « image » trouve les images et « gramplet » trouve les Gramplets.

### Recherche GOQL <a id="goql-search"></a>

Une case à cocher à côté du champ le fait passer en [GOQL](GOQL.fr), un petit
langage de requête pour des questions beaucoup plus précises : toutes les
personnes portant un nom donné nées à un certain endroit avant une
certaine année, par exemple, ou toutes les familles où la mère est morte
avant le père.

### Utiliser le nom d'une colonne dans GOQL <a id="using-a-columns-name-in-goql"></a>

Au lieu d'écrire le GOQL d'une colonne, vous pouvez nommer la colonne entre accents graves. Dans Familles, `` "Fred" in `Father` `` trouve toutes les familles où le nom du père contient « Fred ». Dans Individus, avec une colonne intitulée « Grandchildren », `` `Grandchildren` > 5 `` trouve les individus qui en ont plus de cinq. Les noms ne tiennent pas compte des majuscules.

N'importe quelle colonne de la liste convient : celles qui sont intégrées (`Father`, `Birth`, `Gramps ID`), les colonnes partagées de l'arbre même si votre liste ne les montre pas, et celles gardées dans ce navigateur. Juste avant que la recherche ne se lance, chaque nom est remplacé par le GOQL de cette colonne, donc une recherche utilise toujours la colonne telle qu'elle est maintenant. Quand la colonne est un simple chemin, vous pouvez continuer à lire à partir d'elle : `` `Birth`.sortval `` équivaut à `birth.date.sortval`.

Un nom qui ne correspond à aucune colonne arrête la recherche et dit lequel. La complétion par Tab propose les noms de colonnes de la liste partout où un champ pourrait aller, et après un accent grave elle ne propose que des noms de colonnes.

### L'individu par défaut, la famille par défaut et les signets dans GOQL <a id="the-home-person-home-family-and-bookmarks-in-goql"></a>

Une recherche peut nommer l'individu par défaut, la [famille par défaut](#the-home-family) et vos signets au lieu d'énumérer des handles : `handle == Env.HOME_PERSON` trouve l'individu par défaut, dans Familles `handle == Env.HOME_FAMILY` trouve la famille par défaut, et `handle in Env.BOOKMARKED_PEOPLE` trouve les individus que vous avez mis en signet. Il y a un nom pour chaque genre de signet : `Env.BOOKMARKED_FAMILIES`, `Env.BOOKMARKED_EVENTS`, `Env.BOOKMARKED_PLACES`, `Env.BOOKMARKED_SOURCES`, `Env.BOOKMARKED_CITATIONS`, `Env.BOOKMARKED_REPOSITORIES`, `Env.BOOKMARKED_MEDIA` et `Env.BOOKMARKED_NOTES`.

Ils sont remplis chaque fois que la recherche se lance, donc un filtre enregistré ou une colonne de liste qui les utilise suit vos signets quand ils changent. Ils fonctionnent aussi dans les fonctions de parenté : `handle in ancestors(handle=Env.BOOKMARKED_PEOPLE)` trouve les ascendants de tous ceux que vous avez mis en signet. Sans individu par défaut, une recherche qui utilise `Env.HOME_PERSON` s'arrête et le dit, et de même pour `Env.HOME_FAMILY` sans famille par défaut.

La complétion par Tab propose ces noms après `Env.`, et propose `Env` après `handle in` et partout où une valeur devrait être un enregistrement.

### Complétion par Tab dans la recherche GOQL <a id="tab-completion-in-goql-search"></a>

En mode GOQL, l'indication du champ vide se termine par « <Tab> complète » en guise de rappel. Appuyez sur Tab pour finir le mot que vous saisissez. Si un seul mot convient, il est complété. Si plusieurs conviennent, le champ complète la partie commune et les liste. Continuez à saisir pour réduire la liste, déplacez-vous avec les flèches, et appuyez sur Tab ou Entrée pour en choisir un. Échap ferme la liste.

Les suggestions conviennent à l'endroit de l'expression où vous êtes. Au début, ou après `and`, `or`, `not` ou `(`, vous obtenez des champs et des fonctions. Après un champ, ce qui peut le suivre : `==`, `<`, `in`, `and` et ainsi de suite. Après `==` ou une autre comparaison, des valeurs : des champs, `None`, `True`, `Date(...)` et des valeurs nommées comme `Person.MALE`. Un `<` à moitié saisi propose `<` et `<=`.

Dans une fonction, vous n'obtenez que ce que cet argument peut être. `Date(` ne propose que `"`, puisqu'une date s'écrit toujours entre guillemets. `like(` et `regex(` proposent des champs, puis `"` pour le motif après la virgule. `len(` propose `[` pour commencer une compréhension de liste, ainsi que les listes que possède un enregistrement. Après `for e in`, vous obtenez ce qui peut se parcourir élément par élément, comme `events`, `children` ou `alternate_names`. Après `gender in`, vous obtenez `[` pour commencer une liste de valeurs. Après un champ de liste suivi de `[`, comme `address_list[`, vous obtenez `0` pour le premier élément ; ce qui n'est pas une liste n'y propose rien.

Si le mot que vous avez saisi est déjà complet mais que quelque chose le suit toujours, Tab l'ajoute pour vous et liste ce qui peut venir ensuite :

- un `.` après un enregistrement, un objet ou un groupe de valeurs nommées :
  `primary_name.date` + Tab devient `primary_name.date.`, avec les champs de
  la date listés.
- un `[` après une liste : `address_list` + Tab devient `address_list[`.
- un `(` après une fonction : `any` + Tab devient `any(`.
- une espace après `and`, `or`, `not`, `in`, `is` ou une comparaison comme
  `==`.

`Date` après `==` peut être `Date(` (une date que vous écrivez) ou `Date.` (une valeur nommée comme `Date.MOD_ABOUT`), donc les deux sont listés.

### Des valeurs adaptées au champ <a id="values-that-fit-the-field"></a>

Certains champs stockent un code plutôt que du texte : le sexe d'un individu, le niveau de confiance d'une citation, le modificateur ou la qualité d'une date. Après `==` (ou dans `in [...]`) sur l'un d'eux, Tab ne propose que le groupe de valeurs nommées correspondant. `gender == ` + Tab devient `gender == Person.` et liste les sexes (`MALE`, `FEMALE`, ...). `birth.date.modifier == ` + Tab devient `Date.` avec seulement les modificateurs listés (`MOD_ABOUT`, `MOD_BEFORE`, ...), pas les autres valeurs nommées de la date.

Les champs de texte et les champs oui/non fonctionnent de même. Après `surname == ` (ou tout autre champ de texte), Tab ajoute le `"` ouvrant, puisqu'un texte est presque toujours comparé à quelque chose entre guillemets. Saisissez d'abord une lettre si vous voulez plutôt comparer avec un autre champ (`father.surname == mother.su`). Après `private == `, Tab propose `True` et `False`.

Un type peut aussi se comparer à son nom (voir [Comparer un type à son nom](GOQL.fr#comparing-a-type-with-its-name)). Après `type == ` ou `type in [`, Tab propose le `"` ouvrant, et entre les guillemets il liste les noms de ce type, en comparant ce que vous avez saisi quelles que soient les majuscules : `type == "cen` + Tab devient `type == "Census"`. Le guillemet fermant est ajouté s'il n'y est pas déjà. Cela marche pour tous les champs qui contiennent un type : `birth.type`, `primary_name.type`, ou `c.frel` dans `any(... for c in child_ref_list)`.

Dans `any(...)`, le type de la variable n'est connu qu'une fois la partie `for e in events` saisie.

La complétion sait ce qui vient après un point. Après `birth.`, elle propose les champs de l'évènement, après `primary_name.surname_list[0].` ceux d'un nom de famille, et après `Person.` ou `EventType.` les valeurs nommées (`MALE`, `BIRTH`, ...). Dans `any(e.date.sortval > 0 for e in events)`, `e.` propose les champs d'un évènement une fois la partie `for e in events` saisie. Chaque suggestion dit ce qu'elle est : le type d'un champ, où mène une relation (`→ Event`), ou ce que contient une liste (`[Event]`).

À part les noms d'un type, rien n'est suggéré à l'intérieur d'un texte entre guillemets. En mode GOQL, Tab reste toujours dans le champ, même quand il n'y a rien à compléter ; utilisez Maj+Tab pour en sortir. La recherche en texte simple n'utilise pas la complétion, donc Tab y fonctionne normalement.

### Compléter ancestors() et descendants() <a id="completing-ancestors-and-descendants"></a>

`ancestors(...)` et `descendants(...)` trouvent toute la lignée d'un individu dans une recherche : `handle in ancestors(gramps_id='I0001')` dans la liste des individus montre tous ceux au-dessus de lui, et dans la liste des familles `father in descendants(gramps_id='I0001')` montre les familles dont un descendant est le père. La complétion par Tab les connaît. Après `in`, Tab les propose à côté de `[` partout où le mot avant `in` désigne un individu : `handle` dans la liste des individus, ou `father`, `mother` ou `parent_families[0].father`.

Entre les parenthèses, Tab propose d'abord les deux façons de nommer l'individu de départ, `gramps_id=` et `handle=`, puis les réglages que vous n'avez pas encore donnés : `generations=` (jusqu'où aller ; toutes les générations s'il est omis), `min_generations=` (la génération la plus proche à garder, donc `min_generations=2` commence aux grands-parents) et `blood_only=` (ne suivre que les liens de naissance, pas l'adoption, les beaux-parents ni l'accueil). `descendants(...)` accepte aussi `with_spouses=`, qui ajoute les conjoints et partenaires de tous ceux trouvés. Après `blood_only=` ou `with_spouses=`, Tab propose `True` et `False`.

Deux autres fonctions font un seul pas : `spouses_of(...)`, tous ceux qui forment une famille avec l'individu, et `siblings_of(...)`, les autres enfants des familles de l'individu. `siblings_of(..., half=True)` ajoute les enfants qui n'ont qu'un parent en commun ; après `half=`, Tab propose aussi `True` et `False`. Leurs noms se terminent par `_of` parce que `siblings` tout seul est déjà la liste des frères et sœurs de chaque individu, comme dans `len(siblings) > 3`.

Les quatre peuvent partir de plusieurs individus à la fois. Mettez leurs ID entre crochets : `handle in descendants(gramps_id=['I0001', 'I0002'])` montre tous ceux qui descendent de l'un ou de l'autre. Après `gramps_id=`, Tab propose `[` ainsi que `'`. Une recherche peut partir de 1000 individus au plus. C'est plus rapide que de joindre une recherche par individu avec `or`, car la famille qu'ils ont en commun n'est cherchée qu'une fois.

Un lien comme `father` ou `birth` peut aussi s'utiliser seul, comme handle de cet enregistrement, donc `father` + Tab liste à la fois `father` et `father.`.

### Compléter enclosed_by() et encloses() <a id="completing-enclosed_by-and-encloses"></a>

`enclosed_by(...)` et `encloses(...)` font de même pour les lieux. `enclosed_by(gramps_id='P0042')` est tous les lieux contenus dans P0042, à toute profondeur (les villes d'un comté, et les villages de ces villes), et `encloses(...)` est tous les lieux qui en contiennent un (son comté, son état et son pays). Dans la liste des évènements, `place in enclosed_by(gramps_id='P0042')` trouve tous les évènements qui se sont passés n'importe où dans ce comté, et dans la liste des individus `birth.place in enclosed_by(gramps_id='P0042')` trouve tous ceux qui y sont nés.

Après `in`, Tab les propose à côté de `[` partout où le mot avant `in` désigne un lieu : `handle` dans la liste des lieux, `place` dans la liste des évènements, ou `birth.place` dans la liste des individus. Entre les parenthèses, Tab propose `gramps_id=` et `handle=` ; il n'y a pas d'autres réglages.

Un lieu a aussi un champ `enclosed_by` : le seul lieu directement au-dessus de lui, comme dans `enclosed_by.title == 'Cook County'`. Saisi seul, Tab complète toujours ce champ. Avec les parenthèses, c'est la recherche de tous les lieux contenus. Si vous omettez les parenthèses après `in` (`handle in enclosed_by`), la recherche vous dit de les ajouter.

### Complétion des boucles dans les boucles <a id="completion-for-loops-inside-loops"></a>

Après `for x in`, Tab suit aussi un chemin jusqu'à une liste, pas seulement les listes propres à un enregistrement. Dans la liste des familles, `for s in father.` propose ce qui mène du père à une liste, et `father.primary_name.` propose ensuite `surname_list`. `[` est proposé aussi, puisqu'une boucle peut parcourir une compréhension de liste : `any(s.given_name == "Ann" for s in [c for c in children if ...])`.

Quand une boucle en suit une autre, la seconde parcourt quelque chose qui appartient à la première. Dans `any(... for f in parent_families for c in f.`, Tab ne propose que les listes de `f`, comme `children`, et ensuite `c.` propose les champs d'un individu.

Tab ne suggère que la variable de boucle utilisable à cet endroit. Dans la partie avant `for`, c'est la variable de la dernière boucle. Dans un `if`, c'est celle du `for` juste avant. En dehors de toute boucle, aucune variable de boucle n'est suggérée.

`backlinks[` propose `"`, et entre les guillemets il liste les genres d'enregistrement : `backlinks["Pe` + Tab devient `backlinks["Person"]`.

### Complétion pour les personnes d'un évènement et la famille d'un enfant <a id="completion-for-an-events-people-and-a-childs-family"></a>

Dans la liste des évènements, `event_refs` est l'ensemble des individus et familles auxquels un évènement appartient, chacun avec un rôle. Après `for r in event_refs`, `r.` propose le rôle et les autres champs du lien, plus `referrer`, l'individu ou la famille elle-même. Après `r.referrer.`, Tab liste ce que possède un individu ou une famille (`primary_name`, `birth`, `father`, `children[`, ...), et le point suivant suit celui des deux auquel le nom appartient : `r.referrer.primary_name.` propose les champs d'un nom.

Les valeurs conviennent ici aussi. `r.role == "` liste les rôles (`Primary`, `Witness`, `Family`, ...), et `r.referrer.gender == ` propose `Person.`. Dans la liste des individus, `child_refs` fonctionne de même, et son `c.referrer.` est la famille dont l'individu est un enfant.

Une boucle sur un seul type d'entrée se complète aussi : après `for a in attribute_list['Occupation']`, `a.` propose les champs d'un attribut, et `for r in event_refs['Primary']` propose la même chose que `event_refs`.

`backlinks['Person']` est l'ensemble des individus qui pointent vers un enregistrement (une note, une source, un évènement...), et tout autre genre d'enregistrement fonctionne de même entre les crochets. Après `for p in backlinks['Person']`, `p.` propose les champs d'un individu, de même que `backlinks['Person'].`, qui lit l'un d'eux.

## Les colonnes d'une liste <a id="a-lists-columns"></a>

La roue dentée tout à droite de la rangée du titre d'une liste ouvre sa boîte de dialogue Colonnes. Les colonnes que montre une liste, leur ordre et celles qui sont masquées sont enregistrés dans ce navigateur, séparément pour chaque arbre et chaque liste, donc les listes des autres restent comme elles étaient. Les colonnes que vous ajoutez sont partagées avec l'arbre (voir [Les colonnes partagées avec l'arbre](#columns-shared-with-the-tree)).

### Réordonner et masquer des colonnes <a id="reordering-and-hiding-columns"></a>

La boîte de dialogue liste toutes les colonnes de la liste, intégrées ou à vous, dans l'ordre où la liste les montre. Chaque ligne montre le nom de la colonne et comment un clic sur son en-tête trie la liste (« Trie par Naissance, puis Nom »).

Faites glisser la poignée d'une colonne pour la déplacer, et décochez-la pour la masquer. Au moins une colonne doit rester visible. Masquer la colonne selon laquelle la liste est triée conserve cet ordre ; vous ne pouvez simplement plus cliquer sur son en-tête avant de l'afficher à nouveau.

Réordonner et masquer prennent effet dès que vous enregistrez, sans rien recharger.

### Les détails d'une colonne <a id="a-columns-details"></a>

Cliquez sur la ligne d'une colonne pour ouvrir ses détails en dessous ; cliquez encore pour les fermer. Plusieurs peuvent être ouverts à la fois.

Les détails montrent le **Titre** de la colonne, sa **Valeur** (le [GOQL](GOQL.fr) qu'elle lit) et son **Puis trier par** (voir [Trier selon deux choses à la fois](#sorting-by-two-things-at-once)). En dessous se trouvent **Dupliquer comme nouvelle colonne** et, pour vos propres colonnes, un bouton pour retirer la colonne de la liste.

Le titre et la valeur d'une colonne intégrée ne peuvent pas être changés. Pour en obtenir une qui lit quelque chose d'un peu différent, utilisez **Dupliquer comme nouvelle colonne** : la copie apparaît juste en dessous avec la même valeur, prête à modifier, et l'originale est masquée. Son « Puis trier par » se change directement.

Si l'enregistrement trouve un problème dans une colonne, comme une faute de frappe dans sa valeur, sa ligne dit « À corriger » et ses détails s'ouvrent sur l'erreur.

### Les colonnes masquées au départ <a id="columns-that-start-hidden"></a>

**ID Gramps** et **Dernier changement** sont masqués au départ dans les listes d'individus, de familles, d'évènements, de lieux, de sources, de citations, de dépôts, de médias, de notes et d'étiquettes. Cela laisse plus de place aux noms, aux dates et aux lieux. L'ID Gramps d'un enregistrement reste affiché dans le panneau de droite quand vous le sélectionnez.

Pour afficher l'une ou l'autre, cochez-la dans la boîte de dialogue Colonnes. **Rétablir les valeurs par défaut** les masque de nouveau. Les listes où la date est l'essentiel, comme Articles, Discussions, Récits, Dossiers et Sortie, montrent toujours **Dernier changement**.

### Ajouter une colonne à vous <a id="adding-a-column-of-your-own"></a>

**Ajouter une colonne** ajoute une ligne à la fin avec ses détails ouverts : un **Titre**, une **Valeur** (une expression [GOQL](GOQL.fr)) et un **Puis trier par** (voir [Trier selon deux choses à la fois](#sorting-by-two-things-at-once)). La valeur peut être tout ce que cette liste sait montrer pour un enregistrement, comme `birth.place.title`, `primary_name.nick` ou `len(citations)` (combien de citations sont sur l'individu lui-même). Tab complète les noms de champs, comme dans le champ de recherche. Sans titre, l'en-tête de la colonne est l'expression elle-même. Une ligne laissée sans valeur est abandonnée quand vous enregistrez.

Comme le nom d'une colonne peut s'utiliser dans GOQL (voir [Utiliser le nom d'une colonne dans GOQL](#using-a-columns-name-in-goql)), deux colonnes d'une liste ne peuvent pas avoir le même nom, et un titre ou une expression ne peut pas contenir d'accent grave (`` ` ``). L'enregistrement dit quel nom est déjà pris.

L'enregistrement vérifie d'abord auprès du serveur chaque expression nouvelle ou changée, donc une faute de frappe montre son erreur dans les détails de cette colonne au lieu de casser la liste. La liste se recharge ensuite depuis le serveur pour récupérer la nouvelle colonne ; sur un grand arbre, cela prend autant de temps que le premier chargement de la liste.

Une colonne montre une valeur par ligne : du texte, un nombre ou un oui/non. Les dates (`birth.date`) et les noms (`primary_name`) s'affichent dans le format de l'arbre, et les types, comme celui d'un évènement, montrent leur nom. Un chemin qui se termine par `.change` (`birth.place.change`) s'affiche comme la colonne Dernier changement : depuis combien de temps, avec l'heure exacte au survol.

Une expression qui atteint un enregistrement entier (`birth`), une liste (`tag_list`) ou un autre groupe de valeurs (`address_list[0]`) n'est pas acceptée, puisqu'elle ne pourrait s'afficher que comme des données brutes. La boîte de dialogue dit pourquoi et suggère plutôt une valeur unique : l'un de ses champs, un élément d'une liste (`tag_list[0]`), ou un nombre (`len(tag_list)`).

### Les colonnes partagées avec l'arbre <a id="columns-shared-with-the-tree"></a>

Une colonne que vous ajoutez est enregistrée dans l'arbre, pour tous ceux qui l'utilisent, si vous pouvez modifier l'arbre. Les autres ne la voient pas tout de suite dans leurs listes : elle apparaît sous « Ajouter une colonne » dans leur boîte de dialogue Colonnes, sous « Nouvelle colonne… », et ils la choisissent s'ils la veulent. Votre propre liste garde exactement les colonnes que vous avez choisies.

Changer la valeur, le titre ou le « Puis trier par » d'une colonne partagée la change pour tous ceux qui l'affichent ; ses détails le disent dès que vous la modifiez. Leurs listes reprennent le changement d'elles-mêmes, quelques secondes plus tard. Pour ne la changer que pour vous, dupliquez-la plutôt et modifiez la copie. **Retirer de cette liste (il reste dans l'arbre)** ne la retire que de votre liste ; elle reste dans l'arbre pour les autres.

Chaque colonne partagée est un média étiqueté « List Column », donc elle apparaît dans la liste des médias, avec colonne de liste comme type. L'y supprimer la retire de l'arbre et des listes de tout le monde, et comme tout autre changement, cela peut s'annuler depuis l'Historique.

Si vous ne pouvez pas modifier l'arbre, les colonnes que vous ajoutez ne sont gardées que dans ce navigateur, comme le dit le haut de la boîte de dialogue, et celles de l'arbre sont affichées mais ne peuvent pas être changées (dupliquez-en une pour avoir votre propre copie). Les colonnes créées dans un navigateur avant que les colonnes ne soient partagées sont ajoutées à l'arbre la prochaine fois que quelqu'un qui peut le modifier enregistre la boîte de dialogue Colonnes de cette liste dans ce navigateur.

### Des colonnes tirées d'enregistrements liés <a id="columns-from-linked-records"></a>

Une colonne peut montrer une valeur d'un autre enregistrement en suivant un lien : `birth.place.title` depuis la naissance d'un individu, `father.primary_name` depuis le père d'une famille. Une entrée d'une liste de liens fonctionne de même quand vous donnez sa position : `parent_families[0]` est les parents principaux d'un individu (la première famille parentale de Gramps), donc `parent_families[0].father.primary_name` et `parent_families[0].mother.primary_name` ajoutent son père et sa mère à la liste des individus. `families[0].children[0].primary_name` est le premier enfant de sa première famille, et `citations[0].source.title` est la source de la première citation d'un enregistrement. Tab propose ces listes après un `.`, et `0` après leur `[`.

Pour choisir une entrée d'après ce qu'elle contient plutôt que d'après sa position, écrivez une compréhension de liste et prenez-en une entrée : `[a.value for a in attribute_list if a.type == "Occupation"][0]` montre le premier attribut Profession d'un individu, et `[f for f in parent_families if f.father.surname == "Smith"][0].mother.primary_name` la mère de sa première famille parentale dont le père est un Smith. Quand rien ne correspond, la cellule est vide. Tab propose les champs de l'entrée après `][0].`.

Une colonne peut aussi calculer : `death.date.dateval[2] - birth.date.dateval[2]` montre l'âge au décès de chaque individu d'après les années, et `(death.date.sortval - birth.date.sortval) // 365` les années entières entre les dates exactes. Elle est vide pour ceux qui n'ont pas de naissance et de décès datés et, comme toute colonne de nombres, elle peut être triée. Voir [Arithmétique](GOQL.fr#arithmetic).

Un décompte peut avoir une condition, écrite comme une compréhension. Dans la liste des familles, `len([c for c in child_ref_list if c.frel == "Birth" and c.mrel == "Birth"])` compte les enfants qui sont nés des deux parents, sans les enfants adoptés ni ceux d'un conjoint.

### Compter les valeurs différentes <a id="counting-different-values"></a>

`distinct(...)` compte chaque valeur différente une seule fois. Dans la liste des individus, `len(distinct([f.father for f in parent_families]))` est le nombre de pères différents qu'a un individu dans toutes ses familles parentales. Un homme enregistré comme père dans deux d'entre elles compte une fois, et une famille sans père enregistré ne compte pas du tout. Retirez un, `len(distinct([f.father for f in parent_families])) - 1`, pour les « autres pères » au-delà du premier ; cela montre -1 pour quelqu'un sans père enregistré.

Cela vaut pour n'importe quel champ : `len(distinct([e.place for e in events]))` est le nombre de lieux différents où se sont passés les évènements d'un individu. Sans `distinct`, `len([f.father for f in parent_families])` compte les familles qui ont un père, donc la différence des deux, `len([f.father for f in parent_families]) - len(distinct([f.father for f in parent_families]))`, trouve un père enregistré dans plusieurs familles parentales de quelqu'un, ce qui est souvent une famille en double. Les deux fonctionnent aussi dans une recherche, par ex. `len(distinct([f.father for f in parent_families])) > 1`.

`distinct` a besoin d'un champ à comparer (`f.father`, pas seulement `f`), et pour l'instant il ne peut servir qu'à compter, dans `len(...)`. Tab propose `distinct` après `len(`. Il faut un serveur avec GOQL 0.5.19 ou plus récent ; un plus ancien affiche une erreur pour la colonne.

### Les personnes d'un évènement <a id="an-events-people"></a>

Un évènement ne stocke pas à qui il appartient : c'est chaque individu ou famille qui liste l'évènement, avec un rôle (Primary, Witness, Family...). Dans la liste des évènements, `event_refs` inverse cela, et `referrer` est l'individu ou la famille de chaque lien. `event_refs['Primary'].referrer.primary_name` est la personne principale de l'évènement, celle que Gramps montre comme acteur principal.

On en fait une colonne pour l'âge de la personne au moment de l'évènement : `(date.sortval - event_refs['Primary'].referrer.birth.date.sortval) // 365`. Cherchez `type == 'Death'` pour y voir l'âge au décès, ou ajoutez `and (date.sortval - event_refs['Primary'].referrer.birth.date.sortval) // 365 > 90` pour trouver tous ceux qui sont morts à plus de 90 ans. L'âge compte des années de 365 jours, donc près d'un anniversaire il peut être trop élevé d'un an ; diviser par `365.25` est plus juste. La cellule est vide quand la personne n'a pas de naissance datée, ou quand l'évènement appartient à une famille.

Quand il y a plusieurs personnes au rôle Primary, la colonne en choisit une, toujours la même. Utilisez pour cela `event_refs`, pas `backlinks['Person']` : `backlinks` comprend les témoins et tous les autres liés à l'évènement, sans les distinguer. Il faut un serveur avec GOQL 0.5.21 ou plus récent ; un plus ancien affiche une erreur pour la colonne.

### Un attribut d'après son type <a id="an-attribute-by-its-type"></a>

Les attributs ont un raccourci : mettez le nom du type entre crochets. `attribute_list['Occupation'].value` montre la première profession d'un individu, et dans la liste des citations `source.attribute_list['Film'].value` montre l'attribut « Film » de la source citée. Les types propres à Gramps (Occupation, Age, Nickname...) et ceux que vous avez inventés fonctionnent, écrits comme Gramps les montre en anglais. Cela vaut aussi dans une recherche, par ex. `attribute_list['Occupation'].value == 'Farmer'`. Tab propose les champs de l'attribut après `['Occupation'].`.

### Trier une liste <a id="sorting-a-list"></a>

Cliquez sur l'en-tête de n'importe quelle colonne pour trier la liste selon elle, et encore pour inverser l'ordre. Cela vaut aussi pour vos propres colonnes.

Les dates se trient par date. Les évènements sans date, et les individus sans naissance ou sans décès, viennent en premier dans l'ordre croissant. Les noms se trient comme dans la colonne Nom de la liste des individus : par nom de famille puis prénom, ou l'inverse, selon le format de noms de l'arbre. Cela comprend les colonnes Père et Mère de la liste des familles et toute colonne de noms à vous. Le lieu d'un évènement se trie comme la liste des lieux, par le nom propre du lieu puis par son titre.

Quelques colonnes ne peuvent pas être triées, et cliquer sur leur en-tête ne fait rien. Les types, comme celui d'un évènement, en font partie. Gramps stocke un type comme un nombre, et ces nombres ne suivent pas l'ordre alphabétique (Mariage vient avant Naissance pour lui), donc trier selon eux aurait l'air faux. Il en va de même pour la colonne Type de la liste des médias et pour les titres des discussions et des récits. Dans la boîte de dialogue Colonnes, une colonne qui montre un type dit « Ne peut pas être trié ».

### Trier selon deux choses à la fois <a id="sorting-by-two-things-at-once"></a>

Chaque colonne qui peut être triée a un **Puis trier par** dans ses détails, dans la boîte de dialogue Colonnes. Cliquer sur l'en-tête de la colonne trie d'abord selon la colonne, et les lignes de même valeur selon ce que vous y choisissez. C'est ainsi qu'on groupe les enregistrements selon une chose et qu'on ordonne chaque groupe selon une autre. Dans la liste des individus, une colonne `birth.place.title` avec **Naissance** comme « Puis trier par » liste ensemble tous ceux qui sont nés au même endroit, le plus ancien d'abord. Une colonne « Âge au décès » avec **Nom** liste les individus par âge, et par ordre alphabétique pour chaque âge.

Choisissez une autre des colonnes de la liste, ou **Expression personnalisée…** pour saisir votre propre expression GOQL, comme `len(citations)` ; Tab complète les noms de champs, comme dans le champ de la valeur. **Rien de plus** ne laisse que l'ordre habituel de la liste. En dessous, **Ordre complet** énonce tout le tri, en finissant par l'ordre habituel de la liste (« Lieu de naissance, puis Naissance, puis Nom »), qui départage ce qui est encore à égalité.

Les dates se trient par date et les noms suivent le format de noms de l'arbre, comme dans une colonne. Le second tri va dans le même sens que la colonne : inverser la colonne l'inverse aussi.

Pour vos propres colonnes, « Puis trier par » fait partie de la colonne, donc celui d'une colonne partagée est partagé aussi. Pour une colonne intégrée, il est gardé dans ce navigateur, comme l'ordre de la liste, et **Rétablir les valeurs par défaut** le remet. Certaines colonnes intégrées en ont déjà un : la colonne Date de la liste des évènements trie ceux de la même date par leur description, et la colonne Source de la liste des citations par page.

Les types ne peuvent pas servir, pour la même raison qu'ils ne peuvent pas être triés, pas plus qu'un enregistrement entier ou une liste ; le champ dit pourquoi quand vous enregistrez. Si l'expression lit quelque chose qu'aucune colonne ne montre encore, comme `birth.place.title`, l'enregistrement recharge la liste pour le récupérer.

### Trier de grandes listes <a id="sorting-big-lists"></a>

Trier selon une valeur intérieure à chaque enregistrement oblige le serveur à lire tous ceux de la liste pour chaque page qu'il envoie, ce qui sur un grand arbre prend des minutes et ralentit le serveur pour tous les autres. Des colonnes comme les dates, les parents, le lieu d'un évènement, la source d'une citation, le texte d'une note et la plupart de vos propres colonnes ne se trient donc que tant que la liste a au plus 5000 lignes. Sur une liste plus longue, l'en-tête ne réagit pas, et le survoler dit pourquoi ; réduisez d'abord la liste par une recherche ou un filtre. Si une liste triée dépasse cette taille, par exemple quand vous effacez la recherche, elle revient à son ordre habituel et le dit.

Les colonnes stockées comme un champ à part sur chaque enregistrement, comme ID Gramps, Description, Page ou Dernier changement, se trient à toute taille, de même que la colonne qui donne l'ordre normal d'une liste (le Nom des individus, le Titre des lieux).

### Garder vos colonnes à jour <a id="keeping-your-columns-up-to-date"></a>

Une colonne qui lit un autre enregistrement, comme `birth.place.title`, se met à jour quand celui-ci est modifié, de la même façon que la colonne intégrée Naissance suit une naissance modifiée, et `parent_families[0].father.primary_name` suit une modification du père. Il en va de même pour un décompte des propres évènements, citations, enfants, etc. d'un enregistrement : `len([e for e in events if e.type == "Burial"])` change quand l'un des évènements de l'individu est modifié.

Si la liste est triée selon une telle valeur (Naissance, Père, ou une colonne à vous), modifier l'enregistrement lié déplace aussi la ligne à sa nouvelle place dans la liste.

Quelques expressions lisent des enregistrements que la liste ne peut pas surveiller : les références venues d'autres enregistrements (`backlinks`), et un lien dans la condition d'un décompte, comme `len([e for e in events if e.place.title == "Chicago"])` (les évènements sont surveillés, leurs lieux non). Compter `f.father` dans les familles parentales est surveillé (c'est stocké dans les familles), mais `len(distinct([f.father.primary_name.first_name for f in parent_families]))` lit les propres enregistrements des pères, qui ne le sont pas. La boîte de dialogue les signale. Après la modification de ces enregistrements, la colonne peut rester périmée, même après avoir rechargé la page, jusqu'à ce que la liste soit de nouveau demandée au serveur : quand vous cherchez, triez ou enregistrez la boîte de dialogue Colonnes, ou quand le propre enregistrement de cette ligne change.

## Filtres <a id="filters"></a>

Un bouton **Filtres** à côté du titre de chaque liste principale (Individus, Familles, Évènements, Lieux, Dépôts, Sources, Citations, Médias, Notes ; toutes les listes sauf Étiquettes) ouvre une boîte de dialogue pour réduire la liste.

Un filtre est fait de **règles**, comme « Femmes », « Individus avec médias » ou « Date de naissance entre ». Chaque règle fonctionne comme un filtre à elle seule : choisissez-la et appuyez sur Appliquer. Quand une règle ne suffit pas, un filtre peut en combiner plusieurs avec ET, OU et NON, et vous pouvez enregistrer cette combinaison sous un nom pour la réutiliser.

![Construire un filtre sur la liste des individus à partir de deux règles, « Females » et « People with media » : appliqué, il réduit la liste à 34 personnes et l’en-tête nomme le filtre ; une fois retiré, la liste complète revient](images/filters.gif)

### Choisir un filtre <a id="picking-a-filter"></a>

**Choisir un filtre…**, en haut de la boîte de dialogue, liste tout ce que vous pouvez appliquer à la liste où vous êtes :

- **Filtres enregistrés** : les combinaisons enregistrées dans cet arbre
- **Filtres intégrés** : des combinaisons toutes faites fournies avec Gramps
  Connect
- chaque **règle** pour cette liste, groupée par catégorie (Relations pour les
  individus, puis Dates, Propriétés, Associations, Étiquettes, Vie privée)
- **Règles personnalisées** : les règles écrites pour cet arbre

Saisissez quelques lettres dans le champ pour en trouver un, choisissez-le et appuyez sur Appliquer. Rien ne change dans la liste avant cela. La première entrée, « Nouveau filtre », repart de zéro.

Une règle qui attend quelque chose de vous, comme « Date de naissance entre » ou « Étiqueté », montre ses champs juste sous la liste, prêts pour la saisie. Remplissez-les, puis appuyez sur Appliquer.

Le reste de la boîte de dialogue est rangé derrière un interrupteur replié **▸ Modifier les options**, donc choisir quelque chose et appuyer sur Appliquer suffit à la plupart des gens. L'éditeur complet pour combiner des règles est à un clic.

### Filtrer par parenté <a id="filtering-by-relatives"></a>

Pour voir la famille de quelqu'un dans la liste des individus, sélectionnez cette personne et utilisez **Filtrer par parents ▾** dans le panneau du bas. Il est là pour une personne ou pour une sélection de plusieurs, jusqu'à 1000. Le menu propose **Ascendants**, **Descendants**, **Parents**, **Enfants**, **Conjoints et partenaires** et **Frères et sœurs**.

En choisir un ouvre la boîte de dialogue Filtres avec cette règle remplie pour les personnes sélectionnées, mise en évidence un instant pour que vous voyiez ce qui a été ajouté. Appuyez sur Appliquer pour les voir. Rien ne change dans la liste avant cela.

La nouvelle règle s'ajoute au filtre que vous avez déjà, jointe par ET. Si la liste ne montre que les femmes et que vous choisissez Descendants, vous obtenez les femmes parmi ces descendants. Pour obtenir plutôt tous ceux que les deux règles trouvent à elles deux, passez le groupe à OU dans le Constructeur de filtres. Pour ne garder que la parenté, retirez les autres règles.

La règle nomme les personnes que vous avez sélectionnées, pas les parents trouvés, donc le filtre reste à jour : appliquez-le de nouveau après avoir ajouté un enfant à l'arbre, et l'enfant y figure. Il peut être enregistré comme tout autre filtre. Les règles et leurs options sont décrites sous [Les règles de parenté](#relationship-rules).

Le titre du menu nomme les personnes de départ : « Parents de Thomas Hale : », ou le même avec le nombre des autres pour une sélection. Un nom long est coupé ; laissez le pointeur dessus pour le lire en entier.

### Les parents des personnes que montre une liste <a id="relatives-of-the-people-a-list-shows"></a>

Quand la liste des individus est filtrée par une seule règle qui dit qui elle montre, **Filtrer par parents ▾** a une seconde section qui part de ces personnes au lieu de celles qui sont sélectionnées. Cette règle peut être **Avec signet**, **Individu par défaut** ou l'une des règles de parenté. Avec la liste filtrée par Avec signet, la section est celle des parents des personnes avec signet ; filtrée par les ascendants de l'individu par défaut, celle des parents de ces ascendants.

Choisir dans cette section remplace la règle de la liste au lieu de s'y ajouter, et la nouvelle règle garde l'ancienne à l'intérieur. Sa pastille se lit par exemple « personnes avec signet », et elle est recalculée chaque fois que le filtre tourne : mettez quelqu'un d'autre en signet, et ses parents sont trouvés la fois suivante.

Pas à pas, cela parcourt l'arbre aussi loin que vous voulez. Filtrez par vos signets, choisissez Ascendants avec À partir de la génération 2 pour obtenir les grands-parents, puis Enfants dans la seconde section pour obtenir leurs enfants : les oncles et tantes, et vos parents. Une chaîne peut aller jusqu'à quatre règles.

Une règle gardée à l'intérieur d'une autre ne peut pas avoir **Inclure ces personnes** coché, et elle doit partir d'une seule chose : des personnes choisies une à une, un groupe, ou une autre règle. Quand la règle de la liste ne convient pas, ou que le filtre a plus d'une règle, la seconde section n'apparaît pas. Pour changer les options de la règle intérieure, retirez sa pastille et reconstruisez la chaîne.

### Les filtres intégrés <a id="built-in-filters"></a>

Chaque arbre commence avec quelques filtres tout faits, sous « Filtres intégrés » dans **Choisir un filtre…** :

- **Lacunes de recherche** : les individus sans date de naissance, à qui il
  manque un parent, ou sans sources
- **Individus sans sources**
- **Individus incomplets** : les individus au nom incomplet, sans date de
  naissance, ou avec un évènement à qui il manque sa date ou son lieu
- **Familles sans sources** et **Évènements sans sources**, dans ces listes

Ils viennent avec l'application et ne sont pas stockés dans votre arbre, donc tout le monde les voit, invités compris, et ils peuvent s'améliorer dans les versions suivantes.

### Modifier un filtre intégré <a id="changing-a-built-in-filter"></a>

Choisissez un filtre intégré, changez ses règles sous **Modifier les options**, et appuyez sur **Enregistrer**. Votre version est alors enregistrée dans l'arbre, où elle prend la place du filtre intégré pour tout le monde. Une mention après son nom dit qu'il a été modifié. Tout ce qui l'utilise, comme une règle qui reprend un filtre enregistré, utilise dès lors votre version.

**Restaurer l'original**, en bas de la boîte de dialogue, supprime votre version et ramène celle fournie avec l'application. Un avis propose aussitôt **Annuler**, au cas où vous changeriez d'avis.

Si une version ultérieure de Gramps Connect change un filtre intégré que vous avez modifié, le choisir affiche une note qui le dit. **Garder la mienne** conserve votre version et la note disparaît ; **Utiliser la nouvelle version** restaure l'original.

Pour partir d'un filtre intégré et en faire un filtre distinct, utilisez plutôt **Copier…**.

### Masquer un filtre intégré <a id="hiding-a-built-in-filter"></a>

Un filtre intégré ne peut pas être supprimé, mais **Masquer** (là où se trouve d'habitude Supprimer) le retire de la liste. Cela ne vaut que pour vous, dans ce navigateur, et ne change pas l'arbre. **Afficher les filtres intégrés masqués**, à côté de la liste, les ramène tous. Un filtre qui en utilise un masqué continue de fonctionner.

### Les règles intégrées <a id="the-built-in-rules"></a>

Il existe des dizaines de règles intégrées, qui correspondent à celles des filtres personnalisés de Gramps sur ordinateur. Des exemples pour les individus :

- Femmes / Hommes
- pas de date de naissance enregistrée
- parents manquants
- a des médias
- étiqueté avec un nom que vous saisissez (n'importe quelle étiquette de
  l'arbre)
- né ou décédé entre deux dates que vous saisissez (toute date que Gramps
  comprend, pas seulement une année)

#### Les règles de parenté <a id="relationship-rules"></a>

Dans la liste des individus, les règles **Relations** trouvent des personnes d'après leur lien avec celles que vous choisissez : **Ascendants de**, **Descendants de**, **Parents de**, **Enfants de**, **Conjoints et partenaires de** et **Frères et sœurs de**. **Ajouter un individu…** cherche quelqu'un à ajouter. Chaque personne apparaît comme une pastille avec son nom et son ID Gramps, et une règle peut partir de 1000 personnes au plus. Une personne supprimée depuis est signalée comme introuvable.

Au-dessus de la recherche, **L'individu par défaut** et les personnes avec signet ajoutent un groupe au lieu d'une personne. Un groupe est recalculé chaque fois que le filtre tourne, donc la règle suit un changement d'individu par défaut ou de signets. Les groupes ne comptent pas dans les 1000.

Chaque règle a quelques options :

- **Générations** (Ascendants et Descendants) : jusqu'où aller. Laissé à
  « Tous », toutes les générations.
- **À partir de la génération** (Ascendants et Descendants) : la génération la
  plus proche à garder. 1, les parents ou les enfants, sauf si vous changez ;
  2 commence aux grands-parents ou aux petits-enfants. Quelqu'un lié de deux
  façons compte par la plus proche.
- **Parents biologiques seulement** (Ascendants et Parents) : laisse de côté
  les parents adoptifs, les beaux-parents et les parents d'accueil.
- **Avec leurs conjoints** (Descendants et Enfants) : ajoute les conjoints et
  partenaires de tous ceux trouvés.
- **Inclure les demi-frères et sœurs** (Frères et sœurs) : désactivé, trouve
  les enfants des mêmes parents, comme dans Gramps ; activé, ajoute ceux qui
  n'ont qu'un parent en commun.
- **Inclure ces personnes** : ajoute au résultat celles que vous avez choisies.
  Sans cela elles sont laissées de côté, sauf si l'une est parente d'une autre
  dans la même règle, comme un frère et une sœur choisis ensemble dans Frères
  et sœurs.

Un filtre peut trouver au plus 10 000 personnes par ces règles. Au-delà, la boîte de dialogue le dit et suggère moins de générations ou moins de personnes.

Un invité ne voit que les individus qui ne sont pas privés, donc pour lui ces règles s'arrêtent à une personne privée : aucun ascendant n'est trouvé à travers un parent privé.

#### Les règles intégrées de toutes les listes <a id="built-in-rules-on-every-list"></a>

Chaque liste qui a un bouton Filtres (toutes sauf Étiquettes) a un ensemble de base de règles intégrées. Chacune reçoit celles qui ont un sens pour son type :

- **Étiqueté** (avec un nom d'étiquette que vous saisissez), **Privé** et
  **Non privé**, dans toutes les listes
- **avec notes**, dans toutes sauf Notes
- **avec médias**, dans Familles, Évènements, Lieux, Sources et Citations
- **avec sources**, dans Familles, Évènements, Lieux et Médias
- **avec attributs**, dans Individus, Familles, Évènements, Sources,
  Citations et Médias
- **Individus inutilisés**, **Familles inutilisées**, **Évènements
  inutilisés** et ainsi de suite, une par liste (voir
  [Trouver les enregistrements inutilisés](#finding-unused-records))

#### Les règles propres à chaque type <a id="rules-for-each-type"></a>

Chaque liste sauf Individus a aussi la plupart des règles de Gramps sur ordinateur pour son type, avec une valeur à remplir :

- **Familles :** le prénom contient, le nom contient et l'identifiant Gramps
  correspond à une expression régulière, chacun pour le père, la mère ou un
  enfant ;
  Le type de relation est ; Nombre d'enfants ; A un évènement familial de type
  (éventuellement entre deux dates) ; A un évènement familial dont le nom de
  lieu ou la description contient ; A l'attribut ; Cite la source
  d'identifiant Gramps ; A une citation dont Volume/Page contient ; Nombre
  d'ordonnances SDJ
- **Évènements :** Le type d'évènement est, Date de l'évènement entre, La
  description contient, A l'attribut (un type d'attribut et une partie de sa
  valeur)
- **Lieux :** Le type de lieu est, Le nom contient (le nom propre du lieu ou un
  autre nom), Le code contient, Lieux sans coordonnées
- **Sources :** Le titre, L'auteur, L'abréviation ou Les informations de
  publication contiennent, Nombre de dépôts, La cote dans le dépôt contient,
  A l'attribut
- **Citations :** Volume/Page contient, Niveau de confiance au moins, Date
  entre, L'identifiant Gramps de la source est ou correspond à une expression
  régulière, Le titre ou L'auteur de la source contient, A l'attribut
- **Médias :** Le titre, Le type de média ou Le chemin contient, Date entre, A
  l'attribut, Cite la source d'identifiant Gramps, A une citation dont
  Volume/Page contient
- **Dépôts :** Le nom contient, Le type de dépôt est, L'adresse contient,
  L'adresse web contient
- **Notes :** Le texte contient, Le texte correspond à une expression
  régulière, Le type de note est

#### Les règles communes à ces listes <a id="rules-shared-by-those-lists"></a>

Ces huit listes ont aussi ces règles en commun :

- **L'identifiant Gramps est**, **L'identifiant Gramps correspond à une
  expression régulière**, **Modifié depuis** et **Nombre de références** (plus
  de, moins de ou exactement un nombre), dans les huit
- **Les notes contiennent le texte**, **Les notes correspondent à une
  expression régulière** et **A une note de type**, dans toutes sauf Notes
- **A une citation de niveau de confiance au moins**, dans Familles,
  Évènements, Lieux et Médias

#### Remplir les valeurs <a id="filling-in-values"></a>

Une valeur de type (d'évènement, de lieu, de note, de dépôt, de relation ou d'attribut) propose les types standard de Gramps pendant la saisie, et accepte aussi le nom d'un type personnalisé. Les attributs de sources et de citations sont toujours personnalisés dans Gramps, donc saisissez simplement le nom. Les comparaisons de texte et d'expressions régulières ne tiennent pas compte des majuscules, comme dans Gramps sur ordinateur. **Modifié depuis** accepte une date comme 2024-05-01, avec une heure facultative comme 2024-05-01 14:30, dans votre propre fuseau horaire.

#### Différences avec Gramps sur ordinateur <a id="differences-from-the-desktop-app"></a>

Quelques règles de Gramps sur ordinateur fonctionnent autrement ici :

- Les règles de **date entre** utilisent un simple intervalle de dates. Celle
  de Gramps compte aussi les dates « vers » et « avant » comme se recouvrant.
- **Le nom contient** pour les lieux, et le **nom de lieu** des évènements
  familiaux, ne cherchent pas dans le titre complet construit d'après les lieux
  englobants.
- Les règles sur les noms des membres d'une famille regardent le premier nom de
  famille de chaque nom. C'est son nom principal, sauf si une personne qui en a
  plusieurs en a marqué un autre comme principal.
- **L'adresse contient** pour les dépôts cherche dans chaque partie d'une
  adresse (rue, ville, pays...) séparément, donc un texte à cheval sur deux
  parties, comme « Main St, Springfield », ne correspond pas.
- **L'identifiant Gramps de la source est** pour les citations trouve ce qu'elle
  dit. La même règle dans Gramps sur ordinateur (6.0) ne trouve jamais rien.
- Les règles **Relations** partent de personnes que vous choisissez, jusqu'à
  1000 dans une règle. Les règles d'ascendants et de descendants de Gramps
  partent d'une seule personne. Ses règles de parents, enfants, conjoints et
  frères et sœurs ne partent que des personnes que trouve un autre filtre, donc
  y chercher les frères et sœurs d'une personne oblige à créer d'abord un
  filtre pour elle.
- **Frères et sœurs de** regarde toutes les familles dont une personne est
  l'enfant, et peut inclure les demi-frères et sœurs. La règle de Gramps ne
  regarde que la première famille parentale.
- **À partir de la génération** compte chaque personne par son lien le plus
  proche. Les règles de Gramps « à au moins N générations » comptent toutes
  les façons d'être parent, donc après un mariage entre cousins, quelqu'un qui
  est à la fois grand-parent et arrière-grand-parent correspond là-bas « à
  partir de la génération 3 », mais pas ici.

Les individus ont leurs propres règles, décrites plus haut. Leurs autres règles de Gramps sur ordinateur ne sont pas encore ici ; d'ici là, vous pouvez écrire les vôtres comme Règles personnalisées.

#### Signets, individu par défaut et filtres enregistrés <a id="bookmarks-home-person-and-saved-filters"></a>

Trois règles utilisent ce qui est déjà réglé dans l'application au lieu d'une valeur que vous saisissez :

- **Avec signet**, dans toutes les listes, trouve les enregistrements marqués
  d'une étoile comme [signets](#bookmarks). Ce sont les signets partagés de
  l'arbre, donc elle trouve les mêmes enregistrements pour tout le monde.
- **Individu par défaut**, dans Individus, trouve votre
  [individu par défaut](#the-home-person). Elle est grisée tant que vous n'en
  avez pas défini. La version de Gramps utilise plutôt l'individu par défaut de
  la base de données, qui peut être quelqu'un d'autre.
- Une règle qui reprend un filtre enregistré apparaît dans **+ Ajouter une
  règle** sous **Filtres enregistrés**, une fois pour chaque filtre enregistré
  du même genre. Elle trouve ce que ce filtre trouve, donc vous pouvez partir
  d'un filtre déjà enregistré, ou utiliser NON pour trouver tous ceux qu'il
  laisse de côté. Un filtre enregistré peut en utiliser un autre. Celui que
  vous modifiez est grisé dans la liste, puisqu'un filtre ne peut pas
  s'utiliser lui-même.

Ces règles utilisent les signets, l'individu par défaut et les filtres enregistrés tels qu'ils sont quand vous cliquez sur **Appliquer**. Si un signet ou un filtre enregistré change ensuite, appliquez de nouveau le filtre pour en tenir compte.

### Combiner des règles dans un filtre <a id="combining-rules-into-a-filter"></a>

Ouvrez **Modifier les options** pour voir le **Constructeur de filtres**. Ce que vous avez pris dans **Choisir un filtre…** y est déjà, donc vous pouvez partir d'une règle et en ajouter.

**+ Ajouter une règle** ouvre une liste des mêmes règles, groupées de la même façon, où vous pouvez chercher ; cliquez sur l'une d'elles pour l'ajouter. Quand le filtre est vide, la liste est déjà ouverte.

Combinez plusieurs règles avec ET ou OU, et imbriquez un groupe de règles dans un autre pour mélanger les deux. Inversez n'importe quelle règle ou tout un groupe avec sa propre case **NON**. Il n'y a pas de filtre « non » à créer à part, contrairement à Gramps sur ordinateur.

En coulisse, la boîte de dialogue construit le même GOQL que le mode GOQL du champ de recherche, affiché en lecture seule sous le Constructeur de filtres.

#### Quand il n'y a pas de règles à ajouter <a id="when-there-are-no-rules-to-add"></a>

Si une liste n'a rien à proposer, ni règles intégrées ni règles personnalisées, **+ Ajouter une règle** ne montre pas un champ de recherche vide. Il dit qu'il n'y a pas encore de règles pour cette liste et vous renvoie au bouton **Règles personnalisées**, juste au-dessus du Constructeur de filtres. Une fois que vous y avez enregistré une règle, elle apparaît dans **+ Ajouter une règle** avec le champ de recherche habituel.

### Modifier un filtre enregistré <a id="changing-a-saved-filter"></a>

Pour changer un filtre enregistré, choisissez-le et modifiez ses règles dans Modifier les options. Une note « Modifications non enregistrées » apparaît alors à côté de la liste déroulante.

Choisir autre chose dans **Choisir un filtre…** pendant que cette note est affichée vous demande d'abord confirmation, pour qu'une modification en cours ne soit jamais perdue. Passer d'une règle seule à une autre ne demande rien, puisqu'un clic suffit pour la reprendre.

### Enregistrer un filtre <a id="saving-a-filter"></a>

- **Enregistrer** (actif dès que vous avez changé quelque chose) enregistre
  vos modifications dans le filtre chargé.
- **Copier…** laisse l'original intact et crée un filtre distinct, nommé au
  départ d'après lui avec la mention « (copie) ».
- **Enregistrer…** (quand aucun filtre enregistré n'est choisi) nomme un
  nouveau filtre pour la première fois, donc une règle seule avec ses valeurs
  remplies peut aussi être enregistrée.

Copier et Enregistrer refusent un nom déjà utilisé par un autre filtre
enregistré de la même liste, directement dans la boîte de dialogue de
nommage, pour qu'un second filtre ne puisse pas masquer le premier.

### Supprimer un filtre <a id="deleting-a-filter"></a>

**Supprimer** retire le filtre enregistré choisi et vide le Constructeur de filtres. Il se trouve dans la rangée de boutons du bas, à côté d'Effacer, Enregistrer et Appliquer, et il est désactivé sauf si un filtre enregistré est choisi. Les règles intégrées et les règles personnalisées ne peuvent pas être supprimées d'ici. Pour un filtre intégré, le bouton est plutôt **Masquer**, ou **Restaurer l'original** s'il a été modifié (voir [Les filtres intégrés](#built-in-filters)).

### Règles personnalisées <a id="custom-rules"></a>

Besoin d'une règle absente de la liste intégrée ? **Règles
personnalisées**, dans Modifier les options, ouvre un petit gestionnaire
où vous nommez et enregistrez un extrait GOQL brut. C'est le seul endroit
des Filtres qui accepte du texte de requête brut. Un « i » cerclé à côté
ouvre la même référence de syntaxe GOQL que le champ de recherche.

L'extrait est exécuté sur votre arbre en arrière-plan pendant la saisie,
si bien que **Créer** et **Enregistrer** ne s'activent qu'une fois qu'il
est valide. Une faute de frappe est repérée tout de suite, pas à la
prochaine utilisation de la règle.

Le champ du fragment a la même complétion par Tab que le champ de recherche GOQL (voir [Complétion par Tab dans la recherche GOQL](#tab-completion-in-goql-search)). Un paramètre comme `{minAge}` compte comme une valeur, donc `birth.date.sortval < {minAge} ` + Tab propose quand même `and` et `or`.

Modifiez ou supprimez toute règle que vous avez créée. Dès lors, elle est dans **Choisir un filtre…**, sous Règles personnalisées, pour l'utiliser seule, et dans **+ Ajouter une règle** pour la combiner avec d'autres.

#### Les noms de colonnes dans les règles <a id="column-names-in-rules"></a>

Une règle peut nommer une colonne entre accents graves, comme dans le champ de recherche (voir [Utiliser le nom d'une colonne dans GOQL](#using-a-columns-name-in-goql)). La règle reste liée à la colonne : changez l'expression de la colonne, et toutes les règles qui la nomment, ainsi que les filtres enregistrés qui les utilisent, suivent à leur prochaine exécution. Renommer la colonne ne casse pas la règle ; modifier la règle montre le nouveau nom.

Les règles sont partagées avec tous ceux qui utilisent l'arbre, donc une règle ne peut nommer que des colonnes intégrées et des colonnes partagées avec l'arbre, pas celles gardées seulement dans votre navigateur. Si une colonne que nomme une règle est supprimée de l'arbre, utiliser la règle dit quelle règle et quelle colonne.

#### Règles avec paramètres <a id="rules-with-parameters"></a>

Une règle personnalisée peut avoir ses propres paramètres nommés et typés, comme les règles intégrées d'étiquette et de date. Ajoutez un ou plusieurs paramètres (Texte ou Entier) et citez chacun par `{name}` dans le GOQL. Une fois enregistrée, choisir la règle affiche un champ pour chaque valeur, comme pour une règle intégrée qui en demande une.

### Où les filtres et les règles sont gardés <a id="where-filters-and-rules-are-kept"></a>

Les filtres enregistrés et les règles personnalisées sont gardés dans l'arbre, donc tous ceux qui l'utilisent peuvent s'en servir. Chacun est un média, étiqueté « Saved Filter » ou « Custom Rule », et c'est ainsi qu'il apparaît dans la liste des médias. Sa colonne Type dit « Filtre enregistré » ou « Règle personnalisée » et non « Document », pour qu'on les distingue facilement des vrais documents.

Changez-les dans Filtres, comme décrit plus haut, pas depuis la liste des médias. En supprimer un dans la liste des médias le retire pour tout le monde, et comme tout autre changement, cela peut s'annuler depuis l'Historique.

### Trouver les enregistrements inutilisés <a id="finding-unused-records"></a>

Chaque liste a une règle intégrée qui trouve les enregistrements que rien d'autre dans l'arbre n'utilise : **Individus inutilisés**, **Familles inutilisées**, **Évènements inutilisés**, **Lieux inutilisés**, **Dépôts inutilisés**, **Sources inutilisées**, **Citations inutilisées**, **Médias inutilisés** et **Notes inutilisées**. Elles sont sous **Associations** dans **+ Ajouter une règle**. Ensemble, elles font le travail de l'outil de Gramps sur ordinateur qui retire les objets inutilisés, et qui les montre tous dans une seule fenêtre.

Un enregistrement compte comme inutilisé quand rien ne pointe vers lui : un évènement qui n'appartient à personne, une note rattachée à rien, une source sans citations, un lieu sans évènements ni lieux à l'intérieur. Une famille inutilisée n'a personne. Un individu inutilisé n'appartient à aucune famille et n'a pas d'associations, ni vers quelqu'un ni venant de quelqu'un. Une note qui contient un lien vers un enregistrement, comme une image placée dans son texte, compte comme l'utilisant.

Certains enregistrements sont faits pour rester seuls, donc ces règles les laissent de côté : les notes de type À faire et Lien (comme l'outil de Gramps), les discussions, les messages, les récits, les dossiers et comptes rendus du tableau des preuves, les articles, et les médias propres à l'application : Gramplets, filtres enregistrés, règles personnalisées, colonnes de liste, surcouches de carte, et rapports et exports générés.

Une photo ou un évènement utilisé dans un récit, et un enregistrement épinglé sur un tableau des preuves, comptent comme utilisés (voir [Les récits et dossiers dans Référencé par](Data-Model-and-Editing.fr#stories-and-case-files-in-referenced-by)). Un récit ou un dossier enregistré avant cet ajout ne compte qu'une fois modifié et enregistré de nouveau. D'ici là, ce qu'il montre peut figurer comme inutilisé.

Supprimer des enregistrements inutilisés peut en rendre d'autres inutilisés. Une fois les citations inutilisées supprimées, leurs sources n'en ont peut-être plus, donc relancez ensuite **Sources inutilisées**. L'outil de Gramps fonctionne de même.

Pour supprimer ce que trouve une règle, voir [Agir sur tout ce que trouve un filtre](#acting-on-everything-a-filter-finds). Une suppression peut s'annuler : voir [Annuler une suppression](Data-Model-and-Editing.fr#undoing-a-delete).

### Agir sur tout ce que trouve un filtre <a id="acting-on-everything-a-filter-finds"></a>

Pour supprimer ou étiqueter tous les enregistrements que trouve un filtre
ou une recherche, appuyez sur Ctrl/Cmd+A dans la liste pour les
sélectionner tous, puis utilisez Supprimer ou Étiquette. Voir
[Sélectionner tout ce qu'affiche une liste](Data-Model-and-Editing.fr#selecting-everything-a-list-shows).

## L'individu par défaut <a id="the-home-person"></a>

Définissez une personne comme votre propre point de référence dans
l'arbre. La page d'Accueil et certaines extensions de la communauté s'en
servent.

Lorsque vous ouvrez la liste des individus pour la première fois dans une
session, l'individu par défaut est sélectionné au lieu de la première ligne, sauf si vous arrivez avec une personne précise déjà choisie.

### Changer ou retirer l'individu par défaut <a id="changing-or-clearing-the-home-person"></a>

Dans la carte **Individu et famille par défaut** de la page Accueil, le crayon à côté du nom de votre individu par défaut en choisit un autre. La même boîte de dialogue a un choix pour ne pas en avoir, qui le retire et laisse la page Accueil, les diagrammes et la liste des individus tels qu'ils sont pour quelqu'un qui n'en a jamais défini.

Votre choix est gardé dans ce navigateur, donc un autre ordinateur ou navigateur commence sans lui, sauf si le propriétaire de l'arbre a lié votre compte à un individu (voir plus bas).

### L'individu lié à votre compte <a id="the-person-linked-to-your-account"></a>

Le propriétaire de l'arbre peut lier votre compte à l'individu que vous êtes dans l'arbre (voir [Lier un utilisateur à un individu](Administration-and-Settings.fr#linking-a-user-to-a-person)). Cet individu est alors votre individu par défaut sur tous les ordinateurs et navigateurs où vous vous connectez, sans que vous ayez rien à régler.

Vous pouvez quand même en choisir un autre, ou aucun ; ce choix ne vaut que dans ce navigateur. Quand il diffère de l'individu lié à votre compte, la même boîte de dialogue a **Revenir à moi**, qui revient à celui-ci.

Seul le propriétaire peut définir ou changer le lien, donc s'il est faux, demandez-lui. Il faut un serveur Gramps Web API 3.27 ou plus récent.

### L'individu par défaut propre à l'arbre <a id="the-trees-own-home-person"></a>

Un arbre peut aussi avoir son propre individu par défaut : celui défini dans Gramps avec **Édition → Définir l'individu par défaut**, qui vient avec l'arbre quand vous ouvrez un arbre de Gramps ou importez une sauvegarde de Gramps. Quand vous n'avez choisi personne dans ce navigateur et que votre compte n'est lié à aucun individu, c'est lui votre individu par défaut. En choisir un autre ne change pas celui de l'arbre, que Gramps montre toujours.

### Aller à l'individu par défaut <a id="going-to-the-home-person"></a>

Le bouton maison, tout à droite de l'en-tête de la liste des individus, en face de **Filtres**, va directement à votre individu par défaut : il le sélectionne dans la liste et montre ses détails, où que vous soyez dans la liste.

Si vous n'avez pas encore défini d'individu par défaut, le bouton fait plutôt de l'individu sélectionné votre individu par défaut, comme **Édition → Définir l'individu par défaut** dans Gramps. Quand personne n'est sélectionné, il est grisé.

### La famille par défaut <a id="the-home-family"></a>

Une famille par défaut est un signet avec un nom : une famille à laquelle vous revenez souvent, comme le couple dont descendent tous les cousins d'un projet. Elle est sur la page Accueil, dans la carte **Individu et famille par défaut**.

C'est au départ la propre famille de votre individu par défaut (la première, s'il en a plusieurs), ou celle de ses parents s'il n'en a pas. Ensuite elle reste telle quelle, même si vous changez d'individu par défaut.

Le crayon à côté en choisit une autre, ou prenez **Utiliser la famille de l'individu par défaut** dans la même boîte de dialogue pour la définir d'après votre individu par défaut du moment. Comme l'individu par défaut, elle est gardée dans ce navigateur, séparément pour chaque arbre, et personne d'autre ne voit de différence.

Le bouton maison tout à droite de l'en-tête de la liste des familles y va directement, comme celui d'Individus pour l'individu par défaut. S'il n'y a pas de famille par défaut, le bouton fait de la famille sélectionnée la famille par défaut.

Les recherches, filtres et Gramplets peuvent l'utiliser par son nom (voir [L'individu par défaut, la famille par défaut et les signets dans GOQL](#the-home-person-home-family-and-bookmarks-in-goql)).

### Votre lien de parenté avec l'individu par défaut <a id="relationship-to-your-home-person"></a>

Quand vous sélectionnez une personne dans Individus, une ligne juste sous les boutons en haut du panneau de droite dit quel est son lien avec votre individu par défaut, par exemple cousine au second degré ou beau-père. **Graphe** montre les personnes intermédiaires dans la [fenêtre Relation](Data-Model-and-Editing.fr#the-relationship-window). Avec deux personnes sélectionnées, la même phrase les relie plutôt l'une à l'autre (voir [Le lien de parenté entre deux individus sélectionnés](Data-Model-and-Editing.fr#how-two-selected-people-are-related)).

La recherche suit parents, enfants, frères et sœurs et mariages jusqu'à 15 liens ; au-delà, la ligne dit qu'ils ne sont pas apparentés. Pour l'individu par défaut lui-même, elle le dit. Elle attend un moment après votre sélection, donc parcourir rapidement la liste ne lance pas une recherche pour chaque ligne au passage.
