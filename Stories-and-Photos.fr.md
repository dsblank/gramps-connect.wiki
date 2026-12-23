<!-- translated-from-sha: 3c10fbb38885 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Stories-and-Photos) · [Deutsch](Stories-and-Photos.de) · [Español](Stories-and-Photos.es) · [Nederlands](Stories-and-Photos.nl) · [简体中文](Stories-and-Photos.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Récits et photos

Des façons de raconter l'histoire de votre famille : récits de vie
générés, blog familial, et photos que vous pouvez comparer et étiqueter.

## Récits de vie <a id="life-stories"></a>

Pour toute personne ou famille, l'application compose un diaporama
narratif de leur vie : leurs évènements, les lieux où ils se sont
produits, et les photos associées, avec une courte description écrite pour
chaque moment. Ces récits sont modifiables, pas figés.

![Modifier l’histoire de George VI : choisir la diapositive de sa naissance, ajouter une phrase à son texte, puis la lire en plein écran avec « Present », où la nouvelle phrase apparaît sous la photo de York Cottage](images/stories.gif)

### Commencer un nouveau récit <a id="starting-a-new-story"></a>

Il y a deux façons d'en commencer un :

- **Depuis la page Récits :** cliquez sur **Nouveau récit**, choisissez **Un individu** ou **Une famille**, et cherchez par nom ou par ID Gramps.
- **Depuis l'individu ou la famille :** utilisez le **+** de la section Récits de ses détails.

Dans les deux cas, le récit est fait à partir de ses évènements et ajouté à ses Récits ; il figure donc à la fois sur la page Récits et chez lui. **Nouveau récit** est proposé à tous ceux qui peuvent ajouter et modifier dans l'arbre.

### Options à la génération d'un récit <a id="options-when-generating-a-story"></a>

Générer un récit propose d'abord quelques options :

- **Pour une personne :** inclure aussi ses familles (conjoint, enfants,
  parents, frères et sœurs), pas seulement ses propres évènements.
- **Pour une famille :** quelles naissances et quels décès de ses membres
  inclure.

### Ce que dit un récit généré <a id="what-a-generated-story-says"></a>

Chaque diapositive commence par une phrase, que vous pouvez ensuite réécrire. Les phrases sont écrites en anglais, quelle que soit la langue de l'application, donc réécrivez-les avec vos propres mots si vous écrivez dans une autre. Les personnes sont nommées comme on les dirait, prénoms d'abord (« George V Windsor »), sans ID. Un suffixe comme « Jr » ou « III » est conservé, mais un titre qu'un import GEDCOM a rangé comme suffixe (« King of England ») est laissé de côté.

Quand un moment appartient à un parent, la phrase dit de qui il s'agit :
« Son père, George V Windsor, est né… », « Ses parents, …, se sont
mariés… », « Leur fille, …, est morte… ». La diapositive d'ouverture
compte les moments et donne les années de la personne, par exemple « 13
moments de la vie de George VI Windsor (1895–1952). »

Les lieux dans les phrases omettent les parties vides du nom du lieu, les codes comme les codes postaux, et une partie qui ne fait que répéter la précédente, si bien que « , Florence, , Florence, Italy » se lit « Florence, Italy ». La description propre d'un évènement est ajoutée après la phrase, sans les appels de note (« [124] ») que porte un texte copié de Wikipédia, et réduite à sa première phrase quand elle est longue. Elle commence par une majuscule même quand la description n'en a pas.

### Les évènements sans phrase toute faite <a id="events-without-a-ready-made-sentence"></a>

Les évènements courants ont leur propre phrase (« was born », « were married », « retired »). Tout autre évènement est nommé, suivi de la personne concernée : « Cause of death of Abraham Lincoln on 14 Apr 1865 in Ford's Theater, Washington DC, USA. » Les types d'évènement de Gramps y sont écrits avec les majuscules d'une phrase ordinaire (« Cause of death », et non « Cause Of Death »). Un type d'évènement personnalisé garde les majuscules que vous lui avez données, car il peut contenir un nom ou une abréviation.

Les données de gestion qu'un import GEDCOM laisse sous forme
d'évènements, comme « _UPD » (date de dernière modification de
l'enregistrement), un numéro d'ancêtre ou un « Reference Number » sans
date ni lieu, n'ont pas de diapositive.

### Les photos d'un récit généré <a id="photos-on-a-generated-story"></a>

Une diapositive montre la photo propre de l'évènement s'il en a une.
Sinon, elle montre le portrait de la personne concernée par le moment et,
pour un évènement de couple comme un mariage, les portraits des deux
conjoints. À défaut, elle montre une photo du lieu. Les évènements propres
de la personne ne répètent pas son portrait sur chaque diapositive :
comme toute diapositive sans photo, ils montrent la photo de la
diapositive d'ouverture.

### Modifier un récit <a id="editing-a-story"></a>

La modification d'un récit est organisée comme l'éditeur de récits
téléchargés (voir
[Modifier un récit téléchargé](#changing-a-downloaded-story)) : les
diapositives en liste à gauche, les champs de la diapositive choisie au
milieu, et le récit lui-même qui se joue à droite. Sur un écran étroit,
les trois sont empilés.

Chaque ligne de la liste montre la première photo de la diapositive et son titre, ou son évènement si elle n'a pas de titre propre. Cliquez sur une diapositive pour la modifier, et faites glisser la poignée (⋮⋮) à sa gauche vers le haut ou le bas de la liste pour la déplacer (voir [Faire glisser pour réordonner](Data-Model-and-Editing.fr#dragging-to-reorder) pour l'écran tactile et le clavier). **Récit**, en haut de la liste, contient les réglages du récit lui-même (voir plus bas).

Une diapositive a un titre, un évènement, son texte et ses photos. L'évènement fixe la date et le lieu de la diapositive, qui viennent de l'arbre à chaque affichage du récit. À côté de l'en-tête de la diapositive, **Dupliquer** en fait une copie juste après, et **Supprimer** la retire. **Ajouter une diapositive**, sous la liste, place une nouvelle diapositive vide juste après celle que vous modifiez.

### Réglages du récit <a id="story-settings"></a>

**Récit**, en haut de la liste des diapositives, contient le titre du
récit et deux réglages :

- **Langue** : la langue dans laquelle le récit est écrit, sous forme de
  code court comme `en`, `de` ou `fr-CA`. Un récit téléchargé l'enregistre,
  si bien que les boutons du lecteur sont dans cette langue quand il l'a.
  Laissée vide, un téléchargement utilise la langue réglée dans Gramps
  Connect.
- **Carte** : comment la carte démarre quand le récit se joue. **Au choix
  du spectateur** (par défaut) et **Carte actuelle** démarrent sur la carte
  d'aujourd'hui, **Cartes historiques pour l'année de chaque diapositive**
  démarre sur la carte de l'époque de chaque diapositive, et **Pas de
  carte** joue le récit sans carte. Les lecteurs peuvent toujours basculer
  entre la carte actuelle et les cartes historiques pendant la lecture.

Les deux s'appliquent à Présenter, à l'aperçu à côté de l'éditeur et aux
téléchargements.

### Plusieurs photos sur une diapositive <a id="several-photos-on-a-slide"></a>

Une diapositive peut montrer plusieurs photos. **Choisir un existant…** en prend une parmi les médias de votre arbre, et **Téléverser une photo** en ajoute de nouvelles depuis votre ordinateur (elles deviennent tout de suite des médias de votre arbre, même si vous abandonnez ensuite le récit). Faites glisser une photo par sa poignée (⋮⋮) pour les ordonner, et **Retirer** en enlève une de la diapositive en la laissant dans votre arbre.

Pendant la lecture, la diapositive montre sa première photo, avec une
petite vignette de chaque photo en dessous : cliquez sur l'une pour
l'afficher à la place. Les récits téléchargés gardent toutes les photos,
sauf celles que les options de confidentialité laissent de côté, vérifiées
photo par photo. Seules les images apparaissent sur une diapositive : un
PDF ou un autre fichier peut être ajouté mais n'est pas affiché. Une
diapositive sans photo propre montre la première photo de la diapositive
d'ouverture, comme avant.

### Présenter un récit <a id="presenting-a-story"></a>

**Présenter**, sous le titre du récit, le joue en plein écran, une diapositive à la fois. Utilisez les flèches du clavier ou balayez pour passer de l'une à l'autre. Quand le récit a des lieux, une carte remplit l'arrière-plan et se déplace vers le lieu de chaque diapositive. Un lieu qui n'est qu'un point est montré avec sa région autour (Le Havre avec Paris et Londres en vue), pour qu'on voie où il se trouve. Un lieu avec une forme ou une surcouche de carte historique est cadré autour de celle-ci, mais jamais plus près que la ville où il se trouve. Les formes gardent la couleur et l'opacité de remplissage reçues dans l'éditeur de surcouches, comme dans la vue Carte.

La diapositive d'ouverture montre où se déroule tout le récit : la carte
englobe tous ses lieux à la fois, avec un point sur chacun. À partir du
premier moment, une épingle marque le lieu de la diapositive actuelle, et
une diapositive sans lieu laisse la carte où elle était, l'épingle
estompée.

### Mettre en forme le texte d'une diapositive <a id="formatting-a-slides-text"></a>

Le texte d'une diapositive peut utiliser le **gras** et l'*italique* (les
boutons au-dessus du champ de texte, ou `**gras**` et `*italique*` tapés
directement). Les retours à la ligne que vous saisissez sont conservés en
présentation, et une ligne vide commence un nouveau paragraphe. Rien
d'autre n'est traité comme mise en forme, donc le texte a le même aspect
dans un récit téléchargé qu'ici.

### Télécharger un récit <a id="downloading-a-story"></a>

**Télécharger**, à côté de **Présenter** sur un récit, l'enregistre sous
la forme d'un seul fichier `.story.zip` : le texte, les dates et les lieux
de chaque diapositive, ses photos, et les formes de carte et
surcouches de cartes historiques. Le fichier n'a besoin de rien
d'autre pour s'ouvrir : ni Gramps Connect, ni serveur, ni compte. C'est un
instantané, donc les modifications ultérieures de votre arbre ne changent
pas un récit déjà téléchargé.

Les photos sont redimensionnées pour l'affichage à l'écran et
enregistrées dans un format compact. Leurs métadonnées cachées, comme les
informations de l'appareil et la position GPS, sont supprimées. Vos
originaux dans l'arbre ne sont pas touchés.

Le format est ouvert et documenté, donc d'autres programmes peuvent aussi
créer et afficher des récits. La spécification et des exemples se
trouvent dans le projet
[gramps-connect-stories](https://github.com/dsblank/gramps-connect-stories).

### Options de confidentialité au téléchargement <a id="privacy-options-when-downloading"></a>

Un fichier téléchargé laisse derrière lui les contrôles d'accès de votre
arbre, donc la boîte de dialogue de téléchargement demande quoi inclure :

- **Inclure les données marquées privées** (désactivé par défaut).
  Désactivé, il laisse de côté les diapositives sur des évènements ou des
  personnes privés, les photos et surcouches de carte privées, et le
  lieu de toute diapositive dont le lieu est privé. Affiché seulement si
  vous pouvez voir les enregistrements privés ; sinon, ils ne vous ont
  jamais été envoyés.
- **Inclure les personnes vivantes** (désactivé par défaut). Désactivé, il
  laisse de côté les diapositives sur toute personne peut-être encore en
  vie, et toute photo où elle apparaît, selon la même règle que les
  exports de Gramps lui-même.
- **Inclure les identifiants des enregistrements** (désactivé par défaut). Ajoute les
  ID Gramps des évènements et des photos du récit, pour que quelqu'un qui
  a accès à votre arbre puisse retrouver les enregistrements.

Quand vous changez les interrupteurs, la boîte de dialogue montre combien
de diapositives et de photos seront incluses et ce qui est laissé de
côté. Le texte écrit dans une diapositive n'est jamais modifié, vérifiez
donc qu'il ne mentionne personne que vous laissez de côté. Un récit qui
porte lui-même sur une personne vivante ou privée ne peut pas être
téléchargé tant que vous n'activez pas l'interrupteur correspondant.

### Partager un récit téléchargé <a id="sharing-a-downloaded-story"></a>

Un `.story.zip` téléchargé est un seul fichier que vous pouvez envoyer
par e-mail, mettre sur une clé USB ou partager par n'importe quel service
de partage de fichiers. Qui le reçoit peut l'ouvrir dans le
[Gramps Connect Story Viewer](https://dsblank.github.io/gramps-connect-stories/),
une page web gratuite qui le joue exactement comme **Présenter** :
choisissez ou déposez le fichier, puis utilisez les flèches du clavier ou
balayez entre les diapositives. Le récit n'est jamais téléversé ; il reste
sur son ordinateur.

Pour montrer un récit sur un blog ou un site familial, la page du Story
Viewer propose un court extrait de code à coller.

### Partager un récit par lien <a id="sharing-a-story-by-link"></a>

Si vous gardez le fichier sur un site web, le Story Viewer peut l'ouvrir
de là. Collez l'adresse du fichier dans le champ prévu pour un lien vers
un .story.zip, sous **Ouvrir un récit…**, et choisissez **Ouvrir le
lien**. Le récit s'ouvre, et l'adresse de la page elle-même devient un
lien direct vers lui : l'adresse du lecteur suivie de `?src=` et de
l'adresse du fichier.

Pendant la lecture d'un récit ouvert de cette façon, **Copier le lien**
dans la barre du haut copie ce lien, y compris la diapositive où vous
êtes, pour que la personne qui l'ouvre commence là. Un récit ouvert depuis
un fichier de votre ordinateur n'a pas de lien à partager, donc le bouton
n'est pas affiché.

Le site qui héberge le fichier doit permettre aux autres sites de le
récupérer. GitHub et GitHub Pages le permettent ; les liens de partage de
Dropbox, Google Drive et OneDrive généralement pas, car ils mènent à une
page d'aperçu plutôt qu'au fichier. S'il ne peut pas être récupéré, le
lecteur le dit.

### Modifier un récit téléchargé <a id="changing-a-downloaded-story"></a>

Un récit téléchargé peut être modifié sans Gramps Connect, dans le
[Story Editor](https://dsblank.github.io/gramps-connect-stories/edit.html),
ou avec **Modifier** quand un récit est ouvert dans le Story Viewer. Vous
pouvez changer titres, dates et texte, ajouter ou remplacer des photos,
placer ou déplacer le lieu de chaque diapositive sur une carte, dessiner
des formes et y superposer des scans de cartes anciennes, et ajouter,
retirer ou réordonner des diapositives. L'aperçu à côté du formulaire
montre chaque diapositive telle que les lecteurs la verront.

Le Story Editor est dans la langue de votre navigateur quand c'est
l'allemand, l'espagnol, le français ou le néerlandais, et en anglais
sinon.

**Enregistrer** écrit les modifications dans le fichier ouvert, sous
Chrome et Edge ; les autres navigateurs téléchargent une nouvelle copie.
Le travail non enregistré est gardé dans le navigateur, donc fermer
l'onglet ne le perd pas. Comme le lecteur, l'éditeur fonctionne
entièrement dans votre navigateur : le récit n'est jamais téléversé. La
seule exception est **Chercher sur Wikidata**, qui envoie le nom d'un lieu
à Wikidata quand vous cliquez dessus.

Les modifications faites là-bas restent dans ce fichier et ne reviennent
jamais dans votre arbre. Télécharger à nouveau le récit crée un nouveau
fichier à partir de votre arbre tel qu'il est alors, sans elles.

### Légendes et crédits des photos <a id="photo-captions-and-credits"></a>

Pendant la lecture d'un récit, la légende et le crédit de chaque photo
apparaissent en dessous, reliés par un point, et le crédit est affiché
exactement tel qu'il est écrit. Les versions précédentes mettaient un
« © » devant chaque crédit, ce qui était faux pour les photos du domaine
public ou sous licence libre.

Dans Gramps Connect, les deux viennent de l'enregistrement Média de la
photo, à chaque affichage ou téléchargement du récit :

- **Légende :** la description du média. Une description qui est en fait
  un nom de fichier, comme `York_Cottage.jpg`, est nettoyée en « York
  Cottage » ; un nom de fichier d'appareil photo, comme `IMG_2041`, ne
  donne pas de légende.
- **Crédit :** Gramps n'a pas de champ pour cela, donc il est lu dans les
  attributs du média, par leur nom. Un attribut **Credit** est utilisé
  tel qu'il est écrit. Sinon, le crédit est construit à partir de
  **Author**, **Photographer**, **Creator**, **Artist** ou **Copyright**,
  puis **License**, puis **Source**, par exemple « John Fielding · CC BY
  2.0 · Wikimedia Commons ».

Dans le Story Editor, vous pouvez saisir vous-même la légende et le crédit
de chaque photo. Écrivez le crédit comme le demande la licence de la
photo : par exemple « Jane Smith · CC BY-SA 4.0 · Wikimedia Commons » pour
une photo sous licence libre, ou « © Jane Smith » pour une photo que vous
avez la permission d'utiliser.

## Les articles et le blog familial <a id="articles-and-the-family-blog"></a>

Écrivez vos propres articles, avec un titre, un auteur, un texte mis en forme et des photos, et téléchargez-les en PDF. Un article que vous voulez montrer à la famille peut aussi être affiché dans le blog.

La vue **Articles** de la barre latérale liste tous les articles, le plus récent d'abord. Cliquez sur Afficher pour en voir un en plein écran. Une coche dans la colonne **Dans le blog** marque ceux qui sont affichés dans le blog, et eux seuls apparaissent dans la section Blog de l'Accueil.

Techniquement, un article est une source ordinaire étiquetée « Article » avec son texte dans une note rattachée, donc on peut le chercher et le modifier comme tout autre enregistrement. Un article affiché dans le blog est aussi étiqueté « Blog ». Ceux qui ont été écrits avant que les articles n'existent n'ont que cette étiquette, et apparaissent dans la même liste, comme ceux qui ont été étiquetés « Report » quand les articles s'appelaient des rapports.

### Afficher un article dans le blog <a id="showing-an-article-in-the-blog"></a>

En haut de la page d'écriture se trouve une case **Afficher dans le blog**. Cochez-la pour faire de l'article un article de blog, et décochez-la pour le retirer du blog sans rien supprimer. La même case est là quand vous modifiez l'article.

### Les articles dans la liste des sources <a id="articles-in-the-sources-list"></a>

Une source étiquetée « Article » ou « Blog » est un article partout où vous la rencontrez, pas seulement dans la liste Articles. Dans la liste des sources, ou après avoir suivi un lien vers elle, ses détails ont les mêmes boutons **Afficher**, **Télécharger** et **Éditer**, et **Éditer** ouvre l'éditeur d'articles.

L'éditeur de sources ordinaire est toujours là en haut, sous **Modifier comme source**, pour les champs qu'un article n'utilise pas, comme les informations de publication et les dépôts. Articles l'a aussi.

### Les détails d'un article <a id="a-posts-details"></a>

Sélectionner un article montre son texte, écrit en entier, avec l'ID Gramps de la note, son type et la date de son dernier changement, au-dessus de ses étiquettes, photos et notes. Cliquez sur l'ID de la note pour l'ouvrir dans la liste des notes.

### Écrire un article <a id="writing-a-post"></a>

**Nouvel article**, dans la vue Articles, ouvre une page en plein écran faite pour écrire toute une histoire : un grand titre, l'auteur, les photos de l'article et une large zone d'écriture. Le texte s'écrit avec le même éditeur que n'importe quelle note, il peut donc contenir du gras, de l'italique, du surlignage, du texte coloré, des liens vers des individus et d'autres enregistrements, et des images placées dans le texte (voir [Mettre en forme une note](Data-Model-and-Editing.fr#formatting-a-note)).

La première photo sous **Media** est montrée en grand en haut de l'article, et les autres en rangée de vignettes sous le texte ; faites glisser une photo par la poignée (⋮⋮) à sa gauche pour changer l'ordre. Pour une image au milieu de l'histoire, utilisez plutôt le bouton d'image de l'éditeur.

### Montrer une partie d'une image <a id="showing-part-of-a-picture"></a>

Une image placée dans le texte n'a pas à être la photo entière. Pour n'en montrer qu'un détail, comme une ligne d'une page de recensement ou un visage dans un groupe, cliquez sur l'image dans l'éditeur et choisissez **Recadrer**. La liste montre les cadres déjà dessinés sur cette photo, sur les individus, citations et autres enregistrements qui l'utilisent, chacun avec un petit aperçu. Choisissez-en un, et le texte montre cette partie, agrandie, dans l'article et dans son PDF.

La note ne garde pas de copie du cadre, seulement l'enregistrement dont il vient. Changez le cadre là où il est dessiné, dans la section Media de cet enregistrement, et chaque article qui l'utilise montre la nouvelle partie. Si ce cadre ou cet enregistrement est retiré plus tard, c'est l'image entière qui s'affiche. Pour faire un nouveau cadre, dessinez-le dans la section Media de l'enregistrement auquel il appartient, puis choisissez-le ici. **Afficher toute l'image**, dans la même liste, annule le recadrage.

La photo elle-même n'est jamais modifiée.

### Mettre une carte dans un article <a id="putting-a-map-in-a-post"></a>

Pour montrer où quelque chose s'est passé, cliquez sur **Plan** dans la barre d'outils de l'éditeur et choisissez un lieu ; seuls ceux qui ont des coordonnées sont listés. Une image de la carte autour de ce lieu, avec son épingle et son nom, est ajoutée au texte. Elle s'affiche dans l'article, où cliquer dessus ouvre le lieu sur la carte, et dans le PDF.

L'article ne retient que le lieu dont il s'agit, donc si ses coordonnées sont corrigées, tous les articles qui ont cette carte suivent. Le zoom convient au genre de lieu, plus près pour une maison que pour un pays. Un lieu supprimé, ou dont les coordonnées ont été retirées plus tard, ne montre pas de carte. Dans le PDF, un lieu marqué privé est omis sauf si vous choisissez d'inclure les données privées.

Si le lieu a des surcouches de carte, elles sont dessinées sur la carte, qui se cadre pour les faire tenir (voir [Cartes](Maps.fr#pictures-of-a-place-with-overlays)).

### Choisir où vont les sources <a id="choosing-where-the-sources-go"></a>

Quand un article contient des liens vers des citations ou des sources, son PDF les numérote dans le texte (1a, 2b…) et les liste à la fin sous un titre **Sources**. Pour mettre cette liste ailleurs, par exemple avant un paragraphe de conclusion ou avant les photos, cliquez sur le bouton **Bibliographie** de la barre d'outils de l'éditeur. Il ajoute une ligne `{{bibliography}}`, et la liste est écrite là au lieu de la fin. Déplacez ou supprimez cette ligne comme n'importe quelle autre.

À la lecture de l'article à l'écran, cette ligne apparaît comme une note disant que les sources sont listées dans le PDF. Un article sans cette ligne garde sa liste à la fin.

### Écrire avec un aperçu en direct <a id="writing-with-a-live-preview"></a>

Dans une fenêtre large, la page d'écriture est divisée en deux : le texte à gauche, et à droite l'article tel qu'il se lira, mis à jour pendant que vous écrivez. On y voit la photo principale, les images et leurs recadrages, la carte, et l'endroit où iront les sources. Dans une fenêtre plus étroite, le choix **Écrire** ou **Aperçu** en haut montre l'un ou l'autre.

### Modifier un article <a id="editing-a-post"></a>

Sélectionnez un article dans la vue Articles et cliquez sur **Éditer**, à côté d'**Afficher**. L'article s'ouvre dans la même page en plein écran que pour l'écriture, avec son titre, son auteur, ses photos et son texte actuels. **Enregistrer** remet vos changements dans le même article ; une photo que vous gardez reste telle qu'elle était, recadrage compris.

Une modification n'est pas gardée comme brouillon à la façon d'un nouvel article. **Fermer** avec des changements non enregistrés demande avant de les jeter. **Éditer** n'est proposé qu'à ceux qui ont le droit de modifier l'arbre.

### Les brouillons d'un article <a id="drafts-of-a-post"></a>

Ce que vous écrivez est gardé au fur et à mesure dans votre navigateur, donc **Fermer**, un rechargement ou un onglet fermé ne le perdent pas : le prochain **Nouvel article** reprend là où vous en étiez. Le brouillon est effacé quand vous choisissez **Enregistrer** ou **Abandonner**. Il est gardé séparément pour chaque arbre et chaque utilisateur, et seulement dans ce navigateur.

Échap ne ferme pas cette page, pour qu'un Échap destiné à un menu de la barre d'outils ne puisse pas fermer l'article par accident.

### Télécharger un article en PDF <a id="downloading-a-post-as-a-pdf"></a>

Sélectionnez un article dans la vue Articles et cliquez sur **Télécharger**, à côté d'**Afficher**, pour l'enregistrer en PDF, à garder, imprimer ou envoyer à des proches qui n'utilisent pas Gramps Connect. Quand vous lisez un article en plein écran, la flèche de téléchargement en haut à droite, à côté du bouton de fermeture, fait la même chose. Le PDF contient le titre, l'auteur et la date, la photo principale, le texte avec sa mise en forme et ses images, et les autres photos deux par rangée avec leurs descriptions.

Choisissez le papier **A4** ou **Letter** ; le choix de départ est celui qui est courant là où vous êtes. Le PDF est fait dans votre navigateur (ou l'application de bureau), donc rien n'est envoyé où que ce soit.

### Les sources dans un article téléchargé <a id="sources-in-a-downloaded-post"></a>

On ne peut pas cliquer sur un lien imprimé, donc le PDF écrit les sources en toutes lettres. Chaque lien du texte vers une citation ou une source est suivi d'un petit numéro, et **Sources**, à la fin, les liste dans l'ordre où l'article les mentionne pour la première fois, comme les rapports de Gramps impriment les notes de fin : chaque source une fois, avec en dessous ses citations marquées de lettres (un appel se lit donc « 1a »). Chacune est écrite dans le format qu'utilise son propre panneau Citation. Pour que la source d'un fait soit écrite, liez les mots à la citation en écrivant l'article.

Un lien vers une page web reste cliquable, avec son adresse imprimée derrière. Un lien vers un individu, un lieu ou un autre enregistrement n'est plus que son texte.

### Confidentialité au téléchargement d'un article <a id="privacy-when-downloading-a-post"></a>

Si vous pouvez voir les données privées, **Inclure les données privées** est proposé, et désactivé au départ. Désactivé, il laisse de côté les photos et les citations marquées privées ainsi que les citations d'une source privée, et la boîte de dialogue dit combien. Un article lui-même marqué privé ne peut être téléchargé qu'avec l'interrupteur activé, puisque son texte ne peut pas être omis. Le texte écrit dans l'article n'est pas changé, donc vérifiez qu'il ne mentionne rien que vous préféreriez ne pas partager.

## Les photos d'un enregistrement <a id="photos-on-a-record"></a>

### Choisir la photo qui vient en premier <a id="choosing-which-photo-comes-first"></a>

Un individu, une famille, un lieu ou un autre enregistrement peut avoir plusieurs photos, et la première est l'image utilisée pour lui : c'est la photo d'une personne dans les cases des diagrammes et sur la page Accueil, celle qu'utilise un récit généré, et l'image que Gramps lui-même montre.

Pour changer celle qui vient en premier, ouvrez l'enregistrement et, sous **Media** dans le panneau à côté, faites glisser une photo par la poignée (⋮⋮) à sa gauche et déposez-la en haut. Les poignées apparaissent quand vous pouvez modifier et que l'enregistrement a plus d'un élément sous **Media** (voir [Faire glisser pour réordonner](Data-Model-and-Editing.fr#dragging-to-reorder)).

Le formulaire d'édition de l'enregistrement a les mêmes poignées dans sa liste **Media** ; là, le nouvel ordre est conservé quand vous choisissez **Enregistrer**. Déplacer une photo conserve sa zone sélectionnée (le recadrage utilisé pour un visage), et chaque déplacement peut s'annuler depuis l'Historique de l'enregistrement comme tout autre changement.

### Les citations et notes du lien d'une photo <a id="citations-and-notes-on-a-photos-link"></a>

Le lien entre un enregistrement et une photo ou un document peut porter ses propres citations, notes et attributs. Par exemple, une note peut dire qui a identifié la personne dans une photo de groupe, ou une citation peut dire d'où vient la copie d'un acte. Dans Gramps, ils appartiennent au lien, pas à l'enregistrement ni à la photo.

Cliquez sur une photo sous **Media** dans la page d'un enregistrement, ou sur un enregistrement sous **Référencé par** dans la page d'une photo. Le panneau du bas commence par le lien lui-même, par exemple **Mary Smith** dans **Photo de mariage 1920**, une petite image de la zone sélectionnée et **Éditer la relation**, puis les citations, notes et attributs éventuels du lien.

**Éditer la relation** ouvre une seule boîte de dialogue pour le lien : **Modifier la zone** choisit une autre partie de l'image (comme le bouton ✂ de la ligne), et en dessous se trouvent les citations, notes et attributs du lien, chacun avec **+** pour en ajouter. **Enregistrer** garde tout à la fois (voir [Modifier une relation](Data-Model-and-Editing.fr#editing-a-relationship)).

Les changements sont enregistrés dans l'enregistrement qui contient la photo, et peuvent s'annuler depuis son Historique.

### Les photos sur la page Accueil <a id="photos-on-the-home-page"></a>

La page Accueil montre la première photo de chaque enregistrement à côté de lui : votre individu par défaut, et les individus, familles, lieux et autres enregistrements listés sous Consultés récemment, Journal des modifications, Signets, Anniversaires et Blog. Une photo utilise la même zone (le recadrage choisi pour un visage) que dans les diagrammes. Un enregistrement sans photo montre son icône habituelle, comme les discussions et les récits.

Cliquer sur la photo ouvre l'enregistrement, comme cliquer sur son nom. De là, vous pouvez continuer vers ses diagrammes, sa carte, etc.

## Comparaisons de photos <a id="photo-comparisons"></a>

Superposez deux photos. C'est utile pour des paires « avant/après », ou
pour comparer des photos de la même personne à différents âges.

### Ajouter une photo à comparer <a id="adding-a-photo-to-compare"></a>

Sur la page d'une photo, cliquez sur « + » à côté de **Comparaisons**. Cherchez une autre photo déjà dans l'arbre, ou cliquez sur **Téléverser une image** pour en ajouter une depuis votre ordinateur, comme un meilleur scan, une copie restaurée ou la même maison aujourd'hui.

L'image téléversée devient un nouvel élément de la liste des médias, lié à cette photo comme comparaison et prêt pour le curseur. Elle n'est pas ajoutée aux individus ni aux lieux auxquels la photo d'origine est rattachée ; utilisez « + » dans leurs pages si elle y a aussi sa place.

## Étiqueter des photos <a id="tagging-photos"></a>

Dessinez une zone sur une photo pour indiquer qui ou quoi s'y trouve.
Ouvrez la photo en plein écran et cliquez sur un visage ou un objet
étiqueté pour aller directement à la page de cette personne ou de cet
enregistrement.

### Identifier les personnes d'une photo <a id="identifying-people-in-a-photo"></a>

Dans la vue en taille réelle d'une photo, le bouton rond à côté des boutons de zoom, **Identifier quelqu'un sur cette photo**, vous permet d'indiquer qui y figure. Il est là pour tous ceux qui peuvent modifier l'arbre.

Quand il est activé, le bouton devient jaune et faire glisser dessine un cadre au lieu de déplacer la photo. Vous pouvez quand même d'abord zoomer pour atteindre un petit visage. Dessinez un cadre autour du visage de quelqu'un, et **Qui est-ce ?** s'ouvre en dessous. Saisissez un nom pour trouver la personne dans l'arbre, ou choisissez **Nouvel individu** pour ajouter quelqu'un qui n'y est pas encore ; son prénom et son nom sont remplis d'après ce que vous avez saisi, et vous pouvez les changer avant de l'ajouter.

Il reste activé, pour que vous puissiez encadrer plusieurs personnes à la suite. Échap abandonne le cadre en cours, puis désactive le bouton, puis ferme la photo.

Chaque personne est enregistrée dès que vous la nommez, avec un avis qui a un **Annuler**. Sur le [tableau des preuves](Evidence-Board.fr#photos-and-the-people-in-them), elle attend comme point en suspens jusqu'à l'enregistrement du tableau.

## Des répertoires pour les photos et les documents <a id="folders-for-photos-and-documents"></a>

La liste des médias montre vos photos et documents dans des répertoires, comme le gestionnaire de fichiers de votre ordinateur. Les répertoires sont gardés dans l'arbre familial, donc tous ceux qui y travaillent voient les mêmes.

### Afficher les médias par répertoires <a id="showing-media-as-folders"></a>

L'arborescence des répertoires est à gauche, avec **Media** en haut, qui contient tous les autres. Les répertoires et fichiers du répertoire ouvert sont au milieu, sous forme d'images.

Ouvrir un répertoire montre ses détails dans le panneau de droite : combien de fichiers il contient, combien de répertoires et combien de fichiers en tout, et de quelles sortes de fichiers il s'agit. **Ajouter des médias ici** y ajoute des fichiers, et un autre bouton sélectionne tous ses fichiers, prêts à être déplacés ensemble. Cliquez sur un fichier pour le voir dans le panneau à la place.

Le choix en haut à droite de la liste des médias passe des répertoires à une liste avec des colonnes, comme les autres listes ; **Colonnes** est là quand c'est la liste qui s'affiche. L'application se souvient de votre choix, et des répertoires que vous aviez ouverts.

Aller à un fichier depuis ailleurs, comme les photos d'un individu ou l'Historique, ouvre le répertoire où il se trouve et le montre.

Cliquez sur un répertoire pour l'ouvrir ; la flèche à côté le déplie ou le replie sans quitter celui où vous êtes. Quand l'arborescence est active, les flèches du clavier s'y déplacent et Entrée ouvre un répertoire.

Faites glisser le trait entre l'arborescence et les fichiers pour l'élargir ou la rétrécir. Double-cliquez sur le trait pour le remettre en place. La largeur est mémorisée dans ce navigateur, séparément de celle de l'arborescence des lieux.

Un fichier est dans un répertoire parce que quelqu'un l'y a mis. Ceux qui viennent de Gramps sur un ordinateur avec ses propres répertoires apparaissent dans ceux-ci, et les nouveaux téléversements commencent dans **Media**, en haut.

Chercher ou filtrer dans la liste montre les correspondances du répertoire ouvert et de ceux qu'il contient. Ouvrez **Media** pour chercher partout.

### Le répertoire Système <a id="the-system-folder"></a>

Certains enregistrements de médias ne sont pas des photos ou des documents de famille : ce sont des choses que l'application garde pour vous, comme les Gramplets, les filtres enregistrés, les règles personnalisées, les colonnes de liste, les surcouches de carte, et les rapports et exports. Ils vont dans **Système**, dans un répertoire par genre, chacun avec sa petite image, pour ne pas encombrer les fichiers de la famille. Chaque genre s'utilise toujours depuis son endroit habituel (le menu Gramplets, la boîte de dialogue Filtres, la liste Sortie, etc.).

Les fichiers de Système ne peuvent pas être déplacés, et rien ne peut y être déplacé. Dans la vue en liste, ils s'affichent comme avant.

### Déplacer des fichiers dans des répertoires <a id="moving-files-into-folders"></a>

Faites glisser un fichier sur un répertoire : dans l'arborescence, dans le chemin au-dessus des fichiers, ou parmi les fichiers. Faire glisser l'un de plusieurs fichiers sélectionnés les déplace tous. Pendant ce temps, un répertoire fermé s'ouvre si vous maintenez un moment les fichiers au-dessus.

Vous pouvez aussi sélectionner des fichiers et utiliser **Déplacer vers un répertoire…**, qui fonctionne sans souris et sur un téléphone ou une tablette. Cliquez sur un fichier, puis Ctrl+clic (Cmd sur un Mac) pour en ajouter, Maj+clic pour prendre tous ceux qui sont entre les deux, ou Ctrl+A (Cmd+A) pour prendre tous les fichiers du répertoire.

Le panneau de droite montre le **Répertoire** d'un fichier sous sa date, dans la liste comme dans les répertoires. **Déplacer…**, à côté, ne déplace que ce fichier, sans passer aux répertoires.

Un déplacement est enregistré comme un seul changement, avec un avis qui a un **Annuler**, quel que soit le nombre de fichiers. Déplacer demande des droits d'éditeur ou plus.

### Ajouter des fichiers à un répertoire <a id="adding-files-to-a-folder"></a>

Quand la liste des médias montre les répertoires, les nouveaux fichiers vont dans celui qui est ouvert : **Ajouter des médias** dans le panneau de droite, **Ajouter → Médias…** et les fichiers glissés sur la fenêtre depuis votre ordinateur y arrivent tous, et l'avis dit dans quel répertoire ils sont allés. Les fichiers ajoutés pendant que **Système** est ouvert vont en haut, dans **Media**.

Sur le tableau des preuves, **Une piste ?** demande dans quel répertoire mettre un nouveau scan ou une nouvelle photo, sous **Le mettre dans le répertoire**, et s'en souvient pour le suivant.
Un fichier déjà présent peut aussi servir de point de départ : sélectionnez-le et cliquez sur **Une piste ?** au-dessus de ses détails (voir [Partir d'un fichier déjà dans l'arbre](Evidence-Board.fr#starting-from-a-file-already-in-the-tree)).

Chaque fichier que vous ajoutez garde son propre nom, comme *grandma 1923.jpg*, dans son titre et dans un attribut appelé **Nom du fichier**, même si le serveur le stocke sous un nom à lui. Télécharger le fichier plus tard lui rend ce nom d'origine. Un fichier ajouté avant que les noms ne soient gardés se télécharge sous son titre, comme *Grandma 1923.jpg*, plutôt que sous la suite de lettres et de chiffres du serveur.

Dans un arbre familial [utilisé directement depuis Gramps sur ordinateur](Installing.fr#adding-photos-to-a-tree-from-gramps), le fichier garde aussi son nom sur votre ordinateur, dans un répertoire correspondant.

### Nouveaux répertoires <a id="new-folders"></a>

**Nouveau répertoire** en crée un dans celui qui est ouvert. **Déplacer vers un répertoire…** peut aussi en créer un : choisissez un répertoire, puis saisissez le nom du nouveau à y mettre. Un nouveau répertoire n'est conservé qu'une fois que vous y déplacez des fichiers.

### Renommer et retirer des répertoires <a id="renaming-and-removing-folders"></a>

Quand un répertoire est ouvert, le panneau de droite a **Renommer le répertoire…** et **Retirer le répertoire…** pour tous ceux qui peuvent modifier l'arbre.

Renommer garde tout ce que contient le répertoire à sa place, répertoires intérieurs compris. S'il en existe déjà un avec le nouveau nom, les fichiers sont réunis avec les siens.

Retirer un répertoire ne supprime aucun fichier : ce qu'il contenait monte dans celui du dessus, de même que ses répertoires. Dans les deux cas, c'est enregistré comme un seul changement, avec un avis qui a un **Annuler**.

### Ce que change un répertoire <a id="what-a-folder-changes"></a>

Mettre un fichier dans un répertoire ne déplace pas le fichier sur le serveur ni sur l'ordinateur de qui que ce soit, et il reste rattaché aux mêmes individus, lieux et évènements. Gramps garde le répertoire dans un attribut de l'enregistrement de média appelé **Folder**, donc il apparaît aussi dans les attributs de l'éditeur de médias, dans Gramps Connect et dans Gramps.

### Vérifier les fichiers médias <a id="checking-media-files"></a>

**Outils → Vérifier les fichiers médias…** examine tous les enregistrements de médias, comme l'outil équivalent de Gramps, et liste ce qui demande votre attention, chaque fois avec un moyen de le corriger. Il est pour tous ceux qui peuvent modifier l'arbre, et ne vérifie que quand vous l'ouvrez, car trouver les fichiers manquants oblige à chercher chaque fichier.

- **Fichiers introuvables** : l'enregistrement est là, mais le serveur n'a pas de fichier pour lui. **Téléverser le fichier** remet le même fichier là où l'enregistrement l'attend ; un fichier différent est refusé. **En restaurer plusieurs depuis un ZIP…** en remet beaucoup d'un coup.
- **Fichiers enregistrés avec un emplacement complet sur un ordinateur**, comme *C:\Users\…*, que le serveur ne peut pas atteindre. Si les fichiers ont été copiés dans le répertoire de médias de l'arbre, ou si un répertoire de fichiers a été déplacé, donnez le début de leurs emplacements et ce qu'il doit devenir : le bouton de modification les change tous en un seul changement, vérifie à nouveau et dit combien de fichiers sont maintenant trouvés, avec un **Annuler**. Les fichiers qui n'ont pas de répertoire à eux apparaissent alors dans celui que nomme leur nouvel emplacement.
- **Le même fichier ajouté deux fois** : des enregistrements qui contiennent exactement le même fichier. **Comparer et fusionner** garde un enregistrement et y déplace tout ce qui était rattaché à l'autre.

Cliquez sur le titre d'un enregistrement pour y aller dans la liste des médias. Un fichier introuvable le dit aussi dans le panneau de droite, avec un lien vers cette vérification.
