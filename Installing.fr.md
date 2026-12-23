<!-- translated-from-sha: 56a05604b579 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Installing) · [Deutsch](Installing.de) · [Español](Installing.es) · [Nederlands](Installing.nl) · [简体中文](Installing.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Installation (gramps-connect-desktop)

**gramps-connect-desktop** est la version autonome de Gramps Connect :
une application téléchargeable qui regroupe le frontend
[`app/`](Architecture.fr) et le backend de `gramps-web-api` avec SQLite, et
s'exécute entièrement sur votre propre machine. C'est le moyen le plus
simple d'essayer Gramps Connect dès aujourd'hui, et une véritable
alternative à Gramps sur ordinateur pour le travail quotidien sur votre propre
arbre : pas un aperçu limité d'autre chose.

Elle est conçue pour un seul utilisateur : par défaut, elle n'écoute que sur `127.0.0.1`, donc rien n'est accessible via un réseau (voir [Configuration](#choosing-the-port-or-reaching-it-from-another-computer) pour changer cela). Au premier démarrage, elle vous demande de créer votre propre compte (voir [Votre compte](#your-account)). Pour connecter toute une famille à un même arbre partagé, ou pour voir les fonctionnalités de collaboration en direct à l'œuvre, voyez plutôt [Déploiement](Deploying.fr) : la version autonome n'a personne d'autre dont regarder apparaître les modifications.

Si quelqu'un d'autre héberge l'arbre de votre famille, vous n'avez rien à installer ; vous pouvez quand même [installer le site comme application](#installing-a-family-tree-site-as-an-app) depuis votre navigateur.

Tous les téléchargements actuels se trouvent sur la **[dernière version](https://github.com/dsblank/gramps-connect/releases/latest)**. Tous démarrent avec un arbre vide appelé « Family Tree » (voir [Pour commencer](#getting-started) plus bas pour les façons de le remplir).

Le premier lancement crée un petit répertoire de données dans votre
dossier personnel (`.gramps-connect-desktop`) contenant cet arbre ; les
lancements suivants le réutilisent. Supprimer ce dossier pour repartir
d'une page blanche. Ce sont des builds non signés, x86_64 uniquement,
d'où les avertissements du système décrits ci-dessous : pas un signe
que quelque chose ne va pas.

## Windows

1. Téléchargez `gramps-connect-desktop-windows.zip` depuis la
   [dernière version](https://github.com/dsblank/gramps-connect/releases/latest)
   et décompressez-le (clic droit → Extraire tout).
2. Ouvrez le répertoire extrait et double-cliquez sur
   `gramps-connect-desktop.exe`.
3. Windows affichera probablement un avertissement **SmartScreen**
   (« Windows a protégé votre ordinateur ») car ce n'est pas un
   exécutable signé. Cliquez sur **Informations complémentaires**, puis sur
   **Exécuter quand même**.
4. Une fenêtre s'ouvre automatiquement avec l'application. La première
   fois, créez votre compte ; ensuite, connectez-vous avec.

## macOS (Apple Silicon)

Pour les Mac M1/M2/M3/M4.

1. Téléchargez `gramps-connect-desktop-macos-arm64.zip` depuis la
   [dernière version](https://github.com/dsblank/gramps-connect/releases/latest)
   et décompressez-le (double-clic, ou clic droit → Ouvrir, selon les
   réglages du Mac) pour obtenir `gramps-connect-desktop.app`.
2. Double-cliquez sur `gramps-connect-desktop.app`. Cette version est
   signée avec un Developer ID et notariée par Apple, elle devrait donc
   s'ouvrir normalement sans aucun avertissement Gatekeeper. Si vous en
   voyez un quand même, voyez Dépannage plus bas.
3. Une fenêtre s'ouvre automatiquement avec l'application. La première
   fois, créez votre compte ; ensuite, connectez-vous avec.

## macOS (Intel)

Pour les Mac Intel plus anciens (avant Apple Silicon). Mêmes étapes que
pour Apple Silicon ci-dessus, mais télécharger plutôt
`gramps-connect-desktop-macos-intel.zip`.

## Linux (.deb — Debian, Ubuntu et dérivés) <a id="linux-deb--debian-ubuntu-and-derivatives"></a>

Il faut une version de Linux d'environ 2019 ou plus récente : Ubuntu 20.04, Debian 10, Linux Mint 20 ou au-delà (plus précisément, glibc 2.28 ou plus, ce que vous pouvez vérifier avec `ldd --version`). Les versions plus anciennes comme Ubuntu 18.04 ne peuvent pas la faire tourner. apt refusera de l'y installer (voir Dépannage).

1. Téléchargez le fichier `.deb`
   (`gramps-connect-desktop_*_amd64.deb`) depuis la
   [dernière version](https://github.com/dsblank/gramps-connect/releases/latest).
2. Installez-le : `sudo apt install ./gramps-connect-desktop_*_amd64.deb`
   (l'installation se fait depuis un fichier local et non un dépôt, donc
   apt avertira probablement que le paquet n'est pas signé ; c'est
   attendu, voir Dépannage).
3. Lancez `gramps-connect-desktop` depuis un terminal, ou cherchez
   « Gramps Connect Desktop » dans le menu des applications.
4. L'application s'ouvre dans un onglet de votre **navigateur web par
   défaut**. Sous Linux, c'est toujours le cas : il n'y a pas de fenêtre
   séparée, car celle que Linux pouvait offrir a pris du retard sur les
   navigateurs actuels et cassait des parties de l'application. La première
   fois, créez votre compte ; ensuite, connectez-vous avec.
5. Pour désinstaller : `sudo apt remove gramps-connect-desktop`.

## Linux (.rpm — Fedora, RHEL, AlmaLinux et dérivés) <a id="linux-rpm--fedora-rhel-almalinux-and-derivatives"></a>

Il faut Fedora 29, RHEL/AlmaLinux/Rocky 8 ou plus récent (glibc 2.28 ou plus ; vérifiez avec `ldd --version`).

1. Téléchargez le fichier `.rpm`
   (`gramps-connect-desktop-*.x86_64.rpm`) depuis la
   [dernière version](https://github.com/dsblank/gramps-connect/releases/latest).
2. Installez-le : `sudo dnf install ./gramps-connect-desktop-*.x86_64.rpm`
   (sur un système sans `dnf`, `sudo rpm -i gramps-connect-desktop-*.x86_64.rpm`
   fonctionne aussi, simplement sans résolution automatique des
   dépendances). Comme pour le `.deb` ci-dessus, l'installation depuis un
   fichier local fait que dnf/rpm avertira probablement que le paquet n'est
   pas signé ; c'est attendu.
3. Lancez `gramps-connect-desktop` depuis un terminal, ou cherchez
   « Gramps Connect Desktop » dans le menu des applications.
4. L'application s'ouvre dans un onglet de votre **navigateur web par
   défaut**, comme pour le `.deb` ci-dessus. La première fois, créez votre
   compte.
5. Pour désinstaller : `sudo dnf remove gramps-connect-desktop`.

## Installer le site d'un arbre familial comme application <a id="installing-a-family-tree-site-as-an-app"></a>

Vous n'avez besoin d'aucun téléchargement pour utiliser un arbre hébergé par quelqu'un d'autre : c'est un site web. Mais dans Chrome ou Edge, vous pouvez l'installer comme application sur votre ordinateur ou votre téléphone, avec sa propre icône et sa propre fenêtre, pour qu'il ressemble à un programme plutôt qu'à un onglet de plus.

### Dans Chrome ou Edge <a id="in-chrome-or-edge"></a>

Ouvrez le site et cherchez à l'extrémité droite de la barre d'adresse l'icône d'installation (un petit écran avec une flèche vers le bas). Cliquez dessus, vérifiez le nom et l'adresse dans le cadre qui apparaît, et choisissez **Installer**. Si l'icône n'est pas encore là, cliquez d'abord dans le site pendant une demi-minute, ou utilisez le menu du navigateur : **Caster, enregistrer et partager → Installer la page en tant qu'application** dans Chrome, **Applications → Installer ce site en tant qu'application** dans Edge.

L'application s'ouvre sur la première page du site, connectée comme vous l'étiez dans le navigateur. Pour la retirer, ouvrez le menu de sa fenêtre et choisissez **Désinstaller**.

### Sur iPhone, iPad et dans Safari sur Mac <a id="on-iphone-ipad-and-mac-safari"></a>

Utilisez le bouton Partager et choisissez **Sur l'écran d'accueil** (iPhone et iPad) ou **Ajouter au Dock** (Mac).

### Quand l'installation n'est pas proposée <a id="when-theres-no-install-option"></a>

Le site doit être atteint par `https://` (ou être sur votre propre ordinateur, à `localhost`). Un arbre servi en simple `http://` sur un réseau domestique peut quand même s'utiliser dans un onglet, mais les navigateurs ne proposeront pas de l'installer. Firefox sur un ordinateur n'installe pas les sites comme applications.

## Votre compte <a id="your-account"></a>

Il n'y a pas d'identifiant intégré. Au premier démarrage, l'application vous demande de choisir un nom d'utilisateur et un mot de passe, et si vous le voulez votre nom. Elle ne demande pas d'adresse e-mail : rien sur votre propre ordinateur n'envoie de courrier. Ce compte est l'administrateur du site pour l'arbre de l'application, et vous êtes connecté aussitôt. Ensuite, l'application affiche le formulaire de connexion habituel.

## Pour commencer <a id="getting-started"></a>

Tant qu'un arbre n'a personne, la page Accueil commence par une carte **Pour commencer** qui propose les façons de débuter :

- **Utiliser mon arbre familial de Gramps…** ouvre tel quel un arbre que
  vous tenez déjà dans Gramps sur cet ordinateur (voir
  [Utiliser un arbre familial de Gramps sur ordinateur](#using-a-family-tree-from-desktop-gramps)).
- **Importer un fichier…** apporte un fichier GEDCOM d'un autre programme ou
  site web, ou une sauvegarde de Gramps (`.gramps`), comme **Arbres familiaux →
  Importer… → Arbre familial…**.
- **Ajouter la première personne…** part de zéro, et ouvre cette personne
  une fois enregistrée. Elle devient aussi l'individu par défaut, celui où
  mènent la carte Individu par défaut et le bouton maison de la liste des
  individus, sauf si vous en avez déjà choisi un.

D'ici là, c'est la seule chose sur la page Accueil, puisque les autres cartes seraient toutes vides. Chaque choix n'apparaît que pour quelqu'un qui en a le droit (qui n'en a aucun voit les cartes habituelles), et la carte disparaît dès que l'arbre a une personne. Elle apparaît aussi pour les arbres vides d'un serveur hébergé, sans le choix Gramps, qui n'est que pour l'application de bureau.

La [visite Pour commencer](https://dsblank.github.io/gramps-connect/tour/?tour=getting-started) montre les deux chemins, un arbre venu de Gramps et un nouveau parti de rien, avec les textes lus à voix haute.

Si vous avez lancé l'application avec `--host` pour que d'autres ordinateurs puissent l'atteindre, créez votre compte avant que quelqu'un d'autre ne l'ouvre : tant qu'aucun compte n'existe, c'est la première personne à ouvrir l'application qui le crée.

Les versions antérieures à celle-ci créaient un compte fixe `admin` avec le mot de passe `admin`. Les installations qui l'ont déjà le gardent ; tant qu'il a encore ce mot de passe, le terminal le signale au démarrage de l'application. Changez-le depuis votre menu utilisateur → **Profil**, surtout si d'autres ordinateurs peuvent atteindre l'application.

## Plus d'un arbre <a id="more-than-one-tree"></a>

L'application de bureau peut contenir plusieurs arbres familiaux, pas seulement celui avec lequel elle démarre. Votre compte est l'administrateur du site, donc **Arbres familiaux → Gérer les arbres familiaux…** peut créer d'autres arbres, les renommer, et les activer ou les désactiver. Chaque arbre garde ses photos et autres médias dans son propre répertoire (`media/<ID de l'arbre>/` dans `.gramps-connect-desktop`), donc les arbres ne voient jamais les fichiers des autres.

### Mise à jour depuis une version antérieure <a id="upgrading-from-an-earlier-version"></a>

Les versions antérieures fonctionnaient avec exactement un arbre, configuré autrement. La première fois qu'une version plus récente démarre, elle convertit automatiquement votre répertoire de données, sans rien à faire de votre part. Le compte `admin` de ces versions devient administrateur du site pour votre arbre existant, les autres comptes que vous avez ajoutés restent sur cet arbre avec les mêmes rôles, et vos fichiers médias passent dans le répertoire propre à l'arbre. Le terminal affiche une ligne disant ce qui a été converti. Cela ne se fait qu'une fois. En cas d'interruption, la conversion se termine au prochain démarrage de l'application.

### Utiliser un arbre familial de Gramps sur ordinateur <a id="using-a-family-tree-from-desktop-gramps"></a>

Si vous tenez déjà votre arbre familial dans Gramps 6.0, Gramps Connect Desktop peut l'utiliser tel quel : la même base de données et le même répertoire de médias, sans rien exporter, importer ni copier. Ce que vous changez dans l'un des deux programmes se retrouve aussi dans l'autre.

Connectez-vous comme administrateur du site et cliquez sur **Utiliser mon arbre familial de Gramps…** dans la carte [Pour commencer](#getting-started) de la page Accueil, ou ouvrez **Arbres familiaux → Gérer les arbres familiaux…** et cliquez sur **Depuis Gramps…**. La liste montre les arbres que Gramps garde à son emplacement habituel. Pour un arbre gardé ailleurs, cliquez sur **Choisir…** à côté de **Répertoire de l'arbre familial** et prenez le répertoire où Gramps le garde (celui qui contient `sqlite.db`), ou saisissez son chemin. Le répertoire de médias est au départ le « chemin relatif de base pour les media » de l'arbre dans Gramps, et son propre bouton **Choisir…** le change. **Choisir…** ouvre la boîte de dialogue de votre ordinateur, donc il n'apparaît que sur l'ordinateur où tourne Gramps Connect Desktop. Sous Linux, il lui faut `zenity` ou `kdialog`, que la plupart des bureaux ont déjà ; sans eux, saisissez le chemin. Avant de faire quoi que ce soit, la boîte de dialogue dit combien des fichiers médias de l'arbre peuvent être affichés. Si le répertoire de médias est introuvable, ou si l'arbre n'en a pas, vous pouvez quand même utiliser l'arbre ; ses photos et documents apparaissent simplement comme manquants. Cliquez sur **Utiliser cet arbre** et Gramps Connect y passe. Dans **Gérer les arbres familiaux**, une mention **Gramps** marque les arbres utilisés ainsi, et la colonne Individus montre combien chacun en compte.

Si vous avez défini un individu par défaut dans Gramps (**Édition → Définir l'individu par défaut**), c'est aussi votre [individu par défaut](Search-and-Filters.fr#the-home-person) ici, jusqu'à ce que vous en choisissiez un autre.

**Utiliser cet arbre** construit aussi l'index de recherche de l'arbre, dont la recherche et le bouton **Ajouter…** du tableau des preuves ont besoin pour trouver quoi que ce soit. Sur un grand arbre, cela prend une minute ou deux. Cela fonctionne même quand Gramps a l'arbre ouvert. Un arbre que vous avez commencé à utiliser dans une version antérieure n'a pas encore d'index : la recherche et **Ajouter…** le disent, avec un bouton **Construire l'index de recherche**.

Un seul programme à la fois peut modifier l'arbre. Tant que Gramps a
l'arbre ouvert, il le verrouille, et Gramps Connect affiche **Lecture
seule : verrouillé par Gramps** en haut ; rien ne peut y être modifié.
Fermez l'arbre dans Gramps (ou quittez Gramps) pour pouvoir de nouveau
faire des modifications dans Gramps Connect.

Il arrive qu'un verrou reste en place : quand Gramps, ou un script, s'est arrêté sans fermer l'arbre. Gramps Connect ne peut pas distinguer ce cas d'un arbre que Gramps a réellement ouvert, donc un tel arbre reste **Verrouillé** dans la liste **Depuis Gramps…** et en lecture seule à l'usage. Ouvrir puis fermer l'arbre dans Gramps enlève le verrou. L'administrateur du site peut aussi cliquer sur **Déverrouiller…** (dans la liste, ou sur la mention de lecture seule en haut), qui dit qui a verrouillé l'arbre et quand, et demande d'abord confirmation, comme le « Enlever le verrou » de Gramps. Ne déverrouillez qu'un arbre que Gramps n'utilise pas : sinon, les deux programmes pourraient le modifier en même temps.

Quand vous modifiez l'arbre dans Gramps, Gramps Connect s'en aperçoit dès
que Gramps le ferme, met sa recherche à jour et propose de recharger pour
que vous voyiez les changements. Les modifications faites dans Gramps
n'apparaissent pas dans l'**Historique** de Gramps Connect et ne peuvent
pas y être annulées ; utilisez pour cela le propre Annuler de Gramps.

L'arbre doit être stocké dans SQLite, le format par défaut de Gramps 6,
et avoir été créé par la même version de Gramps que celle qu'utilise
Gramps Connect (6.0). Gramps Connect ne met jamais votre arbre à niveau.
Si Gramps le met à niveau plus tard, par exemple après l'installation
d'un Gramps plus récent, Gramps Connect affiche **Impossible d'ouvrir cet
arbre** et explique pourquoi, et vous pouvez continuer à l'utiliser dans
Gramps.

Les photos et autres fichiers apparaissent quand leur chemin dans Gramps est relatif au répertoire de médias, comme `photos\grandma.jpg`. Les fichiers enregistrés avec un chemin complet (`D:\media\grandma.jpg`), et ceux qui sont hors du répertoire de médias, apparaissent comme manquants. Gramps Connect ne modifie pas vos chemins. Si vous voulez que ces fichiers apparaissent, **Outils → Utilitaires → Gérer les media → Convertir les chemins absolus en chemins relatifs** de Gramps réécrit les chemins complets situés dans le répertoire de médias ; il ne change que les chemins enregistrés dans l'arbre, et ne déplace aucun fichier.

Gramps Connect ajoute un seul fichier à lui, `undo.db`, dans le répertoire de l'arbre (son Historique), que Gramps ignore. **Ne plus utiliser…**, dans la même boîte de dialogue, retire l'arbre de Gramps Connect et laisse chaque fichier exactement tel qu'il est. Si le répertoire de l'arbre est sur un disque qui n'est pas branché, l'application démarre quand même et l'arbre apparaît comme indisponible jusqu'au retour du disque.

### Ajouter des photos à un arbre de Gramps <a id="adding-photos-to-a-tree-from-gramps"></a>

Une photo ou un document que vous ajoutez dans Gramps Connect est copié dans le répertoire de médias de l'arbre sous son propre nom, et Gramps l'y trouve. Pour choisir où il va, ouvrez d'abord un répertoire dans la liste des médias (voir [Ajouter des fichiers à un répertoire](Stories-and-Photos.fr#adding-files-to-a-folder)) : ajouter `cutting.jpg` pendant que *newspapers / some paper* est ouvert l'enregistre sous `newspapers/some paper/cutting.jpg`, et crée ces répertoires sur votre ordinateur s'ils n'y sont pas encore. Les fichiers ajoutés partout ailleurs, par exemple sur la page d'un individu, vont en haut du répertoire de médias.

Gramps fait un lien vers un fichier là où il se trouve déjà. Gramps Connect ne le peut pas, car un navigateur ne dit jamais d'où vient un fichier sur votre ordinateur. Mais si le fichier est déjà dans le répertoire de médias, ouvrez le même répertoire dans la liste des médias et ajoutez-le de là : Gramps Connect voit que c'est le même fichier et l'utilise, sans en faire de copie. (S'il propose de réduire une grande photo, gardez la taille d'origine, sinon ce n'est plus le même fichier.) Un fichier différent du même nom n'est jamais remplacé ; le nouveau est enregistré sous `cutting (2).jpg`.

Déplacer un fichier vers un autre répertoire dans Gramps Connect, ou renommer un répertoire, ne change que l'endroit où il apparaît dans Gramps Connect. Le fichier sur votre ordinateur reste où il est, donc Gramps le trouve toujours. Pour déplacer le fichier lui-même, déplacez-le sur votre ordinateur, puis changez son chemin dans Gramps.

Ajouter des fichiers ainsi demande des droits d'éditeur ou plus. Pour quelqu'un qui peut seulement ajouter, le fichier va en haut du répertoire de médias sous un nom fait de lettres et de chiffres ; Gramps l'y trouve aussi.

### Garder les médias d'un arbre ailleurs <a id="keeping-a-trees-media-somewhere-else"></a>

Comme avec le « chemin relatif de base pour les media » de Gramps sur ordinateur, chaque arbre peut utiliser son propre répertoire de médias n'importe où sur votre ordinateur, par exemple celui que Gramps utilise déjà pour cet arbre. Remplacez le répertoire de l'arbre dans `.gramps-connect-desktop/media/` par un lien vers le répertoire voulu :

1. Fermez l'application.
2. Dans `.gramps-connect-desktop/media/`, trouvez le répertoire de l'arbre.
   Chaque répertoire y porte l'ID d'un arbre (dans un navigateur, l'ID
   apparaît aussi dans l'adresse après `#/t/`). Déplacez son contenu dans
   votre autre répertoire, puis supprimez le répertoire vide.
3. Créez un lien du même nom. Sous Linux ou macOS :
   `ln -s /chemin/vers/vos/medias ~/.gramps-connect-desktop/media/<ID de l'arbre>`.
   Sous Windows, dans une invite de commandes :
   `mklink /J "%USERPROFILE%\.gramps-connect-desktop\media\<ID de l'arbre>" "D:\Vos\Medias"`.
4. Relancez l'application.

Le lien doit être le répertoire de l'arbre lui-même. Les liens vers d'autres endroits *à l'intérieur* de ce répertoire ne fonctionnent pas : par sécurité, le serveur refuse d'ouvrir les fichiers qui se trouvent en réalité hors du répertoire de l'arbre. Les chemins des médias de l'arbre doivent être relatifs au répertoire lié, comme c'est le cas quand le chemin de base de Gramps pointe vers lui. Si les vôtres sont absolus, changez-les d'abord dans Gramps avec **Outils → Utilitaires → Gérer les media → Convertir les chemins absolus en chemins relatifs**.

Tout ce que vous ajoutez dans Gramps Connect (photos, filtres enregistrés, Gramplets, rapports) est aussi enregistré dans le répertoire lié, sous forme de fichiers aux longs noms de somme de contrôle. Si le répertoire est sur un disque qui n'est pas branché, l'application démarre quand même. Elle affiche un avertissement, et les médias de l'arbre apparaissent comme manquants jusqu'au retour du disque.

## Configuration

gramps-connect-desktop fonctionne sans aucune configuration. Le seul réglage facultatif est l'e-mail sortant : par défaut, tout ce qui enverrait un e-mail (réinitialisation de mot de passe, confirmation d'adresse, notification de nouvel utilisateur, même s'il n'y a personne à notifier dans une version à un seul utilisateur) échoue simplement avec « Connection was refused », puisqu'il n'y a pas de serveur de messagerie sur votre machine à qui parler. Pour vraiment envoyer ces e-mails, définissez ces variables d'environnement avant de lancer l'application :

| Variable | Rôle |
| --- | --- |
| `GRAMPSWEB_EMAIL_HOST` | Nom d'hôte du serveur SMTP |
| `GRAMPSWEB_EMAIL_PORT` | Port du serveur SMTP (par défaut `465`) |
| `GRAMPSWEB_EMAIL_HOST_USER` | Nom d'utilisateur de connexion SMTP |
| `GRAMPSWEB_EMAIL_HOST_PASSWORD` | Mot de passe de connexion SMTP |
| `GRAMPSWEB_DEFAULT_FROM_EMAIL` | Adresse « De » des e-mails envoyés |
| `GRAMPSWEB_EMAIL_USE_SSL` | `true`/`false` — connexion TLS/SSL implicite |
| `GRAMPSWEB_EMAIL_USE_STARTTLS` | `true`/`false` — connexion simple mise à niveau via STARTTLS |
| `GRAMPSWEB_EMAIL_USE_TLS` | `true`/`false` — alias plus ancien ; préférer les deux ci-dessus (par défaut `true`, c.-à-d. TLS implicite) |

Seules les variables que vous définissez prennent effet ; pour tout le reste, gramps-web-api utilise sa propre valeur par défaut. Par exemple, pour envoyer par Gmail avec un [mot de passe d'application](https://support.google.com/accounts/answer/185833) :

```bash
GRAMPSWEB_EMAIL_HOST=smtp.gmail.com \
GRAMPSWEB_EMAIL_PORT=587 \
GRAMPSWEB_EMAIL_HOST_USER=you@gmail.com \
GRAMPSWEB_EMAIL_HOST_PASSWORD=your-app-password \
GRAMPSWEB_EMAIL_USE_STARTTLS=true \
GRAMPSWEB_DEFAULT_FROM_EMAIL=you@gmail.com \
./gramps-connect-desktop
```

Lancée depuis un terminal avec `--browser`, l'application se passe de fenêtre native sous macOS et Windows et s'ouvre toujours dans votre navigateur par défaut, comme elle le fait toujours sous Linux, mais ici par choix. C'est pratique si vous préférez utiliser les outils de développement et extensions de votre navigateur (un gestionnaire de mots de passe comme KeePassXC, par exemple), ou pour écarter la vue web native quand quelque chose paraît anormal :

```bash
./gramps-connect-desktop --browser
```

### Garder les données de l'application ailleurs <a id="keeping-the-apps-data-somewhere-else"></a>

Tout ce que gramps-connect-desktop enregistre se trouve dans `.gramps-connect-desktop`, dans votre répertoire personnel. Pour le garder ailleurs, par exemple pour essayer une nouvelle version sans toucher à vos propres données, définissez `GRAMPS_CONNECT_DESKTOP_DIR` sur un autre répertoire avant de lancer l'application : `GRAMPS_CONNECT_DESKTOP_DIR=~/gc-test gramps-connect-desktop`. Les boîtes de dialogue de choix de répertoire et la recherche des arbres de Gramps utilisent toujours votre répertoire personnel.

### Choisir le port, ou y accéder depuis un autre ordinateur <a id="choosing-the-port-or-reaching-it-from-another-computer"></a>

Par défaut, l'application écoute sur `127.0.0.1:5050`, donc seul l'ordinateur sur lequel elle tourne peut l'ouvrir. `--port` choisit un autre port, par exemple quand quelque chose d'autre utilise déjà le 5050 :

```bash
./gramps-connect-desktop --port 8080
```

`--host 0.0.0.0` accepte aussi les connexions d'autres machines de votre réseau, par exemple pour la faire tourner sur votre PC principal et l'utiliser depuis un portable dans une autre pièce. Le terminal affiche alors l'adresse à ouvrir sur l'autre machine, comme `http://192.168.1.20:5050`. Votre pare-feu devra peut-être autoriser ce port. Il n'y a rien à installer sur l'autre machine : un navigateur web suffit, donc une tablette ou un téléphone convient aussi.

L'autre machine peut utiliser cette adresse IP ou le nom propre de cet ordinateur (comme `http://mypc.local:5050`). Tout autre nom est refusé, pour qu'une page web ne puisse pas amener un navigateur à atteindre Gramps Connect sous un nom à elle. Si votre routeur donne un autre nom à cet ordinateur, ajoutez-le avec `--allow-host`, par exemple `./gramps-connect-desktop --host 0.0.0.0 --allow-host genealogy.home`.

Créez votre compte avant de faire cela : tant qu'aucun compte n'existe, c'est la première personne à ouvrir l'application qui le crée. Si vous avez encore le compte `admin` des versions antérieures avec son mot de passe `admin`, changez d'abord ce mot de passe (menu utilisateur → **Profil**). Ne le faites que sur un réseau de confiance. La connexion est en HTTP non chiffré, et un portable sur un Wi-Fi public n'est pas un endroit sûr pour cela. Pour partager un arbre correctement, voir [Déploiement](Deploying.fr).

## Dépannage <a id="troubleshooting"></a>

- **Windows SmartScreen (« Windows a protégé votre ordinateur »)** :
  attendu, puisque cette version n'est pas signée. Cliquez sur
  **Informations complémentaires** → **Exécuter quand même**.
- **macOS Gatekeeper (« ne peut pas être ouvert car Apple ne peut pas
  vérifier l'absence de logiciel malveillant »)** : cette version est signée
  avec un Developer ID et notariée par Apple, donc cela ne devrait pas
  arriver. Si c'est le cas, essayez d'abord de retirer l'indicateur de
  quarantaine de toute la `.app` d'un coup :
  `xattr -cr gramps-connect-desktop.app` (à exécuter dans le Terminal, dans
  le répertoire où vous l'avez décompressée). Merci de le signaler aussi :
  cela veut probablement dire que le ticket de notarisation n'a pas survécu
  au téléchargement ou à la décompression, ou que la version n'a pas été
  notariée correctement.
- **apt/dnf avertit que le `.deb`/`.rpm` n'est pas signé, ou saute une
  vérification OpenPGP** : attendu. Ces paquets sont construits par la CI de
  ce dépôt, et non publiés dans le dépôt signé d'une distribution, donc les
  installer depuis un fichier local a toujours cette apparence ; cela ne veut
  pas dire que quelque chose ne va pas.
- **apt/dnf dit que le paquet demande un `libc6` ou un `glibc` plus récent,
  ou l'application s'arrête au lancement avec ``GLIBC_2.28' not found``** :
  votre version de Linux est plus ancienne que ce que l'application prend en
  charge (glibc 2.28, d'environ 2019 : Ubuntu 20.04, Debian 10, Fedora 29,
  RHEL 8). Le remède est de passer à une version plus récente de votre
  distribution. D'ici là, Gramps Connect peut quand même tourner sur un
  serveur ou dans Docker (voir [Déploiement](Deploying.fr)) et s'utiliser depuis
  un navigateur sur cet ordinateur. Les paquets de la version 1.17.0 et des
  précédentes s'installent quand même et n'échouent qu'au démarrage.
- **`dnf: command not found` / `rpm: command not found`** : votre
  distribution est basée sur Debian/Ubuntu (ou ne fournit pas `rpm`), donc le
  paquet `.rpm` est le mauvais téléchargement. Prenez plutôt le fichier
  `.deb` et installez-le avec
  `sudo apt install ./gramps-connect-desktop_*_amd64.deb` (voir la section
  `.deb` ci-dessus).
- **Aucune fenêtre ni onglet de navigateur n'apparaît, sur aucune
  plateforme** : l'application essaie toujours d'en ouvrir un
  automatiquement une fois son serveur prêt ; si cela échoue, ouvrez
  vous-même `http://127.0.0.1:5050` (ou le port passé avec `--port`). Si rien
  n'écoute là non plus, quelque chose a planté avant d'en arriver là :
  cherchez une erreur dans la sortie du terminal (Windows : lancez
  `gramps-connect-desktop.exe` depuis une fenêtre `cmd` ou PowerShell plutôt
  que par un double-clic, pour pouvoir la voir), et envisagez d'ouvrir un
  ticket avec cette sortie.
- **L'application ne démarre pas / port déjà utilisé** : l'application le dit
  et s'arrête (une boîte de message sous Windows et macOS). Une seule
  instance peut tourner par port (`5050` sauf si vous avez passé `--port`).
  Fermez toute autre copie en cours, ou ce qui utilise ce port, et réessayez,
  ou démarrez celle-ci sur un autre port avec `--port`.
- **Un onglet de navigateur s'ouvre au lieu d'une fenêtre native** : sous
  Linux, l'application s'ouvre toujours ainsi. Sous Windows et macOS, elle
  essaie d'abord sa propre fenêtre et passe au navigateur si elle ne peut pas
  l'ouvrir : WebView2 sous Windows (présent par défaut dans Windows 10/11) ou
  WKWebView sous macOS (toujours présent) n'a pas pu être atteint. Sous
  Windows, une boîte de message dit alors pourquoi (voir
  [plus bas](#when-windows-cant-open-the-apps-own-window)). L'application
  fonctionne pleinement dans l'onglet du navigateur dans tous les cas ; cela
  ne change que sa présentation, pas ce qu'elle sait faire.
- **Repartir d'un arbre vide** : supprimez le répertoire
  `.gramps-connect-desktop` dans votre répertoire personnel, puis relancez.
- **Vous cherchez un vrai déploiement pour plusieurs utilisateurs plutôt que
  cette version locale à un seul utilisateur ?** Voir
  [Déploiement](Deploying.fr).

### Revenir à une version plus ancienne <a id="going-back-to-an-older-version"></a>

Une version plus récente met parfois à jour `users.sqlite`, le fichier du répertoire `.gramps-connect-desktop` qui contient votre compte et votre mot de passe. Elle copie d'abord ce fichier sous `users.sqlite.bak-<date et heure>`. Vos arbres familiaux n'en sont pas modifiés.

Une version plus ancienne ne peut pas lire le fichier mis à jour. Si vous revenez à l'une d'elles, elle s'arrête au démarrage avec un message qui le dit (une boîte de message sous Windows et macOS) au lieu de s'ouvrir. Elle ne change rien. Pour y remédier, réinstallez la version plus récente ou, pour garder l'ancienne, remplacez `users.sqlite` par la copie `users.sqlite.bak-…` la plus récente et redémarrez. Le message nomme cette copie et le répertoire où elle se trouve. Les changements de compte ou de mot de passe faits depuis la copie sont perdus.

### Quand Windows ne peut pas ouvrir la fenêtre de l'application <a id="when-windows-cant-open-the-apps-own-window"></a>

Sous Windows, la fenêtre de l'application a besoin de Microsoft .NET Framework 4.7.2 ou plus récent et du Microsoft Edge WebView2 Runtime, que la plupart des ordinateurs sous Windows 10 et 11 ont déjà. S'il en manque un, l'application s'ouvre dans votre navigateur web et une boîte de message dit lequel, en proposant d'ouvrir la page de téléchargement de Microsoft. Installez-le et redémarrez l'application pour qu'elle ait sa propre fenêtre. La boîte de message apparaît une fois pour chaque problème, pas à chaque démarrage.

La fenêtre ne peut pas non plus s'ouvrir quand l'application est lancée depuis un lecteur réseau. La boîte de message vous demande alors de copier le répertoire `gramps-connect-desktop` sur cet ordinateur, par exemple dans Documents, et de la lancer de là.

Les fichiers décompressés avec **Extraire tout** sont marqués comme téléchargés d'Internet, ce qui empêchait autrefois la fenêtre de s'ouvrir. L'application efface maintenant cette marque de ses propres fichiers quand elle démarre, donc il n'y a rien à faire.

### Le fichier journal <a id="the-log-file"></a>

Tout ce que l'application affiche pendant qu'elle tourne est aussi enregistré dans `gramps-connect-desktop.log`, dans le répertoire `.gramps-connect-desktop` de votre répertoire personnel (sous Windows, `C:\Users\<votre nom>\.gramps-connect-desktop`). Le journal de la fois précédente est gardé à côté sous `gramps-connect-desktop.previous.log`. Si quelque chose ne va pas, y compris si la fenêtre de l'application ne s'ouvre pas, joignez ce fichier à votre signalement : il contient le détail de ce qui s'est passé.

Voir aussi la [FAQ](FAQ.fr) pour les questions sur la sécurité des données et la comparaison de gramps-connect-desktop avec Gramps sur ordinateur et le déploiement sur serveur.
