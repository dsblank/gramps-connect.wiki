<!-- translated-from-sha: b1931f2eb328 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Charts) · [Deutsch](Charts.de) · [Español](Charts.es) · [Nederlands](Charts.nl) · [简体中文](Charts.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Diagrammes

Gramps Connect dessine trois sortes de diagrammes généalogiques : des
diagrammes d'ascendants et de descendants, un diagramme circulaire en
éventail, et un diagramme Générations qui montre des fratries entières.

![George VI dans les trois graphiques : l’arbre déplacé jusqu’à ses ancêtres, l’éventail coloré selon l’âge au décès et élargi d’une génération, et le graphique Générations révélant ses parents avec son bouton +](images/charts.gif)

### Ouvrir un diagramme <a id="opening-a-chart"></a>

**Affichage → Diagrammes, personne de référence** ouvre les diagrammes
sur votre personne de référence (voir
[La personne de référence](Search-and-Filters.fr#the-home-person)). Si vous
n'en avez pas défini, il vous demande d'abord de choisir une personne. Le
bouton Diagrammes d'une personne ou d'une famille ouvre les diagrammes sur
cette personne, ou sur le père de la famille (sa mère s'il n'y a pas de
père).

## Diagrammes d'ascendants et de descendants <a id="ancestor-and-descendant-charts"></a>

La disposition classique en arbre, en remontant les ascendants d'une
personne ou en descendant vers ses descendants. Cliquez et faites glisser
n'importe où sur le diagramme pour le déplacer. Il s'exporte comme le
diagramme en éventail (voir [Exporter un diagramme](#exporting-a-chart)).

## Diagramme en éventail <a id="fan-chart"></a>

Un « éventail » circulaire des ascendants d'une personne.

### Coloration selon la durée de vie <a id="shading-by-lifespan"></a>

Une option colore la part de chaque personne selon la durée réelle de sa
vie, pour que les vies longues et courtes se voient d'un coup d'œil.

### Plus ou moins de générations <a id="more-or-fewer-generations"></a>

La barre d'état a des boutons « + » et « − » pour augmenter ou réduire le
nombre de générations affichées. Réduire ne recharge jamais rien, si bien
qu'agrandir à nouveau est instantané.

### Noms et dates dans chaque part <a id="names-and-dates-in-each-wedge"></a>

Chaque part affiche le nom de la personne avec ses dates de naissance et
de décès en dessous, autant que la place le permet, chaque ligne courbée
le long de son anneau.

- Un nom trop long pour une ligne est coupé en deux : prénoms, puis nom de
  famille.
- Là où une seule ligne tient, c'est le prénom qui est gardé, car c'est lui
  qui distingue les générations.
- Dans les parts étroites des générations lointaines, le texte tourne pour
  partir du centre vers l'extérieur, ce qui permet d'afficher bien plus de
  chaque nom.

Avec **Retourner les étiquettes** activé (par défaut), le texte qui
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

Un « + » continue de développer vers l'extérieur. Une fratrie complète
apparaît à chaque génération jusqu'à laquelle vous développez, pas
seulement pour la personne de départ.

Un « − » gris atténué apparaît à côté de tout « + » dont la branche a été
affichée, pour la replier. Les données restent chargées, si bien que la
redévelopper est instantané.

### Demi-frères et sœurs, beaux-frères et belles-sœurs <a id="half-and-step-siblings"></a>

Les frères et sœurs germains sont regroupés avec un « + » commun, car ils
se développent toujours vers les mêmes parents. Une branche de
demi-fratrie ou de quasi-fratrie a son propre groupe et sa propre
étiquette, chacun avec sa propre ligne vers son propre père et sa propre
mère, au lieu d'une ligne ambiguë au milieu.

Un groupe n'est étiqueté « demi- » que s'il partage un parent de
naissance. Un groupe qui ne partage aucun parent de naissance (par
exemple les enfants qu'un conjoint ultérieur a eus d'un mariage précédent)
est étiqueté « beau- », même si la fiche familiale de ce mariage
ultérieur ressemble par ailleurs en tout point à celle d'une
demi-fratrie.

### Conjoints <a id="spouses"></a>

Sélectionnez une personne et choisissez **Développer les conjoints** dans
sa fiche de détail pour afficher son ou ses conjoints à côté de sa propre
fiche, partout où elle apparaît dans le graphe. Chaque conjoint est montré
comme sa propre fratrie complète, avec son propre « + » pour continuer à
développer.

Une fois le conjoint développé, la ligne de leurs enfants se relie aux
deux parents, au lieu de la seule personne affichée au départ.

### Enfants de plusieurs mariages <a id="children-from-several-marriages"></a>

Une personne ayant des enfants de plus d'un mariage reçoit une case
d'enfants distincte par mariage, chacune avec sa propre ligne de
raccordement vers les deux parents de ce mariage.

### Badges de relation <a id="relationship-badges"></a>

Toute fiche dont le lien avec son parent n'est pas une simple relation de
naissance, frère, sœur ou enfant, porte un petit badge qui le nomme :
Adopté, Beau-fils/Belle-fille, Placé, Parrainé ou Inconnu. Ce sont les
mêmes termes de relation Gramps que partout ailleurs dans l'application.

### Disposition compacte <a id="compact-layout"></a>

Une case à cocher **Compact**, à côté des instructions du diagramme :

- retire la photo de chaque fiche,
- place les dates de naissance et de décès à côté du nom plutôt qu'en
  dessous,
- affiche une fratrie ou un groupe d'enfants en pile verticale plutôt que
  côte à côte.

C'est utile dès qu'une fratrie devient large.

## Exporter un diagramme <a id="exporting-a-chart"></a>

Le diagramme en éventail et le diagramme d'ascendants/descendants ont une
icône d'export qui enregistre le diagramme en PNG, JPEG, SVG ou PDF, comme
l'export de diagrammes de Gramps de bureau. La boîte de dialogue se
souvient de vos derniers choix.

### Ce qui est exporté <a id="what-gets-exported"></a>

Par défaut, c'est le diagramme entier qui est exporté, quel que soit le
zoom ou le déplacement à l'écran. Vous pouvez choisir la seule vue
actuelle à la place. Les exports utilisent des couleurs claires, adaptées
à l'impression, même en mode sombre.

### Taille et papier <a id="size-and-paper"></a>

- PNG et JPEG sont enregistrés à la taille en pixels de votre choix.
- SVG et PDF restent nets à toute taille.
- Le PDF vous laisse choisir le format de papier (A0–A5, B3–B5, Letter,
  Legal, Tabloid, ANSI C/D), l'orientation et la marge.

### Éventails tournés <a id="rotated-fans"></a>

Un éventail tourné peut être exporté tel qu'affiché ou à l'endroit. Un
export à l'endroit retourne ses étiquettes pour qu'elles se lisent à
l'endroit dans cette vue.

### Noms dans d'autres écritures <a id="names-in-other-scripts"></a>

Les noms en écriture latine, grecque ou cyrillique restent du vrai texte
sélectionnable dans le PDF. Un diagramme avec des noms dans d'autres
écritures (chinois, arabe, hébreu, …) est enregistré à la place comme une
image haute résolution dans le PDF.
