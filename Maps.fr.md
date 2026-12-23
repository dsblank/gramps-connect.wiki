<!-- translated-from-sha: edb952b19de3 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Maps) · [Deutsch](Maps.de) · [Español](Maps.es) · [Nederlands](Maps.nl) · [简体中文](Maps.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Cartes

Voyez où les évènements ont eu lieu, dessinez sur la carte, et posez
d'anciennes cartes sur le terrain réel.

![Les lieux de George VI sur la carte, puis « In context » ajoute ceux de tous les autres, zoom arrière sur l’Europe, passage à « Historical » et glissement de 1952 à 1553, où les frontières montrent le royaume de France et la Couronne de Pologne](images/maps.gif)

## Les évènements sur la carte <a id="events-on-the-map"></a>

La carte montre où ont eu lieu les évènements de votre arbre.

### Les listes filtrées ne masquent rien <a id="filtered-lists-dont-hide-anything"></a>

La carte et le graphique temporel couvrent toujours tout l'arbre. Chercher ou filtrer dans la liste des évènements, des lieux ou des médias ne réduit que cette liste : les marqueurs de la carte et les évènements du graphique restent tels quels, et effacer le filtre n'y change rien.

Il en va de même pour les diagrammes, y compris celui des relations. Un individu, une famille ou un ascendant absent d'une liste filtrée d'individus ou de familles s'affiche quand même avec son nom et ses dates.

### Des coordonnées dans n'importe quel format Gramps <a id="coordinates-in-any-gramps-format"></a>

La latitude et la longitude d'un lieu peuvent s'écrire sous toutes les
formes qu'accepte Gramps sur ordinateur : degrés décimaux (`42.6986`), degrés,
minutes et secondes (`42° 41′ 55″ N`, `N42º41'55"`), minutes décimales
(`42°41.92'N`) ou notation à deux-points (`42:41:55`). Chacune est placée
exactement là où Gramps la met, signes sud et ouest compris.

Les lettres de direction peuvent aussi être celles de la langue de votre
interface, comme Gramps sur ordinateur les lit dans sa langue : `O` pour ouest
en français, `O` pour est en allemand, `С`/`Ю`/`В`/`З` en russe,
`北纬`/`东经` en chinois, etc. Comme une même lettre peut signifier des
choses différentes selon la langue, elles sont lues dans la langue
actuellement choisie dans Gramps Connect. Les N, S, E et W anglais
fonctionnent toujours, dans toutes les langues.

### Ne montrer que les lieux de certaines années <a id="show-only-the-places-from-certain-years"></a>

Activez **Lieux avec événements en** au-dessus de la carte et faites glisser les deux extrémités de son curseur pour choisir une période. Seuls les lieux où il s'est passé quelque chose ces années-là restent sur la carte. Le fond de carte ne change pas.

## Cartes historiques <a id="historical-maps"></a>

Changez l'apparence de la carte pour qu'elle ressemble à la région à une
période historique, plutôt qu'à une carte moderne.

Choisissez **Historique** au-dessus de la carte, puis réglez l'**Année de la carte** avec son curseur ou en saisissant une année. Les frontières et les routes deviennent celles de cette année, ainsi que les [surcouches datées](#when-an-overlay-appears). Aucun lieu n'est masqué.

C'est indépendant de **Lieux avec événements en**, donc vous pouvez utiliser les deux : par exemple les lieux de 1850 à 1900 sur une carte de 1840.

L'année de la carte couvre les années des évènements qui y figurent. Quand vous sélectionnez un lieu dont les surcouches ont des dates plus anciennes ou plus récentes, elle va jusqu'à celles-ci.

## Surcouches de carte <a id="map-overlays"></a>

Une surcouche est quelque chose de dessiné sur la carte : la limite
d'une ferme familiale, un itinéraire parcouru par quelqu'un, ou un ancien
plan cadastral ou une photo posés sur leur emplacement réel.

### Les surcouches appartiennent à des lieux <a id="overlays-belong-to-places"></a>

Chaque surcouche appartient à au moins un lieu, et s'ajoute depuis la
section **Surcouches de carte** de ce lieu. Un même bouton propose de
dessiner une nouvelle surcouche ou d'en rattacher une existante.

Une surcouche peut appartenir à plusieurs lieux à la fois (une limite
ou un itinéraire qui en couvre plusieurs, par exemple). Elle ne peut
simplement pas être rattachée deux fois au même lieu.

### Partir d'un fichier de carte <a id="starting-from-a-map-file"></a>

Vous pouvez aussi partir d'un fichier de carte, comme la trace GPS d'une marche jusqu'à une tombe familiale, ou les limites d'une paroisse téléchargées depuis un site de cartographie. Dans la section Surcouches de carte du lieu, **+ → Téléverser un fichier de carte** choisit un ou plusieurs fichiers `.kml`, `.kmz`, `.geojson` ou `.gpx`.

Chaque fichier est conservé exactement tel que vous l'avez téléversé, dans
la liste Médias ordinaire du lieu, et une surcouche de carte en est
tirée à côté. C'est la surcouche qui est dessinée sur la carte et que
vous modifiez. Cela nécessite Gramps Web API 3.24 ou ultérieur pour
reconnaître les types de fichiers.

#### Fichiers de carte déjà dans votre arbre <a id="map-files-already-in-your-tree"></a>

Un fichier de carte déjà présent dans votre arbre (téléversé comme média
ordinaire, ou rattaché dans Gramps sur ordinateur) a plutôt un bouton **Créer
une surcouche de carte**. Il ajoute la nouvelle surcouche à chaque
lieu auquel le fichier est rattaché.

#### Ce qui est conservé du fichier <a id="whats-kept-from-the-file"></a>

Les surcouches gardent tout ce que contenait le fichier : noms,
descriptions, horodatages d'une trace GPS, formes en plusieurs parties, et
les couleurs propres au fichier quand il en définit. Les altitudes ne sont
pas conservées.

Les images contenues dans un fichier `.kmz`, comme une carte numérisée posée sur le terrain, sont laissées de côté, et un message vous le dit. Pour en montrer une sur la carte, ajoutez l'image à vos médias et placez-la comme [surcouche d'image](#image-overlays).

Une forme à laquelle le fichier n'a pas donné de couleur reste sans
couleur quand vous enregistrez dans l'éditeur de surcouches, donc elle
est toujours dessinée dans la couleur propre de la carte (qui change avec
les modes clair et sombre) jusqu'à ce que vous lui en choisissiez une.
L'éditeur l'affiche aussi dans cette couleur.

Une forme que l'éditeur ne peut pas modifier, comme une région trouée ou
dont le contour se croise lui-même, est affichée en pointillés et
enregistrée exactement telle quelle.

### Trouver le contour d'un lieu <a id="finding-a-places-outline"></a>

Vous pouvez mettre sur la carte les vraies limites d'un comté, d'un état, d'un pays ou d'un autre lieu sans chercher de fichier de carte. Ouvrez le lieu, et dans sa section Surcouches de carte choisissez **+ → Rechercher un contour**.

La fenêtre s'ouvre avec le nom du lieu déjà recherché, dans deux sources à la fois :

- **Atlas** : les comtés, états et territoires des États-Unis, avec toutes les versions de leurs limites. Voir [plus bas](#us-county-and-state-outlines-over-time).
- **Wikidata** : des lieux du monde entier. Ce sont en général les limites d'aujourd'hui, et c'est indiqué. Les comtés, états et pays en ont souvent un, mais pas la plupart des villes et des townships.

Chaque résultat dit de laquelle des deux il vient et de quand ou d'où il est, et ceux qui correspondent à l'emplacement de votre lieu viennent en premier. Si celui que vous voulez n'y est pas, saisissez un autre nom, et ajoutez un état ou un pays pour préciser.

Choisissez un résultat pour le voir dessiné, avec un point là où sont les coordonnées du lieu. **Ajouter le contour** le met sur le lieu, et le message qui suit a un **Annuler**.

Avant que vous n'en ajoutiez un, la fenêtre vous dit :

- quelles surcouches le lieu a déjà. Un contour venu de la même source est marqué **Déjà ajouté** et ne peut pas être ajouté deux fois.
- quand un contour ressemble à celui d'un autre lieu. Decatur Township, dans l'Indiana, est dans Marion County, donc choisir le contour de Decatur County, dans une autre partie de l'état, donne un avertissement. Vous pouvez quand même l'ajouter. Cette vérification ne connaît que les comtés et états des États-Unis, et demande que le lieu soit dans son comté ou son état dans votre arbre.
- quand les coordonnées du lieu ne sont pas à l'intérieur du contour.

Si aucune des deux sources n'a de contour, vous pouvez en [dessiner un](#drawing-and-editing) ou téléverser un fichier de carte.

### Contours des comtés et états américains au fil du temps <a id="us-county-and-state-outlines-over-time"></a>

Les comtés des États-Unis ont été divisés, fusionnés et renommés, certains des dizaines de fois, et les états sont issus de territoires bien plus vastes. Les contours de l'Atlas dans **Rechercher un contour** ont toutes les versions d'une limite, et changent avec l'année de la carte historique.

Celui qui porte le nom du lieu est suggéré, en s'aidant du type du lieu, de l'état où il se trouve ou de ses coordonnées pour distinguer les nombreux Washington et Jefferson. Si ce n'est pas celui que vous voulez, saisissez un nom ; un ancien nom marche aussi, donc « Cass, Georgia » trouve Bartow County.

L'aperçu montre comment les limites ont changé. Déplacez le curseur pour parcourir les versions, chacune avec ses dates et ce qui s'est passé (« CASS renamed BARTOW »). **Ajouter le contour** les ajoute alors toutes au lieu, dans une seule surcouche.

Pour le voir, ouvrez le lieu sur la carte, passez celle-ci en Historique et changez l'année. Une carte qui ne montre pas une année particulière a la dernière version.

Le contour d'un état commence par le territoire ou la république qu'il était avant, donc l'Iowa commence comme Territoire de l'Iowa, qui allait jusqu'au Canada. Les territoires divisés ou renommés ont leur propre contour : essayez « Dakota Territory », « Northwest Territory », « Orleans Territory » ou « Louisiana Purchase ».

Bon à savoir :

- Les états et territoires commencent en 1783, à la fin de la guerre d'Indépendance. Il n'y a pas de contour des colonies britanniques dans leur ensemble, mais beaucoup de comtés coloniaux y sont, certains dès les années 1630.
- Les contours viennent de l'[Atlas of Historical County Boundaries](https://publications.newberry.org/ahcb/) de la Newberry Library. Il s'arrête en 2000, donc les changements et comtés plus récents n'y sont pas.
- Ils sont simplifiés, et en général à moins de 80 mètres environ des contours détaillés de l'Atlas. C'est suffisant pour voir dans quel comté se trouvait une ville, mais pas pour décider de quel côté d'une ligne se trouvait une maison.
- Ils sont téléchargés depuis [un site sur GitHub](https://github.com/dsblank/historical-county-outlines), qui apprend seulement quel contour vous regardez.

### Parcelles du cadastre américain <a id="us-land-survey-parcels"></a>

Les concessions de terres et beaucoup d'actes aux États-Unis ne donnent pas d'adresse. Ils décrivent une ferme par sa place dans l'arpentage du gouvernement : « the NW¼ of the SW¼ of Section 14, Township 5 North, Range 5 East of the 3rd Principal Meridian ». Vous pouvez en faire un contour sur la carte.

Ouvrez le lieu de la ferme, et dans sa section Surcouches de carte choisissez **+ → Parcelle du cadastre américain**. Collez la description, ou remplissez vous-même l'état, le township, le range, la section et la partie. L'état est rempli pour vous quand le lieu de la ferme se trouve dans un état. Le dessin montre la parcelle dans sa section, avec un point là où sont les coordonnées du lieu, et **Ajouter le contour** la met sur le lieu.

- **La partie** est un quart ou une moitié, ou plusieurs, comme l'acte les écrit : « SE¼ », « NW¼ SW¼ » (le quart nord-ouest *du* quart sud-ouest), « N½ SE¼ » ou « Lot 3 ». Laissez-la vide pour toute la section, et laissez aussi la section vide pour tout le township.
- **Le méridien** apparaît quand un état a plus d'un township avec les mêmes numéros. Si ni la description ni les coordonnées du lieu ne disent lequel c'est, c'est vous qui choisissez.
- **Ajouter une autre parcelle** est pour une ferme faite de plusieurs. Elles sont ajoutées ensemble dans une seule surcouche. Une description qui en nomme plus d'une n'est lue que jusqu'à la première, donc ajoutez les autres une à une.
- Si le lieu n'a pas de coordonnées, elles sont placées au milieu de la première parcelle, sauf si vous décochez cette option.

Le message qui suit a un **Annuler**, qui retire le contour et les coordonnées qu'il a remplies. Sur la carte, le panneau Surcouches montre chaque parcelle avec la description que vous avez collée.

Bon à savoir :

- Les contours viennent du [Bureau of Land Management](https://gis.blm.gov/arcgis/rest/services/Cadastral/BLM_Natl_PLSS_CadNSDI/MapServer), qui reçoit le township et la section que vous cherchez, mais rien d'autre de votre arbre.
- À beaucoup d'endroits, il n'a que des sections entières. Un quart ou une moitié est alors calculé en divisant la section en parts égales, et marqué **Approximatif**.
- Un lot numéroté n'est trouvé que là où le Bureau a son contour. Sinon, vous pouvez ajouter la section entière.
- C'est l'arpentage tel qu'il est cartographié aujourd'hui, qui peut différer un peu de l'original. Ne vous en servez pas pour trancher une question de limites.
- 30 états ont été arpentés ainsi. Les treize colonies d'origine, le Texas, le Kentucky, le Tennessee et quelques autres ne l'ont pas été, ni les terres décrites par leurs angles et leurs voisins (« beginning at a white oak… »).

### Dessiner et modifier <a id="drawing-and-editing"></a>

L'éditeur de dessin place des lignes, des formes et des images. Une
description est obligatoire avant de pouvoir enregistrer une
surcouche.

### Surcouches d'image <a id="image-overlays"></a>

Faites glisser les quatre coins d'une image indépendamment (déformation
libre) pour l'aligner sur le terrain réel. Chaque surcouche d'image a
sa propre opacité et son propre ordre d'empilement, qui décide laquelle
passe dessus quand plusieurs se chevauchent, comme une ancienne carte du
comté sous un relevé plus détaillé d'une commune.

Une image qui vient d'être ajoutée porte d'abord le nom de sa description de média, celui sous lequel le panneau Surcouches la liste. Changez-le ou effacez-le dans le champ du nom de la surcouche.

### Le panneau Surcouches <a id="the-overlays-panel"></a>

Une fois enregistrée, un panneau en direct sur la carte liste chaque
surcouche, région dessinée et ligne (un itinéraire ou une trace GPS)
du lieu ouvert *et* de tout ce qu'il englobe. Ouvrir un État affiche sa
propre surcouche à côté de celles de chacun de ses comtés.

Si le niveau inférieur n'a pas de surcouche propre (par exemple un
pays dont les régions n'ont pas de contour mais dont les divisions plus
petites en ont), le panneau continue de descendre jusqu'à trouver un
nombre raisonnable de surcouches ou à manquer de lieux.

Dans le panneau, vous pouvez :

- masquer n'importe quelle surcouche,
- essayer une autre opacité pour le reste de la session, un moyen rapide
  de comparer une carte moderne à une ancienne sans toucher aux réglages
  enregistrés,
- cliquer sur une surcouche pour amener la carte à son étendue
  complète.

Baisser l'opacité d'une région dessinée jusqu'à 0 % ne laisse que son contour, ce qui aide quand plusieurs contours se recouvrent (un pays, ses états et leurs comtés) et que les remplissages masqueraient la carte en dessous.

Les images sont listées en premier, puis les régions dessinées, puis les lignes. Les régions et les lignes suivent l'ordre dans lequel elles sont dessinées sur la carte : d'abord le lieu ouvert, puis les lieux qu'il contient, niveau par niveau (un pays, puis ses états, puis leurs comtés).

Chaque ligne montre le nom propre de l'élément. Les fichiers de carte téléversés n'ont souvent pas de nom sur leurs formes, donc un élément sans nom utilise la description de média de sa surcouche (par exemple « Indiana 1817 »). Si un fichier a plusieurs éléments sans nom, ils sont numérotés : « Indiana 1817 (1) », « (2) » et ainsi de suite.

La forme ou l'image d'un lieu enfant se dessine au-dessus de celle de son
parent, si bien qu'une petite surcouche ne disparaît jamais sous une
plus grande qui l'englobe.

### Quand une surcouche apparaît <a id="when-an-overlay-appears"></a>

Les formes et les images suivent l'année de la carte historique de façons différentes :

- **Une forme** (une région, une ligne ou un point) peut avoir ses propres années. Sélectionnez-la dans l'éditeur de dessin et remplissez **Années d'affichage** : une année, ou une période comme « de 1850 à 1880 ». Si le champ reste vide, la forme s'affiche toujours.
- **Une image** suit la date du nom du lieu auquel elle appartient. Une carte ancienne sur un lieu dont le nom est daté de 1850 à 1880 ne s'affiche que ces années-là, et sur un lieu sans date elle s'affiche toujours.

Des images d'époques différentes au même endroit ont besoin chacune de leur propre fiche de lieu (une pour le nom de l'époque du comté, une pour celui de l'époque du township, par exemple), car la date est portée par le nom du lieu.

Le panneau Surcouches donne les années à côté de chaque élément, et dit « masqué pour l'instant » pour celui qui n'est pas sur la carte à cause d'elles. Toutes les versions d'[une limite qui a changé](#a-boundary-that-changed-over-time) partagent une seule ligne, qui donne les années, et l'ancien nom éventuel, de la version affichée sur la carte.

#### Une limite qui a changé au fil du temps <a id="a-boundary-that-changed-over-time"></a>

Une seule surcouche peut contenir toutes les versions d'une limite. Donnez à chaque version le même nom et ses propres années, et la carte montre celle de son année. L'année où une limite a changé, c'est la nouvelle. Une carte qui ne montre pas une année particulière a la dernière version.

Les fichiers de carte dont les formes ont déjà des dates, comme ceux de l'[Atlas of Historical County Boundaries](https://publications.newberry.org/ahcb/), fonctionnent ainsi dès que vous les téléversez. Un état entier est une très grande surcouche, donc pour les comtés américains il est plus simple de [les ajouter un par un](#us-county-and-state-outlines-over-time).

### Coordonnées remplies pour vous <a id="coordinates-filled-in-for-you"></a>

Un lieu n'a pas besoin de latitude ni de longitude avant de recevoir une surcouche. Enregistrer un dessin, téléverser un fichier de carte, rattacher une surcouche existante ou ajouter un contour trouvé les remplit quand le lieu n'en a pas, avec le centre de la surcouche. Ajouter des [parcelles du cadastre américain](#us-land-survey-parcels) utilise le centre de la première. Un lieu créé seulement pour porter les limites d'une ferme ou un itinéraire se retrouve ainsi sur la carte sans que vous ayez à chercher où il est.

Pour une limite qui a changé au fil du temps, c'est le centre de la dernière version. Retirer un contour avec **Annuler** efface aussi les coordonnées qu'il avait remplies.

Quand plusieurs lieux partagent une surcouche, chacun est légèrement
décalé autour de ce centre, pour qu'ils restent des marqueurs distincts.
Les coordonnées existantes ne sont jamais écrasées.

## Une image de carte dans le panneau d'un lieu <a id="a-map-picture-in-a-places-side-panel"></a>

Un lieu avec des coordonnées montre sous son nom, dans le panneau latéral, une petite image de carte avec une épingle à l'endroit exact, pour que vous voyiez où il est sans ouvrir la carte. Cliquez sur l'image pour y ouvrir le lieu.

Le zoom de l'image convient au type du lieu, comme sur le tableau des preuves : un pays montre le pays entier, une ville ses rues. Un lieu sans type, ou avec un type personnalisé, est montré à peu près à l'échelle d'une ville. Un lieu sans coordonnées est montré au milieu de ses [surcouches de carte](#map-overlays). Sans l'un ni l'autre, il n'y a pas d'image.

### Images d'un lieu avec des surcouches <a id="pictures-of-a-place-with-overlays"></a>

Quand le lieu a des surcouches de carte (une carte ancienne posée dessus, ou un contour dessiné autour), l'image les montre et se cadre sur elles, en agrandissant ou réduisant autant qu'il faut pour les faire tenir, au lieu d'utiliser le type du lieu. L'épingle reste à l'endroit du lieu, au milieu, donc une surcouche nettement décalée d'un côté fait un peu plus réduire l'image.

Cela vaut pour ces petites cartes partout où elles apparaissent : le panneau latéral, les tuiles de la hiérarchie des lieux, Les lieux dans le temps, le tableau des preuves, et la carte d'un article, du blog ou non. Une image est dessinée une fois par visite ; après avoir changé une surcouche, rechargez pour voir la nouvelle image.

## Une carte des lieux contenus dans un lieu <a id="a-map-of-the-places-inside-a-place"></a>

Un lieu qui en contient d'autres montre plutôt une carte de ceux-ci : une épingle pour chacun de ceux qui ont des coordonnées, avec l'endroit du lieu lui-même (quand il en a un) sous forme d'anneau bleu. Elle est dans le panneau latéral du lieu, et au-dessus des tuiles quand vous ouvrez le lieu dans la hiérarchie des lieux. Les épingles montrent seulement où sont les lieux ; cliquez sur l'image pour ouvrir le lieu sur la carte.

La carte s'ajuste aux épingles, mais ne s'agrandit pas plus que ce dont a besoin le plus étendu des lieux : un comté dont une seule ville a des coordonnées montre quand même l'étendue du comté, pas une seule rue.

Une ligne sous la carte vous dit ce qui manque ou paraît étrange :

- combien de lieux n'ont pas de coordonnées, pour que vous sachiez quoi remplir ;
- tout lieu très éloigné de tous les autres, ce qui est souvent une coordonnée saisie avec le mauvais signe (une ville de l'Indiana qui atterrit en Chine) ;
- au-delà de 300 lieux, les épingles sont omises et la carte montre seulement la zone qu'ils couvrent.

## Rechercher un lieu sur Wikidata <a id="looking-up-a-place-on-wikidata"></a>

Ajouter un nouveau lieu demande d'abord comment vous voulez l'ajouter :
manuellement ou depuis Wikidata. Wikidata ouvre tout de suite la
recherche ; manuellement mène directement aux champs habituels. Modifier
un lieu *existant* propose plutôt la recherche Wikidata sous forme de
bouton.

### Ce que remplit une recherche <a id="what-a-lookup-fills-in"></a>

Cherchez par nom et confirmez une correspondance. Gramps Connect remplit
les coordonnées du lieu et crée ou relie d'un coup toute sa hiérarchie de
lieux englobants (ville, comté, État, pays), chacun avec ses propres
coordonnées, au lieu que vous créiez et reliiez chaque niveau à la main.

Les coordonnées que le lieu a déjà sont conservées. Quand celles de Wikidata sont différentes, l'écran de confirmation propose sous le lieu une case pour remplacer les coordonnées, décochée par défaut.

### Trouver le bon lieu dans les résultats <a id="finding-the-right-place-in-the-results"></a>

La recherche cherche d'abord les lieux dont le nom, ou l'un de leurs autres noms sur Wikidata, *commence par* ce que vous avez saisi. Saisir un identifiant Wikidata comme `Q2161311` trouve exactement ce lieu.

Quand aucun lieu ne commence par ce que vous avez saisi, comme avec « Hamilton Indiana » (la ville s'appelle simplement « Hamilton »), la recherche recommence plus largement. Elle cherche les lieux dont le nom *ou la description* contient vos mots, donc « town in Indiana » compte. Une note au-dessus des résultats dit quand cela s'est produit. Cette recherche plus large ne donne que ce dont Wikidata a les coordonnées, ce qui écarte les personnes et les films, mais aussi tout lieu qui n'a pas encore d'emplacement sur Wikidata. Elle se lance quand vous cessez de saisir, pas à chaque lettre.

Chaque recherche ramène jusqu'à 50 correspondances, les plus pertinentes d'abord : les lieux qui portent exactement le nom saisi, puis les autres lieux. Les mots saisis en plus du nom qui figurent dans la description d'un résultat le font monter aussi. Dans chaque groupe, les résultats gardent l'ordre de Wikidata.

Les correspondances qui ne sont pas des lieux (personnes, noms de famille, films, équipes sportives) sont masquées, d'après la façon dont Wikidata les décrit (« town in Indiana » est un lieu, pas « British racing driver »). Le compte sous la liste dit combien ont été masquées ; le bouton à côté les ramène, au cas où un lieu serait décrit d'une façon qui n'en a pas l'air. Cela ne fonctionne que pour les descriptions en anglais : une recherche dans une autre langue ne masque rien.

Quand Wikidata a d'autres correspondances, un bouton **Plus de résultats** sous la liste va chercher les 50 suivantes et les classe parmi celles déjà affichées.

### Pages d'homonymie <a id="disambiguation-pages"></a>

Certaines correspondances de Wikidata sont des pages d'homonymie et non des lieux, comme « Richland Township, Indiana », qui dit seulement que treize townships de l'Indiana portent ce nom. Elles sont toujours listées, avec une pastille **Homonymie**, même quand ce qui n'est pas un lieu est masqué.

En choisir une ne construit pas de lieu à partir d'elle. La liste passe aux lieux vers lesquels sa page Wikipédia renvoie, chacun avec le nom complet de son article (« Richland Township, Benton County, Indiana ») et une courte description, les plus pertinents d'abord. Choisissez le bon pour continuer comme d'habitude. **Ouvrir la page** montre la page Wikipédia elle-même, et **Retour aux résultats** revient à la recherche.

La page Wikipédia utilisée est celle de la langue de recherche quand elle existe, sinon l'anglaise. Les liens vers une page d'homonymie plus large sont conservés pour que vous puissiez les ouvrir à leur tour. Les autres liens, comme l'état ou « U.S. state », descendent en bas de la liste ou sont masqués avec ce qui n'est pas un lieu.

### Noms et titres depuis Wikidata <a id="names-and-titles-from-wikidata"></a>

Chaque lieu reçoit seulement son propre nom (« Indianapolis »), jamais
toute la hiérarchie, pour que les titres de lieu automatiques l'affichent
correctement dans n'importe quel format de lieu des **Préférences**. Son
titre enregistré est écrit dans le format de lieu actif, il se lit donc de
la même façon quand les titres automatiques sont désactivés.

Les noms sont pris dans la langue du format de lieu actif, ou dans la
langue de l'interface quand ce format n'en a pas. Chaque autre langue
utilisée par vos formats de lieu est ajoutée comme nom alternatif, quand
Wikidata a un nom différent dans cette langue, si bien que passer à un
format allemand affiche « München » plutôt que « Munich ». La recherche se
fait aussi dans cette première langue. Une langue pour laquelle Wikidata
n'a pas de nom se rabat sur un nom neutre ou anglais.

### Reconnaître les lieux déjà dans votre arbre <a id="recognizing-places-already-in-your-tree"></a>

Avant toute création, chaque niveau de la hiérarchie est comparé à votre arbre. Un lieu déjà lié à cette fiche Wikidata est marqué **Existant**. Sinon, un lieu du même nom est proposé comme **Correspondance possible**, que vous pouvez accepter ou refuser avec **Mauvaise correspondance, en créer un nouveau**. L'accepter lie le lieu à Wikidata, donc la recherche suivante le trouve comme Existant.

Les noms comparés comprennent les autres noms que Wikidata donne à un lieu, comme « KY » pour le Kentucky et « USA » pour les États-Unis, si bien qu'un arbre qui utilise des abréviations correspond quand même au lieu de recevoir un second Kentucky.

Quand le lieu que vous cherchez est déjà dans d'autres lieux, ces lieux englobants sont examinés d'abord, avec leurs autres noms aussi, et sans tenir compte des majuscules ni de la ponctuation : « Washington DC » correspond à « Washington, D.C. ». Ce n'est qu'ensuite que le reste de l'arbre est cherché, et là le nom doit correspondre exactement.

### Les lieux réutilisés reçoivent d'abord le lieu englobant confirmé <a id="reused-places-get-the-confirmed-parent-first"></a>

Un niveau marqué **Existant** est réutilisé tel quel, mais appliquer la recherche s'assure qu'il est dans le niveau au-dessus, et met ce lieu englobant *en premier* dans sa liste. Les titres suivent le premier lieu englobant sans date, donc cela corrige un comté existant qui était aussi lié au mauvais état (« Benton County, MO » pour une ville de l'Arkansas).

Les autres lieux englobants qu'il avait sont conservés après celui qui est confirmé, et non retirés, car ils peuvent être voulus, comme un changement de limites daté. Retirez un lieu indésirable dans la liste **Lieux englobants** de ce lieu.

### Remplacer le nom d'un lieu par celui de Wikidata <a id="replacing-a-places-name-from-wikidata"></a>

Rechercher un lieu qui a déjà un nom ne change jamais ce nom tout seul :
il peut être volontairement différent de celui de Wikidata (« La ferme de
mamie près d'Indianapolis »). Quand le nom existant diffère du lieu
choisi, l'écran de confirmation propose une case **Remplacer le nom « … »
par « … »** sous le lieu lui-même (décochée par défaut).

La cocher donne au lieu le nom de Wikidata et un nouveau titre dans le
format de lieu actif. L'ancien nom n'est pas perdu : il est conservé comme
nom alternatif, donc il apparaît toujours dans la recherche et dans la
liste des noms du lieu.

Le nouveau nom prend la langue de l'ancien (en général aucune) et non celle de Wikidata, pour que les titres le montrent à la place de l'ancien. Le nom de Wikidata est aussi conservé comme autre nom dans sa propre langue. Les lieux dont le nom a été remplacé avant que cela ne fonctionne ainsi se corrigent avec **Outils > Corriger les langues des noms de lieux…** (voir [Modèle de données et édition](Data-Model-and-Editing.fr#fixing-place-name-languages)).

### Contours depuis Wikidata <a id="outlines-from-wikidata"></a>

Quand Wikidata a un contour pour le lieu, l'écran de confirmation a dessous une case **Ajouter son contour à la carte**, cochée par défaut. Un état ou un pays ajouté ainsi montre ses vraies limites sur la carte au lieu d'une simple épingle, comme une surcouche dessinée à la main. Si des lieux englobants sont créés aussi et ont des contours, une autre case ajoute les leurs.

Un lieu qui a déjà une surcouche de carte dit laquelle, et la case est décochée au départ, pour que vous n'en ayez une deuxième que si vous le voulez. S'il a déjà ce même contour, il n'y a pas de case.

Le contour du lieu est ajouté quand vous enregistrez le lieu, et une ligne de l'éditeur le dit jusque-là, avec **Ne pas l'ajouter** si vous changez d'avis. Abandonner la modification n'ajoute rien à ce lieu. Les nouveaux lieux englobants sont différents : **Appliquer** les crée tout de suite, avec leurs contours.

Vous n'avez pas à refaire une recherche du lieu seulement pour son contour : utilisez [Rechercher un contour](#finding-a-places-outline).

Chaque contour est rempli d'une couleur : une teinte par type de lieu
(pays, État, comté, ville, ...), pour que chaque comté se lise comme de la
même famille à côté du contour d'un État, nuancée selon l'ID Wikidata du
lieu pour que des lieux voisins du même type restent distincts. Le contour
porte le nom du lieu, à la fois dans la description média de la
surcouche et dans le panneau Surcouches.
