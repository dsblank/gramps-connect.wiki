<!-- translated-from-sha: 347f38c6235e -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](FAQ) · [Deutsch](FAQ.de) · [Español](FAQ.es) · [Nederlands](FAQ.nl) · [简体中文](FAQ.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# FAQ

## En quoi gramps-connect-desktop diffère-t-il du déploiement basé sur serveur ? <a id="how-does-gramps-connect-desktop-differ-from-the-server-based-deployment"></a>

gramps-connect-desktop est la version autonome (voir
[Installation](Installing.fr)). Un seul fichier regroupe le frontend de
[`app/`](Architecture.fr) et le backend de `gramps-web-api` avec SQLite,
s'exécute entièrement sur votre propre machine, et n'écoute que sur
`127.0.0.1` par défaut : rien n'est accessible via un réseau, sauf si
vous le lancez avec `--host` (voir
[Installation](Installing.fr#choosing-the-port-or-reaching-it-from-another-computer)), et au premier
démarrage vous créez vous-même son compte administrateur. C'est fait
pour essayer Gramps Connect sur votre propre machine, pas pour partager
un arbre avec quelqu'un d'autre.

[`deploy/`](Deploying.fr) est la véritable forme multi-utilisateur : un
`app/` conteneurisé + backend `gramps-web-api` adossé à un véritable
Postgres, devant lequel se trouve Caddy pour le TLS, destiné à être
réellement hébergé quelque part : de vrais secrets, un vrai
domaine/certificat, et plusieurs utilisateurs ayant chacun leur propre
identifiant. C'est aussi le seul moyen de voir la collaboration en
direct en action : la version autonome est conçue pour un seul
utilisateur, il n'y a donc personne d'autre dont regarder apparaître
les modifications.

## Comment gramps-connect-desktop se compare-t-il à Gramps sur ordinateur ? <a id="how-does-gramps-connect-desktop-compare-to-gramps-desktop"></a>

Plus proche que ne le suggère peut-être « déploiement basé sur
serveur » ci-dessus : les deux sont des applications mono-utilisateur,
strictement locales, construites sur la même base de données Gramps
sous-jacente. Aujourd'hui, Desktop est loin devant en fonctionnalités :
des décennies d'outils natifs, de gramplets, et de rapports que la
couche REST de `gramps-web-api` ne couvre pas (encore), ce n'est donc
pas un remplacement direct. Mais une interface plus rapide, basée sur
le navigateur, sur les mêmes données, est un vrai candidat pour
finalement rivaliser avec Desktop pour un usage quotidien.

## Mes données ou tout ce que je fais dans gramps-connect-desktop sont-elles envoyées quelque part ? <a id="will-my-data-or-anything-i-do-in-gramps-connect-desktop-get-sent-anywhere"></a>

Non. Par défaut, il n'écoute que sur `127.0.0.1`, la télémétrie est désactivée, et
tout ce qu'il stocke réside dans `~/.gramps-connect-desktop` sur votre
propre machine. La seule exception, à activation volontaire, est
l'e-mail sortant (réinitialisation de mot de passe, etc.), voir
[Installation#configuration](Installing.fr#configuration), qui est
désactivé sauf à le configurer délibérément.

## Puis-je importer mon véritable arbre familial dans gramps-connect-desktop ? <a id="can-i-import-my-real-family-tree-into-gramps-connect-desktop"></a>

S'il est dans Gramps 6.0, vous n'avez pas besoin de l'importer : Gramps
Connect Desktop peut utiliser les propres fichiers de l'arbre tels quels,
si bien que Gramps et Gramps Connect le partagent. Voir
[Utiliser un arbre familial de Gramps bureau](Installing.fr#using-a-family-tree-from-desktop-gramps).

Sinon, Arbres familiaux → Importer… accepte un fichier Gramps XML
(`.gramps`) ou GEDCOM (`.ged`), comme le vrai déploiement. Son étape
d'aperçu liste ce que contient le fichier et, si l'importateur a eu du
mal avec une partie (le plus souvent des lignes GEDCOM qu'il ne comprend
pas), affiche ce rapport, avec les numéros de ligne concernés du
fichier et un bouton Copier, avant que vous ne vous engagiez à
importer. Si l'import réel signale lui aussi des problèmes, la boîte de
dialogue les affiche avant de recharger au lieu de recharger
directement. (Le rapport nécessite un serveur gramps-web-api v3.23.0 ou
ultérieur ; les serveurs plus anciens l'omettent simplement.) Sur un serveur doté
d'une file de tâches, Gramps Web API 3.24 ou ultérieur termine l'import
avant de mettre à jour l'index de recherche ; après le rechargement, un
avis indique donc que l'index est encore en cours de mise à jour : la
recherche peut manquer les nouveaux enregistrements jusqu'à ce qu'il
annonce avoir fini. Un seul import, une seule restauration ou une seule
Vérification et réparation peut tourner à la fois sur un arbre : en lancer
un autre pendant qu'un premier tourne vous indique ce qui tourne déjà et
qui l'a lancé, pour que vous puissiez réessayer une fois qu'il est fini.
Simplement
ne pas le traiter comme votre seule copie : garder une sauvegarde dans
tous les cas, comme il se doit pour tout outil encore en développement
actif.

## Mettre à jour gramps-connect-desktop efface-t-il mes données ? <a id="does-upgrading-gramps-connect-desktop-wipe-my-data"></a>

Non : `~/.gramps-connect-desktop` est séparé du binaire de l'application, donc installer une version plus récente réutilise ce qui est déjà là. Supprimez vous-même ce répertoire si vous voulez repartir de zéro. Revenir ensuite à une version *plus ancienne* peut demander une étape de plus ; voir [Revenir à une version plus ancienne](Installing.fr#going-back-to-an-older-version).

## Que dois-je sauvegarder avec gramps-connect-desktop ? <a id="what-should-i-back-up-with-gramps-connect-desktop"></a>

Deux choses, un peu comme les utilisateurs de Gramps bureau sauvegardent
leur base de données plus `custom_filters.xml` et les fichiers `.ini` :

1. **Le répertoire `~/.gramps-connect-desktop`**, copié pendant que l'application est fermée. Il contient vos arbres, vos médias, les comptes utilisateurs et les préférences propres à chaque arbre (formats de date et de lieu, modèles de citation). Vos filtres enregistrés et règles personnalisées sont stockés avec les médias, ils s'y trouvent donc aussi.
2. **Vos réglages**, depuis Préférences → Général → Importation et exportation → **Exporter les réglages**. Le jeu de couleurs, la langue, la disposition des colonnes, la position des fenêtres, les sites de recherche et d'autres réglages sont gardés par votre navigateur, qui sous Linux ne fait pas partie de ce répertoire ; la copie du répertoire seule peut donc les manquer. **Importer des réglages…**, au même endroit, les remet en place.

Par ailleurs, **Arbres familiaux → Faire une sauvegarde…** crée un
fichier `.gramps` de l'arbre pour **Restaurer depuis une sauvegarde** ou
pour Gramps bureau. Voir [Sauvegardes](Administration-and-Settings.fr#backups)
pour ce que couvre chacune.

## gramps-web (l'autre frontend web de Gramps) peut-il tourner contre le même backend ? <a id="can-gramps-web-the-other-gramps-web-frontend-run-against-the-same-backend"></a>

Oui, pour le déploiement serveur. Le backend dans
[Déploiement](Deploying.fr) est une instance `gramps-web-api` ordinaire et
non modifiée, `gramps-project/gramps-web` peut donc aussi y pointer : mêmes données, mêmes arbres/utilisateurs, juste une interface
différente sur un port différent. Voir
[Déploiement#running-gramps-web-alongside-gramps-connect](Deploying.fr#running-gramps-web-alongside-gramps-connect)
pour savoir comment configurer cela.

## Quels formats de fichiers généalogiques Gramps Connect prend-il en charge ? <a id="what-genealogy-file-formats-does-gramps-connect-support"></a>

Gramps XML (`.gramps`) et GEDCOM (`.ged`) : les mêmes formats
qu'utilisent Gramps sur ordinateur et gramps-web, un arbre peut donc circuler
librement entre les trois.

## Puis-je avoir Gramps Connect ouvert dans plus d'un onglet de navigateur à la fois ? <a id="can-i-have-gramps-connect-open-in-more-than-one-browser-tab-at-once"></a>

Oui : chaque onglet est un client indépendant du même backend
`gramps-web-api` (voir [Architecture](Architecture.fr)) ; les onglets ne
se parlent jamais entre eux et ne stockent pas non plus eux-mêmes vos
données d'arbre. Travailler sur des personnes, lieux, ou évènements
différents dans des onglets différents est parfaitement sûr et ajoute
une charge négligeable : la seule activité en arrière-plan de chaque
onglet est la petite requête de la synchronisation en direct toutes
les quelques secondes (voir
[Architecture#live-sync](Architecture.fr#live-sync)).

Deux choses rendent cela vraiment sûr, pas seulement « généralement
correct » :

- **Le stockage est délimité de sorte que les onglets ne puissent pas
  interférer.** La connexion réside dans un `sessionStorage` propre à
  chaque onglet, chaque onglet démarre donc sa propre session (voir
  [Sous le capot](Under-the-Hood.fr#browser-storage-sessionstorage-vs-localstorage)).
  La seule chose que les onglets *partagent* réellement, ce sont de
  petites préférences d'interface dans `localStorage` (largeurs de
  colonnes, dernier nœud d'arbre déplié, …) : jamais des données
  généalogiques.
- **Le seul vrai risque, modifier le même enregistrement dans deux onglets,   est intercepté avant de pouvoir causer des dégâts.** Enregistrer un
  Individu/un Évènement/un Lieu/etc. est une écriture de l'objet
  entier ; avant qu'elle ne parte, l'application récupère à nouveau
  cet enregistrement et le compare à ce qu'il y avait quand il a été ouvert
  pour modification (`saveAll()` de `app/src/store/draftStack.ts`). S'il a changé ailleurs entre-temps (un autre onglet, ou un autre utilisateur sur un serveur partagé), l'enregistrement est bloqué avec
  une erreur invitant à rouvrir l'enregistrement, plutôt que d'écraser
  silencieusement qui a enregistré en premier.

## La base de données SQLite de la version pour ordinateur est-elle sûre à utiliser depuis plusieurs onglets ? <a id="is-the-desktop-builds-sqlite-database-safe-to-use-from-multiple-tabs"></a>

Oui. Même si gramps-connect-desktop stocke l'arbre dans un seul fichier
SQLite, chaque onglet de navigateur parle à la même copie locale de
`gramps-web-api`, et ce serveur est délibérément configuré pour traiter
une seule requête à la fois (`threaded=False` dans
`standalone/launcher.py`), plutôt que plusieurs à la fois. Ce n'est pas
un goulot d'étranglement accidentel : il est là parce que le backend
SQLite de Gramps peut verrouiller définitivement la base de données si
deux requêtes atteignent `close()` en même temps (confirmé en direct :
un véritable import d'environ 10 000 objets suivi immédiatement d'un
rechargement de page l'a reproduit, et l'arbre ne s'en est jamais remis
sans tuer le processus). Sérialiser chaque requête à travers un seul
thread contourne complètement cette course, le fichier n'est donc
jamais touché par deux requêtes à la fois, peu importe le nombre
d'onglets ouverts.

## Où puis-je poser des questions ou signaler un problème ? <a id="where-do-i-ask-questions-or-report-a-problem"></a>

Les discussions ont lieu sur le
[forum Discourse de Gramps](https://gramps.discourse.group/c/gramps-connect/35) ; les
issues et pull requests contre le
[dépôt gramps-connect](https://github.com/dsblank/gramps-connect) sont
les bienvenues. Voir [Développement](Development.fr#contributing).

## Comment soutenir Gramps Connect ? <a id="how-can-i-support-gramps-connect"></a>

Gramps Connect est libre et gratuit, et le restera. S'il vous est utile, à vous ou à votre famille, vous pouvez contribuer à financer son développement de deux façons :

- **[Ko-fi](https://ko-fi.com/dsblank)** : un don ponctuel ou mensuel par carte ou PayPal. Aucun compte n'est nécessaire, c'est donc le plus simple pour la famille.
- **[GitHub Sponsors](https://github.com/sponsors/dsblank)** : un montant mensuel ou un don ponctuel, pour ceux qui ont déjà un compte GitHub.

En parler autour de vous, signaler les problèmes et aider à le traduire sont aussi utiles.
