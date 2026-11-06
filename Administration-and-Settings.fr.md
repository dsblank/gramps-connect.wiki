<!-- translated-from-sha: 86d108962c99 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Administration-and-Settings) · [Deutsch](Administration-and-Settings.de) · [Español](Administration-and-Settings.es) · [Nederlands](Administration-and-Settings.nl) · [简体中文](Administration-and-Settings.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Administration et paramètres

Cette page présente les réglages que gère le propriétaire d'un arbre, les
clés qui permettent à d'autres programmes d'ouvrir votre arbre, et le menu
Aide.

## Administration (propriétaires de l'arbre) <a id="administration-tree-owners"></a>

Le propriétaire d'un arbre dispose d'une boîte de dialogue
**Administration** dans le menu utilisateur.

### Mon arbre <a id="my-tree"></a>

L'onglet **Mon arbre** affiche le nom de l'arbre et son utilisation par
rapport aux quotas de personnes et de médias configurés.

### Utilisateurs <a id="users"></a>

L'onglet **Utilisateurs** gère les comptes de cet arbre.

### Réglages du serveur <a id="server-wide-settings"></a>

Les réglages valables pour tout le serveur (e-mail/SMTP, `BASE_URL`,
`FRONTEND_URL`) ne se modifient pas dans l'application. Définissez-les
dans les variables d'environnement ou le fichier de configuration du
serveur (voir [Installation](Installing.fr) et [Déploiement](Deploying.fr)).

gramps-web-api abandonne progressivement les réglages stockés dans sa base
de données. S'il en reste, Aide → Informations système les liste avec un
avertissement.

## Préférences de l'arbre <a id="tree-preferences"></a>

**Administration → Préférences** définit la façon dont les dates, les noms
et les lieux de cet arbre sont écrits, pour tous ceux qui l'utilisent dans
Gramps Connect. Seul le propriétaire de l'arbre (ou un administrateur du
site) peut les modifier.

![Ouvrir « Administration » depuis le menu utilisateur et, sous « Preferences », choisir des dates écrites en toutes lettres et les noms avec le prénom d’abord, puis enregistrer : la page de George VI affiche désormais « George VI Windsor », né le « December 14, 1895 »](images/preferences.gif)

### Dates

Choisissez un format de date. Les dates le suivent dans toute
l'application : tableaux, détails, Chronologie, récits, résultats de
recherche, et diagrammes Arbre, Éventail et Famille. Les champs de date des
boîtes de dialogue d'édition affichent et acceptent le même format.

#### Les dates dans votre propre langue <a id="dates-in-your-own-language"></a>

Les dates sont écrites dans la langue de votre interface, comme Gramps de
bureau les écrit dans cette langue : ses noms de mois, ses mots pour
« vers », « entre … et » et autres, et ses propres dispositions (allemand
« 12. März 1854 », français « 12 mars 1854 », anglais britannique
12/3/1854). Les champs de date acceptent aussi les dates saisies dans
cette langue.

La liste des formats de date est la propre liste Gramps de votre langue,
avec un exemple pour chacun, comme dans les Préférences de Gramps de
bureau. La plupart des formats existent dans toutes les langues (« Jour
Mois Année » et autres), et en choisir un le fixe pour tout le monde,
chacun dans sa propre langue.

Un format propre à votre langue (allemand « Numerisch mit führenden
Nullen », français « JJ/MM/AAAA ») ne s'applique qu'aux personnes qui
utilisent cette langue. Les autres gardent le format partagé, que le
réglage affiche en dessous.

#### Toutes les langues dans lesquelles Gramps écrit les dates <a id="every-language-gramps-writes-dates-in"></a>

Cela couvre les 43 langues dans lesquelles Gramps écrit les dates, y
compris celles dont les noms de mois changent de forme selon les mots qui
les entourent. Le russe écrit « март 1789 » mais « до 4 марта 1789 », et
le tchèque, le finnois, le croate, le slovaque, le slovène et l'ukrainien
fonctionnent de la même façon.

Là où Gramps de bureau écrit une date qu'il ne peut pas relire, ou échoue
dessus, Gramps Connect l'écrit correctement. Seule votre propre langue est
téléchargée, la première fois qu'elle est nécessaire.

#### Calendriers lunaires <a id="lunar-calendars"></a>

Les dates des calendriers lunaires chinois, coréen et vietnamien
(nouveaux dans Gramps 6.2) sont aussi affichées et lues, écrites de façon
traditionnelle en chinois, coréen et vietnamien (« 2024年正月1日 »,
« 2024년 정월 1일 », « Năm 2024 Tháng Giêng Ngày 1 », avec 闰/윤 pour un
mois intercalaire).

Quand le serveur exécute Gramps 6.2 ou ultérieur, l'éditeur complet d'une
date propose ces calendriers, avec un interrupteur « Mois intercalaire » à
côté du mois. Un serveur plus ancien ne peut ni les formater ni les trier,
ils n'y sont donc proposés que pour une date qui en utilise déjà un.

### Noms <a id="names"></a>

Choisissez un format de nom : les formats standard de Gramps plus tous les
formats personnalisés enregistrés dans l'arbre. Le format par défaut est
« Nom, Prénom Suffixe », comme dans Gramps de bureau.

Les noms suivent le format partout où ils sont listés : la colonne Nom de
la liste des Personnes, le père et la mère d'une famille, les détails, les
sélecteurs, l'Accueil, les résultats de recherche et le sujet de la
Carte/Chronologie. Ils suivent exactement les règles de Gramps de bureau, y
compris la suppression d'une virgule ou de parenthèses à côté d'une partie
manquante.

Certaines choses gardent leur propre disposition :

- La liste des Personnes trie par nom de famille, puis par prénom, quel
  que soit le format, comme Gramps de bureau.
- Les diagrammes Arbre, Éventail et Famille et le texte des récits gardent
  leur disposition prénom d'abord.
- Les parents, conjoints et participants aux événements d'une famille,
  dans les résultats de recherche et dans la carte Journal des
  modifications de l'Accueil (et dans Affichage → Journal des
  modifications), utilisent le format de nom du serveur, puisqu'on ne peut
  pas en demander un autre à la recherche du serveur. Signets et Visités
  suivent le vôtre. Les personnes elles-mêmes suivent toujours votre
  format.

### Lieux <a id="places"></a>

Les formats de lieu de Gramps sont là aussi :

- titres de lieu automatiques activés ou non,
- le format à utiliser,
- une liste de formats que vous pouvez compléter. Chacun choisit les
  niveaux de la hiérarchie des lieux à afficher, une langue, la façon dont
  un numéro de maison se joint à sa rue, et s'il faut inverser l'ordre,
  avec un exemple de chacun sur un lieu de votre arbre.

Les titres de lieu suivent le format dans le tableau des Événements, les
détails, la Carte, la Chronologie, les récits et les résultats de
recherche. Le tableau des Lieux est l'exception : il montre le titre
enregistré de chaque lieu, le texte sur lequel porte sa zone de recherche
(voir
[Des titres de lieu où l'on peut chercher](Data-Model-and-Editing.fr#place-titles-you-can-search)).
Le lieu d'un événement est nommé comme il s'appelait à la date de
l'événement, d'après les noms de lieu datés et les lieux englobants de
Gramps.

Le tableau des Lieux trie par le nom propre de chaque lieu, puis par son
titre enregistré, pour s'aligner sur les titres automatiques qui
commencent par le nom du lieu, comme le fait le format standard
« Complet ».

La première fois que des lieux sont affichés avec des titres automatiques,
Gramps Connect télécharge la liste des lieux une fois de plus pour obtenir
les informations supplémentaires dont il a besoin.

### Rapports et exports <a id="reports-and-exports"></a>

Les nouveaux rapports commencent avec les mêmes formats de date et de nom.
Les exports, et le format de lieu d'un rapport, gardent les propres
réglages Gramps du serveur.

### ID Gramps des nouveaux enregistrements <a id="gramps-ids-for-new-records"></a>

Sous **Nouveaux enregistrements**, définissez le format d'ID Gramps de
chaque type d'enregistrement, comme le `I%04d` de Gramps (I0001, I0002,
...). **Utiliser les ID par défaut de Gramps** remplit les neuf.

Gramps Connect donne à un nouvel enregistrement le numéro qui suit le plus
élevé déjà utilisé. Contrairement à Gramps de bureau, il ne revient pas en
arrière pour combler les trous. Si quelqu'un d'autre prend le même ID au
même moment, il réessaie simplement. Un type laissé vide reçoit des ID
Gramps standard (I0001, F0001, ...) du serveur.

Ces formats s'appliquent aux enregistrements créés dans Gramps Connect,
pas aux fichiers importés. Les imports gardent les ID du fichier (le
@I12@ d'un GEDCOM devient I0012), et seul un ID déjà pris est renuméroté.

### Âge limite des vivants <a id="living-age-limit"></a>

Sous **Personnes vivantes**, l'**Âge limite des vivants** (110 par
défaut, comme dans Gramps) est la durée après sa naissance pendant
laquelle une personne sans décès enregistré compte encore comme vivante.
Les anniversaires de la page d'accueil l'utilisent pour **Vivants
seulement**. C'est le même réglage que « Âge maximum probable de vie »
dans Gramps de bureau, et il s'importe depuis celui-ci (voir plus bas).

### Importer les réglages depuis Gramps de bureau <a id="importing-settings-from-gramps-desktop"></a>

**Importer depuis Gramps de bureau…** copie les mêmes réglages, formats
d'ID et âge limite des vivants compris, depuis Gramps sur votre
ordinateur :

1. Choisissez son `gramps.ini` (Linux et macOS :
   `~/.config/gramps/gramps60/` ; Windows : `%APPDATA%\gramps\gramps60\`).
2. Si vous avez créé vos propres formats de lieu, ajoutez
   `place_formats.xml` depuis le dossier parent.
3. Choisissez la langue dans laquelle fonctionne votre Gramps de bureau,
   car Gramps numérote ses formats de date différemment selon la langue.

Un aperçu liste chaque réglage trouvé, ce qu'il deviendrait et ce qu'il
est actuellement. Les réglages que vous n'avez jamais modifiés sur le
bureau sont marqués « Valeur par défaut de Gramps » et décochés. Rien
n'est enregistré avant que vous appuyiez sur Enregistrer.

## Votre profil <a id="your-profile"></a>

**Menu utilisateur → Profil** affiche votre nom et votre adresse e-mail,
et vous permet de changer votre mot de passe.

### Changer votre mot de passe <a id="changing-your-password"></a>

Saisissez votre mot de passe actuel une fois et le nouveau deux fois. Avec
Gramps Web API 3.25.0 ou ultérieur, changer votre mot de passe vous
déconnecte de tous les autres endroits où vous êtes connecté (autres
navigateurs, autres appareils, autres fenêtres de l'application), mais
cette fenêtre reste connectée. Sur les serveurs plus anciens, vos autres
sessions continuent.

## Clés d'API <a id="api-keys"></a>

**Menu utilisateur → Clés d'API…** liste les clés qui permettent à Gramps
sur votre ordinateur, ou à un autre programme, d'ouvrir votre arbre, avec
leur date de création et de dernière utilisation.

### Créer une clé <a id="creating-a-key"></a>

Créez-en une avec un nom comme « Gramps sur mon portable », copiez-la une
fois, et collez-la là où le programme demande une clé d'API Gramps Web
(`GRAMPS_WEB_API_KEY`). Une clé peut lire et modifier l'arbre, mais pas
modifier votre compte.

### Supprimer une clé <a id="removing-a-key"></a>

Supprimer une clé coupe l'accès de ce seul programme ou ordinateur, par
exemple un portable perdu. Les clés que Gramps Web Sync crée pour lui-même
apparaissent aussi ici.

### Serveurs plus anciens <a id="older-servers"></a>

Sur un serveur antérieur à gramps-web-api 3.23.0, la boîte de dialogue
propose plutôt de copier la clé de votre session actuelle. Cette clé a un
accès complet, n'expire jamais et ne peut pas être supprimée ensuite ; sur ces
serveurs, même changer votre mot de passe n'y met pas fin.

## Mettre à jour le cache local <a id="updating-the-local-cache"></a>

Gramps Connect garde une copie de votre arbre dans le navigateur pour que
les listes s'ouvrent vite, et la vérifie auprès du serveur chaque fois que
vous ouvrez une liste. Si une liste semble malgré tout dépassée, par
exemple après que l'arbre a été remplacé ou déplacé sur le serveur,
**Outils → Mettre à jour le cache local…** jette la copie de ce
navigateur et télécharge à nouveau l'arbre.

Rien ne change sur le serveur, donc tout le monde peut l'utiliser, quel
que soit son rôle. Sur un grand arbre, le téléchargement prend un moment,
et les listes se remplissent au fur et à mesure.

## Le menu Aide <a id="the-help-menu"></a>

### Informations sur le chercheur <a id="researcher-information"></a>

**Aide → Chercheur** affiche les coordonnées du chercheur de l'arbre (nom,
adresse, téléphone, e-mail), les informations que portent habituellement
les en-têtes d'export GEDCOM. Tout le monde dans l'arbre peut les voir ; le
bouton Modifier n'apparaît que pour le propriétaire de l'arbre.

### Informations système pour les rapports de bogue <a id="system-information-for-bug-reports"></a>

**Aide → Informations système** affiche les versions de tout ce qui
intervient (Gramps, Gramps Web API, Gramps Connect, Gramps Object Query
Language) et les fonctions du serveur qui influent sur ce que vous voyez,
par exemple si l'e-mail est configuré et quels fichiers ont des
miniatures. Un bouton Copier copie le tout pour le coller dans un rapport
de bogue.

Un administrateur du site, ou le propriétaire d'un serveur à arbre unique,
voit aussi une section Avertissements listant les réglages du serveur
obsolètes et ce qu'il faut utiliser à la place.

### Forum de discussion <a id="discussion-forum"></a>

**Aide → Forum de discussion** ouvre la catégorie gramps-connect du
[forum Discourse de Gramps](https://gramps.discourse.group/c/gramps-connect/35)
dans un nouvel onglet. C'est l'endroit pour poser des questions, partager
des astuces ou discuter d'un problème avant de signaler un bogue.

### Ce wiki, dans l'application <a id="this-wiki-inside-the-app"></a>

**Aide → Documentation** ouvre les pages de ce wiki dans l'application,
avec une navigation latérale, des liens entre les pages et les images, au
lieu de passer à un onglet du navigateur. Un lien « Ouvrir sur GitHub »
mène toujours à la vraie page du wiki pour qui veut la modifier ou la
commenter. Le lien « Lire l'aperçu » d'Aide → À propos ouvre ce wiki
directement dans un nouvel onglet.

### Rechercher dans le wiki <a id="searching-the-wiki"></a>

Le champ de recherche en haut de la barre latérale de Documentation
cherche dans toutes les pages de ce wiki, dans la langue dans laquelle vous
le lisez. Les résultats indiquent la page et la section, avec les mots
trouvés surlignés ; cliquez sur l'un d'eux pour aller directement à cette
section, où les mots trouvés restent surlignés jusqu'à ce que vous suiviez
un lien ou reveniez en arrière. La recherche ignore la casse et les accents, si bien que
« eventail » trouve « éventail », et les expressions en chinois, japonais
et coréen sont recherchées telles qu'elles sont écrites. Appuyez sur Échap
pour le vider.

### De l'aide avant de se connecter <a id="help-before-signing-in"></a>

La page de connexion a trois liens sous le formulaire : **Documentation**,
**Forum de discussion** et **À propos**. Ils ouvrent la même chose que
leurs entrées du menu Aide, si bien qu'une personne pas encore connectée,
ou qui n'y arrive pas, peut quand même lire ce wiki, poser une question
sur le forum, ou voir ce qu'est ce site et avec quel serveur il
communique.

Ils s'affichent sur tous les serveurs, auto-hébergés compris, et restent
volontairement discrets : la page de connexion est la porte d'entrée de
votre serveur, pas une page d'accueil pour le projet.

### Pages traduites <a id="translated-pages"></a>

Si une page a une traduction dans la langue actuelle de l'application,
Documentation l'affiche à la place, et revient à l'anglais pour toute page
pas encore traduite. Les traductions sont des pages sœurs ordinaires du
wiki, par exemple `Home.de.md`. La barre latérale est traduite de la même
façon.

Le wiki a des traductions en allemand, français, espagnol, néerlandais et
chinois simplifié ; d'autres langues sont prévues.
