<!-- translated-from-sha: fb0f4861f9b0 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Architecture) · [Deutsch](Architecture.de) · [Español](Architecture.es) · [Nederlands](Architecture.nl) · [简体中文](Architecture.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Architecture

Gramps Connect est un frontend React (`app/`) qui parle à un backend
`gramps-web-api` via son API REST : il ne fork pas et ne remplace pas
`gramps-web-api`, c'est un client différent pour le même serveur. Deux
mécanismes rendent possible pour ce frontend de sembler à la fois
rapide et collaboratif : un cache local, et une requête légère de
synchronisation en direct superposée à un endpoint que `gramps-web-api`
fournit déjà.

## Cache local <a id="local-first-cache"></a>

Un build WASM de SQLite s'exécute dans le navigateur, reflétant les
données du serveur dans des tables locales et les conservant dans
[OPFS](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system)
(le propre système de fichiers privé du navigateur) pour qu'une visite
répétée puisse complètement éviter le réseau. Les données sont
récupérées via les endpoints rapides `/api/<type>/query/` de
`gramps-web-api`, avec traitement SQL poussé côté serveur, les mêmes
endpoints vers lesquels compilent les conditions [GOQL](GOQL.fr) et les
clauses `where=` des [Gramplets](Gramplets.fr), plutôt qu'en paginant à
travers des réponses REST complètes par objet.

Le gain est ce que décrit [l'Aperçu](Overview.fr#speed) : une fois qu'une
partie de l'arbre a été consultée, parcourir, trier et rechercher dans
cette partie redeviennent instantanés ensuite, même sur des arbres avec
des dizaines de milliers de personnes, où ce genre de recherche peut
sinon prendre bien plus d'une minute contre un backend REST simple et
non indexé.

C'est aussi pourquoi la version pour ordinateur
et un vrai déploiement serveur peuvent partager exactement le même code
frontend sans traitement spécial : le cache se soucie seulement de
parler à un `/api/` de forme `gramps-web-api`, pas de qui l'héberge.

**Comment le cache décide qu'il est obsolète** : avant d'utiliser les
lignes en cache d'une vue, le client les vérifie auprès du serveur
(`cacheMeta.ts`) : l'URL du backend, l'arbre, l'utilisateur et la
disposition des colonnes avec lesquels elles ont été construites ; le nom
et l'id de la base de données ; le nombre de lignes, comparé aux comptes
de `/api/metadata/` ; et l'entrée la plus récente de l'historique des
modifications de l'arbre, si bien qu'une modification de cette table
depuis l'écriture du cache force un nouveau chargement. Toute différence
fait jeter la copie en cache et la recharger.

Ce qu'il ne peut pas voir, c'est un changement qui laisse tout cela
identique : par exemple, les données de l'arbre remplacées sur le serveur
en dehors de l'API avec le même nombre de lignes. Pour cela,
**Outils → Mettre à jour le cache local…** jette la copie de ce
navigateur pour chaque liste et la recharge (voir
[Administration et réglages](Administration-and-Settings.fr#updating-the-local-cache)).

## Synchronisation en direct <a id="live-sync"></a>

Le client interroge l'endpoint déjà existant
`GET /api/transactions/history/` de `gramps-web-api` (le journal
d'audit/annulation des modifications d'objets qu'il fournit déjà, rien
d'ajouté pour l'occasion) à intervalle court. Pour chaque objet que cet
endpoint signale comme modifié, Gramps Connect récupère à nouveau et
met à jour seulement cette ligne dans le cache local.

C'est délibérément simple : aucune connexion persistante de type
WebSocket ni de capture de changement de données spécifique à Postgres
n'est requise, juste un simple `GET` authentifié sur une minuterie : cela fonctionne donc contre *n'importe quel* backend `gramps-web-api`,
pas seulement un avec Postgres derrière. C'est ainsi que « quelqu'un
d'autre corrige une date et votre écran se met à jour tout seul »
(voir [Travailler ensemble](Working-Together.fr#changes-appear-as-they-happen)) fonctionne réellement, et
c'est aussi ainsi que les
[fixtures de développement](Development.fr#dev-fixtures) peuvent exercer
la synchronisation sans avoir besoin d'une véritable instance
Postgres : même les fixtures en pur SQLite le prennent en charge,
puisque ce n'est qu'une requête.

Ce que la synchronisation en direct ne fait *pas* encore : il n'y a pas
de couche de présence (qui consulte ou modifie quoi en ce moment) ni de
navigateur d'historique côté utilisateur : voir
[Feuille de route et limitations connues](Roadmap.fr).

## Organisation du dépôt <a id="repo-layout"></a>

- **`app/`**, le client React de production : les dix vues de type
  d'objet (personne, famille, évènement, lieu, dépôt, source, citation,
  media, note, étiquette, voir
  [Modèle de données et édition](Data-Model-and-Editing.fr)), le filtrage
  `where_expr`/GOQL, un cache WASM SQLite conservé dans OPFS, et la
  synchronisation en direct, derrière une couche de store basée sur
  `useSyncExternalStore` (`app/src/store/`) avec
  `@tanstack/react-virtual` pour le défilement.
- **`dev-fixtures/`** : de véritables backends `gramps-web-api` pour
  faire tourner `app/` localement contre eux ; pas partie du produit
  livré, juste ce qui rend le développement local possible sans
  configurer un serveur à la main. Voir
  [Développement](Development.fr#dev-fixtures) pour les trois variantes
  (`layer2-local-cache/api-fixture`, `api-fixture-example`, et
  `layer3-sync/api-fixture`) et à quoi chacune sert.
- **`packages/gramps-date/`** : un portage TypeScript du propre modèle
  `Date` de Gramps, de la conversion de calendrier, et de l'affichage
  de date sensible à la locale, utilisé par `app/` pour pouvoir rendre,
  analyser ou construire une structure `Date` de Gramps sans un
  aller-retour réseau lent par objet via le propre afficheur de date
  Python de Gramps pour chaque ligne d'un tableau. Il couvre les dix
  calendriers de Gramps (y compris les calendriers lunaires chinois,
  coréen et vietnamien de Gramps 6.2), la saisie et la validation de
  date structurée, ainsi que l'affichage et l'analyse des dates de
  Gramps dans les 43 langues de date de Gramps (l'anglais intégré, les
  autres chargées à la demande), leurs chaînes étant générées à partir
  d'un Gramps réel par son `scripts/generate_gramps_locales.py`. C'est
  une traduction des propres
  `gramps/gen/lib/date.py`/`gcalendar.py`/`_datedisplay.py`/
  `_dateparser.py` du cœur de Gramps, de Python vers TypeScript, vérifiée
  dans sa suite de tests par recoupement avec la sortie de Gramps
  lui-même et les jeux de dates de ses tests unitaires ; les bogues de
  Gramps qu'il corrige au lieu de les recopier sont listés dans son
  `GRAMPS_BUGS.md`. Voir son propre README pour l'histoire complète de
  provenance et de licence (c'est du code GPL-2.0-or-later intégré dans
  ce projet AGPL-3.0-or-later, de la même façon que le propre portage
  `gcalendar.js` de gramps-web le fait déjà).
- **`packages/story/`** : un sous-module git de
  [gramps-connect-stories](https://github.com/dsblank/gramps-connect-stories) :
  le format portable `.story.zip` pour les récits (spécification, JSON Schema,
  exemples) et le paquet `@gramps-connect/story` qui le lit, l'écrit et le
  valide. Ses changements sont validés dans ce dépôt, puis repris ici en
  validant le pointeur de sous-module mis à jour. Voir
  [Récits et photos](Stories-and-Photos.fr).
- **`standalone/`** : le build basé sur PyInstaller de
  gramps-connect-desktop : un lanceur Python (`launcher.py`) qui
  regroupe le frontend construit de `app/` avec `gramps-web-api` et
  SQLite en une seule application à fenêtre native (ou repli
  navigateur). Voir [Installation](Installing.fr).
- **`deploy/`** : les déploiements conteneurisés : la pile multi-utilisateur
  (`app/` + `gramps-web-api` + Postgres + Caddy + Redis/Celery) et
  tiny-host, le tout dans un seul conteneur avec SQLite. Voir
  [Déploiement](Deploying.fr).
- **`gramplet_examples/`** et **`gramplet-store/`** : des Gramplets
  d'exemple et le contenu source du catalogue de le Gramplet Store intégrée à l'application. Voir [Gramplets](Gramplets.fr).

Un workspace npm de premier niveau (`packages/*`, `app`) relie `app/`, `packages/gramps-date` et `packages/story` comme de véritables dépendances de workspace.
Les endpoints rapides `/query/` dont dépend `app/` vivent en réalité
dans `gramps-web-api` lui-même (un dépôt séparé, étendu directement
dedans, rétrocompatible), via
[gramps-object-query-language](https://github.com/dsblank/gramps-object-query-language),
la propre implémentation de GOQL : pas dans ce dépôt.

## Les extensions exécutent du Python dans le navigateur <a id="add-ons-run-python-in-the-browser"></a>

Les [Gramplets](Gramplets.fr), les extensions de l'application, s'exécutent sous [Pyodide](https://pyodide.org/) (CPython compilé en
WebAssembly) directement dans l'onglet de navigateur, contre des
wheels construits localement de `gramps.gen.lib` (le propre modèle de
données de Gramps, de sorte que le code Python d'un Gramplet voit de
vrais objets `Person`/`Family`/…, pas une réimplémentation). Aucune
exécution côté serveur et rien d'installé sur votre machine : voir
[Développement](Development.fr#building-gramplet-wheels) pour comment ces
wheels sont construits, et [Gramplets](Gramplets.fr) pour comment l'API
en bac à sable (`people()`, `filter()`, `db`, `row()`, `html()`, …) est
assemblée.
