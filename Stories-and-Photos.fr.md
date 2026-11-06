<!-- translated-from-sha: e2a95e9ac4ed -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Stories-and-Photos) · [Deutsch](Stories-and-Photos.de) · [Español](Stories-and-Photos.es) · [Nederlands](Stories-and-Photos.nl) · [简体中文](Stories-and-Photos.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Récits et photos

Des façons de raconter l'histoire de votre famille : récits de vie
générés, blog familial, et photos que vous pouvez comparer et étiqueter.

## Récits de vie <a id="life-stories"></a>

Pour toute personne ou famille, l'application compose un diaporama
narratif de leur vie : leurs événements, les lieux où ils se sont
produits, et les photos associées, avec une courte description écrite pour
chaque moment. Ces récits sont modifiables, pas figés.

![Modifier l’histoire de George VI : choisir la diapositive de sa naissance, ajouter une phrase à son texte, puis la lire en plein écran avec « Present », où la nouvelle phrase apparaît sous la photo de York Cottage](images/stories.gif)

### Options à la génération d'un récit <a id="options-when-generating-a-story"></a>

Générer un récit propose d'abord quelques options :

- **Pour une personne :** inclure aussi ses familles (conjoint, enfants,
  parents, frères et sœurs), pas seulement ses propres événements.
- **Pour une famille :** quelles naissances et quels décès de ses membres
  inclure.

### Ce que dit un récit généré <a id="what-a-generated-story-says"></a>

Chaque diapositive commence par une phrase, que vous pouvez ensuite
réécrire. Les personnes sont nommées comme on les dirait, prénoms d'abord
(« George V Windsor »), sans ID. Un suffixe comme « Jr » ou « III » est
conservé, mais un titre qu'un import GEDCOM a rangé comme suffixe (« King
of England ») est laissé de côté.

Quand un moment appartient à un parent, la phrase dit de qui il s'agit :
« Son père, George V Windsor, est né… », « Ses parents, …, se sont
mariés… », « Leur fille, …, est morte… ». La diapositive d'ouverture
compte les moments et donne les années de la personne, par exemple « 13
moments de la vie de George VI Windsor (1895–1952). »

Les lieux dans les phrases omettent les parties vides du nom du lieu, les
codes comme les codes postaux, et une partie qui ne fait que répéter la
précédente, si bien que « , Florence, , Florence, Italy » se lit
« Florence, Italy ». La description propre d'un événement est ajoutée
après la phrase, sans les appels de note (« [124] ») que porte un texte
copié de Wikipédia, et réduite à sa première phrase quand elle est
longue.

Les données de gestion qu'un import GEDCOM laisse sous forme
d'événements, comme « _UPD » (date de dernière modification de
l'enregistrement), un numéro d'ancêtre ou un « Reference Number » sans
date ni lieu, n'ont pas de diapositive.

### Les photos d'un récit généré <a id="photos-on-a-generated-story"></a>

Une diapositive montre la photo propre de l'événement s'il en a une.
Sinon, elle montre le portrait de la personne concernée par le moment et,
pour un événement de couple comme un mariage, les portraits des deux
conjoints. À défaut, elle montre une photo du lieu. Les événements propres
de la personne ne répètent pas son portrait sur chaque diapositive :
comme toute diapositive sans photo, ils montrent la photo de la
diapositive d'ouverture.

### Modifier un récit <a id="editing-a-story"></a>

La modification d'un récit est organisée comme l'éditeur de récits
téléchargés (voir
[Modifier un récit téléchargé](#changing-a-downloaded-story)) : les
diapositives en liste à gauche, les champs de la diapositive choisie au
milieu, et le récit lui-même qui se joue à droite. Sur un écran étroit,
les trois sont empilés.

Chaque ligne de la liste montre la première photo de la diapositive et
son titre, ou son événement si elle n'a pas de titre propre. Cliquez sur
une diapositive pour la modifier, et faites-la glisser vers le haut ou le
bas de la liste pour la déplacer. **Récit**, en haut de la liste, contient
les réglages du récit lui-même (voir plus bas).

Une diapositive a un titre, un événement, son texte et ses photos.
L'événement fixe la date et le lieu de la diapositive, qui viennent de
l'arbre à chaque affichage du récit. À côté de l'en-tête de la
diapositive, ↑ et ↓ la déplacent, **Dupliquer** en fait une copie juste
après, et **Supprimer** la retire. **Ajouter une diapositive**, sous la
liste, place une nouvelle diapositive vide juste après celle que vous
modifiez.

### L'éditeur de récits dans votre langue <a id="the-story-editor-in-your-language"></a>

L'éditeur de récits, les commandes de Présenter et les outils de dessin
et l'aide de l'éditeur de superpositions de carte sont dans la langue de
Gramps Connect quand c'est l'allemand, l'espagnol, le français ou le
néerlandais, les langues dont dispose le lecteur de récits. Les autres
boutons de l'éditeur de superpositions suivent le reste de l'application.
Dans toute autre langue, tout cela utilise les traductions du reste de
l'application, peu nombreuses pour l'instant.

Il ne s'agit que de la langue des boutons et des libellés. Le texte d'un
récit reste tel qu'il a été écrit, et son réglage **Langue** (ci-dessous)
est distinct : c'est la langue dans laquelle le récit est écrit, pas celle
dans laquelle vous le modifiez.

### Réglages du récit <a id="story-settings"></a>

**Récit**, en haut de la liste des diapositives, contient le titre du
récit et deux réglages :

- **Langue** : la langue dans laquelle le récit est écrit, sous forme de
  code court comme `en`, `de` ou `fr-CA`. Un récit téléchargé l'enregistre,
  si bien que les boutons du lecteur sont dans cette langue quand il l'a.
  Laissée vide, un téléchargement utilise la langue réglée dans Gramps
  Connect.
- **Carte** : comment la carte démarre quand le récit se joue. **Au choix
  du spectateur** (par défaut) et **Carte actuelle** démarrent sur la carte
  d'aujourd'hui, **Cartes historiques pour l'année de chaque diapositive**
  démarre sur la carte de l'époque de chaque diapositive, et **Pas de
  carte** joue le récit sans carte. Les lecteurs peuvent toujours basculer
  entre la carte actuelle et les cartes historiques pendant la lecture.

Les deux s'appliquent à Présenter, à l'aperçu à côté de l'éditeur et aux
téléchargements.

### Plusieurs photos sur une diapositive <a id="several-photos-on-a-slide"></a>

Une diapositive peut montrer plusieurs photos. **Choisir un existant…** en
prend une parmi les médias de votre arbre, et **Téléverser une photo** en
ajoute de nouvelles depuis votre ordinateur (elles deviennent tout de
suite des médias de votre arbre, même si vous annulez ensuite le récit).
↑ et ↓ les ordonnent et **Retirer** en enlève une de la diapositive en la
laissant dans votre arbre.

Pendant la lecture, la diapositive montre sa première photo, avec une
petite vignette de chaque photo en dessous : cliquez sur l'une pour
l'afficher à la place. Les récits téléchargés gardent toutes les photos,
sauf celles que les options de confidentialité laissent de côté, vérifiées
photo par photo. Seules les images apparaissent sur une diapositive : un
PDF ou un autre fichier peut être ajouté mais n'est pas affiché. Une
diapositive sans photo propre montre la première photo de la diapositive
d'ouverture, comme avant.

### Voir un récit pendant qu'on le modifie <a id="seeing-a-story-as-you-edit-it"></a>

Le côté droit de l'éditeur joue le récit à la diapositive que vous
modifiez, et se met à jour un instant après chaque changement : nouveau
texte, autre événement ou autres photos, ou diapositives ajoutées et
déplacées. Ses flèches parcourent les diapositives, et l'éditeur suit.
**Présenter**, en haut, joue le récit en plein écran à partir de la
diapositive que vous modifiez.

### Annuler et rétablir pendant la modification d'un récit <a id="undo-and-redo-while-editing-a-story"></a>

**Défaire** (↶) et **Refaire** (↷), en haut de l'éditeur, reculent et
avancent dans les changements faits depuis que vous avez ouvert le récit
pour le modifier, y compris les diapositives ajoutées, retirées et
déplacées. Ctrl+Z et Ctrl+Maj+Z (ou Ctrl+Y) font de même, sauf pendant la
saisie dans un champ, où ils annulent votre frappe comme d'habitude. Une
saisie dans un champ compte pour une seule étape. **Annuler** jette toujours tout ce que vous avez changé.

### Présenter un récit <a id="presenting-a-story"></a>

**Présenter** joue un récit en plein écran, une diapositive à la fois.
Utilisez les flèches du clavier ou balayez pour passer d'une diapositive à
l'autre. Quand le récit a des lieux, une carte remplit l'arrière-plan et
se déplace vers le lieu de chaque diapositive. Un lieu qui n'est qu'un
point est montré avec sa région autour (Le Havre avec Paris et Londres en
vue), pour qu'on voie où il se trouve. Un lieu avec une forme ou une
superposition de carte historique est cadré autour de celle-ci, mais
jamais plus près que la ville où il se trouve. Les formes gardent la
couleur et l'opacité de remplissage reçues dans l'éditeur de
superpositions, comme dans la vue Carte.

La diapositive d'ouverture montre où se déroule tout le récit : la carte
englobe tous ses lieux à la fois, avec un point sur chacun. À partir du
premier moment, une épingle marque le lieu de la diapositive actuelle, et
une diapositive sans lieu laisse la carte où elle était, l'épingle
estompée.

### Le sélecteur de carte sur un petit écran <a id="the-map-switch-on-a-small-screen"></a>

Pendant la lecture d'un récit, le sélecteur de carte **Auto**,
**Standard** et **Historique** se trouve au milieu de la barre du haut.
Quand la fenêtre est trop étroite pour qu'il tienne entre le titre du
récit et les boutons de droite, comme sur un téléphone, il passe sur une
ligne à lui juste sous la barre, et la diapositive descend pour lui faire
de la place, si bien que rien ne se chevauche.

### Mettre en forme le texte d'une diapositive <a id="formatting-a-slides-text"></a>

Le texte d'une diapositive peut utiliser le **gras** et l'*italique* (les
boutons au-dessus du champ de texte, ou `**gras**` et `*italique*` tapés
directement). Les retours à la ligne que vous tapez sont conservés en
présentation, et une ligne vide commence un nouveau paragraphe. Rien
d'autre n'est traité comme mise en forme, donc le texte a le même aspect
dans un récit téléchargé qu'ici.

### Télécharger un récit <a id="downloading-a-story"></a>

**Télécharger**, à côté de **Présenter** sur un récit, l'enregistre sous
la forme d'un seul fichier `.story.zip` : le texte, les dates et les lieux
de chaque diapositive, ses photos, et les formes de carte et
superpositions de cartes historiques. Le fichier n'a besoin de rien
d'autre pour s'ouvrir : ni Gramps Connect, ni serveur, ni compte. C'est un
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
arbre, donc la boîte de dialogue de téléchargement demande quoi inclure :

- **Inclure les données marquées privées** (désactivé par défaut).
  Désactivé, il laisse de côté les diapositives sur des événements ou des
  personnes privés, les photos et superpositions de carte privées, et le
  lieu de toute diapositive dont le lieu est privé. Affiché seulement si
  vous pouvez voir les enregistrements privés ; sinon, ils ne vous ont
  jamais été envoyés.
- **Inclure les personnes vivantes** (désactivé par défaut). Désactivé, il
  laisse de côté les diapositives sur toute personne peut-être encore en
  vie, et toute photo où elle apparaît, selon la même règle que les
  exports de Gramps lui-même.
- **Inclure les ID d'enregistrement** (désactivé par défaut). Ajoute les
  ID Gramps des événements et des photos du récit, pour que quelqu'un qui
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
une page web gratuite qui le joue exactement comme **Présenter** :
choisissez ou déposez le fichier, puis utilisez les flèches du clavier ou
balayez entre les diapositives. Le récit n'est jamais téléversé ; il reste
sur son ordinateur.

Pour montrer un récit sur un blog ou un site familial, la page du Story
Viewer propose un court extrait de code à coller.

### Partager un récit par lien <a id="sharing-a-story-by-link"></a>

Si vous gardez le fichier sur un site web, le Story Viewer peut l'ouvrir
de là. Collez l'adresse du fichier dans le champ prévu pour un lien vers
un .story.zip, sous **Ouvrir un récit…**, et choisissez **Ouvrir le
lien**. Le récit s'ouvre, et l'adresse de la page elle-même devient un
lien direct vers lui : l'adresse du lecteur suivie de `?src=` et de
l'adresse du fichier.

Pendant la lecture d'un récit ouvert de cette façon, **Copier le lien**
dans la barre du haut copie ce lien, y compris la diapositive où vous
êtes, pour que la personne qui l'ouvre commence là. Un récit ouvert depuis
un fichier de votre ordinateur n'a pas de lien à partager, donc le bouton
n'est pas affiché.

Le site qui héberge le fichier doit permettre aux autres sites de le
récupérer. GitHub et GitHub Pages le permettent ; les liens de partage de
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
Chrome et Edge ; les autres navigateurs téléchargent une nouvelle copie.
Le travail non enregistré est gardé dans le navigateur, donc fermer
l'onglet ne le perd pas. Comme le lecteur, l'éditeur fonctionne
entièrement dans votre navigateur : le récit n'est jamais téléversé. La
seule exception est **Chercher sur Wikidata**, qui envoie le nom d'un lieu
à Wikidata quand vous cliquez dessus.

Les modifications faites là-bas restent dans ce fichier et ne reviennent
jamais dans votre arbre. Télécharger à nouveau le récit crée un nouveau
fichier à partir de votre arbre tel qu'il est alors, sans elles.

### Légendes et crédits des photos <a id="photo-captions-and-credits"></a>

Pendant la lecture d'un récit, la légende et le crédit de chaque photo
apparaissent en dessous, reliés par un point, et le crédit est affiché
exactement tel qu'il est écrit. Les versions précédentes mettaient un
« © » devant chaque crédit, ce qui était faux pour les photos du domaine
public ou sous licence libre.

Dans Gramps Connect, les deux viennent de l'enregistrement Média de la
photo, à chaque affichage ou téléchargement du récit :

- **Légende :** la description du média. Une description qui est en fait
  un nom de fichier, comme `York_Cottage.jpg`, est nettoyée en « York
  Cottage » ; un nom de fichier d'appareil photo, comme `IMG_2041`, ne
  donne pas de légende.
- **Crédit :** Gramps n'a pas de champ pour cela, donc il est lu dans les
  attributs du média, par leur nom. Un attribut **Credit** est utilisé
  tel qu'il est écrit. Sinon, le crédit est construit à partir de
  **Author**, **Photographer**, **Creator**, **Artist** ou **Copyright**,
  puis **License**, puis **Source**, par exemple « John Fielding · CC BY
  2.0 · Wikimedia Commons ».

Dans le Story Editor, vous pouvez taper vous-même la légende et le crédit
de chaque photo. Écrivez le crédit comme le demande la licence de la
photo : par exemple « Jane Smith · CC BY-SA 4.0 · Wikimedia Commons » pour
une photo sous licence libre, ou « © Jane Smith » pour une photo que vous
avez la permission d'utiliser.

## Un blog familial <a id="a-family-blog"></a>

Écrivez vos propres billets, avec un titre, un auteur, un texte libre et
des photos.

La vue **Blog** de la barre latérale liste chaque billet dans un fil
façon magazine que l'on peut parcourir. Cliquez sur Afficher pour en voir
un en plein écran. Le billet le plus récent apparaît aussi sur l'Accueil.

En coulisse, un billet est une Source ordinaire étiquetée « Blog », avec
son texte en Note jointe, il est donc consultable par la recherche et
modifiable comme tout autre enregistrement.

## Comparaisons de photos <a id="photo-comparisons"></a>

Superposez deux photos. C'est utile pour des paires « avant/après », ou
pour comparer des photos de la même personne à différents âges.

## Étiqueter des photos <a id="tagging-photos"></a>

Dessinez une zone sur une photo pour indiquer qui ou quoi s'y trouve.
Ouvrez la photo en plein écran et cliquez sur un visage ou un objet
étiqueté pour aller directement à la page de cette personne ou de cet
enregistrement.
