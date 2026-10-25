<!-- translated-from-sha: 7390e6de6388 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Data-Model-and-Editing) · [Deutsch](Data-Model-and-Editing.de) · [Español](Data-Model-and-Editing.es) · [Nederlands](Data-Model-and-Editing.nl) · [简体中文](Data-Model-and-Editing.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Modèle de données et édition

Gramps Connect fonctionne avec le même modèle d'objets que Gramps
lui-même. Il y a dix types de fiches, chacun avec sa propre vue de
liste, son propre champ de recherche consultable (texte simple par
défaut, ou [GOQL](GOQL.fr) via une case à cocher), et son propre endpoint
REST sur `gramps-web-api` :

| Type | Vue de liste | Endpoint de requête |
|---|---|---|
| Person | Individus | `/api/people/query/` |
| Family | Familles | `/api/families/query/` |
| Event | Événements | `/api/events/query/` |
| Place | Lieux | `/api/places/query/` |
| Repository | Dépôts | `/api/repositories/query/` |
| Source | Sources | `/api/sources/query/` |
| Citation | Citations | `/api/citations/query/` |
| Media | Media | `/api/media/query/` |
| Note | Notes | `/api/notes/query/` |
| Tag | Étiquettes | `/api/tags/query/` |

Puisqu'un arbre peut circuler librement entre Gramps Desktop,
gramps-web, et Gramps Connect (voir
[Aperçu](Overview.fr#part-of-the-gramps-family)), ce sont exactement les
types de fiches et les champs que Gramps XML et GEDCOM portent déjà —
Gramps Connect n'en ajoute ni n'en retire aucun.

## Parcourir <a id="browsing"></a>

Choisir une fiche dans une liste, et tout ce qui s'y rapporte —
événements, famille, photos, notes, sources — apparaît à côté. Cliquer
sur l'un d'eux ouvre ses propres détails en dessous, tandis que la
liste et la sélection d'origine restent où elles étaient, quelle que
soit la profondeur atteinte (voir
[Recherche et filtres](Search-and-Filters.fr#drilling-down-without-losing-your-place)).

## Éditer <a id="editing"></a>

![Modifier George VI dans son formulaire complet : ouvrir « Details », ajouter un lien web vers Wikipédia et enregistrer, puis ouvrir « History », où l’entrée la plus récente montre le lien ajouté](images/editing.gif)

### Formulaires d'édition complets <a id="full-editing-forms"></a>

Cliquer sur le bouton d'édition d'un enregistrement ouvre son formulaire
d'édition complet, pour les informations propres de l'enregistrement (un
nom, une date, une description) ou ses liens avec d'autres
enregistrements : par exemple la relation exacte d'un enfant avec ses
parents.

### Liens rapides avec « + » et « − » <a id="quick-links-with--and-"></a>

Pour les petits changements du quotidien, les boutons « + » et « − » sont
un raccourci : rattacher une citation, une photo ou une personne
existante sans ouvrir de formulaire complet, ou en retirer une déjà liée.
Ils ne changent que ce à quoi un enregistrement est relié, pas ses propres
informations.

Le « + » de chaque section se trouve juste à côté de son titre
(survolez-le pour voir ce qu'il ajoute, par exemple « Ajouter un
enfant »), si bien qu'un enregistrement aux sections presque vides reste
compact. Les étiquettes sont aussi affichées sur la ligne de leur titre, à
côté de leur propre « + ».

### Types de lien web <a id="web-link-types"></a>

La case Type d'un lien web propose les types de lien intégrés de Gramps :
« E-mail », « Web Home », « Web Search » et « FTP ». Cliquez dans la case
vide pour les voir tous, ou commencez à taper pour les filtrer.

Vous pouvez toujours saisir votre propre libellé, enregistré comme type
personnalisé. Si la case reste vide, le lien est enregistré comme
« Unknown », la valeur par défaut de Gramps lui-même.

## Ce qui est entièrement modifiable aujourd'hui <a id="whats-fully-editable-today"></a>

Les enregistrements **Personne** et **Famille** sont les plus complets,
avec une exception notable : les ordonnances SDJ sont entièrement en
lecture seule, sans modification, ajout ni détachement.

## Ce qui est partiellement modifiable, par type <a id="whats-partially-editable-by-type"></a>

### Lieu <a id="place"></a>

#### Lieux englobants depuis Wikidata <a id="enclosing-places-from-wikidata"></a>

La hiérarchie des lieux englobants d'un lieu peut être remplie par une
recherche sur Wikidata : cherchez par nom, confirmez une correspondance,
et la chaîne ville/comté/État/pays est créée ou reliée, chaque niveau avec
ses propres coordonnées. Il n'existe toujours aucun moyen d'ajouter, de
retirer ou de réordonner à la main un lieu englobant, indépendamment de
Wikidata.

#### Types de lieu <a id="place-types"></a>

Le champ Type de chaque niveau est aussi déduit de Wikidata, d'après une
table d'environ 2700 classes de divisions administratives et d'habitats
couvrant la plupart des pays (pas seulement le schéma américain
ville/comté/État/pays). Une classe non reconnue laisse le Type vide sur
l'écran de confirmation, à remplir à la main.

#### Titres des lieux recherchés <a id="titles-for-looked-up-places"></a>

Chaque niveau créé par la recherche reçoit son propre nom et un titre
écrit dans le format de lieu actif de l'arbre. Voir
[Cartes](Maps.fr#names-and-titles-from-wikidata) pour la façon dont les noms,
les titres et leurs langues sont choisis.

#### Ajouter un nouveau lieu <a id="adding-a-new-place"></a>

L'éditeur d'un tout nouveau lieu demande d'abord s'il faut l'ajouter
manuellement ou depuis Wikidata, au lieu d'afficher la recherche comme un
champ de plus parmi les champs manuels. Un lieu déjà enregistré qu'on
modifie à nouveau garde la recherche sous forme de simple bouton
d'enrichissement.

#### Contours depuis Wikidata <a id="outlines-from-wikidata"></a>

La même recherche peut aussi récupérer un contour sur Wikidata (une case à
cocher sur l'écran de confirmation, activée par défaut), pour chaque
niveau nouvellement créé *et* pour le lieu ajouté. La carte montre alors
la vraie frontière du lieu au lieu d'une simple épingle à ses coordonnées.

Le contour est rattaché de la même façon qu'une forme dessinée à la main
sur la carte, il peut donc ensuite être modifié ou retiré depuis la vue
Médias comme n'importe quelle autre pièce jointe. Il est coloré selon le
type du lieu et son ID Wikidata, pour que les lieux n'aient pas tous le
même remplissage. Les niveaux de la hiérarchie qui existaient déjà, ou qui
ont été réutilisés, n'en reçoivent pas.

#### Noms de lieu datés <a id="dated-place-names"></a>

Le nom propre (principal) d'un lieu peut porter une date et une langue,
avec le même éditeur de date que les événements et les citations. C'est
ce que lit la visibilité par date des superpositions de carte (voir
[Cartes](Maps.fr#when-an-overlay-appears)).

#### Ce qui manque encore <a id="still-missing"></a>

- Noms alternatifs : la liste `alt_names` d'un lieu est affichée en
  lecture seule, sans moyen d'ajouter, de modifier ou de retirer des
  entrées. Chaque entrée est un nom avec sa propre date et sa propre
  langue, par exemple pour consigner un ancien nom et l'époque où il
  s'appliquait.
- Emplacements historiques.
- Code.

### Note

Manquent : la mise en forme du texte et les liens (les notes sont du texte
brut uniquement), et l'indicateur de format (Fluide/Formaté).

### Média <a id="media"></a>

#### Ce qui est modifiable <a id="what-you-can-edit"></a>

La description, la date et la confidentialité se modifient avec un bouton
Modifier. Le fichier lui-même, son type et sa somme de contrôle restent
tels que le serveur les a tirés du téléversement. Les attributs,
citations, notes et étiquettes se modifient avec les mêmes sections
d'enregistrements liés que tous les autres types d'enregistrement.

#### Afficher les fichiers dans le navigateur <a id="viewing-files-in-the-browser"></a>

Les photos s'ouvrent en taille réelle au clic. Un élément Médias (ou
Sortie) dont le fichier est un PDF, une vidéo, un son, un SVG ou un format
de type texte (HTML, JSON, texte brut, CSV, GEDCOM, KML/XML, ...) a à la
place un bouton Afficher, qui ouvre le fichier dans le navigateur au lieu
d'obliger à le télécharger.

Les aperçus HTML sont affichés de façon isolée (sans scripts), pour que la
mise en forme d'un rapport généré s'affiche sans jamais rien y exécuter.
Les ressources liées par un chemin relatif ne se chargent toutefois pas,
puisque seul ce fichier est disponible, pas un dossier de fichiers voisins.

## Fusionner les enregistrements en double <a id="merging-duplicate-records"></a>

Tous les types d'enregistrement sauf Étiquette peuvent être fusionnés :
sélectionnez deux enregistrements du même type (ctrl/cmd+clic dans une
liste), puis Fusionner.

### Quel enregistrement est conservé <a id="which-record-survives"></a>

Choisissez celui qui est conservé. Ses propres champs définitoires (nom,
titre, date, etc., selon le type) sont gardés et ceux de l'autre écartés,
tandis que ce qui a la forme d'une liste, comme les notes, citations,
médias et attributs, est combiné à partir des deux.

### Références à l'enregistrement fusionné <a id="references-to-the-merged-record"></a>

Toutes les autres références à l'enregistrement qui n'est pas conservé
sont redirigées vers celui qui l'est, avant sa suppression.

### Familles aux parents différents <a id="families-with-different-parents"></a>

Famille est le seul type dont les deux enregistrements peuvent diverger
sur un parent. Dans ce cas, on vous demande, par rôle (père/mère), quel
côté garder.

### Fusionner des étiquettes <a id="merging-tags"></a>

Gramps ne sait pas fusionner des étiquettes, l'application s'en charge
donc elle-même : tout ce qui porte l'étiquette écartée reçoit celle qui
est conservée, puis l'étiquette écartée est supprimée.

## Voir l'historique des modifications <a id="viewing-edit-history"></a>

Chaque enregistrement a un bouton Historique à côté de ses liens
Carte/Chronologie/Graphe. Il ouvre le journal des modifications de cet
enregistrement (qui a fait chacune, quand, et s'il s'agissait d'un ajout,
d'une modification ou d'une suppression), du plus récent au plus ancien,
page par page.

Cliquez sur une entrée pour voir exactement ce qui a changé : une
comparaison avant/après champ par champ, pas seulement le fait que
quelque chose a changé.

C'est le complément a posteriori de la synchronisation en direct (voir
[Architecture](Architecture.fr#live-sync)), qui ne montre les modifications
qu'à leur arrivée. Les deux lisent le même journal de transactions de
`gramps-web-api`.

### Éléments ajoutés et supprimés <a id="added-and-removed-items"></a>

Quand une modification ajoute un élément entier à une liste ou en supprime
un (un lien web, un attribut, une adresse, une référence d'événement), la
comparaison montre cet élément sur une seule ligne avec ses champs remplis,
par exemple `path: https://en.wikipedia.org/wiki/George_VI, desc: Wikipedia`.

Les champs vides sont omis, les types et les dates sont affichés par leur
nom, et un élément privé est marqué comme privé.

### Pas encore d'annulation <a id="no-undo-yet"></a>

Revenir sur un changement veut dire remodifier l'enregistrement à la main.
Voir [Feuille de route et limitations connues](Roadmap.fr) pour l'état
d'avancement.

## Lacunes transversales <a id="cross-cutting-gaps"></a>

### Les champs GrampsType sont surtout du texte libre <a id="grampstype-fields-are-mostly-free-text"></a>

Le type de relation d'une famille ainsi que le type et l'origine d'un
nom ont une liste déroulante des valeurs intégrées de Gramps, et le type
d'un lien web propose ses types intégrés tout en acceptant votre propre
libellé (voir [Types de lien web](#web-link-types)). Les autres champs
GrampsType, dont le type d'un attribut, sont du texte brut, encore sans
suggestions ni validation.

### Les modifications simultanées sont détectées, pas fusionnées <a id="concurrent-edits-are-caught-not-merged"></a>

Si un enregistrement a changé sur le serveur après que vous avez ouvert
son formulaire (par quelqu'un d'autre, ou dans un autre de vos onglets),
l'enregistrement est refusé avec une erreur au lieu d'écraser en silence
l'autre modification. Il n'existe toujours aucun moyen de voir ce qui a
changé ou de fusionner les deux modifications ; il faut rouvrir le
formulaire et refaire la vôtre.

Voir [Feuille de route et limitations connues](Roadmap.fr) pour l'état
d'avancement de ces points.
