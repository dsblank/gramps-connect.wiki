<!-- translated-from-sha: 4c5154d9ffa5 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Citations) · [Deutsch](Citations.de) · [Español](Citations.es) · [Nederlands](Citations.nl)*
<!-- wiki-i18n:available-in:end -->

# Citations

Comment Gramps Connect écrit une citation sous forme de texte, comment une citation copiée d'un site web devient une source et une citation, et comment créer vos propres modèles. Le (i) entouré à côté de **Citation mise en forme**, sur une citation ou une source, ouvre cette page.

Un **modèle de citation** fait deux choses. Il *écrit* une citation à partir des champs de la source et de la citation, et il *lit* une citation collée d'un site web pour la répartir dans ces champs. Un seul modèle par site web fait les deux, donc en ajouter un apprend à Gramps Connect à afficher et à reconnaître les citations de ce site.

## Ce que vous voyez <a id="what-you-see"></a>

### Citation mise en forme <a id="formatted-citation"></a>

Une citation sélectionnée commence par **Citation mise en forme** : sa source écrite comme une référence, avec la page, la date et le niveau de confiance sur la ligne en dessous, comme Gramps imprime les notes de fin d'un rapport :

```
Smith, John, "Parish Registers", London, 1890, (PR)
    p. 12 - 1 May 1890 [High]
```

Une source montre la même première ligne sous **Source mise en forme**. **Copier** met le texte dans le presse-papiers, prêt à coller dans un récit, une note ou un e-mail. Il copie ensemble le texte mis en forme et le texte brut : un traitement de texte ou un e-mail garde les italiques et le gras, et partout ailleurs on obtient les mots seuls. Les dates suivent le format de date de l'arbre (Préférences > **Dates**).

### Écrite avec un modèle, ou telle que collée <a id="written-with-a-template-or-as-pasted"></a>

Le texte d'une citation vient de l'une de ces deux façons :

- **Avec un modèle** : écrit à partir des champs de la source et de la citation. Il suit toute modification ultérieure de ces champs.
- **Tel que collé** : le texte d'où la citation a été collée, affiché exactement comme il était (voir [Tel que collé](#as-pasted)).

La première de ces règles qui s'applique décide :

1. Un choix fait **seulement pour cette citation** (un modèle, ou Tel que collé).
2. Un modèle choisi pour **cette source**, et donc pour toutes ses citations.
3. Une citation qui a un texte collé et pour laquelle rien n'est choisi s'affiche **telle que collée**.
4. Le modèle réglé pour le **genre** de la source, c'est-à-dire le type de média de son dépôt, dans les Préférences (voir [Un modèle pour chaque genre de source](#a-template-for-each-kind-of-source)).
5. Le **Modèle d'affichage par défaut** de l'arbre, dans les Préférences.

Une courte ligne grise sous le texte dit toujours lequel c'est :

| La ligne dit | Signification |
|---|---|
| Tel que collé : affiché exactement comme saisi, pour cette citation seulement. | la citation s'affiche avec son texte collé |
| Écrit avec le modèle de l'arbre (Ancien). | rien n'a été choisi pour elle ni pour sa source |
| Écrit avec le modèle Find a Grave, défini pour cette source. | sa source a choisi un modèle |
| Écrit avec le modèle Journal, défini pour les sources de type Journal. | rien n'a été choisi, et l'arbre règle un modèle pour le genre de sa source |
| Écrit avec le modèle Find a Grave, défini pour cette seule citation. | cette citation a choisi le sien |
| Réglé sur « … » pour cette source, que cet arbre n'a pas ; … | le modèle nommé là a été renommé ou supprimé, donc c'est celui de son genre, ou à défaut celui de l'arbre, qui sert |

### Les dates des citations dans les listes <a id="citation-dates-in-lists"></a>

La liste des citations a une colonne **Date**, la date enregistrée sur chaque citation (par exemple celle de l'acte dans un registre), affichée dans le format de date de l'arbre. Cliquez sur son en-tête pour trier selon elle.

Le **Référencé par** d'une source liste ses citations avec leur page et leur date, donc plusieurs citations de la même source se distinguent facilement. Le titre de la source n'est pas repris sur ces lignes, puisque c'est l'enregistrement que vous regardez. Les citations listées ailleurs sous **Référencé par** (sur une note ou un média) montrent leur date après le titre de la source et la page.

### Le niveau de confiance <a id="confidence"></a>

Quand vous modifiez une citation, **Niveau de confiance** est une liste des cinq niveaux de Gramps : très bas, bas, normal, élevé et très élevé. Une nouvelle citation commence à Normal, comme dans Gramps sur ordinateur. Normal est omis du texte mis en forme, et tout autre niveau s'affiche entre crochets après la page et la date.

### Qui peut la changer <a id="who-can-change-it"></a>

Tous ceux qui peuvent voir une citation voient son texte mis en forme, **Copier** et ce (i). **Modèle**, **Coller son texte** et le collage d'une nouvelle citation modifient des enregistrements, donc ils n'apparaissent que pour ceux qui en ont le droit (éditeurs, propriétaires et administrateurs). Le modèle d'affichage par défaut, les modèles propres à l'arbre, les éléments de citation, la façon dont les citations collées sont reconnues et les modèles par genre de source sont des réglages de l'arbre, dans l'onglet **Citations** des Préférences : tout le monde peut les voir, et un propriétaire ou un administrateur de l'arbre peut les changer.

## Coller une citation d'un site web <a id="pasting-a-citation-from-a-website"></a>

### Coller une citation <a id="paste-a-citation"></a>

Des sites comme FamilySearch et Find a Grave vous donnent une citation toute faite (« Copy Citation »). Pour en faire une source et une citation :

- Dans l'éditeur d'une nouvelle citation, cliquez sur **Coller une citation…** en haut (« Copiée depuis un site web ? Collez-la pour remplir ceci. »). L'éditeur s'ouvre depuis **Ajouter une citation** dans la liste des citations, depuis le menu Ajouter, ou depuis le **+** des Citations d'un enregistrement > **Créer une citation**.
- Ou bien, dans le **+** des Citations d'un enregistrement, choisissez **Coller une citation…** à côté de **Créer une citation**.

Collez la citation dans le champ. Rien n'est encore marqué ; la ligne sous le champ dit à quoi elle ressemble (voir plus bas).

### Marquer ses éléments <a id="marking-its-elements"></a>

Le texte collé fonctionne comme un surligneur : vous marquez chaque morceau avec l'[élément de citation](#citation-elements) qu'il est, comme **Titre**, **Adresse web** ou **Ce qu'est l'enregistrement**. Les marques de la source sont bleues et celles de la citation orange, chacune avec le nom de son élément au-dessus.

- **Marquer un morceau** : sélectionnez-le, puis cliquez sur son élément dans la barre d'outils. Les espaces et virgules aux deux bouts de la sélection sont laissés de côté.
- **Changer une marque** : cliquez à l'intérieur, puis choisissez un autre élément ou **Retirer la marque**. Chaque élément ne contient qu'un morceau, donc le marquer à nouveau le déplace.
- **Modifier le texte** directement dans le champ. Les marques suivent : saisir du texte dans une marque l'agrandit, en saisir avant la déplace, et une modification à cheval sur son bord la retire.
- **Effacer les marques** repart de zéro.

### Ressemble à, et Découper en éléments <a id="looks-like-and-split-into-elements"></a>

Quand vous collez ou saisissez, la ligne sous le champ dit à quel modèle le texte ressemble, par exemple **Ressemble à Find a Grave 23 %**. Le pourcentage est la part du texte que couvrent les mots propres à ce modèle. Rien n'est marqué avant que vous cliquiez sur **Découper en éléments**, qui marque le texte comme ce modèle le lit. Cliquer à nouveau après une modification refait le marquage.

La liste a jusqu'à trois groupes :

- **De vos citations précédentes** : **Comme** une de vos citations précédentes, quand l'une convient (voir plus bas). Elle est choisie en premier, avant tout modèle.
- **Reconnue** : le modèle sous lequel elle a été reconnue (un au plus), et **Texte brut**. Texte brut est choisi quand aucun modèle n'est reconnu : vous marquez les morceaux à la main. Le choisir et cliquer sur Découper en éléments retire les marques d'un modèle.
- **Convient aussi** : tous les autres modèles qui conviennent au texte, à choisir à la main quand la supposition est fausse ou absente. Le modèle d'affichage par défaut de l'arbre vient ici en premier ; pour un texte copié d'un rapport de Gramps, c'est en général Ancien.

Quand le texte a un retour à la ligne, comme souvent un texte copié d'un rapport, il est pris comme l'endroit où finit la source et où commence la citation.

### Marquée comme une citation précédente <a id="marked-like-an-earlier-citation"></a>

Un texte copié du site d'un même service d'archives est présenté chaque fois de la même façon, mais ses morceaux contiennent souvent leurs propres virgules (« Drents Archief, Assen, access number 1100.18, inventory number 1862, ... »), donc aucun modèle ne peut savoir où l'un finit et où commence le suivant. Une fois que vous en avez marqué une à la main et l'avez enregistrée, la suivante n'en a plus besoin.

Quand le texte collé commence comme une citation collée plus tôt (jusqu'à sa première virgule), et que les deux se découpent en autant de morceaux à leurs virgules et points-virgules, **Ressemble à** propose **Comme Drents Archief, Assen** (d'après le service d'archives de la citation précédente, ou sa source). **Découper en éléments** marque alors chaque élément sur autant de morceaux que la dernière fois. C'est la plus récente de ces citations qui sert ; si ses marques commençaient ou finissaient au milieu d'un morceau, elle ne peut pas être suivie et les modèles habituels sont proposés à la place.

### Comment un modèle est reconnu <a id="how-a-template-is-recognised"></a>

Presque n'importe quel texte convient vaguement à un modèle, car les virgules, guillemets et crochets comptent comme ses propres mots. Un modèle n'est reconnu, et choisi sans rien demander, que si ces trois conditions sont remplies :

1. ses propres mots forment au moins **5 %** du texte (**Mots fixes nécessaires**) ;
2. c'est au moins **3 fois** la part du modèle suivant qui découpe le texte autrement (**Avance sur le modèle suivant**) : un modèle écrit pour une citation dépasse nettement les autres, alors qu'un modèle qui ne convient que vaguement a des rivaux proches ;
3. il ne découpe le texte que d'une seule façon.

Les deux nombres sont dans l'onglet Citations des Préférences. Les modèles qui conviennent sans être reconnus sont quand même proposés sous **Convient aussi**.

### L'enregistrer <a id="saving-it"></a>

Sous le texte, deux cadres montrent où va chaque chose : la **Source** et la **Citation**. Si l'arbre a déjà une source avec le titre marqué (sans tenir compte des majuscules), le cadre dit **Déjà dans votre arbre** avec son ID, et la nouvelle citation y est ajoutée ; rien ne change sur cette source. **Créer plutôt une nouvelle source** les garde séparées. Collez dix citations de Find a Grave et vous obtenez une seule source « Find a Grave » avec dix citations.

Il en va de même pour le **Site web ou centre d'archives** marqué : quand l'arbre a un dépôt de ce nom, le cadre de la source dit **déjà dans votre arbre** avec son ID, et une nouvelle source est liée à ce dépôt plutôt qu'à un second du même nom.

**Continuer** remplit l'éditeur de citation : la source (existante, ou nouvelle et montrée comme telle), la page, la date et les attributs. Le texte collé est gardé sur la citation, dans son attribut **Citation text**. Enregistrer l'éditeur crée la citation, et s'il le faut la nouvelle source et le nouveau dépôt, en un seul changement que l'Historique peut annuler. Une citation commencée depuis le **+** d'un enregistrement est aussi liée à celui-ci.

### Corriger plus tard une citation collée <a id="fixing-a-pasted-citation-later"></a>

Sur une citation qui a un texte collé, **Modifier le texte collé** ouvre la même boîte de dialogue avec ses éléments enregistrés de nouveau marqués (seul le texte est gardé ; les marques sont retrouvées d'après les champs enregistrés). Un champ modifié depuis, et qui n'est donc plus dans le texte, n'est simplement pas marqué. **Coller son texte** fait la même chose sur une citation qui n'en a pas.

**Enregistrer** écrit les changements en une seule étape, avec un avis qui a un Annuler :

- Un élément que vous démarquez est vidé ; un champ que le texte n'a jamais eu (modifié depuis, ou ajouté à la main) est laissé tranquille.
- Marquer un autre titre de source déplace la citation vers cette source, ou vers une nouvelle. L'ancienne source ne change jamais, puisque d'autres citations peuvent l'utiliser.
- Vider le texte le retire, et la citation revient au modèle de sa source.

### Quand un modèle l'écrit exactement <a id="when-a-template-writes-it-exactly"></a>

Sous une citation affichée telle que collée, quand un modèle écrit le même texte à partir des champs de la citation, une ligne le dit : « **Find a Grave** écrit cette citation exactement telle que collée. » **L'utiliser pour toutes les citations de …** règle ce modèle pour la source et fait que cette citation le suive, en un seul changement avec un Annuler ; **seulement cette citation** le règle pour celle-ci. Le texte collé reste sur la citation dans les deux cas.

## Choisir un modèle <a id="choosing-a-template"></a>

### Le modèle d'affichage par défaut <a id="the-default-display-template"></a>

Préférences > **Citations** > **Modèle d'affichage par défaut** règle le modèle qu'utilisent toutes les citations, sauf si elles ou leur source en ont choisi un autre. Il ne décide que de la façon dont les citations s'affichent : la lecture d'une citation collée essaie tous les modèles. Il correspond à la préférence de Gramps sur ordinateur pour la mise en forme des citations, que Gramps utilise pour les notes de fin des rapports, et **Importer depuis Gramps sur ordinateur…** la lit dans votre `gramps.ini`.

Les choix sont groupés : ceux qui sont **propres à Gramps** (Ancien, Amélioré), ceux **de cet arbre**, les **Sites web** et **Général**. La description sous le choix dit ce qu'est le modèle choisi, et quelques citations de l'arbre lui-même y sont écrites, pour que vous voyiez la différence avant d'appuyer sur **Enregistrer**.

### Ancien et Amélioré <a id="legacy-and-enhanced"></a>

**Ancien**, le modèle par défaut, est celui que fournit Gramps :

```
Author, "Title", Publication info, (Abbreviation)
    Page - Date [Confidence]
```

Les champs vides sont omis avec leurs virgules, et le niveau de confiance n'apparaît que s'il n'est pas Normal.

**Amélioré**, de l'addon CiteEnhanced de Gramps, est identique mais commence par le premier dépôt de la source et sa cote :

```
Repository [Call number], Author, "Title", Publication info, (Abbreviation)
```

Les deux sont écrits à partir de l'enregistrement déjà à l'écran, donc ils apparaissent tout de suite, et ils utilisent les propres traductions de Gramps pour leur ponctuation (les guillemets français en français, par exemple).

### Les modèles fournis avec Gramps Connect <a id="templates-that-come-with-gramps-connect"></a>

En plus d'Ancien et d'Amélioré, Gramps Connect est fourni avec des modèles pour des sites web et pour des genres de documents courants. Ils sont toujours disponibles, dans le modèle d'affichage par défaut, dans la boîte de dialogue **Modèle** et pour lire les citations collées, sans rien ajouter d'abord à l'arbre :

- **Sites web** : **Find a Grave** et **FamilySearch**, écrits à partir de vraies citations copiées de chaque site, donc ils écrivent les citations comme le site et les reconnaissent quand on les colle.
- **Général** : les [modèles de départ](#starter-templates), pour ce qui a été vu en ligne, dans des archives, dans un livre, dans un journal ou sur une pierre tombale.

Ils peuvent s'améliorer avec les nouvelles versions de Gramps Connect, et les citations qui les utilisent changent alors aussi. Pour en changer un pour cet arbre, créez un **Nouveau modèle** qui part de lui, avec le même nom : le modèle propre à l'arbre prend sa place, et le supprimer ramène celui fourni.

### Un modèle pour les citations d'une source <a id="a-template-for-one-sources-citations"></a>

Un recensement, un registre paroissial et un livre se citent en général différemment. **Modèle**, dans la Citation mise en forme d'une citation ou d'une source, ouvre une liste de tous les modèles : celui par défaut de l'arbre, **Tel que collé**, ceux de l'arbre, Ancien, Amélioré, et ceux des sites web et généraux. Chacun est montré avec l'enregistrement où vous êtes déjà écrit dedans. Cliquez sur l'un d'eux pour le sélectionner, puis sur **Appliquer** ; **Annuler** ne change rien.

Sur une citation, le haut de la liste permet de choisir entre **Toutes les citations de cette source** et **Seulement cette citation**, pour les rares citations qui ont besoin du leur ; **Comme sa source** revient en arrière. **Tel que collé** n'est proposé que pour une seule citation, puisque le texte lui appartient.

Les nouveaux modèles ne se créent pas ici : ils appartiennent à l'arbre, donc c'est un propriétaire ou un administrateur de l'arbre qui les crée dans les Préférences (voir [Créer un modèle](#making-a-template)). Pour eux, le bas de la liste a **En créer un dans les Préférences**, qui ouvre les Préférences à Citations ; les autres voient une note disant qu'un propriétaire de l'arbre peut en ajouter.

Le choix est gardé dans un attribut **Citation template** de la source (ou de la citation) qui contient le nom du modèle, donc Gramps sur ordinateur le conserve et vous pouvez le voir parmi les attributs de l'enregistrement. Les noms correspondent quelles que soient les majuscules. Si l'arbre n'a plus de modèle de ce nom, celui par défaut est utilisé et la ligne grise dit quel nom n'a pas été trouvé.

Pour choisir un modèle pour beaucoup de sources à la fois, sélectionnez-les dans la liste des sources et utilisez **Modèle** dans le panneau à côté (voir [Choisir un modèle pour beaucoup de sources](Data-Model-and-Editing.fr#choosing-a-template-for-many-sources)).

### Un modèle pour chaque genre de source <a id="a-template-for-each-kind-of-source"></a>

La plupart des journaux d'un arbre se citent de la même façon, de même que ses livres et ses pierres tombales. Plutôt que de choisir un modèle pour chaque source, Préférences > **Citations** > **Modèles par genre de source** en règle un pour chaque genre, et toutes les sources de ce genre l'utilisent sauf si elles, ou l'une de leurs citations, en ont choisi un autre.

Le genre d'une source est son **type de média** : livre, journal, pierre tombale, électronique, film, manuscrit et ainsi de suite, la liste que propose Gramps sur ordinateur, ou un nom à vous, comme « Dossier de succession ». Il se règle sur le dépôt de la source : dans la liste **Dépôts** de la source, ouvrez la référence du dépôt et choisissez ou saisissez un **Type de média**. Gramps sur ordinateur montre le même champ, donc un arbre qui l'indique déjà n'a besoin d'aucun autre changement. Quand une source a plusieurs dépôts, c'est le premier qui compte, celui que nomme aussi une citation mise en forme. Une source sans dépôt n'a pas de type de média, et utilise le modèle par défaut de l'arbre.

Dans **Ajouter un type de média**, choisissez un genre ou saisissez son nom, appuyez sur **Ajouter**, puis choisissez son modèle. La liste propose les types de média de Gramps et ceux que votre arbre utilise déjà, et un nom saisi avec d'autres majuscules prend l'orthographe existante. Un genre auquel convient l'un des [modèles de départ](#starter-templates) commence avec lui (un journal avec Journal, une pierre tombale avec Pierre tombale, un livre avec Livre, l'électronique avec Enregistrement en ligne, les films et manuscrits avec Document d'archives), et vous pouvez le changer aussitôt. **✕** retire un genre de la liste, et supprimer un modèle retire les genres qui l'utilisaient, donc leurs sources reviennent au modèle par défaut de l'arbre.

Dans la liste **Modèle** d'une source, le premier choix nomme alors le modèle de son genre, par exemple **Le modèle pour les sources de type Journal (Journal)**, au lieu de celui de l'arbre.

### Tel que collé <a id="as-pasted"></a>

Le texte collé d'une citation est gardé dans son attribut **Citation text**, donc Gramps sur ordinateur le conserve aussi. Choisir **Tel que collé** l'affiche exactement comme il a été saisi, au lieu de l'écrire à partir des champs : il ne change pas quand la source ou la citation est modifiée. Une citation qui a un texte collé et pour laquelle rien n'est choisi s'affiche telle que collée, comme auparavant les citations avec un texte manuel.

Choisir **Comme sa source** ou un autre modèle garde le texte sur la citation, donc il peut être découpé de nouveau ou affiché tel que collé plus tard.

### Annuler un changement <a id="undoing-a-change"></a>

Coller une citation, modifier son texte collé et choisir un modèle modifient chacun des enregistrements en une seule étape ; chaque action apparaît donc dans l'**Historique** et peut y être annulée comme toute autre modification, de même que le choix d'un modèle pour beaucoup de sources à la fois. Les modèles, les éléments de citation, les modèles par genre de source et le modèle d'affichage par défaut sont des Préférences : ils changent quand vous appuyez sur **Enregistrer**, et **Rétablir** avant cela abandonne vos changements, mais les Préférences enregistrées n'ont pas d'historique propre.

## Vos propres modèles <a id="your-own-templates"></a>

### Créer un modèle <a id="making-a-template"></a>

Préférences > **Citations** > **Nouveau modèle** ouvre l'éditeur de modèles. Un modèle a un **nom** et deux lignes, dans un cadre :

- la **ligne de la source**, écrite pour la source, et
- la **ligne de la citation**, écrite pour la citation.

**Partir de** remplit les deux lignes avec Ancien, Amélioré, un modèle de départ ou celui d'un site web ; ces deux derniers donnent aussi leur nom si le modèle n'en a pas encore. En haut du cadre, « <Tab> complète entre accents graves. » a un (i) qui ouvre une courte liste de la façon dont s'écrit un modèle. Pendant que vous saisissez, il écrit quelques citations de l'arbre lui-même avec le modèle, et nomme toute partie que le serveur ne sait pas lire. **OK** attend que les deux lignes se lisent sans problème. Un nouveau modèle devient le modèle d'affichage par défaut de l'arbre ; **Éditer** et **Supprimer** se trouvent à côté de chacun des modèles de l'arbre. Supprimer celui par défaut revient à Ancien. Les modèles sont conservés quand vous appuyez sur **Enregistrer**.

### L'essayer sur une citation collée <a id="trying-it-on-a-pasted-citation"></a>

Sous les exemples, **L'essayer sur une citation collée** prend une citation copiée d'un site web et montre comment le modèle la lit : le texte avec ses éléments marqués, et si le modèle réécrit exactement ce texte. S'il ne convient pas, il dit pourquoi : ses propres mots ne sont pas tous dans le texte, ou il ne convient qu'en mettant presque tout le texte dans un seul élément. Un modèle dont un champ calcule quelque chose (une fonction, par exemple) écrit quand même des citations, mais ne peut pas lire celles qu'on colle, et il dit quel champ est en cause. Le plus simple pour écrire le modèle d'un site web est de partir de trois ou quatre vraies citations de ce site, en ajustant le modèle jusqu'à ce que chacune se découpe comme vous le voulez.

### Comment s'écrit un modèle <a id="how-a-template-is-written"></a>

Un modèle est du texte ordinaire, avec entre accents graves les éléments de citation à remplir. La ligne de la citation du modèle de départ Enregistrement en ligne, par exemple, est :

```
[`What the record is`][ (`Web address`[ : accessed `Date looked at`])][; citing `Where the original is`][, `Page or number`]
```

- **`` `Element name` ``** est remplacé par la valeur de cet élément : n'importe quel nom listé sous [Éléments de citation](#citation-elements). Tab complète les noms, chacun montré avec l'endroit où il est gardé.
- **Tout le reste** entre accents graves est une expression [GOQL](GOQL.fr), comme dans une [colonne de liste](Search-and-Filters.fr#adding-a-column-of-your-own), donc elle peut suivre des liens vers d'autres enregistrements : un attribut sans nom d'élément, comme `` `attribute_list['Film'].value` ``, ou une fonction comme `` `len(notes)` `` (voir [Les champs utilisables](#fields-you-can-use)).
- **Les modèles sont stockés avec les chemins des champs**, pas avec les noms des éléments, donc les versions plus anciennes de Gramps Connect et le serveur les lisent sans changement, et renommer un élément ne casse jamais un modèle.
- **`[ ... ]`** est une partie facultative : elle est omise quand l'un des champs qu'elle contient est vide, donc un auteur ou une page qui manque ne laisse jamais de virgule ou de tiret isolé. Les parties facultatives peuvent s'emboîter ; une partie intérieure vide n'enlève pas celle qui l'entoure.
- **Les séparateurs au début d'une partie** (espaces, `,` `;` `:` `.` et tirets) sont aussi omis quand rien ne précède la partie sur sa ligne. Ainsi `` `author`[, "`title`"] `` donne `"Title"`, et non `, "Title"`, quand il n'y a pas d'auteur. Un `(` ou un guillemet est conservé.
- **La ponctuation en trop est nettoyée** une fois la ligne écrite, donc un champ vide hors de `[ ]` ne laisse pas non plus de signes isolés : une virgule, un point-virgule ou un deux-points juste après un autre, tout à la fin de la ligne (même juste avant un guillemet fermant) ou à côté d'un crochet est omis ; les `()`, `[]` et `""` vides disparaissent ; et les espaces doubles deviennent simples. Ainsi `"Title,"` sans rien derrière devient `"Title"`, et `"Local News," , p. 3` devient `"Local News," p. 3`. Seule la ponctuation écrite par le modèle est nettoyée, jamais ce que contient la valeur d'un champ.
- **`*italic*` et `**bold**`** fonctionnent comme en Markdown : `` *`title`* `` écrit le titre en italique. Seul le texte propre au modèle est lu pour ces marques, jamais la valeur d'un champ, et une marque ouverte dans une partie `[ ]` doit être fermée dans la même partie.
- **Une barre oblique inverse** fait du caractère suivant du texte simple : `\[` et `\]` pour des crochets, `` \` `` pour un accent grave, `\*` pour un astérisque, `\\` pour une barre oblique inverse.

### Éléments de citation <a id="citation-elements"></a>

Ce sont les morceaux dont est faite une citation, comme les appelle Evidence Explained : les modèles s'écrivent avec leurs noms, et les citations collées sont découpées selon eux. Préférences > **Citations** > **Éléments de citation** liste chacun avec l'endroit où il est gardé. Les éléments bleus sont sur la source, partagés par toutes ses citations ; les orange sur la citation.

| Élément | Gardé dans |
|---|---|
| Titre | le titre de la source |
| Auteur | l'auteur de la source |
| Éditeur, année | les informations de publication de la source |
| Titre court | l'abréviation de la source |
| Genre d'enregistrement | l'attribut **Medium** de la source |
| Site web ou centre d'archives | le nom du premier dépôt de la source |
| Numéro d'identifiant | sa cote dans ce dépôt |
| Où se trouve l'original | l'attribut **Original** de la source |
| Ce qu'est l'enregistrement | l'attribut **Item** de la citation |
| Page ou numéro | le Volume/Page de la citation |
| Adresse web | l'attribut **URL** de la citation |
| Date de consultation | l'attribut **Accessed** de la citation |
| Date de l'enregistrement | la date de la citation |
| Enregistrement original | l'attribut **Original** de la citation |
| Contributeur | l'attribut **Contributor** de la citation |
| Niveau de confiance | le niveau de confiance de la citation |

Renommez-les, changez leur ordre (la barre d'outils de marquage le suit), retirez-les, ou utilisez **Ajouter un élément** pour un autre attribut, comme « Cimetière ». **Rétablir les valeurs par défaut** remet la liste d'origine. Un attribut qui n'a pas de nom ici est montré par son propre nom.

### Les champs utilisables <a id="fields-you-can-use"></a>

En plus des noms d'éléments, un modèle peut utiliser n'importe quel champ par son chemin. Sur la **ligne de la source**, les champs appartiennent à la source :

| Champ | Ce que c'est |
|---|---|
| `` `title` ``, `` `author` `` | le titre et l'auteur de la source |
| `` `pubinfo` `` | ses informations de publication |
| `` `abbrev` `` | son abréviation |
| `` `gramps_id` `` | son ID Gramps, par ex. S0012 |
| `` `repositories[0].name` `` | le nom du premier dépôt qui la détient |
| `` `reporef_list[0].call_number` `` | sa cote dans celui-ci |
| `` `reporef_list[0].media_type` `` | son type de média dans celui-ci (Book, Film, Electronic, ...) |
| `` `attribute_list['Film'].value` `` | la valeur de son attribut « Film » |

Sur la **ligne de la citation**, les champs appartiennent à la citation :

| Champ | Ce que c'est |
|---|---|
| `` `page` `` | le Volume/Page de la citation |
| `` `date` `` | sa date, dans le format de date de l'arbre |
| `` `confidence` `` | son niveau de confiance, par son nom (Very Low ... Very High) ; Normal ne montre rien |
| `` `gramps_id` `` | son ID Gramps |
| `` `attribute_list['URL'].value` `` | la valeur de l'un de ses attributs |
| `` `source.title` `` | un champ de sa source : `source.` puis n'importe quel champ de source |

`[1]` au lieu de `[0]` atteint le deuxième dépôt, et ainsi de suite. Le type d'un attribut s'écrit comme Gramps le montre en anglais, que ce soit un type à vous (« Film ») ou l'un des types intégrés de Gramps ; voir [Un attribut d'après son type](Search-and-Filters.fr#an-attribute-by-its-type).

### Les modèles de départ <a id="starter-templates"></a>

Gramps Connect est fourni avec cinq modèles pour des genres de documents courants, écrits dans le style en couches que les généalogistes utilisent pour citer leurs sources (celui que décrivent les livres d'Elizabeth Shown Mills). Choisissez-en un avec **Modèle** pour les sources auxquelles il convient, ou faites-en le départ d'un modèle à vous avec **Partir de**.

| Modèle de départ | Pour | Exemple |
|---|---|---|
| **Enregistrement en ligne** | un document vu sur un site web : FamilySearch, Ancestry, FindMyPast, FreeBMD, Find a Grave, un index en ligne | "England and Wales Census, 1881," database with images, *FamilySearch*<br>John Smith household, Leeds, Yorkshire (https://… : accessed 22 November 2026); citing The National Archives, Kew, RG11/4321, folio 56, page 7 |
| **Document d'archives** | un recensement, un registre paroissial ou d'état civil vu dans des archives ou sur microfilm | St Peter's Parish, Baptisms 1810-1840, Leeds, Yorkshire; West Yorkshire Archive Service, RDP68/3/1<br>John Smith baptism, p. 12, no. 96 (3 May 1820); microfilm 1,234,567 |
| **Livre** | un livre imprimé | Jane Doe, *A History of Leeds* (London: Smith & Co., 1890)<br>p. 45 |
| **Journal** | un article, imprimé ou dans des archives en ligne | *Leeds Mercury* (Leeds, Yorkshire)<br>"Local News," 4 May 1890, p. 3, col. 2 |
| **Pierre tombale** | une pierre tombale ou un monument | Beckett Street Cemetery, Leeds, Yorkshire<br>John Smith gravestone, section B, grave 412, photographed 12 June 2019 |

Toute partie pour laquelle rien n'est enregistré est omise, donc une source sans dépôt ou une citation sans URL se lit quand même correctement.

### Où va chaque partie <a id="where-each-part-goes"></a>

Les modèles de départ utilisent les propres champs de Gramps partout où il y en a un :

| Partie de la citation | Où elle est gardée |
|---|---|
| Titre de la base de données, du registre, du livre ou du journal | le **Titre** de la source |
| Auteur | l'**Auteur** de la source |
| Éditeur, lieu et année (« London: Smith & Co., 1890 ») | les **informations de publication** de la source |
| Site web ou centre d'archives | un **Dépôt** (son nom) |
| Cote d'archives ou film pour toute la source | le **Numéro d'identifiant** de la référence du dépôt |
| Volume, page, folio, entrée, district de recensement | le **Volume/Page** de la citation |
| Date de l'acte (pour une pierre tombale, celle de la photo) | la **Date** de la citation |
| Une transcription | une **Note** sur la citation |

Pour ce que Gramps n'a pas de champ, ils lisent ces attributs, que vous ajoutez dans les attributs de la source ou de la citation :

| Attribut | Sur | Ce qu'il contient | Exemple |
|---|---|---|---|
| **Place** | Source | le lieu que couvre la collection, ou celui d'un journal ou d'un cimetière | Leeds, Yorkshire |
| **Medium** | Source | la forme qu'elle prend | database with images |
| **Original** | Source | les documents originaux dont est tirée une base de données en ligne | The National Archives, Kew |
| **Item** | Citation | de quel document il s'agit | John Smith household |
| **URL** | Citation | l'adresse web propre au document | https://www.familysearch.org/ark:/… |
| **Accessed** | Citation | quand vous l'avez consulté en ligne, comme vous l'écririez | 22 November 2026 |
| **Film** | Citation | un numéro de film, quand il change d'un document à l'autre | 1,234,567 |

Les attributs sont gardés tels qu'ils sont écrits, et Gramps sur ordinateur les conserve aussi. Vos propres modèles peuvent utiliser les noms d'attributs que vous voulez ; ceux-ci sont simplement ceux que lisent les modèles de départ.

### Données privées <a id="private-data"></a>

Un modèle ne peut pas montrer à quelqu'un plus qu'il n'a le droit de voir. Pour quelqu'un qui ne voit pas les enregistrements privés (un invité), un attribut, un dépôt ou une source privés sont simplement vides, donc leur partie du modèle est omise.

### Rapidité <a id="speed"></a>

C'est le serveur qui remplit les modèles, donc le texte mis en forme d'une citation apparaît un moment après le reste de sa page ; Ancien et Amélioré apparaissent tout de suite.

À certains endroits, les modèles sont remplis directement dans le navigateur, donc ils s'affichent aussitôt :

- La boîte de dialogue **Modèle** écrit cet enregistrement avec chaque modèle dès qu'elle s'ouvre.
- Les **Exemples tirés de cet arbre** de l'éditeur de modèles changent pendant que vous saisissez. Le serveur vérifie quand même le modèle quand vous vous arrêtez, et nomme toute partie qu'il ne sait pas lire.
- Le tableau des preuves et **Une piste ?** remplissent les modèles d'après les enregistrements du tableau, donc les citations qui ne sont pas encore enregistrées s'affichent elles aussi avec le modèle de l'arbre.

Ils lisent les mêmes champs, positions `[0]`, attributs `['Name']`, `source.` et `repositories[0].` que le serveur. Un modèle qui utilise autre chose (une fonction GOQL comme `len()`) est toujours rempli par le serveur. Pour un invité dans un très grand arbre, cela peut prendre environ une seconde. Revenir à une citation que vous venez de voir montre son texte tout de suite, pendant qu'il est vérifié à nouveau.

## Une bibliographie des sources d'un enregistrement <a id="a-bibliography-of-a-records-sources"></a>

Le Gramplet de vue **Bibliographie** (du Gramplet Store, pour les individus, familles, évènements, lieux, médias, sources et citations) liste toutes les sources de l'enregistrement sélectionné en une bibliographie numérotée : chaque source une fois, avec en dessous ses citations marquées de lettres, chacune écrite dans son propre format, et un bouton **Copier** pour toute la liste. Cliquez sur un numéro pour ouvrir sa source, ou sur une lettre pour ouvrir cette citation. Pour un individu, elle réunit ses propres citations et celles de ses noms, évènements et familles. Les auteurs de Gramplets peuvent dessiner la même liste avec `bibliography()` ; voir [Gramplets](Gramplets.fr#bibliographies-in-your-own-gramplets).

## Gramps sur ordinateur <a id="gramps-desktop"></a>

Tout ce qui est décrit ici est stocké d'une façon que Gramps sur ordinateur conserve :

- Le texte collé est l'attribut **Citation text** de la citation.
- Un modèle choisi, ou Tel que collé, est un attribut **Citation template** de la source ou de la citation.
- Le modèle d'affichage par défaut de l'arbre, ses modèles et ses éléments de citation font partie des Préférences de l'arbre.

Gramps sur ordinateur ne s'en sert pourtant pas pour écrire ses rapports : ceux-ci suivent sa propre préférence de mise en forme des citations. Les attributs restent simplement sur les enregistrements, visibles dans ses éditeurs, et reviennent dans Gramps Connect sans changement.
