<!-- translated-from-sha: c2dc0eea3c15 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Development) · [Deutsch](Development.de) · [Español](Development.es) · [Nederlands](Development.nl) · [简体中文](Development.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Développement

Cette page couvre la mise en place d'un environnement de développement
local pour `app/` lui-même : par opposition à
[Installation](Installing.fr) (exécuter la version pour ordinateur
empaquetée) ou [Déploiement](Deploying.fr) (exécuter la forme de
production conteneurisée). Voir d'abord [Architecture](Architecture.fr)
pour comment les pièces s'assemblent.

## Premiers pas <a id="getting-started"></a>

```sh
git clone --recurse-submodules https://github.com/dsblank/gramps-connect.git
# (dans un clone existant : git submodule update --init)
npm install                 # installe le workspace (app/ + packages/*)
cp app/.env.example app/.env.local   # pointe vers une instance gramps-web-api en cours d'exécution
npm run dev -w app          # démarre le serveur de développement Vite
```

`packages/story` est un sous-module git de [gramps-connect-stories](https://github.com/dsblank/gramps-connect-stories), donc le clone a besoin de `--recurse-submodules` (voir [Architecture](Architecture.fr#repo-layout)).

`app/` a besoin d'un véritable backend `gramps-web-api` à qui parler : c'est un client pur, il n'y a pas de mode données factices. L'option la
plus légère est
`dev-fixtures/layer2-local-cache/api-fixture-example/setup.sh` (voir
[Fixtures de développement](#dev-fixtures) ci-dessous).

Chaque fixture exécute `gramps-web-api` depuis un checkout des sources
dans le *même* environnement Python que le script de fixture, cet
environnement a donc besoin de :

```sh
pip install -e ~/gramps/gramps --no-deps          # gramps lui-même
pip install -e ~/gramps/gramps-web-api --no-deps  # + ses dépendances, voir ci-dessous
python3 deploy/webapi-requirements.py ~/gramps/gramps-web-api/pyproject.toml \
  | pip install -r /dev/stdin
```

Le `const.py` de `gramps-web-api` fait
`gi.require_version("Gtk", "3.0")` à l'import, un vrai PyGObject *et*
les typelibs GTK3 doivent donc être présents (`apt install python3-gi
gir1.2-gtk-3.0`, ou `conda install -c conda-forge pygobject gtk3`) ;
`PyICU` est optionnel mais fait taire un avertissement de localisation
et corrige le tri des noms.

`app/` a besoin de `gramps-web-api` v3.22.0 ou plus récent : les endpoints `/api/<type>/query/` sur lesquels il repose sont arrivés dans la v3.21.0 (une version, un fork ou une branche plus anciens répondent 404 à chacun d'eux), et l'historique des modifications par objet dans la v3.22.0.

## Fixtures de développement <a id="dev-fixtures"></a>

`dev-fixtures/` contient de véritables backends `gramps-web-api` pour
faire tourner `app/` localement contre eux. Ils ne font pas partie du
produit livré : juste ce qui rend le développement local possible sans
configurer un serveur à la main. **Lire un script avant de l'exécuter** : aucun d'eux n'est idempotent contre un arbre déjà peuplé. Chaque
fixture se connecte comme `gramps`/`gramps`.

- **`layer2-local-cache/api-fixture-example/`** : l'option la plus
  légère : une instance en pur SQLite sur `:5002` chargée avec la
  propre base de données d'exemple officielle de Gramps
  `example.gramps`, utile pour une vraie variété de dates
  (modificateurs, qualité, plages/intervalles). Définir
  `VITE_API_BASE=http://localhost:5002` dans `app/.env.local` pour y
  pointer. La synchronisation en direct fonctionne aussi contre elle,
  puisque ce n'est qu'une requête contre
  `/api/transactions/history/`, pas lié à Postgres.
- **`layer2-local-cache/api-fixture/`** : une autre instance en pur
  SQLite, chargée avec des données synthétiques générées par
  `gramps-bench` à la place, pour des tests de mise à l'échelle contre
  un grand arbre.
- **`layer3-sync/api-fixture/`** : une instance adossée à un véritable
  Postgres (`SharedPostgreSQL`), utile pour exercer des modifications
  réellement concurrentes de plusieurs rédacteurs contre le même arbre.
  C'est ce que le `VITE_API_BASE` par défaut de `app/.env.example`
  vise, et cela nécessite un Postgres en cours d'exécution plus
  l'extension `SharedPostgreSQL` en plus de tout ce dont les fixtures
  SQLite ont besoin.

### Secrets des fixtures <a id="fixture-secrets"></a>

Le `SECRET_KEY` de chaque fixture (et, pour celles en Postgres, le mot de
passe de la base) n'est pas dans son `config.cfg`. Ils viennent des
variables d'environnement `GRAMPSWEB_SECRET_KEY` et
`GRAMPSWEB_POSTGRES_PASSWORD`, que `config.cfg` remplit depuis un `.env`
non suivi placé à côté. Avant la première exécution, copiez le
`.env.example` de cette fixture vers `.env` et remplissez-le : n'importe
quelle longue chaîne aléatoire pour la clé, et le mot de passe de votre
rôle Postgres local.

### Médias des fixtures <a id="fixture-media"></a>

Les médias téléversés de `layer3-sync` sont dans leur propre répertoire
`api-fixture/media/`, un sous-répertoire par arbre. Sans `MEDIA_BASE_DIR`,
gramps-web-api se rabattrait sur le chemin des médias Gramps de l'arbre,
qui est le répertoire Images du bureau quand aucun n'est défini.

## Partager une base de données avec Gramps Web <a id="sharing-a-database-with-gramps-web"></a>

Au lieu d'un backend de `dev-fixtures/`, `app/` peut parler au `gramps-web-api` d'un conteneur Docker de [Gramps Web](https://www.grampsweb.org/). Les deux interfaces lisent et écrivent alors la même base de données. La commande du [démarrage rapide de Gramps Web](https://www.grampsweb.org/install_setup/quickstart/) ne garde rien d'un redémarrage du conteneur à l'autre ; ajoutez donc des volumes pour son état, et autorisez l'origine d'`app/` par CORS :

```sh
docker run -p 5055:5000 \
  -e GRAMPSWEB_TREE=new \
  -e GRAMPSWEB_CORS_ORIGINS=http://localhost:5173 \
  -v gramps_db:/root/.gramps/grampsdb \
  -v gramps_users:/app/users \
  -v gramps_media:/app/media \
  -v gramps_index:/app/indexdir \
  -v gramps_thumb_cache:/app/thumbnail_cache \
  -v gramps_cache:/app/cache \
  -v gramps_secret:/app/secret \
  ghcr.io/gramps-project/grampsweb:latest
```

Allez une fois sur `http://localhost:5055` pour créer le compte propriétaire dans Gramps Web, puis mettez `VITE_API_BASE=http://localhost:5055` dans `app/.env.local`, relancez `npm run dev -w app`, et connectez-vous avec ce même compte. `GRAMPSWEB_CORS_ORIGINS` doit correspondre à l'URL où vous ouvrez `app/`. Le `-e TREE=new` du démarrage rapide fonctionne encore, mais il est obsolète au profit de `GRAMPSWEB_TREE`. La documentation de déploiement de Gramps Web contient un `docker-compose.yml` avec les mêmes volumes, plus Celery/Redis pour les tâches de fond ; ajoutez-y `GRAMPSWEB_CORS_ORIGINS` à son environnement.

Les modifications faites dans Gramps Web apparaissent dans `app/` grâce à la synchronisation en direct. Gramps Web affiche celles d'`app/` au rechargement. Il faut le même gramps-web-api v3.22.0 ou plus récent que ci-dessus. L'image `grampsweb:latest` actuelle convient ; Gramps Web affiche la version de son API sous Settings → System Information.

## Construire les wheels de Gramplet <a id="building-gramplet-wheels"></a>

Les [Gramplets](Gramplets.fr) exécutent du Python dans le navigateur sous
Pyodide, contre des wheels construits localement que l'étape
postinstall de `npm install` *saute* (avec une ligne de log) quand ils
ne sont pas encore là : laissant les Gramplets échouer à l'exécution
avec `No known package with name 'gramps-gen-lib'`. Les construire une
fois :

```sh
python3 scripts/build-stub-wheels.py    # substituts gi + orjson pour Pyodide
python3 scripts/build-gramps-wheel.py   # gramps.gen.lib comme wheel Pyodide
node app/scripts/copy-wasm.mjs          # les enregistre dans public/pyodide/
```

## Tester <a id="testing"></a>

```sh
npm run test -w app         # Vitest : logique pure de store/sync, pas de rendu complet de l'application
npm run typecheck -w app    # tsc --noEmit
npm run test -w packages/gramps-date
pytest tests/               # préréglages de filtre GOQL intégrés vs. vraies règles gramps-core
```

La suite `pytest` (`tests/gql_presets/`, voir son propre README)
vérifie chaque préréglage de Filtres intégré
(`app/src/data/gqlFilterPresets.ts`) contre la vraie classe `Rule` de
gramps-core qu'il est censé porter, exécuté contre le propre arbre
d'exemple fourni avec gramps-core : cela ne vérifie pas seulement « est-ce
que ça compile » mais « est-ce que ça sélectionne les mêmes lignes que
la règle de bureau ». Nécessite que `gramps`/`gramps-object-query-language`
soit importable (déjà vrai partout où gramps-web-api lui-même tourne) ;
aucune étape séparée n'est nécessaire pour garder sa propre
instantanée JSON des préréglages synchronisée, cela se passe
automatiquement.

## Traductions <a id="translations"></a>

Les chaînes d'interface de `app/` passent par `t()` (`app/src/i18n/i18n.ts`), qui reprend l'approche de [gramps-web](https://github.com/gramps-project/gramps-web) : une simple recherche `{anglais: traduit}`, sans bibliothèque i18n, réunie à partir de trois sources par langue, choisies au moment de `setLanguage()` et gardées en mémoire jusqu'au prochain changement de langue. Les dernières sources l'emportent :

- **Les chaînes d'interface de gramps-web et celles des addons de Gramps** : amorcées sous forme de fichiers statiques `app/public/lang/{locale}.json` (suivis par git, pour que l'application fonctionne sans réseau) par `scripts/bootstrap-translations.py`. Il télécharge le composant Gramps Web depuis [Weblate](https://hosted.weblate.org/projects/gramps-project/) (son API en lecture seule est publique ; un zip par composant, donc une exécution coûte deux requêtes sur les 100 par jour accordées à un client anonyme) et ajoute les chaînes de chaque addon depuis `../addons-source/*/po/*-local.po` quand cette copie est présente. Lancez-le (`python3 scripts/bootstrap-translations.py --force`, il faut `pip install polib`) chaque fois que vous voulez rafraîchir le corpus statique ; il n'est branché sur aucune étape de build. `--cache DIR` garde les téléchargements pour qu'une deuxième exécution n'interroge pas Weblate à nouveau. Il n'écrase jamais que des fichiers sous `app/public/lang/`, et tout mauvais résultat s'annule par un `git checkout`.
- **Les chaînes propres à Gramps Connect** : `app/public/lang/app/{locale}.json`, écrites pour cette application : tout ce qu'elle dit et qui n'est pas du vocabulaire de Gramps (phrases, boutons, textes d'aide, mots du tableau des preuves). `COMPLETE_LANGUAGES` liste les langues qui sont complètes.
- **Le vocabulaire de Gramps sur ordinateur** : les mots que l'application partage avec Gramps (`desktopStrings` dans `i18n.ts` : une liste tenue à la main plus le nom de chaque type de Gramps). Ajoutez-y une chaîne quand c'est un vrai mot du vocabulaire de Gramps et non quelque chose de propre à gramps-connect, écrite exactement comme Gramps l'écrit (`node scripts/i18n-extract.mjs --where de "Home Person"` montre la correspondance). Deux sources, la plus récente l'emporte :
  - `app/public/lang/gramps/{locale}.json`, écrit par le même script d'amorçage à partir du dernier catalogue de Gramps sur Weblate (seulement les mots de la liste, donc chaque fichier est petit) ; et
  - *en direct*, en envoyant la liste par POST à l'endpoint `GET/POST /api/translations/<lang>` de `gramps-web-api`, qui la passe par le catalogue du paquet `gramps` installé, si bien qu'un mot que le dernier catalogue n'a pas encore vient quand même du `gramps` du serveur, quel qu'il soit.

  Gramps ne garde quelques mots (les noms des calendriers, « Bookmarks ») que sous un contexte gettext, qu'une recherche simple ne trouve pas. Listez-les dans `desktopContexts`, et l'application demande `context␄text` (le séparateur est `\x04`), que l'endpoint trouve tel quel.

### Écrire du texte traduisible <a id="writing-translatable-text"></a>

Écrivez des phrases entières, avec des emplacements `{name}` pour les parties qui changent : `t("Delete {count} objects?").replace("{count}", ...)`, jamais `"Delete " + count + " " + t("objects")`. L'ordre des mots varie d'une langue à l'autre, donc une phrase faite de morceaux ne peut pas être traduite. Pour une phrase qui contient un lien ou du gras, utilisez `tNodes()` (`app/src/i18n/tNodes.tsx`), qui remplit `{name}` avec des éléments React. Pour « this person » / « this family » et les autres formules propres à chaque type, utilisez les tables de formules entières de `app/src/i18n/typePhrases.ts`.

Un texte gardé dans une liste ou un réglage et traduit plus tard par `t(variable)` est marqué là où il est écrit avec `N_("...")`, qui renvoie son argument inchangé, comme le `N_()` de gettext. Les descriptions stockées dans l'historique des modifications de l'arbre restent en anglais, puisque tous ceux qui lisent l'historique voient le même texte.

### Quand un mot a deux sens <a id="when-one-word-means-two-things"></a>

Les catalogues ont pour clé le texte anglais, donc un même texte anglais ne peut pas avoir deux traductions. Quand un mot veut dire autre chose ailleurs, donnez à cet autre sens un contexte, comme Gramps le fait avec le `msgctxt` de gettext : `tx("source code", "Code")` au lieu de `t("Code")`. Son entrée de catalogue est `context<EOT>text` (avec entre les deux le caractère `\u0004`, tel que le stocke un catalogue gettext compilé, il s'affiche donc `\u0004` dans les fichiers JSON). Sans formulation pour ce sens, `tx()` utilise celle du texte simple, mais jamais celle d'un mot de Gramps, puisque la formulation de Gramps est faite pour le sens de Gramps.

Deux règles gardent les choses simples :

- **Le mot simple garde le sens de Gramps.** Si le mot est dans `desktopStrings`, c'est l'autre sens, celui de l'application, qui reçoit le contexte, et non l'inverse. `Code` est le code de lieu de Gramps dans l'éditeur de lieux, et `tx("source code", "Code")` est le code d'un Gramplet.
- **Là où Gramps a un contexte pour ce sens, utilisez le sien.** Le format de papier « Letter » est `tx("paper size", "Letter")`, listé dans `desktopStrings` sous `"paper size\u0004Letter"`, si bien que la formulation de Gramps vient avec. Un mot simple que Gramps ne garde que sous un contexte (`Bookmarks`, les noms des calendriers, `To Do`) va plutôt dans `desktopContexts`.

`scripts/i18n-extract.mjs` trouve les appels à `tx()` avec des arguments littéraux, donc le test des catalogues les couvre aussi. **Aider à traduire** liste chaque sens séparément, avec son contexte sous l'anglais, et son fichier copié a une entrée par texte avec un `context` facultatif.

### Vérifier qu'une langue est complète <a id="checking-a-language-is-complete"></a>

`node scripts/i18n-extract.mjs` liste toutes les chaînes que l'application affiche, trouvées en analysant `app/src` (`t("...")`, `N_("...")`, `tNodes("...")`) et les listes de mots de l'éditeur de récits dans `packages/story`. Le paquet des récits apporte son propre allemand, espagnol, français et néerlandais, donc un catalogue n'a pas besoin des mots de l'éditeur de récits, mais dans toute autre langue c'est lui qui les fournit ; `--missing de` liste celles qui n'ont pas d'allemand (les mots de Gramps sont omis, puisque le serveur les traduit), et `--calls` liste les appels `t(variable)` dont le texte doit être marqué avec `N_()`. `--where de "Clear" "Code"` dit de quelle source vient l'allemand de chaque mot et ce qu'il dit, ce qu'il faut vérifier avant de citer un libellé dans une page traduite du wiki. Pour chaque langue de `COMPLETE_LANGUAGES`, `app/src/i18n/__tests__/appCatalogs.test.ts` échoue quand une chaîne n'a pas de traduction, quand le catalogue en contient une que l'application n'utilise plus, ou quand les `{placeholders}` d'une traduction ne correspondent pas à l'anglais ; une nouvelle chaîne a donc besoin de sa traduction dans toutes ces langues avant de pouvoir être fusionnée.

`app/public/lang/app/en.json` est le modèle anglais : toutes les clés que le catalogue d'une langue peut contenir (le texte propre à l'application, plus les mots de Gramps dans `desktopOverrides`), chacune avec l'anglais qu'elle affiche. Les outils de traduction comme Weblate traduisent à partir de lui (comme « monolingual base language file », avec les catalogues en `app/public/lang/app/*.json`). L'application ne le charge que pendant l'utilisation d'**Aider à traduire**, pour reconnaître le texte qui n'a pas encore de traduction. `node scripts/i18n-extract.mjs --template` le réécrit, et le test des catalogues échoue quand il ne correspond plus à l'application ; un changement qui ajoute ou retire du texte comprend donc le modèle réécrit.

Les suggestions du panneau **Aider à traduire** de l'application (voir « Aider à une traduction » dans Administration et réglages) arrivent sous forme de texte collé (enregistrez-le comme fichier `.json`) avec le texte anglais et une meilleure formulation. `node scripts/i18n-extract.mjs --merge FILE... de` (un ou plusieurs fichiers) montre chaque changement à côté de la formulation qu'il remplace (et l'écran où il a été fait, quand le fichier le dit) et saute ce qui ne peut pas entrer. Quand deux fichiers formulent différemment le même texte, aucun n'est retenu : il est listé comme un conflit que vous devez trancher. Sont aussi sautés : un texte que l'application n'a plus, les mots de Gramps, une formulation dont les `{placeholders}` diffèrent, et ce qui est déjà à jour. Rien n'est écrit tant qu'on n'ajoute pas `--write`.

Un texte traduit ne doit pas être mis en minuscules pour l'affichage (`t(label).toLowerCase()` à l'intérieur d'une phrase) : l'allemand met une majuscule aux noms. Utilisez `lowerFirst()` de `i18n.ts`, qui laisse l'allemand tel quel. `--lowercased` liste les endroits qui le font, et `app/src/i18n/__tests__/lowercased.test.ts` échoue dès qu'il y en a un ; mettre en minuscules seulement pour comparer du texte, ou comme clé de Map ou de Set, ne pose pas de problème.

### Graphique de l'état des traductions <a id="translation-status-chart"></a>

`python3 scripts/translation-status.py` compte quelle part de chaque partie est couverte par chaque langue (le texte propre à l'application, les mots de Gramps, les dates, l'éditeur de récits, le Gramplet Store et le wiki) et écrit le graphique d'Administration et réglages, `images/translation-status.svg` dans le wiki, en affichant les mêmes chiffres sous forme de tableau. Les chiffres de l'application viennent de `node scripts/i18n-extract.mjs --status` ; les mots de Gramps sont comptés d'après son dernier catalogue plus les fichiers po d'une copie voisine `../gramps`, puisque le catalogue omet les mots qu'une langue écrit comme l'anglais. Le chiffre du wiki compte des mots, pas des pages : le `translated-from-sha` de chaque traduction nomme la version anglaise dont elle est tirée, que le script retrouve dans l'historique git du wiki, et les paragraphes de la page anglaise d'aujourd'hui inchangés depuis cette version comptent comme traduits. Relancez-le après l'arrivée d'une traduction, avec `--wiki DIR` pour une copie du wiki autre que `../gramps-connect.wiki`.

### Style et glossaire allemands <a id="german-style-and-glossary"></a>

[`docs/Translating-German.md`](https://github.com/dsblank/gramps-connect/blob/main/docs/Translating-German.md) contient les règles que suit l'allemand (il dit « du », et utilise les termes de Gramps là où Gramps en a) et un glossaire. Lisez-le avant d'écrire ou de relire de l'allemand, et complétez-le quand une relecture fixe un nouveau terme.

### Pages du wiki traduites <a id="translated-wiki-pages"></a>

`python3 scripts/sync-wiki-translations.py report` liste toutes les pages traduites du wiki qui sont en retard sur leur page anglaise, jamais tamponnées, ou dont le plan de titres diffère du sien, et se termine avec 1 s'il y en a. Après avoir mis à jour une traduction, `stamp PAGE LANG` l'enregistre. `--wiki DIR` dirige l'une ou l'autre commande vers une copie du wiki autre que `../gramps-connect.wiki`, comme un worktree sur une branche de travail.

## Contribuer <a id="contributing"></a>

Les discussions ont lieu sur le
[forum Discourse de Gramps](https://gramps.discourse.group/) ; les
issues et pull requests contre le
[dépôt gramps-connect](https://github.com/dsblank/gramps-connect) sont
les bienvenues.

## Licence <a id="license"></a>

AGPL-3.0-or-later, assortie à `gramps-web-api` et `gramps-web`.
`packages/gramps-date` traduit du code GPL-2.0-or-later du cœur de
Gramps dans la base de code AGPL-3.0-or-later de ce projet : voir son
propre README (et [Architecture](Architecture.fr#repo-layout)) pour
comment ces deux licences se combinent.
