<!-- translated-from-sha: df59a48ee375 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Administration-and-Settings) · [Deutsch](Administration-and-Settings.de) · [Español](Administration-and-Settings.es) · [Nederlands](Administration-and-Settings.nl) · [简体中文](Administration-and-Settings.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Administration et réglages

Cette page présente vos préférences, les réglages que gère le propriétaire d'un arbre, les sauvegardes, les clés qui permettent à d'autres programmes d'ouvrir votre arbre, et le menu Aide.

## Administration (propriétaires de l'arbre) <a id="administration-tree-owners"></a>

Le propriétaire d'un arbre dispose d'une boîte de dialogue
**Administration** dans le menu utilisateur.

### Mon arbre <a id="my-tree"></a>

L'onglet **Mon arbre** affiche le nom de l'arbre et son utilisation par
rapport aux quotas de personnes et de médias configurés.

### Utilisateurs <a id="users"></a>

L'onglet **Utilisateurs** gère les comptes de cet arbre.

### Lier un utilisateur à un individu <a id="linking-a-user-to-a-person"></a>

**Éditer**, sur un utilisateur de l'onglet **Utilisateurs**, contient **Individu dans l'arbre** : choisissez l'individu que cet utilisateur est dans l'arbre. Cet individu devient son [individu par défaut](Search-and-Filters.fr#the-person-linked-to-your-account) sur chaque ordinateur et navigateur où il se connecte ; un proche qui découvre l'arbre part ainsi de lui-même sans avoir à chercher sa propre fiche. Il peut quand même choisir un autre individu par défaut dans son propre navigateur.

**Enlever** retire le lien. Seuls les propriétaires peuvent l'établir ou le changer ; les utilisateurs ne peuvent pas se lier eux-mêmes. Si l'individu lié est fusionné avec un autre dans Gramps Connect, le lien passe à celui qui reste ; s'il est supprimé (ou fusionné dans Gramps sur ordinateur), le lien est abandonné.

Les administrateurs du site peuvent lier les utilisateurs de l'arbre auquel ils sont connectés. Cela demande un serveur Gramps Web API 3.27 ou ultérieur ; avec un serveur plus ancien, le champ n'est pas affiché.

### Réglages du serveur <a id="server-wide-settings"></a>

Les réglages valables pour tout le serveur (e-mail/SMTP, `BASE_URL`,
`FRONTEND_URL`) ne se modifient pas dans l'application. Définissez-les
dans les variables d'environnement ou le fichier de configuration du
serveur (voir [Installation](Installing.fr) et [Déploiement](Deploying.fr)).

gramps-web-api abandonne progressivement les réglages stockés dans sa base
de données. S'il en reste, Aide → Information système les liste avec un
avertissement.

## Préférences <a id="preferences"></a>

**Préférences** est la première entrée du menu utilisateur, pour tout le monde. Il y a deux onglets. **Général** contient vos propres choix, pour vous seul dans ce navigateur. Le second onglet porte le nom de l'arbre que vous avez ouvert et contient les réglages partagés de cet arbre (voir [Préférences de l'arbre](#tree-preferences)).

Les deux onglets se présentent et fonctionnent de la même façon. Leurs parties sont listées à gauche, et vous en voyez une à la fois. Dans **Général**, ce sont **Apparence**, **Langue**, **Notifications** et **Barre latérale**. En dernier dans chaque onglet, sous un trait, vient la partie qui importe ou exporte des réglages en une fois : **Importation et exportation** dans Général, **Importer** dans l'onglet de l'arbre. La fenêtre garde la même taille quel que soit l'onglet, et une partie longue défile.

### Mode clair ou sombre et langue <a id="lightdark-mode-and-language"></a>

Dans l'onglet **Général**, **Apparence** choisit le mode **Clair**, **Sombre** ou **Auto**, et **Langue** choisit la langue dans laquelle Gramps Connect s'affiche. **Auto**, le choix de départ, suit le réglage clair ou sombre de votre ordinateur. Les deux prennent effet tout de suite, sans Enregistrer.

Ces choix ne valent que pour vous, dans ce navigateur : quelqu'un d'autre qui utilise le même arbre garde les siens.

### Aider à une traduction <a id="helping-with-a-translation"></a>

Si un mot sonne faux dans votre langue, ou est encore en anglais, vous pouvez le corriger depuis l'application. Dans l'onglet **Général**, sous **Langue**, activez **Aider à traduire** (il faut une autre langue que l'anglais). Un interrupteur **Traduire** apparaît alors dans la barre d'état en bas de la fenêtre, sur tous les écrans. Quand une boîte de dialogue est ouverte, le même interrupteur flotte au-dessus d'elle, pour que vous puissiez aussi traduire ses textes.

Tant que **Traduire** est activé, cliquer sur n'importe quel texte ouvre un panneau au lieu de faire ce que ce texte fait d'habitude ; le pointeur devient une croix pour vous le rappeler. Désactivez-le pour utiliser l'application normalement, et réactivez-le pour le texte suivant. Cliquer sur un bouton qui ouvre un menu ou une liste pourrait vouloir dire « traduire ce bouton » ou « l'ouvrir », donc son panneau a un bouton **Ouvrir son menu** : appuyez dessus, le menu s'ouvre comme d'habitude, et vous pouvez alors cliquer sur les textes qu'il contient. Le panneau montre l'original anglais, d'où vient la traduction actuelle (de l'application, de Gramps, de Gramps Web, ou encore de nulle part) et un champ pour votre formulation. **Enregistrer** l'utilise tout de suite, pour que vous la voyiez à sa place ; **Effacer** revient à la formulation précédente. Les mots qui viennent de Gramps lui-même se corrigent de préférence dans les traductions de Gramps, ce qui aide tout le monde ; le panneau y renvoie, et vous pouvez quand même proposer une autre formulation pour cette application.

Certains textes ont un vide que l'application remplit, comme un nom ou un nombre. Le panneau les montre avec le vide entre accolades, par exemple `{name}` pour le nom d'un modèle. Gardez `{name}` dans votre formulation, là où il doit être dans la phrase, et elle marchera pour tous les noms. **Enregistrer** attend qu'il y soit.

Vos suggestions restent dans ce navigateur, et rien n'est ajouté à votre arbre. Sous **Langue**, dans les réglages, un tableau liste chaque suggestion avec le texte anglais, la traduction d'avant, votre formulation, l'écran où vous étiez en l'enregistrant et un **Effacer** pour chacune. Le nom de l'écran va aussi dans le texte copié, comme indication pour la personne qui le lit, quand un même mot anglais demande des formulations différentes selon l'endroit. **Copier mes suggestions**, sous **Langue** dans les réglages, les met dans le presse-papiers sous forme de texte à coller dans une issue sur GitHub ou un message sur le forum de Gramps, où chacune est vérifiée avant d'être intégrée. Désactiver **Aider à traduire** masque l'interrupteur **Traduire** et garde vos suggestions.

Vos suggestions s'affichent à la place des formulations de l'application jusqu'à ce que vous les effaciez. **Réinitialiser toutes mes suggestions**, à côté du bouton de copie, efface d'un coup toutes celles de la langue actuelle, par exemple après qu'une nouvelle version apporte une traduction complète. Si vous changez d'avis, **Annuler**, à côté du message, les remet ; il reste là jusqu'à ce que vous fermiez les réglages.

Quand un même mot anglais a des sens différents selon l'endroit, le panneau liste chaque sens séparément, avec sous l'anglais une courte mention qui dit lequel, pour que chacun puisse avoir sa formulation. **Copier mes suggestions** inclut la langue, cette mention et l'écran où vous étiez pour chacune.

Le nom et la description d'un Gramplet se traduisent de la même façon : cliquez dessus pendant que **Traduire** est activé. Ils ne font pas partie du texte de l'application (ils appartiennent à la fiche du Gramplet Store), donc votre formulation s'affiche dans le Store et sur le Gramplet et, une fois vos suggestions vérifiées, elle va dans cette fiche, où tous les utilisateurs l'obtiennent. Une traduction que la fiche a déjà l'emporte sur une suggestion, et un Gramplet que vous avez renommé garde votre nom.

Une nouvelle version de Gramps Connect s'occupe de votre liste. Une suggestion que la traduction officielle dit désormais mot pour mot est retirée, puisqu'elle a été reprise. Une suggestion dont la formulation officielle a changé depuis que vous l'avez enregistrée reste, avec dans le tableau une note qui donne la nouvelle formulation, pour que vous décidiez de garder la vôtre ou d'appuyer sur **Effacer**. Il en va de même pour un texte qui a perdu sa traduction, ce qui veut dire en général que l'anglais a été reformulé.

### Où en est chaque langue <a id="how-complete-each-language-is"></a>

Gramps Connect peut s'afficher dans toutes les langues de Gramps, mais la part traduite varie beaucoup. Le graphique ci-dessous montre, pour chaque langue, où en est chaque partie :

- **Texte propre à l'application** : tout ce que Gramps Connect dit lui-même, des boutons aux textes d'aide.
- **Mots de Gramps** : les mots partagés avec Gramps, comme Individu, Naissance et Annuler. Ils viennent de la traduction de Gramps, c'est pourquoi la plupart des langues les ont déjà. Pour combler les manques, aidez à traduire Gramps sur [Weblate](https://hosted.weblate.org/projects/gramps-project/) : les mots s'améliorent alors dans Gramps lui-même comme ici.
- **Dates** : si l'on peut saisir et afficher les dates dans cette langue, comme dans Gramps.
- **Éditeur de récits** : les mots de l'éditeur de récits.
- **Gramplet Store** : le nom et la description de chaque Gramplet dans le Store, et sa page d'aide.
- **Wiki** : quelle part de cette documentation peut se lire dans la langue, telle qu'elle est aujourd'hui. Un paragraphe traduit compte tant que le paragraphe anglais n'a pas changé depuis sa traduction ; un paragraphe nouveau ou reformulé ne compte pas encore, ni une page sans traduction. Les longues pages comptent plus que les courtes.

Tout ce qui n'est pas encore traduit s'affiche en anglais. Une langue où peu du texte propre à l'application est fait est un bon point de départ avec **Aider à traduire**.

![Un graphique avec une ligne par langue et une colonne par partie, qui montre quelle part de chaque partie est traduite dans chaque langue](images/translation-status.svg)

### Couleurs et texte <a id="colors-and-text"></a>

Gramps Connect utilise un seul jeu de couleurs, le même dans l'application, ses récits, le blog et la charte graphique du projet, choisi pour que le texte reste lisible en mode Clair comme en mode Sombre.

- En mode Sombre, les boutons et la ligne en surbrillance utilisent un bleu plus vif, pour se détacher du fond sombre.
- Le texte secondaire, comme les dates, les légendes et les conseils, est assez foncé (assez clair en mode Sombre) pour se lire confortablement, dans les récits aussi.
- Les boutons rouges comme Supprimer utilisent un rouge plus profond, pour que leur texte blanc se lise facilement. Les boutons et pastilles de couleur prennent un texte noir ou blanc selon leur couleur.
- Tous les bleus de l'application sont le même bleu, et les titres utilisent la même police que le reste.

### Notifications du bureau <a id="desktop-notifications"></a>

Dans la partie **Notifications** de l'onglet **Général**, **Notifications du bureau** affiche les alertes comme des notifications de votre ordinateur, en plus de celles de la page. Ces alertes signalent par exemple un nouveau message, une invitation à une discussion, ou un rapport, un export ou un téléchargement terminé.

L'activer demande d'abord l'autorisation à votre navigateur. Cela ne fonctionne que pendant que Gramps Connect est ouvert dans un onglet. L'interrupteur se trouvait auparavant dans le menu utilisateur.

Quand les notifications ne peuvent pas fonctionner, l'interrupteur dit pourquoi : le navigateur les a bloquées pour ce site (autorisez-les dans les réglages du site du navigateur, puis réactivez l'interrupteur), ou la page n'est pas sur une connexion sécurisée `https://`, sans laquelle les navigateurs ne les proposent pas du tout.

### Nouvelles de Gramps Connect <a id="gramps-connect-news"></a>

**Rechercher des nouvelles de Gramps Connect**, sous **Général → Notifications**, est activé par défaut. Une fois par jour, Gramps Connect consulte les sites du projet et vous dit ce qu'il y a de nouveau :

- Les nouveaux articles du blog de Gramps Connect, signalés par un point sur le menu **Aide** (voir [Le blog et les visites guidées de Gramps Connect](#the-gramps-connect-blog-and-tours)).
- Pour les propriétaires et administrateurs, qui peuvent installer des Gramplets : les nouveaux Gramplets du Store et les mises à jour de ceux qui sont installés (voir [Être informé des nouveaux Gramplets](Gramplets.fr#hearing-about-new-gramplets)).

Le désactiver arrête les deux vérifications et masque leurs points et leurs compteurs. Si vous aviez désactivé l'ancien réglage qui ne concernait que le Gramplet Store, celui-ci est désactivé au départ lui aussi.

### Organiser la barre latérale <a id="arranging-the-sidebar"></a>

La liste sous **Général → Barre latérale** fixe l'ordre des icônes du côté gauche de la fenêtre. Faites glisser une icône par sa poignée pour la déplacer, par exemple pour mettre Récits, Articles et Dossiers près du haut si c'est ce que vous ouvrez le plus.

Décochez une icône que vous n'utilisez pas pour la masquer de la barre latérale. Une partie masquée de l'application fonctionne toujours : les liens, les menus et la page Accueil y mènent encore. Chaque vue de la barre latérale est aussi dans le menu **Afficher**, donc une vue masquée reste à un clic : les listes ordinaires de Gramps (Individus, Familles, Évènements et les autres) sont sous **Afficher → Listes**, et Sortie, Récits, Articles et les autres listes de l'application suivent en dessous. **Réinitialiser la barre latérale** remet toutes les icônes, dans l'ordre habituel.

Ce choix est le vôtre, dans ce navigateur, et il est le même pour tous les arbres que vous ouvrez. Accueil reste toujours en haut de la barre latérale, et ne défile plus hors de vue quand la fenêtre est trop basse pour toutes les icônes.

### Exporter, importer et réinitialiser vos réglages <a id="exporting-importing-and-resetting-your-settings"></a>

**Général → Importation et exportation** contient trois boutons. **Exporter les réglages** enregistre vos réglages de ce navigateur dans un fichier `.json`. **Importer des réglages…** relit un tel fichier, par exemple pour configurer un second ordinateur de la même façon. **Réinitialiser les réglages…** remet tout comme à la première ouverture de Gramps Connect.

Le fichier contient le mode clair ou sombre, la langue, les notifications, les largeurs de colonnes et les tailles des panneaux, la position de la carte et des fenêtres flottantes, vos sites de Recherche externe, les choix d'export des diagrammes, l'ordre de la barre latérale, les vues où apparaît chaque Gramplet, votre individu par défaut, votre famille par défaut et un éventuel brouillon d'article non publié. Il ne contient ni votre connexion, ni votre historique de visites, ni les préférences de l'arbre des autres onglets, qui sont gardées sur le serveur.

L'import s'ajoute à ce que vous avez : un réglage absent du fichier reste tel quel. L'import et la réinitialisation demandent tous deux confirmation avant de changer quoi que ce soit, puis rechargent la page pour que chaque réglage prenne effet ; vous restez connecté.

## Préférences de l'arbre <a id="tree-preferences"></a>

L'onglet des Préférences qui porte le nom de votre arbre fixe la façon dont ses dates, noms, lieux et citations sont écrits, pour tous ceux qui l'utilisent dans Gramps Connect, ainsi que les ID que reçoivent les nouveaux enregistrements. Tout le monde peut voir ces réglages, mais seul le propriétaire de l'arbre (ou un administrateur du site) peut les changer ; pour les autres ils sont en lecture seule, et chaque onglet le dit.

### Un onglet par partie <a id="one-tab-per-part"></a>

Du côté gauche de l'onglet de l'arbre, il y a un onglet pour chaque partie : **Dates**, **Noms**, **Lieux**, **Citations**, **Individus vivants** et **Nouveaux enregistrements**, puis **Importer** pour ceux qui peuvent changer les réglages. L'onglet porte le nom de l'arbre pour qu'on sache clairement lequel on change, et ces réglages restent séparés des vôtres dans **Général**, qui n'a pas de bouton Enregistrer parce que ses choix s'appliquent tout de suite.

Les modifications restent quand vous changez d'onglet, même en passant par **Général**. Un onglet qui a des changements non enregistrés affiche un point (« Citations • »), et l'onglet de l'arbre aussi. La barre d'enregistrement en bas de chaque onglet les liste, et un seul **Enregistrer** les garde tous ensemble. La fenêtre garde la même taille quel que soit l'onglet : un onglet long défile, et la barre d'enregistrement reste visible en dessous.

Fermer les Préférences avec des changements non enregistrés demande d'abord confirmation, en nommant les onglets concernés, pour que vous puissiez revenir les enregistrer. Ces onglets formaient auparavant une seule rangée à côté de **Général**, et Enregistrer apparaissait aussi dans **Général**.

### Dates

Choisissez un format de date. Les dates le suivent dans toute
l'application : tableaux, détails, Graphique temporel, récits, résultats de
recherche, et diagrammes Arbre, Éventail et Famille. Les champs de date des
boîtes de dialogue d'édition affichent et acceptent le même format.

#### Dates « vers » <a id="about-dates"></a>

**Portée des dates « vers »** est le nombre d'années de part et d'autre que couvre une date écrite « vers 1850 » (ou « estimée 1850 ») : 50 par défaut, comme dans la préférence équivalente de Gramps sur ordinateur, donc de 1800 à 1900. La période de la hiérarchie des lieux s'en sert pour décider quels noms de lieux et quels lieux englobants étaient valables (voir [Les lieux tels qu'ils étaient une année donnée](Data-Model-and-Editing.fr#places-as-they-were-in-a-year)). Les imports depuis Gramps sur ordinateur l'apportent aussi.

#### Les dates dans votre propre langue <a id="dates-in-your-own-language"></a>

Les dates sont écrites dans la langue de votre interface, comme Gramps de
bureau les écrit dans cette langue : ses noms de mois, ses mots pour
« vers », « entre … et » et autres, et ses propres dispositions (allemand
« 12. März 1854 », français « 12 mars 1854 », anglais britannique
12/3/1854). Les champs de date acceptent aussi les dates saisies dans
cette langue.

La liste des formats de date est la propre liste Gramps de votre langue,
avec un exemple pour chacun, comme dans les Préférences de Gramps de
bureau. La plupart des formats existent dans toutes les langues (« Jour
Mois Année » et autres), et en choisir un le fixe pour tout le monde,
chacun dans sa propre langue.

Un format propre à votre langue (allemand « Numerisch mit führenden
Nullen », français « JJ/MM/AAAA ») ne s'applique qu'aux personnes qui
utilisent cette langue. Les autres gardent le format partagé, que le
réglage affiche en dessous.

#### Toutes les langues dans lesquelles Gramps écrit les dates <a id="every-language-gramps-writes-dates-in"></a>

Cela couvre les 43 langues dans lesquelles Gramps écrit les dates, y
compris celles dont les noms de mois changent de forme selon les mots qui
les entourent. Le russe écrit « март 1789 » mais « до 4 марта 1789 », et
le tchèque, le finnois, le croate, le slovaque, le slovène et l'ukrainien
fonctionnent de la même façon.

Là où Gramps sur ordinateur écrit une date qu'il ne peut pas relire, ou échoue
dessus, Gramps Connect l'écrit correctement. Seule votre propre langue est
téléchargée, la première fois qu'elle est nécessaire.

#### Calendriers lunaires <a id="lunar-calendars"></a>

Les dates des calendriers lunaires chinois, coréen et vietnamien
(nouveaux dans Gramps 6.2) sont aussi affichées et lues, écrites de façon
traditionnelle en chinois, coréen et vietnamien (« 2024年正月1日 »,
« 2024년 정월 1일 », « Năm 2024 Tháng Giêng Ngày 1 », avec 闰/윤 pour un
mois intercalaire).

Quand le serveur exécute Gramps 6.2 ou ultérieur, l'éditeur complet d'une
date propose ces calendriers, avec un interrupteur « Mois intercalaire » à
côté du mois. Un serveur plus ancien ne peut ni les formater ni les trier,
ils n'y sont donc proposés que pour une date qui en utilise déjà un.

### Noms <a id="names"></a>

Choisissez un format de nom : les formats standard de Gramps plus tous les
formats personnalisés enregistrés dans l'arbre. Le format par défaut est
« Nom, Prénom Suffixe », comme dans Gramps sur ordinateur.

Les noms suivent le format partout où ils sont listés : la colonne Nom de
la liste des individus, le père et la mère d'une famille, les détails, les
sélecteurs, l'Accueil, les résultats de recherche et le sujet de la
Carte/Chronologie. Ils suivent exactement les règles de Gramps sur ordinateur, y
compris la suppression d'une virgule ou de parenthèses à côté d'une partie
manquante.

Certaines choses gardent leur propre disposition :

- Les diagrammes Arbre, Éventail et Famille et le texte des récits gardent leur disposition avec le prénom en premier.
- Les parents, conjoints et participants aux évènements dans les résultats de recherche et dans la carte du journal des modifications de l'Accueil (et sous Afficher) utilisent le format de noms du serveur, car on ne peut pas en demander un autre à sa recherche. Les Signets et les Consultés suivent le vôtre. Les individus eux-mêmes suivent toujours votre format.

### Trier les individus selon le format de nom <a id="sorting-people-by-the-name-format"></a>

La liste des individus se trie aussi selon le format de nom, comme dans Gramps sur ordinateur. Avec « Nom, Prénom Suffixe », elle est triée par nom, puis par prénom. Avec « Prénom » ou « Prénom Nom Suffixe », elle est triée par prénom, puis par nom. Cliquer sur l'en-tête de la colonne Nom inverse ce même ordre. Les listes où l'on choisit quelqu'un, dans les boîtes de dialogue d'édition, suivent le même ordre.

Le tri suit les parties du nom dans l'ordre où le format les écrit. Le nom et le prénom le décident. Les autres parties (suffixe, titre, surnom) ne comptent que quand un format personnalisé commence par l'une d'elles ; un format qui commence par le surnom, par exemple, trie par surnom. Trier par ces autres parties est plus lent dans un grand arbre.

Changer le format dans les Préférences trie à nouveau la liste aussitôt, sauf si vous avez cliqué sur une autre colonne pour trier.

### Le format d'affichage propre à un nom <a id="a-names-own-display-format"></a>

Un nom isolé peut s'écarter du format de l'arbre. Dans l'éditeur du nom d'un individu, ouvrez **Affichage et groupe de noms** et choisissez **Afficher comme**. Choisissez par exemple « Prénom Nom Suffixe » pour quelqu'un dont le nom se lit mal avec le nom de famille en premier. « Par défaut » désigne le format de l'arbre, et la liste propose aussi les formats personnalisés de l'arbre. La section s'ouvre d'elle-même quand le nom a déjà son propre format ou un groupe de noms.

Comme dans Gramps sur ordinateur, ce nom s'affiche alors dans son propre format partout où s'appliquerait celui de l'arbre : listes, choix, détails, Accueil et sujet du Plan ou du Graphique temporel. Un format qui n'existe plus, ou un format personnalisé désactivé dans Gramps sur ordinateur, laisse place à celui de l'arbre.

Les noms que le serveur met en forme ignorent le format propre à un nom : les parents et conjoints d'un individu dans les panneaux de détail, ainsi que les résultats de recherche et les entrées du journal des modifications mentionnés ci-dessus.

L'éditeur de nom n'a pas de **Trier comme** : ici, tout le monde trie selon le format de l'arbre. Un « Trier comme » défini dans Gramps sur ordinateur est conservé tel quel à l'enregistrement.

### Groupes de noms de famille <a id="surname-groups"></a>

Les variantes d'un même nom de famille peuvent être regroupées, comme dans Gramps sur ordinateur : Smyth et Smythe sous Smith, par exemple. Chercher « Smith » dans la liste des individus trouve alors aussi les Smyth et les Smythe. Chercher « Smyth » ne trouve toujours que les Smyth.

Pour grouper un nom, ouvrez son éditeur, dépliez **Affichage et groupe de noms** et saisissez le groupe dans **Grouper comme**. Les éditeurs (et rôles supérieurs) ont aussi une option qui groupe tous les Smyth de l'arbre sous Smith en une fois. Un nom déjà groupé le dit sous le champ, avec un bouton pour cesser de le grouper.

Grouper tout le monde, ou cesser de le faire, se produit quand vous enregistrez l'individu. D'ici là, l'éditeur de nom montre ce qui va changer, avec un bouton **Annuler**, et abandonner la modification l'écarte. (Gramps sur ordinateur l'applique dès que l'éditeur de nom se ferme.) Une fois enregistré, ce n'est pas dans l'historique des modifications, donc on ne peut pas l'annuler de là.

Les détails d'un individu affichent **Groupé sous** quand son nom a un groupe autre que son propre nom de famille.

Les groupes que quelqu'un d'autre crée pendant que l'application est ouverte vous parviennent quand vous revenez à l'onglet ou ouvrez un éditeur de nom. Ceux qui sont définis sur un seul nom se tiennent à jour tout seuls.

Les listes où l'on choisit quelqu'un, dans les boîtes de dialogue d'édition (pour un conjoint, par exemple), suivent les groupes comme la liste des individus. Une recherche saisie avant que l'application ait fini de charger les groupes se met à jour d'elle-même à leur arrivée.

### Les parties du nom dans les détails d'un individu <a id="name-parts-in-a-persons-details"></a>

Les détails d'un individu listent les parties de son nom que le format laisse de côté : **Titre**, **Suffixe**, **Prénom usuel**, **Surnom** et **Surnom de la famille**. Avec le format par défaut (« Nom, Prénom Suffixe »), un surnom ou un prénom usuel apparaît ici au lieu de disparaître.

Une partie que le format montre déjà n'est pas répétée. Par exemple, un suffixe n'apparaît ici que si le nom est affiché dans un format qui n'en a pas, comme « Prénom ».

Le type du nom apparaît aussi quand ce n'est pas un nom de naissance (par exemple un nom marital), et la date du nom quand il en a une.

### Lieux <a id="places"></a>

Les formats de lieu de Gramps sont là aussi :

- titres de lieu automatiques activés ou non,
- le format à utiliser,
- une liste de formats que vous pouvez compléter. Chacun choisit les
  niveaux de la hiérarchie des lieux à afficher, une langue, la façon dont
  un numéro de maison se joint à sa rue, et s'il faut inverser l'ordre,
  avec un exemple de chacun sur un lieu de votre arbre.

Les titres de lieu suivent le format dans le tableau des Évènements, les
détails, le Plan, le Graphique temporel, les récits et les résultats de
recherche. Le tableau des Lieux est l'exception : il montre le titre
enregistré de chaque lieu, le texte sur lequel porte sa zone de recherche
(voir
[Des titres de lieu où l'on peut chercher](Data-Model-and-Editing.fr#place-titles-you-can-search)).
Le lieu d'un évènement est nommé comme il s'appelait à la date de
l'évènement, d'après les noms de lieu datés et les lieux englobants de
Gramps.

Le tableau des Lieux trie par le nom propre de chaque lieu, puis par son
titre enregistré, pour s'aligner sur les titres automatiques qui
commencent par le nom du lieu, comme le fait le format standard
« Complet ».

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
...). **Utiliser les identifiants par défaut de Gramps** remplit les neuf.

Gramps Connect donne à un nouvel enregistrement le numéro qui suit le plus
élevé déjà utilisé. Contrairement à Gramps sur ordinateur, il ne revient pas en
arrière pour combler les trous. Si quelqu'un d'autre prend le même ID au
même moment, il réessaie simplement. Un type laissé vide reçoit des ID
Gramps standard (I0001, F0001, ...) du serveur.

Ces formats s'appliquent aux enregistrements créés dans Gramps Connect,
pas aux fichiers importés. Les imports gardent les ID du fichier (le
@I12@ d'un GEDCOM devient I0012), et seul un ID déjà pris est renuméroté.

### Âge limite des vivants <a id="living-age-limit"></a>

Sous **Individus vivants**, l'**Âge limite des vivants** (110 par défaut, comme dans Gramps) est la durée après sa naissance pendant laquelle quelqu'un sans décès enregistré compte encore comme vivant. Les anniversaires de la page Accueil l'utilisent pour **Vivants seulement**. C'est le même réglage que l'âge maximum probable de vie de Gramps sur ordinateur, et il s'importe depuis celui-ci (voir plus bas).

### Modèles de citation <a id="citation-templates"></a>

L'onglet **Citations** contient, dans l'ordre :

- **Modèle d'affichage par défaut** : comment les citations sont écrites en haut de chaque citation et de chaque source, sauf si l'une d'elles en demande un autre : **Ancien** (celui de Gramps, le choix par défaut), **Amélioré**, un de ceux de l'arbre, ou un de ceux que fournit Gramps Connect (Find a Grave, FamilySearch, et des modèles généraux pour les documents en ligne, les archives, les livres, les journaux et les pierres tombales). Une description du modèle choisi, et quelques citations de l'arbre écrites avec lui, figurent sous le choix.
- **Éléments de citation** : les noms avec lesquels on écrit les modèles, et selon lesquels les citations collées sont découpées.
- **Modèles** : chaque modèle avec ses deux lignes, celui par défaut marqué **Par défaut**, et **Nouveau modèle**.
- **Reconnaissance des citations collées** : à quel point une correspondance doit être sûre pour qu'une citation collée soit découpée sans demander.

Le fonctionnement des modèles, des éléments et du collage est décrit dans la page [Citations](Citations.fr).

### Importer les réglages depuis Gramps sur ordinateur <a id="importing-settings-from-gramps-desktop"></a>

L'onglet **Importer** des réglages de l'arbre, avec **Importer depuis Gramps sur ordinateur…**, copie les mêmes réglages, formats d'ID, âge limite des vivants, portée des dates « vers » et mise en forme des citations compris, depuis Gramps sur votre ordinateur :

1. Choisissez son `gramps.ini` (Linux et macOS :
   `~/.config/gramps/gramps60/` ; Windows : `%APPDATA%\gramps\gramps60\`).
2. Si vous avez créé vos propres formats de lieu, ajoutez
   `place_formats.xml` depuis le répertoire parent.
3. Choisissez la langue dans laquelle fonctionne votre Gramps sur ordinateur,
   car Gramps numérote ses formats de date différemment selon la langue.

Un aperçu liste chaque réglage trouvé, ce qu'il deviendrait et ce qu'il est actuellement. Les réglages que vous n'avez jamais modifiés sur ordinateur sont marqués « Par défaut de Gramps » et laissés décochés. Rien n'est enregistré avant que vous appuyiez sur Enregistrer : après l'import, les onglets qu'il a changés sont marqués d'un point et le premier s'ouvre, pour que vous puissiez les vérifier avant de les enregistrer.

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

Créez-en une avec un nom comme « Gramps sur mon portable », copiez-la une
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
accès complet, n'expire jamais et ne peut pas être supprimée ensuite ; sur ces
serveurs, même changer votre mot de passe n'y met pas fin.

## Sauvegardes <a id="backups"></a>

### Faire une sauvegarde <a id="make-backup"></a>

**Arbres familiaux → Faire une sauvegarde…** enregistre tout l'arbre dans un fichier Gramps XML (`.gramps`), enregistrements privés et personnes vivantes compris, quels que soient les derniers réglages de la boîte de dialogue Exporter. C'est le fichier que lit **Restaurer depuis une sauvegarde**, et Gramps sur ordinateur peut l'importer aussi. Comme pour tout export, le fichier terminé apparaît dans Sortie, d'où vous pouvez le télécharger.

### Ce qu'un fichier de sauvegarde laisse de côté <a id="what-a-backup-file-leaves-out"></a>

Un fichier `.gramps` contient les enregistrements de l'arbre, mais pas tout ce qui les entoure. La boîte de dialogue de sauvegarde liste ce qui manque, avec un bouton de téléchargement pour chaque partie qui peut l'être :

- **Fichiers médias** : les photos et les documents, mais aussi le contenu des filtres enregistrés, des règles personnalisées, des Gramplets et des surcouches de carte, qui sont gardés comme fichiers médias. **Télécharger les médias** les enregistre tous dans un seul `.zip`.
- **Réglages de ce navigateur** : la disposition, les largeurs de colonnes, les positions des fenêtres, les sites de recherche et les brouillons. **Exporter les réglages** enregistre le même fichier que Préférences → Général → Importation et exportation (voir [Exporter, importer et réinitialiser vos réglages](#exporting-importing-and-resetting-your-settings)).
- **Les Préférences de l'arbre** (formats de date et de lieu, modèles de citation) et les **comptes utilisateurs** sont gardés sur le serveur et ne figurent dans aucun téléchargement.

### Restaurer depuis une sauvegarde <a id="restore-from-backup"></a>

**Arbres familiaux → Restaurer depuis une sauvegarde…** ramène tout l'arbre au contenu d'un fichier de sauvegarde `.gramps` : les enregistrements absents du fichier sont supprimés, et les autres écrasés. Un aperçu montre ce qui serait ajouté, écrasé et supprimé avant tout changement, et l'opération est irréversible. Les fichiers médias reviennent séparément, avec **Arbres familiaux → Importer → Médias…** et le `.zip` de Télécharger les médias.

### Sauvegarder Gramps Connect Desktop <a id="backing-up-gramps-connect-desktop"></a>

Dans Gramps Connect Desktop, tout ce que l'application garde sur votre ordinateur est dans le répertoire `~/.gramps-connect-desktop` : les arbres, les médias, les comptes utilisateurs et les Préférences de chaque arbre. Copier ce répertoire pendant que l'application est fermée est la sauvegarde la plus complète, et le remettre en place restaure tout.

Les réglages de votre navigateur ne sont pas forcément dans ce répertoire (sous Linux, l'application s'ouvre dans votre navigateur habituel, qui les garde dans son propre profil), donc utilisez aussi **Exporter les réglages**. Ensemble, le répertoire et le fichier de réglages couvrent ce que les utilisateurs de Gramps sur ordinateur sauvegardent avec leur base de données, `custom_filters.xml` et les fichiers `.ini`.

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
les en-têtes d'export GEDCOM. Tout le monde dans l'arbre peut les voir ; le
bouton Modifier n'apparaît que pour le propriétaire de l'arbre.

### Information système pour les rapports de bogue <a id="system-information-for-bug-reports"></a>

**Aide → Information système** affiche les versions de tout ce qui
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

### Le blog et les visites guidées de Gramps Connect <a id="the-gramps-connect-blog-and-tours"></a>

**Aide → Blog et visites guidées de Gramps Connect** ouvre le [blog de Gramps Connect](https://dsblank.github.io/gramps-connect/blog/) (en anglais) dans un nouvel onglet. On y publie les annonces de versions et des articles sur les nouveautés. C'est le blog du projet, pas le Blog de votre arbre dans le menu Afficher.

Le lien **Tours** du blog mène aux [visites guidées](https://dsblank.github.io/gramps-connect/tour/) : des présentations commentées qui se déroulent toutes seules, comme un aperçu de ce que sait faire Gramps Connect et une visite de vos dix premières minutes avec l'application de bureau. Chaque visite a un lien **All tours** pour revenir à la liste.

Quand un nouvel article sort, un petit point apparaît sur le menu **Aide**, et **Blog et visites guidées de Gramps Connect** indique combien d'articles vous n'avez pas vus. Ouvrir le blog de là efface ce compteur. Gramps Connect cherche de nouveaux articles une fois par jour. La première fois, il se contente de noter ceux qui existent déjà, pour ne pas vous signaler les anciens. Ce que vous avez vu est mémorisé dans ce navigateur.

Pour l'arrêter, désactivez **Rechercher des nouvelles de Gramps Connect** dans **Préférences → Général → Notifications** (voir [Nouvelles de Gramps Connect](#gramps-connect-news)).

### Ce wiki, dans l'application <a id="this-wiki-inside-the-app"></a>

**Aide → Documentation** ouvre les pages de ce wiki dans l'application,
avec une navigation latérale, des liens entre les pages et les images, au
lieu de passer à un onglet du navigateur. Un lien « Ouvrir sur GitHub »
mène toujours à la vraie page du wiki pour qui veut la modifier ou la
commenter. Le lien « Lire l'aperçu » d'Aide → À propos ouvre ce wiki
directement dans un nouvel onglet.

### Soutenir Gramps Connect <a id="supporting-gramps-connect"></a>

**Aide → À propos** se termine par un lien vers les façons de soutenir le développement de Gramps Connect. Il ouvre [Comment soutenir Gramps Connect ?](FAQ.fr#how-can-i-support-gramps-connect) dans un nouvel onglet, où figurent les possibilités actuelles, pour qu'elles puissent changer sans nouvelle version de l'application.

### Rechercher dans le wiki <a id="searching-the-wiki"></a>

Le champ de recherche en haut de la barre latérale de Documentation
cherche dans toutes les pages de ce wiki, dans la langue dans laquelle vous
le lisez. Les résultats indiquent la page et la section, avec les mots
trouvés surlignés ; cliquez sur l'un d'eux pour aller directement à cette
section, où les mots trouvés restent surlignés jusqu'à ce que vous suiviez
un lien ou reveniez en arrière. La recherche ignore la casse et les accents, si bien que
« eventail » trouve « éventail », et les expressions en chinois, japonais
et coréen sont recherchées telles qu'elles sont écrites. Appuyez sur Échap
pour le vider.

### Pages traduites <a id="translated-pages"></a>

Si une page a une traduction dans la langue actuelle de l'application,
Documentation l'affiche à la place, et revient à l'anglais pour toute page
pas encore traduite. Les traductions sont des pages sœurs ordinaires du
wiki, par exemple `Home.de.md`. La barre latérale est traduite de la même
façon.

Le wiki a des traductions en allemand, français, espagnol, néerlandais et
chinois simplifié ; d'autres langues sont prévues.
