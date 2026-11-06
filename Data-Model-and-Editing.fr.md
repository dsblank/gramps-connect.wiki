<!-- translated-from-sha: 41de42d8be69 -->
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

### Mettre un signet sur un enregistrement <a id="bookmarking-a-record"></a>

L'étoile à côté du nom d'un enregistrement le met en signet, dans les
signets Gramps partagés de l'arbre, que liste **Affichage → Signets**. La
modifier nécessite la permission de modifier l'arbre (voir
[Recherche et filtres](Search-and-Filters.fr#bookmarks)).

### Rechercher sur d'autres sites de généalogie <a id="searching-other-genealogy-websites"></a>

La page d'une personne a un bouton **Recherche externe** à côté de
Carte, Chronologie et Diagrammes. Il ouvre une liste de sites web, chacun
étant un lien qui ouvre dans un nouvel onglet les résultats de recherche
de ce site pour cette personne :

- collections d'archives : FamilySearch, Ancestry, MyHeritage et
  Findmypast
- arbres partagés : WikiTree, Geni et Geneanet
- sépultures : Find A Grave et BillionGraves
- livres et le reste du web : recherches en texte intégral dans les
  livres numérisés d'Internet Archive et de HathiTrust (annuaires,
  histoires locales et familiales), et Google

Chaque site indique si ses archives sont ouvertes à tous, nécessitent un
compte gratuit ou un abonnement.

Le haut de la boîte de dialogue montre ce qui sera recherché : le prénom
et le nom de la personne, ses années de naissance et de décès, et son lieu
de naissance (ou de décès s'il n'y a pas de lieu de naissance). Cliquez
sur **Modifier** pour changer l'un d'eux pour cette recherche seulement,
par exemple pour essayer une autre orthographe ou retirer un lieu erroné.
L'enregistrement de la personne n'est pas modifié. La recherche envoie
ces informations au site sur lequel vous cliquez, dans le lien.

**Personnaliser…** vous permet de désactiver les sites que vous
n'utilisez pas et d'ajouter les vôtres. Un moteur de recherche
personnalisé, c'est un nom plus une URL de recherche avec des
paramètres comme `{{name_surname}}` ou `{{birth_year}}`. Cliquez sur un
paramètre pour l'insérer, et utilisez **Essayer avec cette personne**
pour vérifier le lien avant de l'ajouter. Les paramètres sont les mêmes
que ceux de Gramps Web, donc une URL personnalisée venue de là fonctionne
ici telle quelle. Ces choix sont enregistrés dans votre navigateur
uniquement, sans être partagés avec d'autres utilisateurs ou d'autres
appareils.

### Sites régionaux suggérés <a id="suggested-regional-sites"></a>

La liste principale ne contient que des sites couvrant le monde entier.
**Personnaliser…** propose aussi quelques sites régionaux sous **Sites
suggérés** : CompGen (Allemagne), Open Archives (Pays-Bas et Belgique) et
les avis de famille de Trove (Australie). **Ajouter** en place un dans la
liste à côté de vos moteurs personnalisés, et le retirer de là le rend de
nouveau disponible à l'ajout.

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

#### Des titres de lieu où l'on peut chercher <a id="place-titles-you-can-search"></a>

Un lieu a à la fois un **Nom** (« Indianapolis ») et un **Titre**
enregistré (« Indianapolis, Marion County, Indiana, United States »).
L'éditeur de lieu montre les deux. Le tableau des Lieux montre le titre
enregistré, et sa zone de recherche porte sur lui, si bien qu'une
recherche de « Marion » trouve tous les lieux dont le titre mentionne
Marion County, et la liste montre pourquoi chacun correspond.

Le bouton **Reconstruire** du champ Titre réécrit le titre dans le format
de lieu actif (voir **Préférences**) à partir du nom et de ses lieux
englobants. Utilisez-le après avoir déplacé un lieu dans un autre lieu
englobant, ou pour un titre antérieur à la hiérarchie du lieu. Il est
grisé tant que la liste des lieux est en cours de chargement, et quand le
titre est déjà à jour.

Taper un nouveau nom reconstruit le titre pour vous, tant que le titre
suivait encore le nom : vide, le nom seul, ou un titre reconstruit. Un
titre que vous avez tapé vous-même n'est pas touché. Le nom lui-même reste
seulement le nom propre du lieu, pour que les titres automatiques ailleurs
ne répètent pas les lieux englobants.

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

Rechercher à nouveau le même lieu n'ajoute pas une seconde copie de son
contour : si le lieu a déjà le contour de cet élément Wikidata, il est
gardé tel quel (y compris vos modifications) et aucun nouveau n'est
récupéré.

#### Noms de lieu datés <a id="dated-place-names"></a>

Le nom propre (principal) d'un lieu peut porter une date et une langue,
avec le même éditeur de date que les événements et les citations. C'est
ce que lit la visibilité par date des superpositions de carte (voir
[Cartes](Maps.fr#when-an-overlay-appears)).

#### Vérifier les coordonnées pendant la saisie <a id="checking-coordinates-as-you-type"></a>

Les champs Latitude et Longitude sont vérifiés pendant la saisie, de la
même façon que la carte les lit (voir
[Cartes](Maps.fr#coordinates-in-any-gramps-format)). Sous une valeur
lisible, une petite ligne l'affiche en décimal, par exemple
`= 42.698611° N`. La lettre y est toujours l'anglaise, donc une lettre de
direction tapée dans la mauvaise langue se voit tout de suite : par ex.
un `O` allemand (est) s'affiche en aperçu comme `E`.

Une valeur illisible est marquée en rouge avec quelques exemples de
formats, et ne remplir qu'un des deux champs signale que le lieu a besoin
des deux pour apparaître sur la carte. Comme dans Gramps de bureau, une
valeur en rouge peut quand même être enregistrée, pour que corriger un
autre champ d'un lieu aux coordonnées importées défectueuses ne soit pas
bloqué.

#### Coller des coordonnées depuis un site de cartes <a id="pasting-coordinates-from-a-map-site"></a>

Coller une paire « latitude, longitude », telle que Google Maps ou
OpenStreetMap la copient (`42.69861, 2.89556`), dans l'un des deux champs
remplit les deux. Tout ce qui n'est pas une paire se colle normalement.
Une valeur seule avec une virgule décimale comme `42,5` est laissée telle
quelle au lieu d'être coupée en latitude 42 et longitude 5.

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

#### Télécharger un fichier <a id="downloading-a-file"></a>

Chaque objet média a un bouton Télécharger à côté de Voir, y compris les
fichiers que le navigateur ne peut pas du tout afficher, comme un zip,
pour lesquels c'est le seul moyen d'obtenir le fichier. Les éléments de
Sortie gardent leur propre bouton Télécharger en haut du volet, qui
demande alors s'il faut garder le fichier généré.

La visionneuse de photos en plein écran et la visionneuse de fichiers ont
aussi un bouton Télécharger dans le coin supérieur droit, à côté du bouton
de fermeture. Il enregistre le fichier déjà affiché, donc rien n'est
récupéré deux fois.

Le fichier est enregistré sous son nom d'origine : le nom donné à un
rapport ou un export généré, sinon le nom propre du fichier d'après son
chemin enregistré (sans dossiers), sinon le handle de l'enregistrement.

## Travailler avec de nombreux enregistrements <a id="working-with-many-records"></a>

### Sélectionner plusieurs enregistrements <a id="selecting-several-records"></a>

Cliquez sur une ligne pour la sélectionner. Ctrl/Cmd+clic ajoute ou
retire une ligne de plus, et Maj+clic sélectionne toutes les lignes entre
la dernière sur laquelle vous avez cliqué et celle-ci, aussi éloignées
soient-elles. Survoler la liste un instant affiche un rappel de ces
raccourcis.

Avec deux lignes sélectionnées, le volet de droite les montre côte à côte,
avec Fusionner, Supprimer et Étiquette au-dessus. Avec trois ou plus, il
liste la sélection (les 100 premières, puis combien d'autres) avec
Supprimer et Étiquette. Chacune est nommée comme dans son propre en-tête :
une personne par son nom, un événement par son type et sa date (par ex.
« Naissance : 1990 »).

### Sélectionner tout ce qu'affiche une liste <a id="selecting-everything-a-list-shows"></a>

Ctrl/Cmd+A (quand vous n'êtes pas en train de taper dans un champ)
sélectionne toutes les lignes de la liste : tout ce qu'affiche votre
recherche ou filtre actuel, ou la liste entière s'il n'y en a pas. Sur une
grande liste encore en chargement, le volet affiche « Sélection… 12 000
sur 48 000 » et la sélection se complète une fois toutes les lignes
arrivées.

C'est ainsi qu'on supprime ou étiquette tout ce que trouve un filtre :
filtrez, appuyez sur Ctrl/Cmd+A, puis Supprimer ou Étiquette.

### Supprimer de nombreux enregistrements <a id="deleting-many-records"></a>

La boîte de dialogue indique combien d'enregistrements elle va supprimer.
Au-delà de 500, elle demande d'abord votre mot de passe (sauf si vous vous
êtes connecté dans les 15 dernières minutes environ), comme garde-fou
contre la suppression par erreur du mauvais ensemble, par ex. un
Ctrl/Cmd+A avec le mauvais filtre.

Une grosse suppression affiche sa progression et ne peut pas être fermée
avant la fin. Avec Gramps Web API 3.25.0 ou ultérieur, elle s'exécute sur
le serveur en une seule modification. Sur les serveurs plus anciens, elle
procède par lots de 500 : si quelque chose échoue en cours de route, la
boîte de dialogue indique combien ont déjà été supprimés et la liste
montre ce qui reste.

Supprimer des lieux rattache tout lieu qu'ils englobaient au lieu le plus
proche qui existe encore, quel que soit le nombre supprimé d'un coup.

Comme toute suppression, elle
[ne peut pas être annulée depuis Gramps Connect](#no-undo-yet).

### Étiqueter de nombreux enregistrements <a id="tagging-many-records"></a>

L'étiquetage ajoute l'étiquette à chaque enregistrement sélectionné, un
par un. Au-delà de 50, la boîte de dialogue montre combien sont faits et
propose un bouton Annuler ; ce qui est déjà étiqueté le reste.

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
Un enregistrement supprimé ne peut pas non plus être récupéré depuis
Gramps Connect. Le serveur garde quand même chaque modification,
suppressions comprises, dans l'historique de l'arbre ; c'est pourquoi les
boîtes de dialogue de suppression disent « Cela ne peut pas être annulé
d'ici. » Voir [Feuille de route et limitations connues](Roadmap.fr) pour
l'état d'avancement.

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
