<!-- translated-from-sha: 6f0128cb8368 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Data-Model-and-Editing) · [Deutsch](Data-Model-and-Editing.de) · [Español](Data-Model-and-Editing.es) · [Nederlands](Data-Model-and-Editing.nl) · [简体中文](Data-Model-and-Editing.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Modèle de données et édition

Gramps Connect fonctionne avec le même modèle d'objets que Gramps
lui-même. Il y a dix types d'enregistrements, chacun avec sa propre vue de
liste, son propre champ de recherche consultable (texte simple par
défaut, ou [GOQL](GOQL.fr) via une case à cocher), et son propre endpoint
REST sur `gramps-web-api` :

| Type | Vue de liste | Endpoint de requête |
|---|---|---|
| Person | Individus | `/api/people/query/` |
| Family | Familles | `/api/families/query/` |
| Event | Évènements | `/api/events/query/` |
| Place | Lieux | `/api/places/query/` |
| Repository | Dépôts | `/api/repositories/query/` |
| Source | Sources | `/api/sources/query/` |
| Citation | Citations | `/api/citations/query/` |
| Media | Media | `/api/media/query/` |
| Note | Notes | `/api/notes/query/` |
| Tag | Étiquettes | `/api/tags/query/` |

Puisqu'un arbre peut circuler librement entre Gramps sur ordinateur,
gramps-web, et Gramps Connect (voir
[Aperçu](Overview.fr#part-of-the-gramps-family)), ce sont exactement les
types d'enregistrements et les champs que Gramps XML et GEDCOM portent déjà : Gramps Connect n'en ajoute ni n'en retire aucun.

## Parcourir <a id="browsing"></a>

Choisir un enregistrement dans une liste, et tout ce qui s'y rapporte (évènements, famille, photos, notes, sources) apparaît à côté. Cliquer
sur l'un d'eux ouvre ses propres détails en dessous, tandis que la
liste et la sélection d'origine restent où elles étaient, quelle que
soit la profondeur atteinte (voir
[Recherche et filtres](Search-and-Filters.fr#drilling-down-without-losing-your-place)).

### Mettre un signet sur un enregistrement <a id="bookmarking-a-record"></a>

L'étoile à côté du nom d'un enregistrement le met en signet, dans les
signets Gramps partagés de l'arbre, que liste **Afficher → Signets**. La
modifier nécessite la permission de modifier l'arbre (voir
[Recherche et filtres](Search-and-Filters.fr#bookmarks)).

### Les citations mises en forme <a id="formatted-citations"></a>

Une citation sélectionnée commence par **Citation mise en forme** : sa source écrite comme une référence, avec la page, la date et le niveau de confiance sur la ligne en dessous, comme Gramps imprime les notes de fin d'un rapport. Une source montre la première ligne sous **Source mise en forme**, et **Copier** met le texte dans le presse-papiers.

Les éditeurs peuvent choisir un autre modèle pour les citations d'une source avec **Modèle**. Une citation copiée d'un site web peut se coller avec **Coller une citation…** et être répartie dans les champs de la source et de la citation. Tout ce qui concerne la façon dont les citations sont écrites, y compris les modèles propres à l'arbre, se trouve sur la page [Citations](Citations.fr), que le (i) à côté de Citation mise en forme ouvre.

### Les citations d'un enregistrement <a id="citations-on-a-record"></a>

**Citations**, dans le panneau à côté d'un enregistrement, liste ses propres citations et celles des choses qui lui appartiennent. Pour un individu, ce sont ses noms, évènements, adresses, attributs, associations, ordonnances SDJ et photos. Pour une famille, ce sont ses évènements et ses enfants. C'est le même ensemble que montre le Gramplet Citations de Gramps sur ordinateur.

Les citations sont groupées sous leur source, pour que vous voyiez quels documents appuient ce que vous savez. Les sources sont triées par dépôt, puis par titre, celles qui n'ont pas de dépôt venant après les autres. Sous chaque source, les citations sont triées par date, puis par page, celles sans date en dernier. La bibliographie d'un Gramplet suit le même ordre.

Chaque citation montre sa page, sa date et son niveau de confiance, sauf s'il est Normal. Une citation qui n'est pas sur l'enregistrement lui-même dit où elle est, par exemple « sur Naissance : 1850 », et ce lien ouvre l'évènement. Le **−** qui retire une citation n'est présent que sur les citations propres à l'enregistrement. Pour en retirer une d'un évènement, ouvrez cet évènement.

La section est fermée au départ et ne montre que le nombre de citations. L'ouvrir les charge. Elle reste ouverte ou fermée pour tous les enregistrements que vous voyez ensuite, dans ce navigateur, jusqu'à ce que vous changiez.

### Les citations groupées par dépôt <a id="citations-grouped-by-repository"></a>

Quand l'une des sources d'un enregistrement a un dépôt, **Citations** montre chaque dépôt comme un titre, avec ses sources et leurs citations en dessous. On voit ainsi plus facilement où chaque preuve est conservée, et pourquoi les sources viennent dans cet ordre. Cliquez sur le nom d'un dépôt pour l'ouvrir.

Une source ne figure que sous son premier dépôt, celui dont dépend l'ordre. Les sources sans dépôt viennent en dernier, sous **(aucun dépôt)**. Si aucune des sources de l'enregistrement n'a de dépôt, la liste montre seulement les sources et les citations, sans titres de dépôts.

### Les autres dépôts d'une source <a id="other-repositories-for-a-source"></a>

Quand une source est conservée dans plusieurs dépôts, une courte ligne **Aussi à :** sous son nom liste les autres. Par exemple, un livre que vous avez lu autrefois dans une bibliothèque et dont vous possédez maintenant un exemplaire peut figurer sous votre propre dépôt, avec la bibliothèque nommée après **Aussi à :**. Cliquez sur un nom pour ouvrir ce dépôt.

Pour choisir sous quel dépôt une source figure, ouvrez-la et faites glisser ce dépôt en haut de sa liste **Dépôts**. Le premier est aussi celui que nomme une citation mise en forme, donc une bonne habitude est de mettre d'abord les archives qui détiennent l'original, puis l'éditeur éventuel (un service en ligne qui l'a copié).

Chaque évènement sous **Évènements** montre un décompte comme « 2 citations, 1 note » pour ce qui est sur l'évènement lui-même. Les citations et notes portées par le lien de l'individu ou de la famille avec lui sont comptées à part, après un 🔗 : « 🔗 1 citation · 2 citations, 1 note ». D'autres lignes, comme les enfants et les associations, montrent de la même façon des décomptes 🔗 pour leurs liens.

### Qui un évènement concerne, dans Référencé par <a id="who-an-event-is-about-in-referenced-by"></a>

**Référencé par**, en bas du panneau à côté d'un enregistrement, liste les enregistrements qui pointent vers lui. Les évènements de cette liste nomment les personnes concernées après leur type et leur date, par exemple « Naissance : 1850 · Smith, John ». Un évènement familial nomme le couple, chacun par son propre nom. Les témoins et autres personnes au rôle mineur ne sont pas listés ; ouvrez l'évènement pour voir tous ceux qui y figurent.

Les noms mettent un moment à apparaître : ils sont cherchés pour tous les évènements de la liste à la fois, une fois le reste du panneau chargé.

### Les associations dans Référencé par <a id="associations-in-referenced-by"></a>

Quand quelqu'un a une association avec la personne que vous regardez, il figure sous **Référencé par** avec la nature de l'association entre parenthèses, par exemple « Doe, Jane (Marraine) ». Une association sans description ne montre que le nom.

### Les récits et dossiers dans Référencé par <a id="stories-and-case-files-in-referenced-by"></a>

Un [récit](Stories-and-Photos.fr#life-stories) compte comme utilisant les évènements et photos de ses diapositives, et un dossier du [tableau des preuves](Evidence-Board.fr) comme utilisant tous les enregistrements qui y sont épinglés. Ces enregistrements listent le récit ou le dossier sous **Référencé par**, par son titre. Cliquez dessus pour ouvrir le récit, ou le dossier.

Cela évite aussi qu'ils soient considérés comme [inutilisés](Search-and-Filters.fr#finding-unused-records), et cela survit à une fusion. Si un enregistrement d'un tableau ou d'un récit est fusionné dans un autre, le tableau ou le récit montre celui qui a été conservé.

Un récit ou un dossier fait avant cet ajout commence à compter la prochaine fois qu'il est modifié et enregistré.

### Rechercher sur d'autres sites de généalogie <a id="searching-other-genealogy-websites"></a>

La page d'un individu a un bouton **Recherche externe** à côté de Plan, Graphique temporel et Diagrammes, de même que le panneau latéral d'un individu sur le [tableau des preuves](Evidence-Board.fr#searching-other-websites). Il ouvre une liste de sites web, chacun étant un lien qui ouvre dans un nouvel onglet les résultats de recherche de ce site pour cette personne :

- collections d'archives : FamilySearch, Ancestry, MyHeritage et
  Findmypast
- arbres partagés : WikiTree, Geni et Geneanet
- sépultures : Find A Grave et BillionGraves
- livres et le reste du web : recherches en texte intégral dans les
  livres numérisés d'Internet Archive et de HathiTrust (annuaires,
  histoires locales et familiales), et Google

Chaque site indique si ses archives sont ouvertes à tous, nécessitent un
compte gratuit ou un abonnement.

Le haut de la fenêtre montre ce qui sera recherché : le prénom et le nom de la personne, ses années de naissance et de décès, et son lieu de naissance (ou de décès s'il n'y a pas de lieu de naissance). Cliquez sur **Éditer** pour changer l'un d'eux pour cette recherche seulement, par exemple pour essayer une autre orthographe ou retirer un lieu erroné. L'enregistrement de la personne n'est pas modifié. La recherche envoie ces informations au site sur lequel vous cliquez, dans le lien.

**Personnaliser…** vous permet de désactiver les sites que vous
n'utilisez pas et d'ajouter les vôtres. Un moteur de recherche
personnalisé, c'est un nom plus une URL de recherche avec des
paramètres comme `{{name_surname}}` ou `{{birth_year}}`. Cliquez sur un
paramètre pour l'insérer, et utilisez **L'essayer avec cet individu**
pour vérifier le lien avant de l'ajouter. Les paramètres sont les mêmes
que ceux de Gramps Web, donc une URL personnalisée venue de là fonctionne
ici telle quelle. Ces choix sont enregistrés dans votre navigateur
uniquement, sans être partagés avec d'autres utilisateurs ou d'autres
appareils.

### Chercher sous un nom d'épouse ou un autre nom <a id="searching-by-a-married-name-or-other-name"></a>

Les documents nomment les gens comme ils s'appelaient à l'époque, donc ceux d'une femme après son mariage sont en général à son nom d'épouse. Quand une personne a plusieurs noms enregistrés (un nom de naissance et un nom d'épouse, par exemple, ou un alias), la fenêtre Recherche externe montre chacun comme une pastille au-dessus de ce qui sera recherché, avec le type du nom. Cliquez sur une pastille pour chercher sous ce nom ; tous les liens changent pour l'utiliser, et les années et le lieu restent les mêmes.

Seuls les noms enregistrés sur la personne sont proposés. Pour chercher sous un nom d'épouse, ajoutez-le à la personne comme autre nom, avec le type Nom marital. Sans cela, **Éditer** vous permet toujours de saisir n'importe quel nom pour une seule recherche.

### La fenêtre Recherche externe <a id="the-external-search-window"></a>

Recherche externe s'ouvre dans une fenêtre flottante, comme les discussions et les Gramplets, et non dans une boîte de dialogue qui bloque la page. Elle reste ouverte pendant que vous vous déplacez dans l'application, pour que vous puissiez garder sous les yeux les évènements et sources de la personne, ou en consulter une autre, tout en parcourant les sites. Déplacez-la par sa barre de titre, redimensionnez-la par n'importe quel bord ou coin, et double-cliquez sur le titre pour l'agrandir au maximum. Sa position et sa taille sont mémorisées.

Il n'y a qu'une fenêtre Recherche externe. Cliquer sur **Recherche externe** dans la page d'une autre personne la fait passer à celle-ci, en repartant de ses propres informations. Le bouton **▾** la réduit en une pastille en bas de l'écran, à côté des Gramplets et discussions réduits. Cliquez sur la pastille pour ramener la fenêtre.

### Sites régionaux suggérés <a id="suggested-regional-sites"></a>

La liste principale ne contient que des sites couvrant le monde entier.
**Personnaliser…** propose aussi quelques sites régionaux sous **Sites
suggérés** : CompGen (Allemagne), Open Archives (Pays-Bas et Belgique) et
les avis de famille de Trove (Australie). **Ajouter** en place un dans la
liste à côté de vos moteurs personnalisés, et le retirer de là le rend de
nouveau disponible à l'ajout.

## Éditer <a id="editing"></a>

![Modifier George VI dans son formulaire complet : ouvrir « Details », ajouter un lien web vers Wikipédia et enregistrer, puis ouvrir « History », où l’entrée la plus récente montre le lien ajouté](images/editing.gif)

### Formulaires d'édition complets <a id="full-editing-forms"></a>

Cliquer sur le bouton d'édition d'un enregistrement ouvre son formulaire
d'édition complet, pour les informations propres de l'enregistrement (un
nom, une date, une description) ou ses liens avec d'autres
enregistrements : par exemple la relation exacte d'un enfant avec ses
parents.

### Liens rapides avec « + » et « − » <a id="quick-links-with--and-"></a>

Pour les petits changements de tous les jours, les boutons « + » et « − » sont un raccourci : rattachez une citation, une photo ou une personne sans ouvrir de formulaire complet, ou retirez-en une déjà liée. Ils ne changent que ce à quoi un enregistrement est relié, pas ses propres informations.

Le « + » de chaque section se trouve juste à côté de son titre
(survolez-le pour voir ce qu'il ajoute, par exemple « Ajouter un
enfant »), si bien qu'un enregistrement aux sections presque vides reste
compact. Les étiquettes sont aussi affichées sur la ligne de leur titre, à
côté de leur propre « + ».

### Créer un nouvel enregistrement depuis « + » <a id="creating-a-new-record-from-"></a>

Quand ce que vous voulez ajouter n'est pas encore dans l'arbre, le bouton **Créer** de la boîte de dialogue « + » le crée. Dans les Notes d'un individu, cliquez sur « + », puis sur **Créer une note** : une boîte de dialogue s'ouvre pour la nouvelle note, et quand vous l'enregistrez, la note est ajoutée à celles de cet individu, le tout en une étape. Il en va de même pour les citations, évènements, individus (associations, enfants, parents et participants à un évènement), familles, lieux (y compris les lieux englobants), sources, dépôts et étiquettes. Pour les étiquettes, ce que vous avez saisi dans le champ de recherche devient le nom de la nouvelle étiquette.

Sous Media, le bouton est **Téléverser des fichiers**. Les fichiers choisis sont téléversés et ajoutés ensemble à l'enregistrement.

Créer demande le droit d'ajouter des enregistrements, en plus de celui de modifier celui où vous êtes. Sans lui, « + » ne propose que des enregistrements déjà existants.

Le nouvel enregistrement est d'abord enregistré, puis lié, en deux changements distincts ; chacun apparaît donc séparément dans l'Historique et peut être annulé séparément. Si le lien échoue, le nouvel enregistrement est conservé et un message le dit ; retrouvez-le dans sa liste et ajoutez-le avec « + ».

### Dupliquer une source ou une citation <a id="duplicating-a-source-or-citation"></a>

Quand plusieurs sources ne diffèrent que par un détail ou deux, comme des registres des mêmes archives qui couvrent des années différentes, ouvrez-en une et cliquez sur **Dupliquer** à côté d'**Éditer**. Un formulaire de nouvelle source s'ouvre avec tout déjà rempli : le titre, l'auteur, les dépôts avec leurs cotes, les notes, les médias et les étiquettes. Changez ce qui diffère (par exemple les dates du titre et la cote) et enregistrez. Vous arrivez alors directement sur la nouvelle source.

Les citations fonctionnent de même : une citation dupliquée garde sa source, sa page, sa date, son niveau de confiance, ses attributs et ses étiquettes. Ses notes et médias sont vides au départ, car la note d'une citation est en général la transcription de cette page et son média l'image de celle-ci, ce qui ne conviendra pas à la nouvelle page. Ajoutez la transcription et l'image de la nouvelle page, ou prenez une note existante dans **Récent** si vous voulez vraiment en partager une.

La copie reçoit son propre ID Gramps quand vous l'enregistrez. Les notes et médias d'une source sont liés à la copie, pas copiés eux-mêmes, donc les deux enregistrements partagent la même note. Rien n'est enregistré tant que vous n'avez pas cliqué sur **Enregistrer**, et le nouvel enregistrement peut être annulé depuis l'Historique comme tout autre changement. Dupliquer demande le droit d'ajouter des enregistrements.

### Choisir un type <a id="choosing-a-type"></a>

Le champ **Type** d'un lieu, d'un évènement, d'une note, d'un dépôt ou d'un attribut permet de choisir ou de saisir, et porte la même flèche haut-bas que les autres listes déroulantes. Un clic liste les types intégrés de Gramps (Pays, État, Comté, Ville… pour un lieu), puis les types personnalisés déjà utilisés dans cet arbre sous **Utilisé dans cet arbre**. Saisir du texte réduit la liste, et tout ce qui n'y figure pas est enregistré comme nouveau type personnalisé.

Quand vous quittez le champ, une orthographe qui ne diffère que par les majuscules ou les espaces est ramenée à celle qui existe, si bien que « comté » devient « Comté » au lieu d'un second type personnalisé presque identique. Les champs Type de l'écran de confirmation de la recherche Wikidata fonctionnent de la même façon.

Le type d'un attribut fonctionne ainsi lui aussi. Individus, familles, évènements et médias partagent les types d'attribut intégrés de Gramps (Âge, Cause, Surnom, Profession…), et **Utilisé dans cet arbre** ne liste que les types personnalisés déjà utilisés sur ce genre d'enregistrement. Les sources et les citations ont leurs propres types d'attribut.

### Ajouter des évènements à un individu ou à une famille <a id="adding-events-to-a-person-or-family"></a>

Dans la boîte de dialogue **Éditer** d'un individu ou d'une famille, ouvrez **Détails** et faites défiler jusqu'à **Évènements**. Cliquez sur **+ Nouvel évènement** pour en créer un, comme un diplôme ou une profession, ou cherchez dans le champ pour lier un évènement déjà dans l'arbre, comme un recensement partagé avec d'autres personnes.

Chaque évènement de la liste a une liste déroulante **Rôle** qui montre comment cet individu ou cette famille y a pris part. Un nouvel évènement commence par **Principal** pour un individu (c'est son propre évènement) et **Famille** pour une famille, ce qui est ce que vous voulez presque toujours. Changez-le sur cette ligne, par exemple en **Témoin** ou **Déclarant** quand vous liez quelqu'un à l'évènement d'une autre personne. Le rôle des évènements ajoutés plus tôt se change de la même façon.

### Saisir une date <a id="typing-a-date"></a>

Chaque champ de date a une zone de texte où vous pouvez saisir la date comme vous l'écririez. Cliquez sur le **(i)** à côté pour un court rappel de ce qu'elle comprend.

- **Un jour, un mois ou une année :** `1850`, `jan 1850`, `12 jan 1850`,
  `12 janvier 1850`. La forme `1850-01-12` fonctionne toujours.
- **Des nombres seuls,** comme `12/1/1850`, sont lus dans le format de date
  de votre arbre (réglé dans les Préférences), donc vérifiez que le jour et
  le mois sont bien ceux que vous vouliez.
- **Incertaine :** `vers 1850`, `estimé 1850`, `calculé 1850`.
- **Un seul côté :** `avant 1850`, `après 1850`.
- **Une période :** `entre 1840 et 1850` veut dire à un moment de cet
  intervalle ; `de 1840 à 1850` veut dire tout le temps, comme pour une
  résidence.
- **Une date double :** `1745/6` est pour une date comptée en 1745 à
  l'époque et en 1746 aujourd'hui.
- **Un autre calendrier :** ajoutez-le entre parenthèses, comme dans
  `12 jan 1850 (julien)`. Les dates hébraïques, républicaines, musulmanes et
  persanes fonctionnent de la même façon.
- **Avant l'an 1 :** `44 avant J.-C.`.

Les mots sont ceux de la langue dans laquelle vous utilisez l'application ; avec l'application en allemand, vous écririez `um 1850` pour « vers 1850 ». Un texte qui ne se lit pas comme une date, comme `printemps 1850` ou `1850 ou 1851`, n'est pas refusé : il est conservé exactement comme vous l'avez saisi, comme date en texte seul. Le bouton **»** à côté du champ ouvre tous les détails de la date, dont le calendrier, la qualité et un texte à part.

### Les évènements listés par date <a id="events-listed-by-date"></a>

Sous **Évènements**, dans le panneau à côté d'un individu ou d'une famille, les évènements sont listés par date, le plus ancien d'abord, quel que soit l'ordre où ils ont été ajoutés. Un baptême ajouté après un décès s'affiche quand même avant lui.

Un évènement sans date reste à sa place dans la liste, entre les évènements datés qui l'entourent. À dates égales, l'ordre d'ajout est conservé. Cela ne change que l'affichage de la liste : l'ordre enregistré dans l'arbre, que Gramps montre dans son propre onglet Évènements, n'est pas modifié.

Sous chaque évènement se trouvent sa description et son lieu, s'il en a, pour que vous distinguiez plusieurs recensements ou emplois sans les ouvrir un à un. Le lieu est écrit dans le [format de lieux](Administration-and-Settings.fr) qu'utilise l'arbre, avec le nom qu'il portait au moment de l'évènement.

Cliquez sur le titre **Évènements** pour fermer la liste, et encore pour la rouvrir. Le nombre à côté du titre est celui des évènements. L'application retient si vous l'avez laissée ouverte ou fermée, pour tous les individus et toutes les familles.

### Ajouter des associations <a id="adding-associations"></a>

Les **Associations** relient un individu à quelqu'un qui n'est pas de la famille mais qui a compté pour lui, comme un parrain, un professeur ou un associé. Elles sont dans la même section **Détails** de la boîte de dialogue **Éditer** d'un individu, sous les liens web. Cherchez l'autre personne, ou cliquez sur **+ Nouvel individu** si elle n'est pas encore dans l'arbre.

Chaque association a ensuite son propre champ **Relation** sur sa ligne. Saisissez comment les deux sont liés, par exemple « Parrain ». C'est du texte libre, que vous pouvez changer plus tard de la même façon.

### Ajouter parents, partenaires et enfants depuis un individu <a id="adding-parents-partners-and-children-from-a-person"></a>

La page d'un individu vous permet d'ajouter directement sa famille, sans construire d'abord un enregistrement de famille.

Sous **Parents**, quelqu'un qui n'a pas encore de parents montre **Ajouter un père** et **Ajouter une mère**. Chacun vous permet de choisir quelqu'un déjà dans l'arbre ou de créer un nouvel individu (un nouveau père est masculin au départ, une nouvelle mère féminine). La famille qui les unit est créée pour vous, avec cet individu comme enfant. Quand un parent est déjà là, l'emplacement de l'autre apparaît à côté et complète cette même famille. Le **−** à côté d'un parent retire cet individu des enfants de cette famille ; la famille et les parents restent dans l'arbre. Un individu qui est enfant dans plusieurs familles (adoption, beaux-parents, accueil) montre les parents de chaque famille, avec les mêmes choix pour chacune.

Le **+** à côté de **Familles** propose :

- **Ajouter un partenaire…** : quelqu'un de l'arbre ou un nouvel individu.
  Ils forment ensemble une nouvelle famille, comme père et mère selon leur
  sexe ; la boîte de dialogue **Éditer** de la famille permet de les
  échanger.
- **Ajouter un enfant…** : quelqu'un de l'arbre ou un nouvel individu.
  **Avec** choisit la famille de quel partenaire l'enfant rejoint, ou
  **Personne d'autre pour l'instant** pour une nouvelle famille dont cet
  individu est pour le moment le seul parent.
- **Ajouter à une famille existante…** : choisit un enregistrement de famille
  déjà dans l'arbre, ou en crée un dans l'éditeur de famille complet, à la
  manière de Gramps.

Les enfants de chaque famille sont listés en dessous d'elle.

Chacune de ces actions est un seul changement, que vous pouvez annuler depuis l'**Historique** de l'enregistrement. Créer un nouvel individu l'enregistre d'abord, puis l'ajoute, ce qui fait deux changements.

### Ajouter des enfants à une famille <a id="adding-children-to-a-family"></a>

Dans la boîte de dialogue **Éditer** d'une famille, la liste **Enfants** se trouve sous le père et la mère. Cherchez un enfant déjà dans l'arbre, ou cliquez sur **+ Nouvel individu** pour en ajouter un nouveau.

Un enfant est ajouté comme enfant de **Naissance** des deux parents. Sous le nom de chaque enfant se trouvent des listes déroulantes **Père** et **Mère**. Changez l'une ou l'autre pour un enfant adopté, d'un conjoint, accueilli ou parrainé, par exemple **Naissance** pour la mère et **Enfant du conjoint** pour le père.

### Citer une relation entre parent et enfant <a id="citing-a-parent-and-child-relationship"></a>

Une citation peut dire comment vous savez qu'un individu est l'enfant d'une famille, et si c'est par naissance, par adoption ou autrement. Dans Gramps, cette preuve appartient à la relation, pas à l'enfant ni à la famille.

Cliquez sur un enfant sous **Enfants** dans la page d'une famille, ou sur une famille sous **Parents** dans la page d'un individu. Le panneau du bas commence alors par la relation elle-même, par exemple « **Mary Smith**, enfant de **John Smith et Anne Jones** », son type (Naissance, Adoption…) et **Éditer la relation**. Les citations et notes que la relation a déjà sont listées en dessous ; une relation qui n'en a pas tient sur une seule ligne.

**Éditer la relation**, ou le bouton 🔗 de la ligne, ouvre la boîte de dialogue décrite dans [Modifier une relation](#editing-a-relationship), où vous réglez le type et ajoutez ou retirez ses citations et notes. L'enregistrement modifie la famille, donc il peut s'annuler depuis l'Historique de celle-ci.

### Modifier une relation <a id="editing-a-relationship"></a>

Une relation (un enfant dans une famille, la part d'un individu dans un évènement, une association, une personne sur une photo) se modifie dans une seule boîte de dialogue : ouvrez-la avec **Éditer la relation** dans le panneau du bas ou avec le bouton 🔗 de la ligne.

En haut se trouvent les champs propres à la relation : Naissance ou Adoption pour chaque parent, le rôle dans un évènement, la description d'une association ou la zone d'une photo. En dessous se trouvent **Citations de cette relation** et **Notes sur cette relation** et, pour les évènements et les photos, les **Attributs** de la relation. Utilisez **+** pour ajouter une citation ou une note existante, en créer une nouvelle ou coller une citation, et **−** pour en retirer une.

Rien n'est enregistré tant que vous n'avez pas cliqué sur **Enregistrer** ; tout ce que vous avez changé est alors enregistré ensemble, en un seul changement qui peut s'annuler depuis l'Historique de l'enregistrement. Une citation ou une note que vous créez depuis la boîte de dialogue est enregistrée comme un enregistrement à part quand vous l'enregistrez ; seul son ajout à la relation attend **Enregistrer**. **Annuler** demande confirmation avant de jeter des changements.

### Citer une association <a id="citing-an-association"></a>

Les associations fonctionnent de la même façon. Cliquez sur une personne sous **Associations** ou, dans la page de l'autre personne, sur la personne sous **Référencé par**. Le panneau du bas commence par l'association de **Jane Doe** avec **John Doe**, sa description, et les citations et notes qu'elle a. **Éditer la relation** change la description ainsi que ses citations et notes (voir [Modifier une relation](#editing-a-relationship)). Les changements sont enregistrés dans l'individu qui porte l'association, et peuvent s'annuler depuis son Historique.

### La part d'un individu dans un évènement <a id="a-persons-part-in-an-event"></a>

Chaque individu ou famille d'un évènement a un rôle, comme **Témoin** ou **Parrain**, et peut avoir ses propres citations, notes et attributs. Par exemple, un acte de baptême peut être cité comme preuve que quelqu'un y était parrain ou marraine. Un attribut courant est l'**Âge** de la personne au moment de l'évènement, que les imports GEDCOM apportent souvent. Tout cela appartient à la part de cette personne dans l'évènement, pas à la personne ni à l'évènement.

Cliquez sur un évènement sous **Évènements** dans la page d'un individu ou d'une famille, ou sur un individu ou une famille sous **Acteurs principaux** dans la page d'un évènement. Le panneau du bas commence par la part de **Mary Smith** dans **Baptême : 1890** et le rôle. Les citations, notes et attributs de cette part sont listés en dessous ; la plupart n'en ont pas, et l'évènement lui-même suit donc aussitôt.

**Éditer la relation**, ou le bouton 🔗 de la ligne, ouvre le rôle avec ses citations, notes et attributs (voir [Modifier une relation](#editing-a-relationship)).

Les changements sont enregistrés dans l'individu ou la famille, et peuvent s'annuler depuis son Historique.

### Mettre les enfants dans l'ordre <a id="putting-children-in-order"></a>

Les enfants d'une famille sont conservés dans l'ordre où ils sont listés, en général l'aîné d'abord. Les nouveaux enfants s'ajoutent à la fin, donc un enfant ajouté plus tard peut avoir besoin d'être déplacé. Dans la page d'une famille, sous **Enfants** dans le panneau à côté, faites glisser un enfant par la poignée (⋮⋮) à gauche de sa ligne et déposez-le à sa place. Chaque déplacement est enregistré tout de suite et peut s'annuler depuis l'Historique de la famille.

La boîte de dialogue **Éditer** de la famille a les mêmes poignées dans sa liste **Enfants** ; là, le nouvel ordre est conservé quand vous choisissez **Enregistrer**. Un enfant garde ses relations **Père** et **Mère** quand on le déplace.

### Faire glisser pour réordonner <a id="dragging-to-reorder"></a>

Les listes dont l'ordre compte (les photos et notes d'un enregistrement, les enfants d'une famille, les lieux englobants d'un lieu, les dépôts d'une source, les mêmes listes dans les boîtes de dialogue d'édition, les notes et citations d'un enregistrement dans la sienne, et les diapositives d'un récit avec les photos de chacune) montrent une poignée (⋮⋮) à gauche de chaque ligne quand vous pouvez modifier et qu'il y a plus d'une ligne. Faites glisser la poignée vers le haut ou le bas et déposez la ligne à sa place ; le reste de la ligne fonctionne comme avant, donc cliquer sur un nom l'ouvre toujours.

Cela marche aussi avec un doigt sur un téléphone ou une tablette. Au clavier, allez à une poignée avec Tab, appuyez sur Espace pour prendre la ligne, déplacez-la avec les flèches, et appuyez de nouveau sur Espace pour la déposer (Échap la remet en place).

Dans le panneau à côté d'un enregistrement, le nouvel ordre est enregistré dès que vous déposez, en un seul changement que vous pouvez annuler depuis l'Historique de l'enregistrement. Si quelqu'un d'autre a changé la liste entre-temps, la ligne revient à sa place et il vous est demandé de recharger.

### Ordonner les notes et les citations <a id="ordering-notes-and-citations"></a>

Les **Notes** et **Citations** d'un enregistrement sont conservées dans l'ordre où elles sont listées, celui où les rapports et exports de Gramps les impriment. Dans n'importe quelle boîte de dialogue d'édition (un individu, une famille, un évènement, un lieu, etc.), faites glisser une note ou une citation par sa poignée (⋮⋮) pour la déplacer. Le nouvel ordre est conservé quand vous choisissez **Enregistrer**.

Les notes peuvent aussi être réordonnées dans le panneau à côté d'un enregistrement, sous **Notes**, **Discussions** et **Récits**. Chaque liste se réordonne à part, et chaque déplacement est enregistré dès que vous déposez, comme Enfants et Media au même endroit. Les citations ne peuvent pas être réordonnées dans le panneau, car il les groupe par source et montre aussi celles des évènements et des noms de l'enregistrement, donc la liste n'y est pas dans l'ordre enregistré.

Un champ **Étiquettes** n'a pas de poignées : les étiquettes d'un enregistrement sont toujours listées dans l'ordre des étiquettes (voir plus bas).

### Ordonner les étiquettes <a id="ordering-tags"></a>

Quand un enregistrement a plusieurs étiquettes, c'est celle qui est la plus haute dans la liste des étiquettes qui l'emporte, par exemple pour la couleur de l'enregistrement dans les diagrammes. Dans la boîte de dialogue **Éditer** d'une étiquette, sous **Détails**, **Ordre de priorité** liste toutes les étiquettes dans cet ordre, celle que vous modifiez étant mise en évidence. Faites-la glisser par sa poignée (⋮⋮) jusqu'à sa place, puis choisissez **Enregistrer**.

Chaque ligne montre le numéro de l'étiquette (la « priorité » de Gramps ; 0 est en haut). Plusieurs étiquettes peuvent partager un numéro. Elles sont alors listées par nom. Dès que vous en déplacez une, toutes sont renumérotées 0, 1, 2… dans le nouvel ordre, et une ligne dont le numéro change montre l'ancien et le nouveau, par exemple « 5 → 1 ». C'est ainsi que la boîte de dialogue de Gramps pour organiser les étiquettes les renumérote.

L'étiquette et toutes celles renumérotées sont enregistrées ensemble en un seul changement, « Reorder tags », qui peut s'annuler en une étape depuis l'Historique. Si quelqu'un d'autre a changé l'une de ces étiquettes entre-temps, rien n'est enregistré et il vous est demandé de réessayer. Changer seulement le nom ou la couleur d'une étiquette, sans la déplacer, laisse les autres tranquilles. Une nouvelle étiquette va en bas de la liste sauf si vous la déplacez. Seuls les éditeurs peuvent changer l'ordre.

## Ce qui est entièrement modifiable aujourd'hui <a id="whats-fully-editable-today"></a>

Les enregistrements **Individu** et **Famille** sont les plus complets,
avec une exception notable : les ordonnances SDJ sont entièrement en
lecture seule, sans modification, ajout ni détachement.

### Lieu <a id="place"></a>

Tous les champs d'un lieu sont modifiables, dans l'éditeur de lieux complet comme dans le plus petit qui s'ouvre depuis le champ Lieu d'un évènement.

#### Lieux englobants depuis Wikidata <a id="enclosing-places-from-wikidata"></a>

La hiérarchie des lieux englobants d'un lieu peut être remplie par une recherche sur Wikidata : cherchez par nom, confirmez une correspondance, et la chaîne ville/comté/état/pays est créée ou reliée, chaque niveau avec ses propres coordonnées. Pour une histoire datée (un lieu passé d'un district à un autre), voir la section suivante. Vous pouvez aussi modifier la hiérarchie à la main.

#### Une histoire datée depuis GOV <a id="dated-history-from-gov"></a>

Pour les lieux d'Europe centrale, **Rechercher dans GOV…** (à côté de **Rechercher sur Wikidata…** dans l'éditeur d'un lieu enregistré) apporte l'histoire du lieu depuis GOV, le Geschichtliches Orts-Verzeichnis du Verein für Computergenealogie : comment il s'appelait et quand, et dans quels districts, provinces et pays il se trouvait, avec les dates. Ohlau, par exemple, était dans le Kreis Ohlau jusqu'au 30 septembre 1932, dans le Kreis Brieg pendant un an, puis de nouveau dans le Kreis Ohlau.

Cherchez par nom, ou collez un lien ou un identifiant GOV. Si le lieu a déjà un lien vers GOV ou Wikidata, sa fiche GOV est listée en premier. Les villes et districts viennent avant les fiches d'églises et de tribunaux, et les lieux proches de celui que vous modifiez viennent en premier, avec la distance de chacun. En choisir un lit son histoire dans GOV (quelques secondes pour un lieu ordinaire).

Vous voyez alors tous les lieux que GOV place au-dessus de celui-ci, du plus haut au plus bas, avec les autres noms de chacun et les années où il a fait partie de chacun des autres. Les lieux déjà dans votre arbre sont marqués ; un lieu reconnu seulement par son nom est une **Correspondance possible**, que vous pouvez refuser. **Omettre** écarte un lieu que vous ne gardez pas, et relie directement ceux qui l'entourent pour les années où les deux liens étaient valables. Les villes, villages, et les districts, provinces et pays où ils se trouvaient sont toujours inclus ; les lieux d'église, ressorts judiciaires et bureaux d'état civil peuvent être ajoutés avec les cases à cocher. Les traductions des noms de grands lieux (l'Allemagne en danois ou en russe) sont omises, mais les noms dans les langues de vos formats de lieux ou dans celles de la région, et tout nom avec des dates, sont conservés.

**Ajouter à l'arbre** ajoute les nouveaux lieux, avec leurs liens datés, autres noms, coordonnées et un lien vers leur page GOV, en un seul changement. Les lieux déjà dans votre arbre ne reçoivent que ce qui leur manque : rien de ce qu'ils ont n'est changé ni retiré, et un lien non daté vers le même lieu reçoit les dates de GOV. Le lieu que vous modifiez reçoit ses ajouts dans l'éditeur, à enregistrer ou à annuler comme d'habitude. Un avis avec **Annuler** reprend tout le changement, de même que son entrée dans l'**Historique**.

GOV partage ses données sous la [licence CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Chaque lieu auquel il ajoute quelque chose reçoit une citation d'une source « GOV – Geschichtliches Orts-Verzeichnis », dont la note donne la licence. Si vous transmettez ces données, créditez GOV et gardez-leur cette licence.

#### Modifier les lieux englobants à la main <a id="editing-enclosing-places-by-hand"></a>

La liste **Lieux englobants** d'un lieu, dans le panneau latéral, se modifie directement. Cliquez sur **+** et choisissez un lieu. Si le lieu a déjà un lieu englobant, vous choisissez où va le nouveau : **entre** ce lieu et un lieu existant, ce qui ajoute un niveau (une ville dans un état devient une ville dans un comté dans cet état, le comté étant placé dans l'état pour vous), ou **comme autre lieu englobant** à côté des actuels.

Chaque ligne a son propre **−** pour la retirer, ce qui ne supprime pas le lieu englobant lui-même. Un lieu qui n'a plus de lieu englobant devient un lieu de premier niveau. Le bouton **📅** indique quand ce lieu était dans celui-là (« de 1820 à 1850 »), pour les lieux dont les limites ont changé au fil du temps. Quand il y en a plusieurs, faites-les glisser par leurs poignées (⋮⋮) pour les réordonner. Les titres utilisent le premier dont la date convient, et un lieu non daté convient toujours.

Un lieu ne peut pas être mis dans lui-même ni dans un lieu qu'il contient déjà. Si le titre d'un lieu suivait encore son nom et sa hiérarchie, il est reconstruit pour la nouvelle hiérarchie. Un titre que vous avez saisi vous-même est conservé. Les lieux plus bas dont les titres étaient construits d'après la hiérarchie sont mis à jour aussi (voir [Les titres dans un lieu renommé](#titles-inside-a-renamed-place)).

#### La hiérarchie d'un lieu <a id="place-hierarchy"></a>

Quand un lieu est à plus d'un niveau de profondeur, le panneau latéral montre un arbre **Hiérarchie des lieux** au-dessus de la liste **Lieux englobants**. Il va du lieu de premier niveau jusqu'à celui-ci, décalé d'un cran par niveau, avec le type de chacun à côté de son nom, pour que vous puissiez vérifier d'un coup d'œil toute une chaîne comme pays, état, comté, ville.

Cliquez sur n'importe quel niveau pour ouvrir ce lieu, et remontez ainsi la hiérarchie clic par clic. L'arbre suit le premier lieu englobant à chaque niveau. Un lieu qui en a plusieurs ne montre ici que cette première branche, et la liste complète reste dans **Lieux englobants** en dessous.

#### Les lieux sous forme de hiérarchie <a id="places-as-a-hierarchy"></a>

La liste des lieux peut aussi s'afficher sous forme de hiérarchie, comme des répertoires dans un gestionnaire de fichiers. Changez avec les boutons en haut à droite de la liste : **Afficher en hiérarchie** ou **Afficher en liste**. La liste reste le choix par défaut, et le vôtre est mémorisé dans ce navigateur.

Un lieu qui en contient d'autres s'affiche comme un répertoire. L'arborescence à gauche part des lieux de premier niveau (les pays, par exemple, puis les états et les comtés) et liste tous les lieux : d'abord les lieux simples, chacun avec une épingle, puis les répertoires. Les tuiles sont dans le même ordre. Cliquez sur un répertoire pour l'ouvrir, ou sur un lieu simple pour le voir parmi ses voisins. Un niveau qui a énormément de lieux simples liste les 200 premiers et une ligne « lieux de plus » qui ouvre le répertoire. Faites glisser le trait entre l'arborescence et les tuiles pour élargir ou rétrécir l'arborescence, et double-cliquez dessus pour le remettre en place. À l'intérieur vient d'abord le lieu lui-même, marqué « Ce lieu », suivi des lieux qu'il contient. Ceux qui en contiennent d'autres sont à leur tour des répertoires, et le reste sont des tuiles avec une petite carte de l'endroit de chacun (quand il a des coordonnées). Le chemin au-dessus permet de remonter.

Cliquer sur la tuile d'un lieu le montre dans le panneau latéral, comme cliquer sur une ligne dans la liste. Ouvrir un répertoire y montre aussi ce lieu.

Pour prendre plusieurs lieux, par exemple deux à fusionner, maintenez Ctrl (Cmd sur un Mac) et cliquez sur chacun. Cela marche aussi sur les répertoires, dans les tuiles comme dans l'arborescence : avec Ctrl maintenu, un répertoire est ajouté à la sélection au lieu de s'ouvrir. Maj+clic prend une suite de tuiles, comme dans la liste.

Un lieu qui est dans plusieurs lieux (une ville dans un comté jusqu'en 1850 et dans un autre ensuite) figure sous chacun, avec les dates de ce lien sous son nom.

Une recherche conserve la hiérarchie : les lieux qui correspondent sont montrés dans ceux où ils se trouvent, et l'arborescence s'ouvre jusqu'à eux. Les lieux englobants qui ne correspondent pas sont estompés, puisqu'ils ne sont là que pour montrer où sont les correspondances. Effacez la recherche pour revoir tous les lieux.

Si un lieu est enregistré dans un lieu qui est lui-même dans le premier (une boucle), il figure au premier niveau, marqué « Dans une boucle », pour que vous puissiez le trouver et corriger ses lieux englobants. Si la plupart de vos lieux ne sont encore dans aucun autre, l'arborescence le dit. Ajouter des lieux englobants à la main, ou avec la recherche Wikidata, la construit peu à peu.

Quand le lieu ouvert contient des lieux qui ont des coordonnées, une carte au-dessus des tuiles montre une épingle pour chacun (voir [Cartes](Maps.fr#a-map-of-the-places-inside-a-place)).

#### Les lieux tels qu'ils étaient une année donnée <a id="places-as-they-were-in-a-year"></a>

Les lieux changent de nom et passent dans d'autres comtés et pays. Le curseur au-dessus des tuiles montre la hiérarchie telle qu'elle était : faites-le glisser, ou activez **Choisir une période** à côté. Avec les deux extrémités ensemble, il montre une seule année (« 1900 ») ; écartez-les pour une période (« 1900–1950 »). La hiérarchie change quand vous relâchez le curseur, ou au fur et à mesure quand vous le déplacez avec les flèches. Désactivez **Choisir une période** pour revoir tous les lieux à toutes les dates.

Chaque lieu ne figure alors que dans les lieux où il se trouvait ces années-là, et porte le nom qu'il avait. La ville d'Ohlau, en Prusse jusqu'en 1945, et Oława, en Pologne depuis 1945, figure sous la Prusse en 1900, sous la Pologne en 1960, et sous les deux pour 1900–1950. Sur une période, un lieu montre le nom qu'il avait à la fin, avec ses autres noms de ces années en gris derrière : « Oława (Ohlau) ». Quand un lieu avait des noms en plusieurs langues, c'est la langue du format de lieux choisi dans les Préférences qui est utilisée, comme pour les titres de lieux. Indiquez la langue de chaque nom dans l'éditeur de lieux pour que cela fonctionne.

Les noms et lieux englobants sans date comptent toujours. « Avant 1945 » et « à partir de 1945 » remontent ou avancent sans limite ; une année seule (« 1945 ») couvre toute cette année. Un nom daté « vers 1850 » (ou estimé) compte pour les années de part et d'autre réglées sous **Portée des dates « vers »** dans les Préférences : 50 par défaut, comme dans Gramps, donc de 1800 à 1900. Réduisez cette valeur si vos dates « vers » sont plus précises que cela.

Les lieux qui ont un trou dans ces années sont aussi réunis dans un répertoire en haut, **Il manque un nom ou un lieu englobant en 1900** : un lieu sans nom pour ces années (Gramps écrirait « ? » dans son titre), ou un lieu qui est dans d'autres, mais dans aucun à ce moment-là. Chaque tuile dit lequel des deux. C'est un moyen rapide de trouver une date qui manque ou qui est mal saisie.

Certaines personnes datent exprès un lieu englobant du « 1er janvier 1 », pour qu'il ne convienne jamais à une vraie date et reste hors du titre du lieu, comme dans Gramps : Harvard gardée sous Cambridge mais intitulée seulement « Harvard », ou les océans réunis sous un lieu « Océans ». Toute date de ce genre, en l'an 1 ou avant, compte ici comme toujours valable : le lieu reste dans ce lieu pour toutes les années, n'est pas compté comme un trou, et n'étire pas le curseur jusqu'à l'an 1. Son titre omet toujours ce lieu. Pour regrouper des lieux (plutôt que pour cacher un lieu dans un titre), un [répertoire d'étiquette](#tag-folders) fait le même travail sans lieu ni date inventés.

Tant que **Choisir une période** est activé, déplacer un lieu enregistre un changement de limites à partir d'une date (voir [Enregistrer un changement de limites](#recording-a-boundary-change)). **Nouveau lieu ici** est alors désactivé. Les années du curseur sont mémorisées, comme le répertoire ouvert.

#### Déplacer des lieux dans la hiérarchie <a id="moving-places-in-the-hierarchy"></a>

Faites glisser les lieux pour les déplacer : sélectionnez une ou plusieurs tuiles (Ctrl/Cmd+clic), puis faites-les glisser sur la tuile d'un autre lieu (un répertoire, ou un lieu simple, qui devient alors un répertoire), sur un lieu de l'arborescence à gauche, ou sur un lieu du chemin au-dessus des tuiles. Déposez-les sur **Lieux** pour en faire des lieux de premier niveau. Restez un moment au-dessus d'un lieu fermé dans l'arborescence et il s'ouvre, pour que vous puissiez déposer plus bas.

Un déplacement change le lieu englobant de chaque lieu : celui où il était montré est remplacé par celui sur lequel vous l'avez déposé, en gardant les dates de ce lien. Les autres lieux où il se trouve aussi restent tels quels. Maintenez Ctrl (Cmd sur un Mac) en déposant pour le garder où il est et ajouter plutôt le nouveau lieu comme autre lieu englobant.

**Déplacer vers un lieu…**, au-dessus des tuiles, fait la même chose sans glisser : prenez le lieu dans une recherche, ou choisissez le premier niveau. **Nouveau lieu ici** ouvre l'éditeur d'un nouveau lieu déjà placé dans le lieu ouvert.

Un déplacement est un seul changement, quel que soit le nombre de lieux, avec un **Annuler** juste après. Un lieu ne peut pas être déplacé dans lui-même, ni dans un lieu qu'il contient.

Les titres suivent le déplacement. Un lieu déplacé dont le titre était construit d'après la hiérarchie, vide, ou réduit à son nom reçoit un titre construit d'après son nouveau lieu, sauf si son nom énumère déjà ses lieux, comme c'est souvent le cas des noms importés (« 17 Bruton St., London, England ») ; celui-là est laissé tel quel pour ne pas se répéter. Sous les lieux déplacés, les titres construits d'après la hiérarchie sont reconstruits aussi (déplacez un comté, et les titres de ses villes nomment le nouvel état) ; un titre que vous avez saisi vous-même, un titre vide ou réduit au nom y est laissé tranquille. L'avis dit combien de titres en dessous ont été mis à jour, et Annuler les remet aussi. Déplacer demande des droits d'éditeur ou plus. Vous pouvez aussi changer la place d'un lieu dans la liste **Lieux englobants** de son panneau latéral.

#### Les répertoires d'étiquette <a id="tag-folders"></a>

Certains groupes de lieux ne sont pas géographiques : les océans, les lieux qui n'existent plus, ceux d'une étude sur un seul patronyme, ceux qui restent à vérifier. Pour les garder ensemble sans inventer un lieu « Océans » où les mettre, utilisez une étiquette dont le nom commence par **Places:** (« Places: Océans »). Chacune de ces étiquettes est un répertoire en haut de la hiérarchie, nommé d'après le reste de l'étiquette (« Océans »), qui contient tous les lieux qui la portent. Créez l'étiquette dans le panneau latéral d'un lieu (**Étiquettes**, puis **+**) ou dans la liste des étiquettes.

Faites glisser des lieux sur un répertoire d'étiquette pour leur donner son étiquette. Cela ne les retire pas des lieux où ils sont : un lieu qui est dans un comté et dans le répertoire « À vérifier » figure dans les deux. Faites glisser un lieu hors d'un répertoire d'étiquette (sur un lieu, ou sur **Lieux**) pour lui retirer l'étiquette ; **Nouveau lieu ici**, dans un répertoire d'étiquette, crée un lieu qui la porte. Chaque action est un seul changement, avec un **Annuler**.

Un répertoire d'étiquette vaut à toutes les dates, donc il reste là quand **Choisir une période** est activé, mais y figurer ne compte pas comme être dans un lieu : un lieu d'un répertoire d'étiquette qui n'est dans aucun lieu ces années-là est quand même signalé comme en manquant un. Les étiquettes ne changent jamais le titre d'un lieu. Dans Gramps sur ordinateur, les mêmes étiquettes sont là pour filtrer la vue Lieux.

#### Enregistrer un changement de limites <a id="recording-a-boundary-change"></a>

Les frontières bougent : la Hollande s'est divisée en Hollande-Septentrionale et Hollande-Méridionale en 1840, un comté éclate en plusieurs, le Grand Londres a absorbé en 1965 des parties du Middlesex, du Kent, du Surrey et de l'Essex. Le lieu englobant de chaque ville change à une date, et avant, modifier les villes une à une était le seul moyen de l'enregistrer.

Un déplacement avec une date le fait pour beaucoup de lieux à la fois. Activez **Choisir une période**, ouvrez l'ancien lieu, sélectionnez les villes concernées (Ctrl/Cmd+clic, ou Ctrl/Cmd+A pour toutes) et faites-les glisser sur leur nouveau lieu. **À partir de quand ?** demande la date, en partant de la première année du curseur ; saisissez un mois ou un jour si vous le connaissez (« 1 avril 1840 »). À partir de cette date, les villes sont dans le nouveau lieu, et leur lien avec l'ancien se termine la veille. **Déplacer vers un lieu…** a le même champ de date de début, et quand la période est désactivée, il est facultatif.

La façon dont l'ancien lien se termine dépend de sa date. Un lien non daté devient « jusqu'au 31 mars 1840 », et « à partir de 1600 » devient « de 1600 au 31 mars 1840 ». Un lien dont la date est « vers », « avant », une date unique ou un intervalle ne peut pas être coupé proprement, donc ce lieu n'est pas changé du tout : l'avis dit combien ont été laissés ainsi, et ils restent sélectionnés pour que vous puissiez ouvrir chacun. Un lien daté du « 1er janvier 1 » n'est jamais terminé.

Quand les lieux viennent d'un [répertoire d'étiquette](#tag-folders) ou du répertoire **Il manque un nom ou un lieu englobant…** et non de leur ancien lieu, le lien qui se termine est celui vers un lieu du même type que le nouveau : comté pour comté, province pour province. Les hiérarchies d'un autre type, ecclésiastiques, judiciaires ou autres, ne sont pas touchées. Une ville qui n'était alors dans aucun lieu de ce type est simplement ajoutée, et l'avis les compte aussi.

Les répertoires d'étiquette sont donc le bon moyen de réunir les lieux d'un changement qui traverse des frontières. Étiquetez les villes « Places: Vers le Grand Londres » au fur et à mesure que vous les trouvez ; quand vous êtes prêt, ouvrez ce répertoire, sélectionnez-les toutes, et faites-les glisser sur le Grand Londres avec la date. Elles quittent le répertoire, puisque sortir d'un répertoire d'étiquette retire son étiquette.

Maintenir Ctrl (Cmd sur un Mac) en déposant ajoute le nouveau lieu à partir de cette date et ne termine rien. Déposer sur **Lieux** termine le lien avec l'ancien lieu sans en ajouter. Chaque changement de limites est un seul changement, avec un **Annuler**, et les titres qui suivent la hiérarchie sont mis à jour comme pour tout déplacement.

#### Types de lieu <a id="place-types"></a>

Le champ Type de chaque niveau est aussi déduit de Wikidata, d'après une table d'environ 2700 classes de divisions administratives et d'habitats couvrant la plupart des pays (pas seulement le schéma américain ville/comté/état/pays). Une classe non reconnue laisse le Type vide sur l'écran de confirmation, à choisir ou à saisir vous-même.

#### Titres des lieux recherchés <a id="titles-for-looked-up-places"></a>

Chaque niveau créé par la recherche reçoit son propre nom et un titre
écrit dans le format de lieu actif de l'arbre. Voir
[Cartes](Maps.fr#names-and-titles-from-wikidata) pour la façon dont les noms,
les titres et leurs langues sont choisis.

#### Des titres de lieu où l'on peut chercher <a id="place-titles-you-can-search"></a>

Un lieu a à la fois un **Nom** (« Indianapolis ») et un **Titre**
enregistré (« Indianapolis, Marion County, Indiana, United States »).
L'éditeur de lieu montre les deux. Le tableau des Lieux montre le titre
enregistré, et sa zone de recherche porte sur lui, si bien qu'une
recherche de « Marion » trouve tous les lieux dont le titre mentionne
Marion County, et la liste montre pourquoi chacun correspond.

Quand le titre diffère de celui que le format de lieux actif (voir **Préférences**) construirait d'après le nom et les lieux englobants, deux choix apparaissent sous le champ Titre : **Votre titre** et **À partir du nom et des lieux englobants**, chacun avec son texte complet. Prenez l'un ou l'autre, et revenez en arrière si vous changez d'avis avant d'enregistrer. Cela se présente après qu'une recherche Wikidata a ajouté des lieux englobants à un lieu qui avait déjà un titre, après le déplacement d'un lieu dans un autre lieu englobant, pour un titre plus ancien que la hiérarchie du lieu, ou pour un lieu enregistré sans aucun titre (**Votre titre** le dit alors, et la liste des lieux montre seulement son nom). Le choix apparaît une fois les lieux englobants chargés, et pas du tout quand les deux titres sont déjà identiques.

Saisir un nouveau nom reconstruit le titre pour vous, tant que le titre
suivait encore le nom : vide, le nom seul, ou un titre reconstruit. Un
titre que vous avez tapé vous-même n'est pas touché. Le nom lui-même reste
seulement le nom propre du lieu, pour que les titres automatiques ailleurs
ne répètent pas les lieux englobants.

Pour donner d'un coup à beaucoup de lieux leur titre construit, sélectionnez-les dans la liste des lieux et utilisez **Titres** (voir [Reconstruire beaucoup de titres de lieux](#rebuilding-many-place-titles)).

#### Les titres dans un lieu renommé <a id="titles-inside-a-renamed-place"></a>

Renommer un lieu change les titres de ceux qu'il contient : renommez « Illinois Territory » en « Illinois », et « Springfield, Sangamon County, Illinois Territory » n'est plus à jour. Quand vous enregistrez le changement de nom, les lieux qu'il contient et dont le titre était construit d'après le nom et la hiérarchie reçoivent le nouveau titre construit. Changer le type d'un lieu, ses autres noms ou ses lieux englobants fait de même.

Les titres que vous avez saisis vous-même, les titres vides et ceux qui ne sont que le nom du lieu sont laissés tranquilles. Un avis dit combien de titres ont été mis à jour, avec un **Annuler** qui ne remet que ces titres ; le changement de nom lui-même reste, et peut s'annuler depuis l'**Historique** du lieu. Cela demande des droits d'éditeur ou plus. Si les lieux sont encore en cours de chargement quand vous enregistrez, les titres intérieurs restent tels qu'ils étaient.

#### Autres noms <a id="alternate-names"></a>

Les **Détails** d'un lieu listent ses **Autres noms**, que vous pouvez ajouter, modifier et retirer. Chacun a un nom, une langue (comme `en`, `fr` ou `la`, ou rien) et une date facultative pour l'époque où le nom s'appliquait, par exemple un nom plus ancien et la période où il était en usage. Chaque nom est dans son propre cadre avec sa langue et sa date, pour qu'on sache clairement quelle date va avec quel nom. Le panneau de détail les liste sous **Alias**, et ils servent aussi à la recherche.

Fusionner des lieux et l'option **Remplacer le nom** de Wikidata ajoutent des autres noms pour vous : une fusion garde les noms du lieu qui disparaît, et un nom remplacé reste comme autre nom. Cela peut laisser des quasi-doublons, comme « Indianapolis » en deux langues ou d'anciens noms en forme de titre complet comme « Indianapolis, Marion Co., IN », que vous pouvez maintenant retirer ici.

Un titre utilise d'abord le nom principal, puis ceux-ci dans l'ordre : le premier valable à la date, dans la langue du format de lieux. Voir plus bas dans quels cas un autre nom se retrouve dans les titres à la place du principal.

#### Corriger les langues des noms de lieux <a id="fixing-place-name-languages"></a>

Un titre utilise le premier nom de chaque lieu dans la langue du format de lieux, comme Gramps sur ordinateur, en commençant par le nom principal. Un lieu dont le nom principal a une autre langue que l'un de ses autres noms montre ce dernier dans les titres. Les versions antérieures de **Remplacer le nom** de Wikidata laissaient des lieux ainsi : le nouveau nom recevait la langue de Wikidata (« en »), et l'ancien, gardé sans langue, continuait de l'emporter.

**Outils > Corriger les langues des noms de lieux…** trouve ces lieux et liste ce qu'il changerait avant de changer quoi que ce soit. Il donne à chaque nom principal la langue du format de lieux. Il reconstruit aussi les titres enregistrés qui suivaient les anciens noms, y compris ceux de lieux plus bas qui contiennent le nom d'un lieu corrigé. Un titre que vous avez écrit vous-même est laissé tranquille.

Chaque lieu est enregistré séparément, donc chacun peut s'annuler depuis son **Historique**. Les lieux que quelqu'un d'autre a changés après l'affichage de la liste gardent ces changements.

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
contour : si le lieu a déjà le contour de cet élément Wikidata, il est
gardé tel quel (y compris vos modifications) et aucun nouveau n'est
récupéré.

#### Noms de lieu datés <a id="dated-place-names"></a>

Le nom propre (principal) d'un lieu peut porter une date et une langue,
avec le même éditeur de date que les évènements et les citations. C'est
ce que lit la visibilité par date des surcouches de carte (voir
[Cartes](Maps.fr#when-an-overlay-appears)).

#### Coller des coordonnées depuis un site de cartes <a id="pasting-coordinates-from-a-map-site"></a>

Coller une paire « latitude, longitude », telle que Google Maps ou
OpenStreetMap la copient (`42.69861, 2.89556`), dans l'un des deux champs
remplit les deux. Tout ce qui n'est pas une paire se colle normalement.
Une valeur seule avec une virgule décimale comme `42,5` est laissée telle
quelle au lieu d'être coupée en latitude 42 et longitude 5.

#### Le code d'un lieu <a id="place-code"></a>

Le champ Code contient un code court pour le lieu, comme un code de pays (`GB`) ou un code postal, le même champ que Code dans l'éditeur de lieux de Gramps sur ordinateur.

#### Autres emplacements <a id="alternate-locations"></a>

Les autres emplacements (Alternate Locations) listent pour un lieu des adresses à l'ancienne : rue, localité, ville, paroisse, comté, état, code postal, pays et téléphone. Gramps les utilisait avant que les lieux ne deviennent une hiérarchie, et les garde pour noter à quoi un lieu appartenait à d'autres époques, comme une paroisse ou un comté antérieurs. Les arbres importés de GEDCOM ou de vieilles versions de Gramps en ont souvent.

Ajoutez-en un avec le bouton « + » de cette liste, remplissez ceux de ses champs que vous voulez, et retirez-le avec « − ». C'est la même liste que l'onglet correspondant de Gramps sur ordinateur, donc les changements y apparaissent aussi.

### Note

Tous les champs d'une note sont modifiables : son texte et sa mise en forme, son type, sa confidentialité, ses étiquettes, et si elle est préformatée.

### Les notes préformatées <a id="preformatted-notes"></a>

L'interrupteur Préformaté de l'éditeur de notes est le même réglage que la case du même nom dans Gramps sur ordinateur. Activez-le pour une note disposée avec des espaces et des tabulations, comme la transcription d'un recensement en tableau. Gramps garde alors cet espacement dans les rapports au lieu de recomposer le texte.

Quand il est activé, l'éditeur utilise une police à chasse fixe et ne coupe pas les longues lignes, pour que les colonnes s'alignent pendant la saisie, telles que la note s'affiche sur son enregistrement. La touche Tab insère une tabulation au lieu de passer au champ suivant ; Maj+Tab sort toujours de l'éditeur.

### Mettre en forme une note <a id="formatting-a-note"></a>

Le texte d'une note se modifie avec un éditeur de texte enrichi. La barre d'outils a gras, italique, souligné, barré, exposant, indice, surlignage et couleur du texte, plus un bouton qui efface la mise en forme, et annuler/rétablir. Ctrl/Cmd+B, I et U fonctionnent comme d'habitude, Ctrl/Cmd+Maj+H surligne, et quelques raccourcis s'appliquent pendant la saisie : `**bold**`, `_italic_`, `~~struck~~` et `==highlighted==`. Un `*` seul est laissé tel quel, donc les marques de naissance comme `*1850` restent comme vous les avez saisies.

La mise en forme est stockée à la manière de Gramps (le texte stylé propre à la note), et non en HTML ou en Markdown. Une note mise en forme ici a le même aspect dans Gramps sur ordinateur et dans Gramps Web, et inversement. Les mises en forme que ces applications prennent en charge mais que cette barre d'outils ne propose pas, comme la police et sa taille, sont affichées et conservées quand vous modifiez le texte autour.

Les notes sont disposées ligne par ligne, comme dans Gramps : Entrée commence une nouvelle ligne, et une ligne blanche est simplement une ligne vide. Il n'y a ni titres ni listes, car une note Gramps n'a aucun moyen de les stocker.

### Les liens dans une note <a id="links-in-a-note"></a>

Le bouton de lien transforme le texte sélectionné en lien vers une page web. Le bouton à côté, avec une personne et une flèche, fait plutôt un lien vers un enregistrement de l'arbre : choisissez le type d'enregistrement (Individu, Famille, Évènement, Lieu, Source, Citation, Dépôt, Media ou Note) et cherchez-le. Si du texte est sélectionné, il devient le lien ; sinon, c'est le nom de l'enregistrement qui est inséré comme lien. Ce sont les mêmes liens d'enregistrement que ceux de l'éditeur de notes de Gramps sur ordinateur.

Cliquer sur un lien d'enregistrement dans une note ouvre cet enregistrement. Les liens web s'ouvrent dans un nouvel onglet.

### Les images dans une note <a id="pictures-in-a-note"></a>

Le bouton d'image place une image dans le texte : prenez un média existant ou téléversez une nouvelle image. L'image se met dans la ligne où était le curseur, peut être déplacée en la faisant glisser, et s'efface comme n'importe quel caractère.

L'image est stockée à la manière de Gramps Web : comme un lien vers le média, donc Gramps sur ordinateur la montre comme un lien. Cliquer sur une image dans une note ouvre son enregistrement de média.

## Ce qui est partiellement modifiable, par type <a id="whats-partially-editable-by-type"></a>

### Média <a id="media"></a>

#### Ce qui est modifiable <a id="what-you-can-edit"></a>

Le bouton **Éditer** ouvre la boîte de dialogue d'édition du média, avec son chemin, sa description, sa date, sa confidentialité et ses attributs. Le type et la somme de contrôle du fichier restent ceux que le serveur a déterminés au téléversement. Les citations, notes et étiquettes se modifient par les mêmes sections d'enregistrements liés que pour tous les autres types.

#### Le chemin d'un média <a id="media-path"></a>

Le chemin dit où le fichier est stocké, relativement au répertoire de médias de l'arbre, comme dans Gramps sur ordinateur. Le changer fait pointer l'élément vers un autre fichier ; cela ne déplace ni ne renomme le fichier lui-même. Utilisez-le pour corriger un élément dont le fichier a été déplacé ou renommé sur le serveur. Si rien n'est stocké au nouveau chemin, l'élément ne montre pas d'image.

#### Les attributs d'un média <a id="media-attributes"></a>

Les attributs sont des informations supplémentaires sur le fichier, sous forme de paires type/valeur, comme un photographe, un copyright ou une cote d'archives. Ajoutez, changez ou retirez-les dans la boîte de dialogue d'édition du média avec **+ Ajouter un attribut**. Les attributs enregistrés apparaissent dans la section Attributs du panneau latéral de l'élément.

#### Réduire les grandes images <a id="shrinking-large-images"></a>

Quand vous ajoutez une image volumineuse, de plus de 5 Mo ou de plus de 5000 pixels sur son plus grand côté, gramps-connect demande avant de la téléverser. Vous pouvez garder l'original, ou téléverser une copie réduite de 4000, 2500 ou 1600 pixels sur son plus grand côté. La boîte de dialogue montre la taille que donne chaque choix. Cela vaut quelle que soit la façon d'ajouter l'image : en la déposant sur l'application, avec le sélecteur de fichiers, dans la liste de médias d'un enregistrement, avec **Insérer une image** dans une note ou parmi les photos d'un récit.

Une copie réduite suffit largement pour tout ce qui se regarde à l'écran, comme une surcouche de carte, une photo sur la diapositive d'un récit ou une image dans une note, et elle se charge bien plus vite partout où elle s'affiche. Gardez l'original quand les détails fins comptent, comme de petits caractères sur un document numérisé.

Le redimensionnement se fait dans votre navigateur avant tout envoi. La copie garde le format de l'image (un PNG garde sa transparence), et un JPEG garde ses informations de photo, comme la date de prise de vue, l'appareil et l'emplacement. Si vous ajoutez plusieurs grandes images à la fois, une seule question vaut pour toutes. La boîte de dialogue retient votre dernier choix, et **Annuler** ne téléverse rien. Les photos de téléphone ordinaires sont assez petites pour que la question ne se pose pas.

#### La date d'un média <a id="the-media-date"></a>

La date d'un média est celle où la photo a été prise (ou le document écrit), comme dans Gramps sur ordinateur. La boîte de dialogue d'édition du média le dit sous le champ Date.

Pour une numérisation, utilisez la date de l'original, pas le jour où il a été numérisé. Quand une photo montre quelque chose qui s'est passé à un autre moment, comme une image plus tardive d'un mariage antérieur, gardez ici la date propre de la photo et liez plutôt la photo à cet évènement. L'évènement a sa propre date.

#### Afficher les fichiers dans le navigateur <a id="viewing-files-in-the-browser"></a>

Les photos s'ouvrent en taille réelle au clic. Un élément Médias (ou
Sortie) dont le fichier est un PDF, une vidéo, un son, un SVG ou un format
de type texte (HTML, JSON, texte brut, CSV, GEDCOM, KML/XML, ...) a à la
place un bouton Afficher, qui ouvre le fichier dans le navigateur au lieu
d'obliger à le télécharger.

Les aperçus HTML sont affichés de façon isolée (sans scripts), pour que la
mise en forme d'un rapport généré s'affiche sans jamais rien y exécuter.
Les ressources liées par un chemin relatif ne se chargent toutefois pas,
puisque seul ce fichier est disponible, pas un répertoire de fichiers voisins.

#### Zoomer dans une photo <a id="zooming-a-photo"></a>

La visionneuse de photos en plein écran a des boutons pour réduire (−) et agrandir (+) dans le coin supérieur droit, à côté de Télécharger. Chaque clic agrandit de moitié, vers le milieu de l'écran, jusqu'à 8 fois la taille ajustée.

Vous pouvez aussi zoomer avec la molette ou en écartant deux doigts, vers l'endroit que vous pointez, ou double-cliquer pour agrandir et encore pour revenir. Les touches + et − zooment aussi, et 0 ajuste de nouveau la photo à l'écran.

Une fois la photo agrandie, faites-la glisser (ou utilisez les flèches) pour vous y déplacer. Elle s'arrête à ses bords, donc vous ne pouvez pas la perdre hors de l'écran.

Cliquez sur la zone sombre autour de la photo ou sur le bouton de fermeture, ou appuyez sur Échap, pour fermer la visionneuse. Cliquer sur la photo elle-même ne la ferme pas.

#### Parcourir les photos d'un enregistrement <a id="going-through-a-records-photos"></a>

Quand vous ouvrez une photo depuis un individu, une citation ou tout autre enregistrement qui en a plusieurs, la visionneuse en plein écran a des boutons fléchés à gauche et à droite pour la photo précédente et la suivante. Les touches fléchées gauche et droite font de même. Après la dernière photo revient la première, et le coin supérieur gauche montre où vous en êtes, par exemple « 2 / 5 ».

Seules les photos sont comprises. Les PDF, vidéos et autres fichiers s'ouvrent toujours avec leur propre bouton Afficher. Les images d'un article de blog fonctionnent de la même façon.

Quand la photo est agrandie, les touches fléchées vous y déplacent ; appuyez sur 0 pour l'ajuster de nouveau à l'écran, ou utilisez les boutons. Les boutons sont masqués pendant que vous identifiez quelqu'un sur une photo.

#### Télécharger un fichier <a id="downloading-a-file"></a>

Chaque média a un bouton Télécharger, sur la même rangée qu'Afficher (et que Plan, pour une surcouche de carte). Les fichiers que le navigateur ne peut pas du tout montrer, comme un zip, l'ont aussi, puisque c'est le seul moyen d'obtenir le fichier. Les éléments de Sortie ont Télécharger au même endroit, à côté d'Afficher ; après le téléchargement, il vous est demandé si vous voulez garder le fichier généré. Les récits et les articles de blog mettent aussi leur Télécharger sur cette rangée, donc il est toujours sous le titre de l'enregistrement, à côté du bouton qui le montre.

La visionneuse de photos en plein écran et la visionneuse de fichiers ont
aussi un bouton Télécharger dans le coin supérieur droit, à côté du bouton
de fermeture. Il enregistre le fichier déjà affiché, donc rien n'est
récupéré deux fois.

Le fichier est enregistré sous son nom d'origine : le nom donné à un
rapport ou un export généré, sinon le nom propre du fichier d'après son
chemin enregistré (sans répertoires), sinon le handle de l'enregistrement.

## Travailler avec de nombreux enregistrements <a id="working-with-many-records"></a>

### Sélectionner plusieurs enregistrements <a id="selecting-several-records"></a>

Cliquez sur une ligne pour la sélectionner. Ctrl/Cmd+clic ajoute ou
retire une ligne de plus, et Maj+clic sélectionne toutes les lignes entre
la dernière sur laquelle vous avez cliqué et celle-ci, aussi éloignées
soient-elles. Survoler la liste un instant affiche un rappel de ces
raccourcis.

Avec deux lignes sélectionnées, le panneau de droite les montre côte à côte, avec Fusionner, Supprimer, Étiquette et Vie privée au-dessus. Avec trois ou plus, il liste la sélection (les 100 premières, puis combien d'autres) avec Supprimer, Étiquette et Vie privée. Chacune est nommée comme dans son propre en-tête : un individu par son nom, un évènement par son type et sa date (par ex. « Naissance : 1990 »).

### Le lien de parenté entre deux individus sélectionnés <a id="how-two-selected-people-are-related"></a>

Dans Individus, juste sous les boutons en haut du panneau de droite, une phrase d'une ligne dit quel est le lien de parenté, avec les mêmes mots que Gramps. Avec un seul individu sélectionné, elle le relie à votre [individu par défaut](Search-and-Filters.fr#relationship-to-your-home-person). Prenez-en un second (Ctrl/Cmd+clic) et la même ligne, sous Fusionner, Supprimer et Étiquette, dit quel est le lien du second avec le premier, par exemple que Xena Cousin est une cousine éloignée de Hal Home. **Graphe** ouvre la fenêtre Relation sur les deux (voir plus bas).

La ligne a toujours la même hauteur, donc les boutons au-dessus et les détails en dessous ne bougent pas quand vous parcourez la liste. Une phrase trop longue pour le panneau est coupée ; passez la souris dessus pour la lire en entier.

La recherche se fait sur gramps-web-api et suit parents, enfants, frères et sœurs et mariages jusqu'à 15 liens, donc la belle-famille et les liens par mariage comptent aussi. Quand il n'y a rien dans cette limite, la ligne dit qu'ils ne sont pas apparentés.

### La fenêtre Relation <a id="the-relationship-window"></a>

Le diagramme du lien de parenté entre deux individus s'ouvre dans une fenêtre flottante, comme Recherche externe : la phrase, et en dessous les personnes intermédiaires, le même diagramme que le [diagramme Relation](Charts.fr#relationship-chart), avec des boutons de page quand ils sont liés de plus d'une façon. Cliquez sur n'importe qui dans le diagramme pour l'ouvrir, ou pour le voir sur le Plan, le Graphique temporel ou l'Arbre.

La fenêtre reste sur les deux individus pour lesquels elle a été ouverte pendant que vous vous déplacez dans l'application, pour que vous gardiez le lien sous les yeux en vous renseignant sur ceux qui s'y trouvent. Il n'y a qu'une fenêtre Relation : l'ouvrir pour une autre paire la fait passer à celle-ci. Déplacez-la par sa barre de titre, redimensionnez-la par n'importe quel bord ou coin, double-cliquez sur le titre pour l'agrandir au maximum, ou réduisez-la en une pastille en bas de l'écran. Sa position et sa taille sont mémorisées.

### Sélectionner tout ce qu'affiche une liste <a id="selecting-everything-a-list-shows"></a>

Ctrl/Cmd+A (quand vous n'êtes pas en train de saisir dans un champ)
sélectionne toutes les lignes de la liste : tout ce qu'affiche votre
recherche ou filtre actuel, ou la liste entière s'il n'y en a pas. Sur une
grande liste encore en chargement, le panneau affiche « Sélection… 12 000
sur 48 000 » et la sélection se complète une fois toutes les lignes
arrivées.

C'est ainsi qu'on supprime, étiquette ou rend privé tout ce que trouve un filtre : filtrez, appuyez sur Ctrl/Cmd+A, puis sur Supprimer, Étiquette ou Vie privée.

### Annuler une suppression <a id="undoing-a-delete"></a>

Quand vous avez supprimé un enregistrement avec son bouton **Supprimer**, un avis en bas de l'écran dit ce qui a été supprimé, avec un lien **Annuler**. Il reste environ 12 secondes. Annuler ramène l'enregistrement avec tous les liens vers lui que la suppression avait nettoyés, et tout enregistrement supprimé avec lui (comme les citations d'une source supprimée), le tout en une étape.

Annuler la suppression d'un lieu remet aussi en place les lieux qu'il contenait, que la suppression avait remontés dans son lieu englobant. Si quelqu'un a changé l'un de ces enregistrements entre-temps, l'annulation ne se fait pas et l'avis le dit.

Les discussions et les sorties ne proposent pas Annuler : leurs messages et notes de rapport sont supprimés séparément. Leur boîte de dialogue de suppression le dit.

### Supprimer de nombreux enregistrements <a id="deleting-many-records"></a>

La boîte de dialogue indique combien d'enregistrements elle va supprimer.
Au-delà de 500, elle demande d'abord votre mot de passe (sauf si vous vous
êtes connecté dans les 15 dernières minutes environ), comme garde-fou
contre la suppression par erreur du mauvais ensemble, par ex. un
Ctrl/Cmd+A avec le mauvais filtre.

Une grosse suppression affiche sa progression et ne peut pas être fermée
avant la fin. Avec Gramps Web API 3.25.0 ou ultérieur, elle s'exécute sur
le serveur en une seule modification. Sur les serveurs plus anciens, elle
procède par lots de 500 : si quelque chose échoue en cours de route, la
boîte de dialogue indique combien ont déjà été supprimés et la liste
montre ce qui reste.

Supprimer des lieux rattache tout lieu qu'ils englobaient au lieu le plus
proche qui existe encore, quel que soit le nombre supprimé d'un coup.

Contrairement à la suppression d'un seul enregistrement, une suppression groupée [ne peut pas encore être annulée depuis Gramps Connect](#what-cant-be-undone-yet).

### Étiqueter de nombreux enregistrements <a id="tagging-many-records"></a>

**Étiquette** ajoute une étiquette à tous les enregistrements sélectionnés ou, avec **Retirer l'étiquette**, leur en enlève une. L'ajout accepte aussi un nouveau nom, ce qui crée l'étiquette. Toute la sélection est modifiée en un seul changement sur le serveur : soit tout se fait, soit rien, et cela apparaît comme une seule entrée dans l'historique de l'arbre. À la fin, un message dit combien d'enregistrements ont changé et combien avaient déjà (ou n'avaient pas) l'étiquette.

Au-delà de 500 enregistrements, cela tourne en arrière-plan sur le serveur, et la boîte de dialogue montre l'avancement. On ne peut pas l'interrompre en cours de route, puisque c'est un seul changement.

### Rendre beaucoup d'enregistrements privés ou publics <a id="making-many-records-private-or-public"></a>

**Vie privée**, à côté d'Étiquette, rend tous les enregistrements sélectionnés privés, ou publics, en un seul changement là aussi. Les enregistrements privés sont cachés aux utilisateurs qui ont le rôle Invité. Seul chaque enregistrement lui-même change, pas les références et autres détails qu'il contient, comme avec l'interrupteur Privé de l'éditeur d'un enregistrement.

Étiquette et Vie privée demandent Gramps Web API 3.26 ou plus récent, et ne sont pas proposés dans la liste des étiquettes, puisqu'une étiquette ne peut être ni étiquetée ni privée.

### Reconstruire beaucoup de titres de lieux <a id="rebuilding-many-place-titles"></a>

**Titres**, à côté de Vie privée dans la liste des lieux, donne à chaque lieu sélectionné le titre construit d'après son nom et les lieux où il se trouve, dans le format de lieux choisi dans les **Préférences**. C'est le choix **À partir du nom et des lieux englobants** de l'éditeur, pour des centaines de lieux à la fois : utile quand les titres ont été saisis à la main au fil des ans, importés dans des styles mélangés, ou écrits avant que les lieux n'aient une hiérarchie.

Pour corriger un groupe, filtrez la liste des lieux (par exemple sur un pays, ou avec une recherche), appuyez sur Ctrl/Cmd+A pour tous les sélectionner, puis sur **Titres**. Une liste montre le titre actuel de chaque lieu et le nouveau avant tout enregistrement. Les lieux qui ont déjà le titre construit, et ceux sans nom, sont omis. Les titres que vous avez saisis vous-même sont remplacés aussi, donc parcourez d'abord la liste.

Tous les titres sont enregistrés en un seul changement, avec un **Annuler** juste après, et Annuler depuis l'**Historique** de n'importe lequel de ces lieux les remet tous. Si quelqu'un d'autre change l'un des lieux pendant que vous regardez la liste, rien n'est enregistré et vous pouvez réessayer. Titres demande des droits d'éditeur ou plus.

### Choisir un modèle pour beaucoup de sources <a id="choosing-a-template-for-many-sources"></a>

**Modèle**, à côté de Vie privée dans la liste des sources, choisit le modèle de citation de toutes les sources sélectionnées, pour que toutes leurs citations soient écrites de la même façon. C'est le **Modèle** de la Citation mise en forme d'une source, pour beaucoup de sources à la fois : filtrez ou cherchez dans la liste des sources (par exemple « Gazette »), appuyez sur Ctrl/Cmd+A pour toutes les sélectionner, puis sur **Modèle**.

Choisissez un modèle et appuyez sur **Appliquer**. Il remplace tout modèle que ces sources avaient choisi auparavant ; une citation qui a choisi le sien le garde. **Aucun modèle propre** retire leur choix, donc elles utilisent le modèle de leur genre de source, ou à défaut celui par défaut de l'arbre (voir [Un modèle pour chaque genre de source](Citations.fr#a-template-for-each-kind-of-source)).

Toutes les sources sont modifiées en un seul changement, avec un **Annuler** juste après, et Annuler depuis l'**Historique** de n'importe laquelle de ces sources remet tous les modèles. Les sources qui ont déjà le modèle sont laissées tranquilles. Si quelqu'un d'autre change l'une des sources entre-temps, rien n'est enregistré et vous pouvez réessayer. Modèle demande des droits d'éditeur ou plus.

## Fusionner les enregistrements en double <a id="merging-duplicate-records"></a>

Tous les types d'enregistrement sauf Étiquette peuvent être fusionnés :
sélectionnez deux enregistrements du même type (ctrl/cmd+clic dans une
liste), puis Fusionner.

### Quel enregistrement est conservé <a id="which-record-survives"></a>

Choisissez celui qui est conservé. Ses propres champs définitoires (nom,
titre, date, etc., selon le type) sont gardés et ceux de l'autre écartés,
tandis que ce qui a la forme d'une liste, comme les notes, citations,
médias et attributs, est combiné à partir des deux.

Après la fusion, l'enregistrement conservé est sélectionné, donc son panneau latéral montre le résultat.

### Annuler une fusion <a id="undoing-a-merge"></a>

Un avis après la fusion dit ce qui a été fusionné dans quoi, avec un lien **Annuler**. Annuler remet les deux enregistrements comme ils étaient, tout ce qui pointait vers celui qui a disparu pointant de nouveau vers lui, en une seule étape. Quand la fusion a aussi retiré le nom de l'autre lieu des autres noms, cela est annulé avec elle.

Si l'un des enregistrements a été changé après la fusion (par vous ou quelqu'un d'autre), Annuler s'arrête et le dit au lieu d'écraser ce changement.

### Distinguer deux lieux <a id="telling-two-places-apart"></a>

Lors d'une fusion de lieux, chaque choix montre le titre enregistré du lieu exactement tel qu'il est, et non le titre construit d'après ses lieux englobants. Deux doublons construisent en général le même titre d'après leur hiérarchie, donc c'est le titre enregistré (avec l'ID) qui permet de les distinguer.

### Le nom de l'autre lieu <a id="the-other-places-name"></a>

Gramps garde le nom du lieu qui disparaît comme autre nom de celui qui reste. C'est juste quand c'est vraiment un autre nom du lieu, mais pas quand c'est une faute d'orthographe (« Kentuky ») ou le même nom écrit autrement (« indiana », « , , Indiana »), qui resterait alors pour de bon.

Quand les noms diffèrent, la boîte de dialogue de fusion demande donc s'il faut garder ce nom comme autre nom. La case est décochée au départ quand les deux noms sont les mêmes aux majuscules, espaces et ponctuation près, et cochée sinon. Décochez-la et le nom est retiré des autres noms juste après la fusion. C'est un second changement, donc l'Historique le liste à part de la fusion.

### Références à l'enregistrement fusionné <a id="references-to-the-merged-record"></a>

Toutes les autres références à l'enregistrement qui n'est pas conservé
sont redirigées vers celui qui l'est, avant sa suppression.

### Familles aux parents différents <a id="families-with-different-parents"></a>

Famille est le seul type dont les deux enregistrements peuvent diverger
sur un parent. Dans ce cas, on vous demande, par rôle (père/mère), quel
côté garder.

### Fusionner des étiquettes <a id="merging-tags"></a>

Gramps ne sait pas fusionner des étiquettes, donc l'application s'en charge elle-même : tout ce qui porte l'étiquette écartée reçoit celle qui est conservée, puis l'étiquette écartée est supprimée. C'est quand même un seul changement, fait d'un coup ou pas du tout, avec le même **Annuler** que les autres fusions.

## Voir l'historique des modifications <a id="viewing-edit-history"></a>

Chaque enregistrement a un bouton Historique à côté de ses liens
Plan/Graphique temporel/Graphe. Il ouvre le journal des modifications de cet
enregistrement (qui a fait chacune, quand, et s'il s'agissait d'un ajout,
d'une modification ou d'une suppression), du plus récent au plus ancien,
page par page.

Cliquez sur une entrée pour voir exactement ce qui a changé : une
comparaison avant/après champ par champ, pas seulement le fait que
quelque chose a changé.

C'est le complément a posteriori de la synchronisation en direct (voir
[Architecture](Architecture.fr#live-sync)), qui ne montre les modifications
qu'à leur arrivée. Les deux lisent le même journal de transactions de
`gramps-web-api`.

### Annuler un changement depuis l'Historique <a id="undoing-a-change-from-history"></a>

Les éditeurs et au-dessus voient un bouton **Annuler** sur chaque entrée de l'Historique d'un enregistrement. Il reprend tout le changement dont l'entrée faisait partie, pas seulement la part de cet enregistrement : annuler le déplacement de 15 lieux dans Londres depuis l'un d'eux les remet tous les 15. Avant que quoi que ce soit ne se passe, une courte boîte de dialogue dit quel était le changement, qui l'a fait et quand, et combien d'enregistrements il couvrait.

Un changement ne peut être annulé que tant que ses enregistrements contiennent encore ce qu'il y a laissé. Dans l'Historique d'un enregistrement, cela veut en général dire l'entrée la plus récente : toutes celles d'en dessous ont changé le même enregistrement, et un changement plus récent est venu après. Annulez d'abord les plus récentes, dans l'ordre, et chacune en dessous devient annulable à son tour. Quand un changement ne peut pas encore être annulé, la boîte de dialogue nomme les enregistrements qui ont changé depuis et le bouton Annuler reste désactivé.

Annuler un changement qui a ajouté un enregistrement supprime de nouveau celui-ci, donc c'est refusé quand d'autres enregistrements pointent désormais vers lui, par exemple une famille qui a ajouté le nouvel individu comme enfant. La boîte de dialogue les nomme.

L'annulation est elle-même un changement dans l'Historique, et l'avis qui la suit a son propre Annuler, qui rétablit le changement.

### Les changements d'avant Gramps Connect <a id="changes-from-before-gramps-connect"></a>

Les enregistrements arrivés par un import, comme une sauvegarde de Gramps ou un fichier GEDCOM, n'ont pas d'entrée dans l'Historique pour l'import lui-même. À la place, la dernière ligne de l'Historique montre quand l'enregistrement a été changé pour la dernière fois avant que Gramps Connect ne commence à en garder la trace : « Modifié pour la dernière fois avant le début de l'historique de Gramps Connect », avec la date.

Pour une sauvegarde de Gramps, c'est la date de dernier changement propre à l'enregistrement, prise dans le fichier. Si le fichier n'en avait pas, c'est le moment de l'import. La ligne reste la même après des modifications ultérieures, donc vous pouvez toujours voir la date que l'enregistrement avait à son arrivée, sans devoir afficher la colonne Dernier changement.

La ligne n'apparaît pas pour les enregistrements ajoutés dans Gramps Connect, car leur historique commence déjà par « Ajouté(e) ».

### Éléments ajoutés et supprimés <a id="added-and-removed-items"></a>

Quand une modification ajoute un élément entier à une liste ou en supprime
un (un lien web, un attribut, une adresse, une référence d'évènement), la
comparaison montre cet élément sur une seule ligne avec ses champs remplis,
par exemple `path: https://en.wikipedia.org/wiki/George_VI, desc: Wikipedia`.

Les champs vides sont omis, les types et les dates sont affichés par leur
nom, et un élément privé est marqué comme privé.

### Ce qui ne peut pas encore être annulé <a id="what-cant-be-undone-yet"></a>

La plupart des changements peuvent s'annuler juste après avoir été faits, depuis l'avis qui les suit, ou plus tard depuis l'Historique d'un enregistrement (voir [Annuler un changement depuis l'Historique](#undoing-a-change-from-history)). Un enregistrement supprimé n'a pas de bouton Historique d'où partir, donc une suppression groupée ne peut pas encore être reprise depuis Gramps Connect, ni une suppression simple une fois son avis disparu. Le serveur garde quand même tous les changements, suppressions comprises, dans l'historique de l'arbre. Voir [Feuille de route et limitations connues](Roadmap.fr) pour l'état actuel.

## Lacunes transversales <a id="cross-cutting-gaps"></a>

### Certaines listes de types n'acceptent pas de valeurs personnalisées <a id="some-type-dropdowns-dont-take-custom-values"></a>

Les types de lieu, d'évènement, de note, de dépôt et d'attribut suggèrent les types intégrés et ceux déjà utilisés, et acceptent les vôtres (voir [Choisir un type](#choosing-a-type)), de même que le type d'un lien web. Le type de relation d'une famille, le type et l'origine d'un nom, la relation d'un enfant avec chaque parent, le rôle d'une référence d'évènement et le type de support d'une référence de dépôt sont des listes déroulantes des seules valeurs intégrées de Gramps, donc une valeur personnalisée ne peut pas encore y être saisie.

### Les modifications simultanées sont détectées, pas fusionnées <a id="concurrent-edits-are-caught-not-merged"></a>

Si un enregistrement a changé sur le serveur après que vous avez ouvert
son formulaire (par quelqu'un d'autre, ou dans un autre de vos onglets),
l'enregistrement est refusé avec une erreur au lieu d'écraser en silence
l'autre modification. Il n'existe toujours aucun moyen de voir ce qui a
changé ou de fusionner les deux modifications ; il faut rouvrir le
formulaire et refaire la vôtre.

Voir [Feuille de route et limitations connues](Roadmap.fr) pour l'état
d'avancement de ces points.
