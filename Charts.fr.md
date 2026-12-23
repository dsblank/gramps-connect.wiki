<!-- translated-from-sha: fd02af7e76d9 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Charts) · [Deutsch](Charts.de) · [Español](Charts.es) · [Nederlands](Charts.nl) · [简体中文](Charts.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Diagrammes

Gramps Connect dessine trois sortes de diagrammes généalogiques : des diagrammes d'ascendants et de descendants, un diagramme circulaire en éventail, et un diagramme Générations qui montre des fratries entières. Un quatrième, le diagramme Relation, montre comment un individu est apparenté à votre individu par défaut. Pour les lieux, le diagramme Les lieux dans le temps montre de quoi un lieu a fait partie, et ce qu'il contenait, au fil des ans.

![George VI dans les trois graphiques : l’arbre déplacé jusqu’à ses ancêtres, l’éventail coloré selon l’âge au décès et élargi d’une génération, et le graphique Générations révélant ses parents avec son bouton +](images/charts.gif)

### Ouvrir un diagramme <a id="opening-a-chart"></a>

**Afficher → Diagrammes, individu par défaut** ouvre les diagrammes sur votre individu par défaut (voir [L'individu par défaut](Search-and-Filters.fr#the-home-person)). Si vous n'en avez pas défini, il vous demande d'abord de choisir quelqu'un. Le bouton Diagrammes d'un individu ou d'une famille ouvre les diagrammes sur cet individu, ou sur le père de la famille (sa mère s'il n'y a pas de père). Le bouton Diagrammes d'un lieu ouvre le diagramme [Les lieux dans le temps](#places-in-time) sur ce lieu.

## Diagrammes d'ascendants et de descendants <a id="ancestor-and-descendant-charts"></a>

La disposition classique en arbre, en remontant les ascendants d'une
personne ou en descendant vers ses descendants. Cliquez et faites glisser
n'importe où sur le diagramme pour le déplacer. Il s'exporte comme le
diagramme en éventail (voir [Exporter un diagramme](#exporting-a-chart)).

### Déplier et replier des branches <a id="expanding-and-collapsing-branches"></a>

Une case au bord de ce qui est affiché, avec d'autres ascendants ou descendants au-delà, porte un « + » plein sur son côté extérieur. Cliquez dessus pour afficher la génération suivante de cette branche.

Une case qui montre ses parents ou ses enfants porte au même endroit un « − » en contour. Cliquez dessus pour replier cette branche en un « + ». Rien n'est perdu : cliquer à nouveau sur le « + » ramène aussitôt la branche, aussi profonde qu'avant.

Replier ne concerne que la case sur laquelle vous avez cliqué. Si la même personne apparaît deux fois dans l'arbre (par exemple à cause d'un mariage entre cousins), l'autre copie reste telle quelle.

### Enfants adoptés, beaux-enfants et enfants placés <a id="adopted-step-and-foster-children"></a>

Les enfants adoptés, les beaux-enfants et les enfants placés sont affichés dans l'arbre comme tout autre enfant. Le trait qui les relie à ce parent est en pointillé au lieu d'être plein, pour qu'on les distingue d'un coup d'œil des enfants de naissance. Il en va de même pour un ascendant : si votre lien avec un parent n'est pas de naissance, le trait qui monte vers lui est en pointillé.

Parfois, le même enfant figure dans deux des familles d'un parent. Par exemple, le fils d'une mère peut figurer avec son père de naissance, puis avec l'homme qu'elle a épousé plus tard et qui l'a adopté. Il n'est quand même affiché qu'une fois sous elle, dans la famille où ses deux parents le sont par naissance, avec ses propres enfants et petits-enfants en dessous. En partant du père adoptif, on voit le même fils sous lui, sur un trait en pointillé.

### Colorer les cases <a id="coloring-the-boxes"></a>

La barre colorée sur le bord gauche de chaque case indique le sexe par défaut. Le menu **Couleur** de la barre d'état peut la faire passer à **Étiquette**, **Attribut** ou **Filtre**, qui fonctionnent comme dans le diagramme en éventail (voir [Colorer par étiquette ou attribut](#coloring-by-tag-or-attribute) et [Colorer par un filtre](#coloring-by-a-filter)) : la barre prend la couleur de l'étiquette, la valeur de l'attribut ou le résultat du filtre pour l'individu, et une légende apparaît au-dessus des commandes. Le reste de la case ne change pas, donc les photos et les noms restent aussi lisibles qu'avant.

Si vous avez choisi un attribut ou un filtre dans un diagramme, passer d'Arbre à Éventail ou à Générations le conserve. Le choix de Couleur de chaque diagramme est aussi mémorisé dans ce navigateur, et il est donc encore là la prochaine fois que vous ouvrez Diagrammes.

## Diagramme en éventail <a id="fan-chart"></a>

Un « éventail » circulaire des ascendants d'une personne.

### Coloration selon la durée de vie <a id="shading-by-lifespan"></a>

Une option colore la part de chaque personne selon la durée réelle de sa
vie, pour que les vies longues et courtes se voient d'un coup d'œil.

### Colorer par étiquette ou attribut <a id="coloring-by-tag-or-attribute"></a>

Le menu **Couleur** de la barre d'état peut aussi colorer chaque individu selon quelque chose qui est enregistré à son sujet. **Étiquette** utilise la couleur de l'étiquette de chacun, si bien que ceux que vous avez étiquetés « ToDo » ou « Impasse » ressortent. Si quelqu'un a plusieurs étiquettes, c'est la plus haute dans l'ordre des étiquettes qui l'emporte (voir [Ordonner les étiquettes](Data-Model-and-Editing.fr#ordering-tags)), comme dans Gramps, et survoler un secteur les liste toutes. Une étiquette sans couleur propre (comme ToDo dans Gramps) s'affiche en gris foncé, pour que ses individus se distinguent quand même de ceux qui n'en ont pas.

**Attribut** colore les individus selon l'un de leurs attributs ; un second menu choisit le type, parmi ceux que les individus de l'éventail ont vraiment. Les types qui ne contiennent qu'un identifiant, un texte différent pour chacun (comme un _UID ou un RIN importé), ne sont pas proposés, puisqu'il n'y a rien à comparer. Les nombres vont du clair au foncé, ce qui convient à un niveau de recherche, par exemple de 1 à 6 selon que chaque ascendant a été plus ou moins étudié. Les autres valeurs, comme une profession, reçoivent chacune leur couleur : les huit plus fréquentes, et le reste sous « Autre ».

Une légende au-dessus des commandes montre chaque couleur et combien d'individus de l'éventail l'ont, plus un gris « Aucune étiquette » ou « Non saisi » pour tous les autres. Dans chaque secteur, le nom passe du texte foncé au texte clair pour rester lisible quelle que soit la couleur de l'étiquette.

### Colorer par un filtre <a id="coloring-by-a-filter"></a>

**Filtre**, dans le menu **Couleur**, met en évidence les individus qui correspondent à un filtre : ils deviennent bleus et tous les autres gris, avec une légende qui compte « Correspondances » et « Autres ». Un second menu liste les filtres d'individus enregistrés dans l'arbre et les filtres prédéfinis, comme « Lacunes de recherche » (voir [Recherche et filtres](Search-and-Filters.fr)), si bien que tout filtre que vous avez construit pour la liste des individus, comme « sans date de naissance » ou « né dans l'Ohio », peut aussi être montré sur le diagramme. Un filtre inutilisable pour le moment (par exemple, qui utilise une règle supprimée depuis) est grisé dans le menu.

Le dernier choix de ce menu, **GOQL…**, ouvre un champ pour saisir une requête, comme `birth.date.sortval < Date('1850')` pour tous ceux qui sont nés avant 1850. <Tab> complète les noms de champs comme dans le champ de recherche des listes. Le diagramme se met à jour quand vous appuyez sur Entrée ou quittez le champ. Si la requête contient une erreur, le champ dit laquelle et le diagramme garde sa dernière coloration valable.

Le diagramme n'interroge le serveur que sur les individus qu'il affiche, et l'interroge à nouveau quand vous affichez plus de générations.

### Plus ou moins de générations <a id="more-or-fewer-generations"></a>

La barre d'état a des boutons « + » et « − » pour augmenter ou réduire le
nombre de générations affichées. Réduire ne recharge jamais rien, si bien
qu'agrandir à nouveau est instantané.

### Noms et dates dans chaque part <a id="names-and-dates-in-each-wedge"></a>

Chaque part affiche le nom de la personne avec ses dates de naissance et
de décès en dessous, autant que la place le permet, chaque ligne courbée
le long de son anneau.

- Un nom trop long pour une ligne est coupé en deux : prénoms, puis nom de
  famille.
- Là où une seule ligne tient, c'est le prénom qui est gardé, car c'est lui
  qui distingue les générations.
- Dans les parts étroites des générations lointaines, le texte tourne pour
  partir du centre vers l'extérieur, ce qui permet d'afficher bien plus de
  chaque nom.

Avec **Retourner les libellés** activé (par défaut), le texte qui
serait sinon à l'envers, dans la moitié inférieure de l'éventail ou là où
vous l'avez tourné, est retourné pour se lire à l'endroit.

### Faire pivoter l'éventail <a id="rotating-the-fan"></a>

Ctrl+glisser (ou Cmd+glisser) n'importe où sur l'éventail, dans l'un ou
l'autre mode de coloration, le fait tourner autour de son propre centre,
pour amener une branche précise en haut.

- Maintenez aussi Maj pour le tourner par pas de 15°.
- Un glissement relâché à quelques degrés de la verticale se cale
  exactement droit.
- Tant que l'éventail est tourné, un petit bouton boussole dans son coin
  supérieur droit montre son orientation. Cliquez dessus pour ramener
  l'éventail en douceur à son orientation d'origine.

## Diagramme Générations <a id="generations-chart"></a>

Le diagramme Générations montre les parents d'une personne et sa fratrie
complète, y compris les demi-frères et sœurs, les beaux-frères et
belles-sœurs et les frères et sœurs adoptifs, que le diagramme
d'ascendants ordinaire n'a pas la place de montrer. Une ligne horizontale
marque la limite entre les générations.

En plus des barres de défilement, vous pouvez cliquer et faire glisser
n'importe où sur le diagramme pour le déplacer, comme sur les autres
diagrammes.

### Développer et replier <a id="expanding-and-folding"></a>

Un « + » continue de développer vers l'extérieur. Une fratrie complète
apparaît à chaque génération jusqu'à laquelle vous développez, pas
seulement pour la personne de départ.

Un « − » gris atténué apparaît à côté de tout « + » dont la branche a été
affichée, pour la replier. Les données restent chargées, si bien que la
redévelopper est instantané.

### Demi-frères et sœurs, beaux-frères et belles-sœurs <a id="half-and-step-siblings"></a>

Les frères et sœurs germains sont regroupés avec un « + » commun, car ils
se développent toujours vers les mêmes parents. Une branche de
demi-fratrie ou de quasi-fratrie a son propre groupe et sa propre
étiquette, chacun avec sa propre ligne vers son propre père et sa propre
mère, au lieu d'une ligne ambiguë au milieu.

Un groupe n'est étiqueté « demi- » que s'il partage un parent de
naissance. Un groupe qui ne partage aucun parent de naissance (par
exemple les enfants qu'un conjoint ultérieur a eus d'un mariage précédent)
est étiqueté « beau- », même si la fiche familiale de ce mariage
ultérieur ressemble par ailleurs en tout point à celle d'une
demi-fratrie.

### Conjoints <a id="spouses"></a>

Sélectionnez un individu et choisissez **Afficher les conjoints** dans sa fiche de détail pour montrer son ou ses conjoints à côté de sa propre carte, partout où elle apparaît dans le diagramme. Chaque conjoint est montré avec sa propre fratrie complète, et son propre « + » pour continuer à déplier.

Une fois les conjoints d'un individu affichés, le même bouton devient **Masquer les conjoints**. Choisissez-le pour retirer ces cartes et retrouver le diagramme d'avant.

Une fois le conjoint développé, la ligne de leurs enfants se relie aux
deux parents, au lieu de la seule personne affichée au départ.

Un conjoint qui a déjà une carte sur le diagramme, par exemple une première épouse déjà montrée parmi les parents au-dessus, n'est pas montré une deuxième fois. Seuls les conjoints qui n'y sont pas encore sont ajoutés.

### Enfants de plusieurs mariages <a id="children-from-several-marriages"></a>

Une personne ayant des enfants de plus d'un mariage reçoit une case
d'enfants distincte par mariage, chacune avec sa propre ligne de
raccordement vers les deux parents de ce mariage.

### Enfants figurant dans plusieurs familles <a id="children-listed-in-more-than-one-family"></a>

Parfois, le même enfant figure dans deux des familles d'un parent. Un cas fréquent est celui d'un veuf qui se remarie et ajoute ses enfants à la nouvelle famille comme beaux-enfants de sa seconde épouse. Chaque enfant n'est quand même affiché qu'une fois, sous la famille où il est né (les deux parents par naissance), avec ses propres enfants et petits-enfants en dessous.

Le cadre de l'autre famille les nomme alors dans une courte note, par exemple pour dire que John Smith y figure aussi, comme beau-fils. Cliquez sur la note pour le sélectionner.

### Qui est l'autre parent <a id="who-the-other-parent-is"></a>

Quand un seul des membres d'un couple a sa carte sur le diagramme, le trait va de cette personne au cadre des enfants. Le haut du cadre dit alors qui est l'autre parent, par exemple « avec Jane Brown \*1850 †1910 », pour que vous puissiez distinguer plusieurs mariages sans déplier les conjoints de personne.

Dès que vous utilisez **Afficher les conjoints** et que l'autre parent a sa propre carte, la légende disparaît, puisque les deux traits mènent maintenant au cadre.

### La fiche de détail <a id="the-details-card"></a>

Cliquer sur une carte ouvre les détails de cette personne en bas à gauche. Quand se déplacer dans le diagramme en retire cette personne, par exemple en faisant de quelqu'un d'autre la racine ou en repliant sa branche avec « − », la fiche de détail se ferme aussi, pour ne jamais montrer quelqu'un qui n'est plus sur le diagramme.

### Badges de relation <a id="relationship-badges"></a>

Toute fiche dont le lien avec son parent n'est pas une simple relation de
naissance, frère, sœur ou enfant, porte un petit badge qui le nomme :
Adopté, Beau-fils/Belle-fille, Placé, Parrainé ou Inconnu. Ce sont les
mêmes termes de relation Gramps que partout ailleurs dans l'application.

### Disposition compacte <a id="compact-layout"></a>

Une case à cocher **Compact**, à côté des instructions du diagramme, est cochée par défaut :

- retire la photo de chaque fiche,
- place les dates de naissance et de décès à côté du nom plutôt qu'en
  dessous,
- affiche une fratrie ou un groupe d'enfants en pile verticale plutôt que
  côte à côte.

Une fratrie large reste ainsi facile à parcourir. Décochez-la pour les cartes plus grandes avec photos.

### Colorer les cartes <a id="coloring-the-cards"></a>

Les cartes de Générations sont neutres par défaut. Le menu **Couleur** à côté de **Compact** peut ajouter une fine barre colorée au bord gauche de chaque carte, selon **Étiquette**, **Attribut** ou **Filtre**, les mêmes choix que dans le diagramme en éventail (voir [Colorer par étiquette ou attribut](#coloring-by-tag-or-attribute) et [Colorer par un filtre](#coloring-by-a-filter)), avec une légende au-dessus des commandes. Survoler une carte dit pourquoi elle a sa couleur. Remettez **Aucun** pour des cartes neutres.

## Diagramme Relation <a id="relationship-chart"></a>

**Relation**, le quatrième choix à côté d'Arbre, Éventail et Générations, montre comment deux personnes sont apparentées : une phrase, par exemple que Mary Flora est la cousine germaine par alliance de Douglas Blank à cinq générations d'écart, et en dessous les personnes entre les deux, dessinées comme un arbre familial.

### Choisir les deux personnes <a id="picking-the-two-people"></a>

Deux champs en haut contiennent les personnes comparées. Le premier commence par votre [individu par défaut](Search-and-Filters.fr#the-home-person), le second par la personne du diagramme. Cliquez sur l'un ou l'autre pour chercher quelqu'un d'autre.

La phrase décrit la seconde personne par rapport à la première. Le bouton d'échange entre les champs l'inverse, pour que vous puissiez lire la relation d'un côté comme de l'autre.

Choisir quelqu'un ici ne change que ce diagramme ; Arbre, Éventail et Générations restent sur leur personne. Le premier champ garde son choix pendant que vous déplacez le diagramme vers quelqu'un d'autre, pour que vous puissiez comparer une personne à plusieurs. Le second champ revient à la nouvelle personne du diagramme.

### Comparer à partir de quelqu'un du diagramme <a id="comparing-from-someone-in-the-chart"></a>

Cliquez sur une personne du diagramme pour **Utiliser comme premier individu** ou **Utiliser comme deuxième individu**. Cela la met dans ce champ et redessine le diagramme, pour que vous puissiez suivre un lien une personne à la fois sans chercher chacune.

### Les noms des parents par alliance éloignés <a id="names-for-distant-in-laws"></a>

Quand Gramps n'a pas de mot pour quelqu'un, par exemple une personne apparentée par deux mariages, la phrase et les cartes la nomment à partir de la dernière personne que Gramps a su nommer : le cousin au troisième degré d'un grand-oncle par alliance, par exemple. Chaque mariage suivant ajoute une étape, si bien que le nom reste court, quel que soit le nombre de générations traversées.

### Plus d'un lien <a id="more-than-one-connection"></a>

Quand les deux sont liés de plus d'une façon (jusqu'à cinq), des boutons de page au-dessus du diagramme les parcourent, chacun avec ce que ce lien fait de la personne du diagramme. La recherche tourne sur gramps-web-api et suit les parents, les enfants, les frères et sœurs et les mariages jusqu'à 15 liens.

## Les lieux dans le temps <a id="places-in-time"></a>

Les frontières bougent, les lieux changent de nom, et une ville peut appartenir à un comté pendant un siècle, puis à un autre. Le diagramme Les lieux dans le temps montre tout cela pour un lieu. Ouvrez un lieu et choisissez **Diagrammes**.

Le lieu de départ est au milieu. Les lieux dont il a fait partie sont au-dessus, jusqu'en haut, et les lieux qu'il contient sont en dessous. Chaque trait porte les dates de ce lien, comme « avant 1945 » ou « depuis 1945 ». Une carte montre le nom du lieu, ses autres noms entre parenthèses, une petite carte géographique quand le lieu a des coordonnées, son type et son ID Gramps.

### Voir une année, ou quelques-unes <a id="seeing-one-year-or-a-few"></a>

Le curseur au-dessus du diagramme choisit une période. Faites-le glisser, ou activez **Choisir une période**, et le diagramme montre le lieu tel qu'il était ces années-là : le nom qu'il avait alors et les lieux dont il faisait alors partie. Écartez les deux poignées pour couvrir plusieurs années. Désactivez **Choisir une période** pour revoir tous les liens, à n'importe quelle date. Les repères du curseur sont les années où quelque chose change sur le diagramme, et ◀ et ▶ sautent au précédent ou au suivant. Les dates suivent les mêmes règles que la période de la hiérarchie des lieux (voir [Les lieux tels qu'ils étaient une année donnée](Data-Model-and-Editing.fr#places-as-they-were-in-a-year)).

### En afficher plus ou moins <a id="showing-more-or-less"></a>

Les **+** et **−** ronds sur les bords haut et bas d'une carte affichent ou masquent les lieux au-dessus et en dessous ; le diagramme se déplace, en réduisant un peu le zoom si nécessaire, pour que les lieux qu'il amène soient à l'écran. Un lieu qui en contient beaucoup montre les quelques douzaines premiers ; cliquez sur la carte qui annonce d'autres lieux pour voir le reste.

Quand un lieu en contient beaucoup, ils sont disposés en rangées sous lui, comme les étagères d'une bibliothèque, toutes suspendues à un même trait, pour que le diagramme ne déborde pas loin sur les côtés de l'écran. Un lieu de ces rangées que vous dépliez davantage, ou qui fait aussi partie d'un autre lieu du diagramme, en sort et se place à côté d'elles.

Cliquez sur une carte pour sa fiche de détail, dans le même coin que dans les autres diagrammes. Elle liste tous les noms du lieu, les lieux dont il a fait partie et ceux qu'il a contenus, chacun avec ses dates ; un lien y mène à ce lieu sur le diagramme. Double-cliquez sur une carte, ou choisissez **Faire de ce lieu la racine**, pour mettre ce lieu au milieu. **Ouvrir dans Lieux** y va dans Lieux.

Faites glisser pour vous déplacer, et utilisez la molette ou deux doigts pour zoomer. Vues de très loin, les cartes se réduisent à leur nom. **Exporter l'image** enregistre le diagramme, comme pour les autres (voir [Exporter un diagramme](#exporting-a-chart)).

## Exporter un diagramme <a id="exporting-a-chart"></a>

Tous les diagrammes de la vue Diagrammes (Arbre, Éventail, Générations et Relation) ont une icône d'export (⭳) qui enregistre le diagramme en PNG, JPEG, SVG ou PDF, comme l'export de diagrammes de Gramps sur ordinateur. La boîte de dialogue se souvient de vos derniers choix.

### Diagrammes Générations et Relation <a id="generations-and-relationship-charts"></a>

Ces deux diagrammes sont souvent plus grands que l'écran, donc les exporter est le moyen le plus simple d'en voir un en entier ou de l'imprimer. Comme pour les autres, l'icône est à l'extrémité droite de la rangée sous le diagramme.

L'image ressemble au diagramme à l'écran : les mêmes cartes, noms, dates, photos et traits, sans les boutons « + » et « − ». Quand deux personnes sont liées de plus d'une façon, l'export montre le lien affiché à ce moment-là.

### Ce qui est exporté <a id="what-gets-exported"></a>

Par défaut, c'est le diagramme entier qui est exporté, quel que soit le
zoom ou le déplacement à l'écran. Vous pouvez choisir la seule vue
actuelle à la place. Les exports utilisent des couleurs claires, adaptées
à l'impression, même en mode sombre.

Quand un diagramme est coloré par étiquette ou attribut, sa légende l'accompagne : une rangée de couleurs et de libellés sous le diagramme, pour qu'un exemplaire imprimé dise encore ce que signifient les couleurs.

### Taille et papier <a id="size-and-paper"></a>

- PNG et JPEG sont enregistrés à la taille en pixels de votre choix.
- SVG et PDF restent nets à toute taille.
- Le PDF vous laisse choisir le format de papier (A0–A5, B3–B5, Letter,
  Legal, Tabloid, ANSI C/D), l'orientation et la marge.

### Noms dans d'autres écritures <a id="names-in-other-scripts"></a>

Les noms en écriture latine, grecque ou cyrillique restent du vrai texte
sélectionnable dans le PDF. Un diagramme avec des noms dans d'autres
écritures (chinois, arabe, hébreu, …) est enregistré à la place comme une
image haute résolution dans le PDF.
