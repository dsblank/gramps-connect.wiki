<!-- translated-from-sha: 3a0e7ec83033 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Installing) · [Deutsch](Installing.de) · [Español](Installing.es) · [Nederlands](Installing.nl) · [简体中文](Installing.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Installation (gramps-connect-desktop)

**gramps-connect-desktop** est la version autonome de Gramps Connect :
une application téléchargeable qui regroupe le frontend
[`app/`](Architecture.fr) et le backend de `gramps-web-api` avec SQLite, et
s'exécute entièrement sur votre propre machine. C'est le moyen le plus
simple d'essayer Gramps Connect dès aujourd'hui, et une véritable
alternative à Gramps Desktop pour le travail quotidien sur votre propre
arbre — pas un aperçu limité d'autre chose.

Elle est conçue pour un seul utilisateur : par défaut, elle n'écoute que
sur `127.0.0.1`, donc rien n'est accessible via un réseau (voir
[Configuration](#choosing-the-port-or-reaching-it-from-another-computer) pour changer cela). Au premier démarrage, elle vous demande de créer votre
propre compte (voir [Votre compte](#your-account)). Pour
connecter toute une famille à un même arbre partagé, ou pour voir les
fonctionnalités de collaboration en direct en action, voir plutôt
[Déploiement](Deploying.fr) — la version autonome n'a personne d'autre
dont regarder apparaître les modifications.

Chaque téléchargement actuel se trouve sur la
**[dernière version](https://github.com/dsblank/gramps-connect/releases/latest)**.
Tous démarrent avec un arbre vide — importer votre propre fichier
Gramps XML (`.gramps`) ou GEDCOM (`.ged`) via l'écran Arbres
généalogiques → Importer… de l'application une fois qu'elle tourne.

Le premier lancement crée un petit répertoire de données dans votre
dossier personnel (`.gramps-connect-desktop`) contenant cet arbre ; les
lancements suivants le réutilisent. Supprimer ce dossier pour repartir
d'une page blanche. Ce sont des builds non signés, x86_64 uniquement,
d'où les avertissements du système décrits ci-dessous — pas un signe
que quelque chose ne va pas.

## Windows

1. Télécharger `gramps-connect-desktop-windows.zip` depuis la
   [dernière version](https://github.com/dsblank/gramps-connect/releases/latest)
   et le décompresser (clic droit → Extraire tout).
2. Ouvrir le dossier extrait et double-cliquer sur
   `gramps-connect-desktop.exe`.
3. Windows affichera probablement un avertissement **SmartScreen**
   (« Windows a protégé votre ordinateur ») car ce n'est pas un
   exécutable signé. Cliquer sur **Informations complémentaires**, puis
   **Exécuter quand même**.
4. Une fenêtre s'ouvre automatiquement, l'application tourne. La première
   fois, créer votre compte ; ensuite, vous connecter avec.

## macOS (Apple Silicon)

Pour les Mac M1/M2/M3/M4.

1. Télécharger `gramps-connect-desktop-macos-arm64.zip` depuis la
   [dernière version](https://github.com/dsblank/gramps-connect/releases/latest)
   et le décompresser (double-clic, ou clic droit → Ouvrir, selon les
   réglages du Mac) pour obtenir `gramps-connect-desktop.app`.
2. Double-cliquer sur `gramps-connect-desktop.app`. Ce build est signé
   avec un Developer ID et notarié par Apple, il devrait donc s'ouvrir
   normalement sans aucun avertissement Gatekeeper. Si un avertissement
   apparaît quand même, voir le Dépannage ci-dessous.
3. Une fenêtre s'ouvre automatiquement, l'application tourne. La première
   fois, créer votre compte ; ensuite, vous connecter avec.

## macOS (Intel)

Pour les Mac Intel plus anciens (avant Apple Silicon). Mêmes étapes que
pour Apple Silicon ci-dessus, mais télécharger plutôt
`gramps-connect-desktop-macos-intel.zip`.

## Linux (.deb — Debian, Ubuntu et dérivés) <a id="linux-deb--debian-ubuntu-and-derivatives"></a>

1. Télécharger le fichier `.deb`
   (`gramps-connect-desktop_*_amd64.deb`) depuis la
   [dernière version](https://github.com/dsblank/gramps-connect/releases/latest).
2. L'installer : `sudo apt install ./gramps-connect-desktop_*_amd64.deb`
   (installation depuis un fichier local plutôt qu'un dépôt, apt
   avertira donc probablement que le paquet n'est pas signé — attendu,
   voir Dépannage).
3. Lancer `gramps-connect-desktop` depuis un terminal, ou chercher
   « Gramps Connect Desktop » dans le menu des applications.
4. Cela s'ouvre dans sa propre **fenêtre native**, en utilisant GTK3 +
   WebKit2 déjà présents sur le système (courant sur les bureaux Linux —
   beaucoup d'applications en dépendent déjà ; aucun des deux n'est
   fourni avec ce paquet). Si le système ne les a pas, cela s'ouvre
   plutôt dans un **onglet de navigateur** (voir Dépannage). La première
   fois, créer votre compte ; ensuite, vous connecter avec.
5. Pour désinstaller : `sudo apt remove gramps-connect-desktop`.

## Linux (.rpm — Fedora, RHEL, AlmaLinux et dérivés) <a id="linux-rpm--fedora-rhel-almalinux-and-derivatives"></a>

1. Télécharger le fichier `.rpm`
   (`gramps-connect-desktop-*.x86_64.rpm`) depuis la
   [dernière version](https://github.com/dsblank/gramps-connect/releases/latest).
2. L'installer : `sudo dnf install ./gramps-connect-desktop-*.x86_64.rpm`
   (sur un système sans `dnf`, `sudo rpm -i
   gramps-connect-desktop-*.x86_64.rpm` fonctionne aussi, simplement
   sans résolution automatique des dépendances). Comme pour le `.deb`
   ci-dessus, installer depuis un fichier local signifie que dnf/rpm
   avertira probablement que le paquet n'est pas signé — attendu.
3. Lancer `gramps-connect-desktop` depuis un terminal, ou chercher
   « Gramps Connect Desktop » dans le menu des applications.
4. Cela s'ouvre dans sa propre **fenêtre native** (ou bascule vers un
   onglet de navigateur) — comme pour le `.deb` ci-dessus. La première fois,
   créer votre compte ; ensuite, vous connecter avec.
5. Pour désinstaller : `sudo dnf remove gramps-connect-desktop`.

## Votre compte <a id="your-account"></a>

Il n'y a pas d'identifiant intégré. Au premier démarrage, l'application
vous invite à **créer le compte administrateur** : choisissez un nom
d'utilisateur et un mot de passe, et indiquez votre nom et votre e-mail
(l'e-mail sert à réinitialiser un mot de passe oublié). Ce compte est
l'administrateur du site pour l'arbre de l'application, et vous êtes
connecté aussitôt. Ensuite, l'application affiche le formulaire de
connexion habituel.

Si vous avez lancé l'application avec `--host` pour que d'autres
ordinateurs puissent l'atteindre, créez votre compte avant que quelqu'un
d'autre ne l'ouvre : tant qu'aucun compte n'existe, c'est la première
personne à ouvrir l'application qui le crée.

Les versions antérieures créaient un compte fixe `admin` avec le mot de
passe `admin`. Les installations qui l'ont déjà le gardent ; tant qu'il a
encore ce mot de passe, le terminal le signale au démarrage. Changez-le
depuis le menu utilisateur → **Profil**, surtout si d'autres ordinateurs
peuvent atteindre l'application.

## Plus d'un arbre <a id="more-than-one-tree"></a>

L'application de bureau peut contenir plusieurs arbres généalogiques, pas
seulement celui avec lequel elle démarre. Votre compte est
l'administrateur du site, donc **Arbres
généalogiques → Gérer les arbres généalogiques…** permet de créer
d'autres arbres, de les renommer et de les activer ou les désactiver.
Chaque arbre garde ses photos et autres médias dans son propre dossier
(`media/<ID de l'arbre>/` dans `.gramps-connect-desktop`), donc les
arbres ne voient jamais les fichiers des autres.

### Mise à jour depuis une version antérieure <a id="upgrading-from-an-earlier-version"></a>

Les versions antérieures fonctionnaient avec exactement un arbre,
configuré différemment. La première fois qu'une version plus récente
démarre, elle convertit automatiquement votre dossier de données, sans
rien à faire de votre part. L'identifiant `admin` de ces versions devient administrateur
du site de votre arbre existant, les autres comptes que vous avez ajoutés
restent sur cet arbre avec les mêmes rôles, et vos fichiers médias sont
déplacés dans le dossier propre à l'arbre. Le terminal affiche une ligne
indiquant ce qui a été converti. Cela ne se fait qu'une fois. Si c'est
interrompu, cela se termine au prochain démarrage de l'application.

### Utiliser un arbre familial de Gramps bureau <a id="using-a-family-tree-from-desktop-gramps"></a>

Si vous tenez déjà votre arbre familial dans Gramps 6.0, Gramps Connect
Desktop peut l'utiliser tel quel : la même base de données et le même
dossier de médias, sans rien exporter, importer ni copier. Ce que vous
changez dans l'un des deux programmes se retrouve aussi dans l'autre.

Connectez-vous en tant qu'administrateur du site, ouvrez **Arbres familiaux → Gestion des
arbres familiaux…** et cliquez sur **Depuis Gramps…**. La liste montre
les arbres que Gramps garde à son emplacement habituel. Pour un arbre
gardé ailleurs, cliquez sur **Choisir…** à côté de **Répertoire de
l'arbre familial** et choisissez le dossier où Gramps le garde (celui qui contient
`sqlite.db`), ou tapez son chemin. Le dossier de médias est d'abord le
propre « chemin de base pour les chemins relatifs des médias » de l'arbre
dans Gramps, et son propre bouton **Choisir…** le change. **Choisir…**
ouvre la boîte de dialogue de dossiers de votre ordinateur ; il n'apparaît
donc que sur l'ordinateur où tourne Gramps Connect Desktop. Sous Linux, il
lui faut `zenity` ou `kdialog`, que la plupart des bureaux ont déjà ; sans
eux, tapez le chemin. Avant de faire quoi que ce soit, la boîte de
dialogue indique combien des fichiers médias de l'arbre peuvent être
affichés. Si le dossier de médias est introuvable, ou si l'arbre n'en a
pas, vous pouvez quand même utiliser l'arbre ; ses photos et documents
apparaissent simplement comme manquants. Cliquez sur **Utiliser cet
arbre**, puis sélectionnez-le comme n'importe quel autre arbre. Dans la
liste, une étiquette **Gramps** marque les arbres utilisés de cette façon.

Un seul programme à la fois peut modifier l'arbre. Tant que Gramps a
l'arbre ouvert, il le verrouille, et Gramps Connect affiche **Lecture
seule : verrouillé par Gramps** en haut ; rien ne peut y être modifié.
Fermez l'arbre dans Gramps (ou quittez Gramps) pour pouvoir de nouveau
faire des modifications dans Gramps Connect.

Il arrive qu'un verrou reste en place : quand Gramps, ou un script, s'est
arrêté sans fermer l'arbre. Gramps Connect ne peut pas faire la
différence avec un arbre que Gramps a réellement ouvert ; un tel arbre
reste donc **Verrouillé** dans la liste **Depuis Gramps…** et en lecture
seule à l'usage. Ouvrir puis fermer l'arbre dans Gramps enlève le verrou.
L'administrateur du site peut aussi cliquer sur **Déverrouiller…** (dans
la liste, ou sur l'étiquette de lecture seule en haut), qui indique qui a
verrouillé l'arbre et quand, et demande d'abord confirmation, comme le
« Enlever le verrou » de Gramps. Ne déverrouillez qu'un arbre que Gramps
n'utilise pas : sinon, les deux programmes pourraient le modifier en même
temps.

Quand vous modifiez l'arbre dans Gramps, Gramps Connect s'en aperçoit dès
que Gramps le ferme, met sa recherche à jour et propose de recharger pour
que vous voyiez les changements. Les modifications faites dans Gramps
n'apparaissent pas dans l'**Historique** de Gramps Connect et ne peuvent
pas y être annulées ; utilisez pour cela le propre Annuler de Gramps.

L'arbre doit être stocké dans SQLite, le format par défaut de Gramps 6,
et avoir été créé par la même version de Gramps que celle qu'utilise
Gramps Connect (6.0). Gramps Connect ne met jamais votre arbre à niveau.
Si Gramps le met à niveau plus tard, par exemple après l'installation
d'un Gramps plus récent, Gramps Connect affiche **Impossible d'ouvrir cet
arbre** et explique pourquoi, et vous pouvez continuer à l'utiliser dans
Gramps.

Les photos et autres fichiers apparaissent quand leur chemin dans Gramps
est relatif au dossier de médias, comme `photos\grandma.jpg`. Les fichiers
enregistrés avec un chemin complet (`D:\media\grandma.jpg`), et les
fichiers hors du dossier de médias, apparaissent comme manquants. Gramps
Connect ne modifie pas vos chemins. Si vous voulez que ces fichiers
apparaissent, **Outils → Utilitaires → Gérer les media → Convertir les
chemins absolus en chemins relatifs** de Gramps réécrit les chemins
complets situés dans le dossier de médias ; il ne change que les chemins
enregistrés dans l'arbre et ne déplace aucun fichier.

Gramps Connect ajoute quelques fichiers à lui : `undo.db` dans le dossier
de l'arbre (son Historique), et les photos que vous ajoutez dans Gramps
Connect, dans le dossier de médias. Gramps ignore les deux. **Ne plus
utiliser…**, dans la même boîte de dialogue, retire l'arbre de Gramps
Connect et laisse chaque fichier exactement tel qu'il est. Si le dossier
de l'arbre se trouve sur un disque qui n'est pas branché, l'application
démarre quand même et l'arbre apparaît comme indisponible jusqu'au retour
du disque.

### Garder les médias d'un arbre ailleurs <a id="keeping-a-trees-media-somewhere-else"></a>

Comme le « chemin relatif de base pour les media » de
Gramps de bureau, chaque arbre peut utiliser son propre dossier de médias
n'importe où sur votre ordinateur, par exemple le dossier que Gramps de
bureau utilise déjà pour cet arbre. Remplacez le dossier de l'arbre dans
`.gramps-connect-desktop/media/` par un lien vers le dossier voulu :

1. Fermez l'application.
2. Dans `.gramps-connect-desktop/media/`, trouvez le dossier de l'arbre.
   Chaque dossier y porte l'ID d'un arbre (dans un navigateur, l'ID
   apparaît aussi dans l'adresse après `#/t/`). Déplacez son contenu dans
   votre autre dossier, puis supprimez le dossier vide.
3. Créez un lien du même nom. Sous Linux ou macOS :
   `ln -s /chemin/vers/vos/medias ~/.gramps-connect-desktop/media/<ID de l'arbre>`.
   Sous Windows, dans une invite de commandes :
   `mklink /J "%USERPROFILE%\.gramps-connect-desktop\media\<ID de l'arbre>" "D:\Vos\Medias"`.
4. Relancez l'application.

Le lien doit être le dossier de l'arbre lui-même. Les liens vers d'autres
endroits *à l'intérieur* du dossier de l'arbre ne fonctionnent pas : par
sécurité, le serveur refuse d'ouvrir les fichiers qui se trouvent en
réalité hors du dossier de l'arbre. Les chemins des médias de l'arbre
doivent être relatifs au dossier lié, comme c'est le cas quand le chemin
de base de Gramps de bureau pointe vers lui. Si vos chemins sont
absolus, changez-les d'abord dans Gramps de bureau avec **Outils →
Utilitaires → Gérer les media → Convertir les chemins absolus en
chemins relatifs**.

Tout ce que vous ajoutez dans Gramps Connect (photos, filtres
enregistrés, gramplets, rapports) est aussi enregistré dans le dossier
lié, sous forme de fichiers aux longs noms de somme de contrôle. Si le
dossier est sur un disque qui n'est pas branché, l'application démarre
quand même. Elle affiche un avertissement, et les médias de l'arbre
apparaissent comme manquants jusqu'au retour du disque.

## Configuration

gramps-connect-desktop fonctionne sans aucune configuration. Le seul
réglage optionnel est l'e-mail sortant : par défaut, tout ce qui
enverrait un e-mail (réinitialisation de mot de passe, confirmation
d'e-mail, notification de nouvel utilisateur — bien qu'il n'y ait
personne à notifier sur un build mono-utilisateur) échoue simplement
avec « Connection was refused », puisqu'il n'y a pas de serveur de
messagerie sur votre machine à qui parler. Pour réellement envoyer ces
e-mails, définir ces variables d'environnement avant de lancer
l'application :

| Variable | Rôle |
| --- | --- |
| `GRAMPSWEB_EMAIL_HOST` | Nom d'hôte du serveur SMTP |
| `GRAMPSWEB_EMAIL_PORT` | Port du serveur SMTP (par défaut `465`) |
| `GRAMPSWEB_EMAIL_HOST_USER` | Nom d'utilisateur de connexion SMTP |
| `GRAMPSWEB_EMAIL_HOST_PASSWORD` | Mot de passe de connexion SMTP |
| `GRAMPSWEB_DEFAULT_FROM_EMAIL` | Adresse « De » des e-mails envoyés |
| `GRAMPSWEB_EMAIL_USE_SSL` | `true`/`false` — connexion TLS/SSL implicite |
| `GRAMPSWEB_EMAIL_USE_STARTTLS` | `true`/`false` — connexion simple mise à niveau via STARTTLS |
| `GRAMPSWEB_EMAIL_USE_TLS` | `true`/`false` — alias plus ancien ; préférer les deux ci-dessus (par défaut `true`, c.-à-d. TLS implicite) |

Seules les variables définies prennent effet ; tout ce qui n'est pas
défini retombe sur la propre valeur par défaut de gramps-web-api pour
cette option. Par exemple, pour envoyer via Gmail avec un
[mot de passe d'application](https://support.google.com/accounts/answer/185833) :

```bash
GRAMPSWEB_EMAIL_HOST=smtp.gmail.com \
GRAMPSWEB_EMAIL_PORT=587 \
GRAMPSWEB_EMAIL_HOST_USER=you@gmail.com \
GRAMPSWEB_EMAIL_HOST_PASSWORD=your-app-password \
GRAMPSWEB_EMAIL_USE_STARTTLS=true \
GRAMPSWEB_DEFAULT_FROM_EMAIL=you@gmail.com \
./gramps-connect-desktop
```

Lancé depuis un terminal, `--browser` saute la fenêtre native sous
macOS/Windows et ouvre toujours le navigateur par défaut à la place —
le même repli que Linux utilise toujours (voir
[Architecture](Architecture.fr#repo-layout)), simplement choisi
délibérément plutôt qu'automatique. Pratique pour utiliser les propres
outils de développement/extensions de son navigateur, ou pour écarter
la webview native quand quelque chose semble anormal :

```bash
./gramps-connect-desktop --browser
```

### Garder les données de l'application ailleurs <a id="keeping-the-apps-data-somewhere-else"></a>

Tout ce que gramps-connect-desktop enregistre se trouve dans
`.gramps-connect-desktop`, dans votre dossier personnel. Pour le garder
ailleurs, par exemple pour essayer une nouvelle version sans toucher à vos
propres données, définissez `GRAMPS_CONNECT_DESKTOP_DIR` sur un autre
dossier avant de lancer l'application :
`GRAMPS_CONNECT_DESKTOP_DIR=~/gc-test gramps-connect-desktop`. Les boîtes
de dialogue de dossiers et la recherche des arbres de Gramps bureau
utilisent toujours votre dossier personnel.

### Choisir le port, ou y accéder depuis un autre ordinateur <a id="choosing-the-port-or-reaching-it-from-another-computer"></a>

Par défaut, l'application écoute sur `127.0.0.1:5050`, donc seul
l'ordinateur sur lequel elle tourne peut l'ouvrir. `--port` choisit un
autre port, par exemple quand quelque chose d'autre utilise déjà le 5050 :

```bash
./gramps-connect-desktop --port 8080
```

`--host 0.0.0.0` accepte aussi les connexions d'autres machines de votre
réseau, par exemple pour la faire tourner sur votre PC principal et
l'utiliser depuis un portable dans une autre pièce. Le terminal affiche
alors l'adresse à ouvrir sur l'autre machine, comme
`http://192.168.1.20:5050`. Votre pare-feu devra peut-être autoriser ce
port. Il n'y a rien à installer sur l'autre appareil : un navigateur web
suffit, donc une tablette ou un téléphone convient aussi.

Créez votre compte avant de faire cela : tant qu'aucun compte n'existe,
c'est la première personne à ouvrir l'application qui le crée. Si vous
avez encore le compte `admin` des versions précédentes avec le mot de
passe `admin`, changez d'abord ce mot de passe (menu utilisateur →
**Profil**).
Ne le faites que sur un réseau de confiance. La connexion est en HTTP
non chiffré, et un portable sur un Wi-Fi public n'est pas un endroit sûr
pour cela. Pour partager un arbre correctement, voir
[Déploiement](Deploying.fr).

## Dépannage <a id="troubleshooting"></a>

- **Windows SmartScreen (« Windows a protégé votre ordinateur »)** —
  attendu, puisque ce build n'est pas signé. Cliquer sur
  **Informations complémentaires** → **Exécuter quand même**.
- **macOS Gatekeeper (« ne peut pas être ouvert car Apple ne peut pas
  vérifier l'absence de logiciel malveillant »)** — ce build est signé
  avec un Developer ID et notarié par Apple, cela ne devrait donc pas
  arriver. Si c'est le cas, essayer d'abord de retirer l'indicateur de
  quarantaine de toute la `.app` d'un coup :
  `xattr -cr gramps-connect-desktop.app` (à exécuter depuis le
  Terminal, dans le dossier où elle a été décompressée). Merci de le
  signaler également — cela veut probablement dire que le ticket de
  notarisation n'a pas survécu au téléchargement/décompression comme
  prévu, ou que le build n'a pas été notarié correctement.
- **apt/dnf avertit que le `.deb`/`.rpm` n'est pas signé, ou saute une
  vérification OpenPGP** — attendu. Ces paquets sont construits par la
  propre CI de ce dépôt, non publiés sur un dépôt de distribution
  signé, les installer depuis un fichier local a donc toujours cette
  apparence ; cela ne veut pas dire que quelque chose ne va pas.
- **`dnf: command not found` / `rpm: command not found`** — votre
  distribution est basée sur Debian/Ubuntu (ou ne fournit pas `rpm`
  autrement), le paquet `.rpm` est donc le mauvais téléchargement.
  Prendre plutôt le fichier `.deb` et l'installer avec
  `sudo apt install ./gramps-connect-desktop_*_amd64.deb` (voir la
  section `.deb` ci-dessus).
- **Aucune fenêtre ni onglet de navigateur n'apparaît, sur aucune
  plateforme** — l'application essaie toujours d'en ouvrir un
  automatiquement une fois son serveur prêt ; si cela échoue d'une
  façon ou d'une autre, ouvrir soi-même `http://127.0.0.1:5050` (ou le port passé avec
  `--port`). Si
  rien n'écoute là non plus, quelque chose a planté avant d'atteindre
  ce point — vérifier la sortie du terminal (Windows : lancer
  `gramps-connect-desktop.exe` depuis une fenêtre `cmd`/PowerShell
  plutôt que par double-clic, pour pouvoir la voir) pour une erreur, et
  envisager d'ouvrir un ticket avec cette sortie.
- **L'application ne démarre pas / port déjà utilisé** — une seule
  instance peut tourner par port (`5050` sauf si `--port` a été passé).
  Fermer toute autre copie en cours d'exécution, ou tout ce qui utilise
  ce port, et réessayer, ou démarrer celle-ci sur un autre port avec
  `--port`.
- **Un onglet de navigateur s'ouvre à la place d'une fenêtre native** —
  l'application essaie toujours d'abord une fenêtre native et bascule
  automatiquement si ce n'est pas possible : WebView2 sous Windows
  (présent par défaut sous Windows 10/11) ou WKWebView sous macOS
  (toujours présent) n'a pas pu être atteint, ou sous Linux, GTK3 +
  WebKit2 ne sont pas installés au niveau du système (installer
  `python3-gi`, `gir1.2-gtk-3.0` et `gir1.2-webkit2-4.1`, ou les
  équivalents de votre distribution, et relancer pour obtenir une
  fenêtre native à la place). L'application fonctionne pleinement dans
  l'onglet de navigateur dans les deux cas — cela n'affecte que la
  présentation, pas ce qu'elle peut faire.
- **Repartir d'un arbre vide** — supprimer le dossier
  `.gramps-connect-desktop` dans votre répertoire personnel, puis
  relancer.
- **Vous cherchez un vrai déploiement multi-utilisateur plutôt que ce
  build local mono-utilisateur ?** Voir [Déploiement](Deploying.fr).

Voir aussi [FAQ](FAQ.fr) pour des questions sur la sécurité des données et
la comparaison entre gramps-connect-desktop, Gramps Desktop et le
déploiement serveur.
