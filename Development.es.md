<!-- translated-from-sha: c2dc0eea3c15 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Development) · [Deutsch](Development.de) · [Français](Development.fr) · [Nederlands](Development.nl) · [简体中文](Development.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Desarrollo

Esta página explica cómo preparar un entorno de desarrollo local para el
propio `app/`, a diferencia de [Instalación](Installing.es) (ejecutar la
versión de escritorio empaquetada) o [Despliegue](Deploying.es) (ejecutar la
forma de producción en contenedores). Consulte primero
[Arquitectura](Architecture.es) para ver cómo encajan las piezas.

## Primeros pasos <a id="getting-started"></a>

```sh
git clone --recurse-submodules https://github.com/dsblank/gramps-connect.git
# (en un clon existente: git submodule update --init)
npm install                 # instala el espacio de trabajo (app/ + packages/*)
cp app/.env.example app/.env.local   # apunta a una instancia de gramps-web-api en ejecución
npm run dev -w app          # inicia el servidor de desarrollo de Vite
```

`packages/story` es un submódulo git de
[gramps-connect-stories](https://github.com/dsblank/gramps-connect-stories),
así que el clon necesita `--recurse-submodules` (véase
[Arquitectura](Architecture.es#repo-layout)).

`app/` necesita un backend `gramps-web-api` real con el que hablar: es un
cliente puro, no hay modo de datos simulados. La opción más ligera es
`dev-fixtures/layer2-local-cache/api-fixture-example/setup.sh` (véase
[Entornos de prueba de desarrollo](#dev-fixtures) más abajo).

Todos los entornos de prueba ejecutan `gramps-web-api` desde una copia
del código fuente en el *mismo* entorno de Python que el script del
entorno de prueba, así que ese entorno necesita:

```sh
pip install -e ~/gramps/gramps --no-deps          # el propio gramps
pip install -e ~/gramps/gramps-web-api --no-deps  # + sus dependencias, véase abajo
python3 deploy/webapi-requirements.py ~/gramps/gramps-web-api/pyproject.toml \
  | pip install -r /dev/stdin
```

El `const.py` de `gramps-web-api` hace `gi.require_version("Gtk", "3.0")`
al importarse, así que tienen que estar presentes PyGObject real *y* las
typelibs de GTK3 (`apt install python3-gi gir1.2-gtk-3.0`, o
`conda install -c conda-forge pygobject gtk3`); `PyICU` es opcional, pero
silencia una advertencia de localización y corrige la ordenación de
nombres.

`app/` necesita `gramps-web-api` v3.22.0 o posterior: los endpoints
`/api/<type>/query/` en los que se basa llegaron en la v3.21.0 (una versión,
bifurcación o rama anterior devuelve 404 en todos ellos), y el historial de
cambios por objeto en la v3.22.0.

## Entornos de prueba de desarrollo <a id="dev-fixtures"></a>

`dev-fixtures/` contiene backends `gramps-web-api` reales contra los que
ejecutar `app/` localmente. No forman parte del producto distribuido,
simplemente hacen posible el desarrollo local sin configurar a mano un
servidor propio. **Lea un script antes de ejecutarlo**: ninguno es
idempotente frente a un árbol ya poblado. Todos los entornos de prueba
inician sesión como `gramps`/`gramps`.

- **`layer2-local-cache/api-fixture-example/`**: la opción más ligera:
  una instancia de SQLite simple en `:5002` cargada con la base de datos
  de ejemplo oficial de Gramps, `example.gramps`, útil por su variedad
  real de fechas (modificadores, calidad, rangos/intervalos). Ponga
  `VITE_API_BASE=http://localhost:5002` en `app/.env.local` para apuntar
  a ella. La sincronización en vivo también funciona con ella, ya que es
  solo un sondeo de `/api/transactions/history/`, no ligado a Postgres.
- **`layer2-local-cache/api-fixture/`**: otra instancia de SQLite simple,
  cargada en cambio con datos sintéticos generados por `gramps-bench`,
  para pruebas de escala con un árbol grande.
- **`layer3-sync/api-fixture/`**: una instancia respaldada por un
  Postgres real (`SharedPostgreSQL`), útil para ejercitar ediciones
  realmente simultáneas de varios escritores sobre el mismo árbol. Es a
  la que apunta el `VITE_API_BASE` de forma predeterminada de `app/.env.example`, y
  necesita un Postgres en ejecución y el complemento `SharedPostgreSQL`,
  además de todo lo que necesitan los entornos de prueba con SQLite.

### Secretos de los fixtures <a id="fixture-secrets"></a>

El `SECRET_KEY` de cada fixture (y, en los de Postgres, la contraseña de
la base de datos) no está en su `config.cfg`. Vienen de las variables de
entorno `GRAMPSWEB_SECRET_KEY` y `GRAMPSWEB_POSTGRES_PASSWORD`, que
`config.cfg` rellena desde un `.env` sin seguimiento situado a su lado.
Antes de la primera ejecución, copie el `.env.example` de ese fixture a
`.env` y rellénelo: cualquier cadena aleatoria larga para la clave, y la
contraseña de su rol local de Postgres.

### Multimedia de los fixtures <a id="fixture-media"></a>

Los archivos multimedia subidos de `layer3-sync` están en su propia
carpeta `api-fixture/media/`, con una subcarpeta por árbol. Sin un
`MEDIA_BASE_DIR`, gramps-web-api recurriría a la ruta multimedia de
Gramps del árbol, que es la carpeta Imágenes del escritorio cuando no hay
ninguna configurada.

## Compartir una base de datos con Gramps Web <a id="sharing-a-database-with-gramps-web"></a>

En lugar de un backend de `dev-fixtures/`, `app/` puede hablar con el
`gramps-web-api` que hay dentro de un contenedor Docker de
[Gramps Web](https://www.grampsweb.org/). Las dos interfaces leen y escriben
entonces la misma base de datos. La orden de la
[guía rápida de Gramps Web](https://www.grampsweb.org/install_setup/quickstart/)
no conserva nada al reiniciar el contenedor, así que agregue volúmenes para su
estado y permita el origen de `app/` mediante CORS:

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

Visite `http://localhost:5055` una vez para crear la cuenta de propietario en
Gramps Web, luego ponga `VITE_API_BASE=http://localhost:5055` en
`app/.env.local`, reinicie `npm run dev -w app` e inicie sesión con esa misma
cuenta. `GRAMPSWEB_CORS_ORIGINS` tiene que coincidir con la URL en la que abre
`app/`. El `-e TREE=new` de la guía rápida sigue funcionando, pero está en
desuso en favor de `GRAMPSWEB_TREE`. La propia documentación de despliegue de
Gramps Web tiene un `docker-compose.yml` con los mismos volúmenes más
Celery/Redis para los trabajos en segundo plano; agregue allí
`GRAMPSWEB_CORS_ORIGINS` a su entorno.

Los cambios hechos en Gramps Web aparecen en `app/` mediante la sincronización
en vivo. Gramps Web muestra los de `app/` al recargar. Esto necesita el mismo
gramps-web-api v3.22.0 o posterior indicado arriba. La imagen actual
`grampsweb:latest` sirve; Gramps Web muestra la versión de su API en Settings →
System Information.

## Compilar las wheels de los grampletes <a id="building-gramplet-wheels"></a>

Los [grampletes](Gramplets.es) ejecutan Python en el navegador con Pyodide,
sobre wheels compiladas localmente que el paso postinstall de
`npm install` *omite* (con una línea en el registro) cuando todavía no
existen, lo que deja los grampletes fallando en tiempo de ejecución con
`No known package with name 'gramps-gen-lib'`. Compílelas una vez:

```sh
python3 scripts/build-stub-wheels.py    # sustitutos de gi + orjson para Pyodide
python3 scripts/build-gramps-wheel.py   # gramps.gen.lib como wheel de Pyodide
node app/scripts/copy-wasm.mjs          # las registra en public/pyodide/
```

## Pruebas <a id="testing"></a>

```sh
npm run test -w app         # Vitest: lógica pura de almacén/sincronización, no renderizado completo de la aplicación
npm run typecheck -w app    # tsc --noEmit
npm run test -w packages/gramps-date
pytest tests/               # filtros predefinidos de GOQL frente a las reglas reales de gramps-core
```

El conjunto de pruebas de `pytest` (`tests/gql_presets/`, véase su propio
README) comprueba cada filtro predefinido de Filtros
(`app/src/data/gqlFilterPresets.ts`) frente a la clase `Rule` real de
gramps-core que pretende adaptar, ejecutándose sobre el árbol de ejemplo
incluido en gramps-core: detecta no solo «¿compila esto?», sino «¿selecciona
las mismas filas que seleccionaría la regla de escritorio?». Necesita que
`gramps`/`gramps-object-query-language` se puedan importar (ya es así
dondequiera que se ejecute gramps-web-api); no hace falta ningún paso
aparte para mantener sincronizada su propia instantánea JSON de los
filtros predefinidos, eso ocurre automáticamente.

## Traducciones <a id="translations"></a>

Las cadenas de la interfaz de `app/` pasan por `t()`
(`app/src/i18n/i18n.ts`), que imita el enfoque del propio
[gramps-web](https://github.com/gramps-project/gramps-web) (una simple
búsqueda `{english: translated}`, sin biblioteca de i18n), combinando tres
fuentes por idioma, elegidas en el momento de `setLanguage()` y guardadas
en memoria hasta el siguiente cambio de idioma. Ganan las fuentes posteriores:

- **Las cadenas de la interfaz de gramps-web y las de los complementos de
  Gramps**: preparadas como archivos estáticos
  `app/public/lang/{locale}.json` (incluidos en git, para que la aplicación
  funcione sin conexión de red) por `scripts/bootstrap-translations.py`.
  Descarga el componente Gramps Web de
  [Weblate](https://hosted.weblate.org/projects/gramps-project/) (su API de
  solo lectura es pública; un zip por componente, así que una ejecución gasta
  dos de las 100 peticiones diarias de un cliente anónimo) y agrega las
  cadenas de cada complemento desde `../addons-source/*/po/*-local.po` cuando
  esa copia está ahí. Ejecútelo
  (`python3 scripts/bootstrap-translations.py --force`, necesita
  `pip install polib`) cuando quiera actualizar el corpus estático; no forma
  parte de ningún paso de compilación. `--cache DIR` conserva las descargas
  para que una segunda ejecución no vuelva a consultar Weblate. Solo
  sobrescribe archivos de `app/public/lang/`, y cualquier mal resultado se
  deshace con un `git checkout`.
- **Las cadenas propias de Gramps Connect**: `app/public/lang/app/{locale}.json`,
  escritas para esta aplicación: todo lo que dice y no es vocabulario de Gramps
  (frases, botones, textos de ayuda, palabras del tablero de pruebas). Los
  idiomas completos se enumeran en `COMPLETE_LANGUAGES` (véase más abajo).
- **El vocabulario de Gramps de escritorio**: las palabras que la aplicación
  comparte con Gramps (`desktopStrings` en `i18n.ts`: una lista mantenida a
  mano más los nombres de todos los tipos de Gramps). Agregue ahí una cadena
  cuando sea verdadero vocabulario de Gramps y no algo propio de
  gramps-connect, escrita exactamente como la escribe Gramps
  (`node scripts/i18n-extract.mjs --where de "Home Person"` muestra la
  coincidencia). Dos fuentes, y gana la más nueva:
  - `app/public/lang/gramps/{locale}.json`, escrito por el mismo script a
    partir del catálogo más reciente de Gramps en Weblate (solo las palabras de
    la lista, así que cada archivo es pequeño); y
  - *en vivo*, enviando la lista por POST al endpoint
    `GET/POST /api/translations/<lang>` de `gramps-web-api`, que la pasa por el
    catálogo del paquete `gramps` instalado, de modo que una palabra que el
    catálogo más reciente aún no tiene llega igualmente del `gramps` que haya
    en el servidor.

Gramps guarda unas pocas palabras (los nombres de los calendarios,
«Bookmarks») solo bajo un contexto de gettext, y una búsqueda simple no las
encuentra. Enumérelas en `desktopContexts` y la aplicación pide `context␄text`
(el separador es `\x04`), que el endpoint encuentra tal cual.

### Escribir texto traducible <a id="writing-translatable-text"></a>

Escriba frases enteras, con marcadores `{name}` para las partes que cambian:
`t("Delete {count} objects?").replace("{count}", ...)`, nunca
`"Delete " + count + " " + t("objects")`. El orden de las palabras varía entre
idiomas, así que una frase hecha de trozos no se puede traducir. Para una frase
con un enlace o texto en negrita dentro, use `tNodes()`
(`app/src/i18n/tNodes.tsx`), que rellena `{name}` con elementos de React. Para
«this person» / «this family» y frases parecidas según el tipo, use las tablas
de frases completas de `app/src/i18n/typePhrases.ts`.

El texto guardado en una lista o un ajuste y traducido más tarde por
`t(variable)` se marca donde se escribe con `N_("...")`, que devuelve su
argumento sin cambios, como hace el `N_()` de gettext. Las descripciones que se
guardan en el historial de cambios del árbol siguen en inglés, porque todos los
que leen el historial ven el mismo texto.

### Cuando una palabra significa dos cosas <a id="when-one-word-means-two-things"></a>

Los catálogos usan como clave el texto en inglés, así que un mismo texto inglés
no puede tener dos traducciones. Cuando una palabra significa otra cosa en otro
sitio, dé al otro significado un contexto, como hace Gramps con el `msgctxt` de
gettext: `tx("source code", "Code")` en lugar de `t("Code")`. Su entrada en el
catálogo es `context<EOT>text` (con el carácter `\u0004` en medio, que es como
lo guarda un catálogo gettext compilado, así que en los archivos JSON aparece
como `\u0004`). Si no hay texto para ese significado, `tx()` usa el de la
palabra sola, pero nunca el de una palabra de Gramps, porque el texto de Gramps
es para el significado de Gramps.

Dos reglas mantienen esto sencillo:

- **La palabra sola conserva el significado de Gramps.** Si la palabra está en
  `desktopStrings`, el contexto lo recibe el otro significado de la aplicación,
  no al revés. `Code` es el código de lugar de Gramps en el editor de lugares,
  y `tx("source code", "Code")` es el código de un gramplete.
- **Si Gramps tiene un contexto para ese significado, use el suyo.** El tamaño
  de papel «Letter» es `tx("paper size", "Letter")`, y figura en
  `desktopStrings` como `"paper size\u0004Letter"`, así que trae el texto de
  Gramps. Una palabra sola que Gramps guarda únicamente bajo un contexto
  (`Bookmarks`, los nombres de los calendarios, `To Do`) va en
  `desktopContexts`.

`scripts/i18n-extract.mjs` encuentra las llamadas a `tx()` con argumentos
literales, así que la prueba del catálogo también las abarca. **Ayudar a
traducir** enumera cada significado por separado, con su contexto debajo del
inglés, y el archivo que copia tiene una entrada por texto con un `context`
opcional.

### Comprobar que un idioma está completo <a id="checking-a-language-is-complete"></a>

`node scripts/i18n-extract.mjs` enumera todas las cadenas que muestra la
aplicación, encontradas analizando `app/src` (`t("...")`, `N_("...")`,
`tNodes("...")`) y las listas de palabras del editor de relatos en
`packages/story`. El paquete de relatos trae su propio alemán, español, francés
y neerlandés, así que un catálogo no tiene por qué incluir las palabras del
editor de relatos, pero en cualquier otro idioma se toman de él; `--missing de`
enumera las que no tienen alemán (las palabras propias de Gramps se omiten,
porque las traduce el servidor), y `--calls` las llamadas `t(variable)` cuyo
texto tiene que marcarse con `N_()`. `--where de "Clear" "Code"` indica de qué
fuente viene el alemán de cada palabra y qué dice, que es lo que conviene
comprobar antes de citar un rótulo en una página traducida del wiki. Para cada
idioma de `COMPLETE_LANGUAGES`,
`app/src/i18n/__tests__/appCatalogs.test.ts` falla cuando una cadena no tiene
traducción, cuando el catálogo contiene una que la aplicación ya no usa, o
cuando los `{placeholders}` de una traducción no coinciden con los del inglés,
así que una cadena nueva necesita su alemán antes de poder fusionarse.

`app/public/lang/app/en.json` es la plantilla en inglés: todas las claves que
puede contener el catálogo de un idioma (el texto propio de la aplicación, más
las palabras de Gramps de `desktopOverrides`), cada una con el inglés que
muestra. Las herramientas de traducción como Weblate traducen a partir de ella
(como «monolingual base language file», con los catálogos en
`app/public/lang/app/*.json`). La aplicación solo la carga mientras se usa
**Ayudar a traducir**, para reconocer el texto que aún no tiene traducción.
`node scripts/i18n-extract.mjs --template` la vuelve a escribir, y la prueba del
catálogo falla cuando ya no coincide con la aplicación, así que un cambio que
agrega o quita texto incluye la plantilla reescrita.

Las sugerencias del panel **Ayudar a traducir** de la aplicación (véase «Ayudar
con una traducción» en Administración y ajustes) llegan como texto pegado
(guárdelo como archivo `.json`) con el texto en inglés y una redacción mejor.
`node scripts/i18n-extract.mjs --merge FILE... de` (uno o varios archivos)
muestra cada cambio junto al texto que sustituye (y la pantalla donde se hizo,
si el archivo lo dice) y omite lo que no puede entrar. Cuando dos archivos
redactan el mismo texto de forma distinta, no se toma ninguno: figura como
conflicto para que usted lo resuelva. También se omiten el texto que la
aplicación ya no tiene, las palabras propias de Gramps, las redacciones cuyos
`{placeholders}` difieren y lo que ya está al día. No se escribe nada hasta que
se agrega `--write`.

El texto traducido no debe pasarse a minúsculas para mostrarlo
(`t(label).toLowerCase()` dentro de una frase): el alemán escribe los
sustantivos con mayúscula. Use `lowerFirst()` de `i18n.ts`, que no toca el
alemán. `--lowercased` enumera los sitios que lo hacen, y
`app/src/i18n/__tests__/lowercased.test.ts` falla si hay alguno; pasar a
minúsculas solo para comparar texto, o como clave de un Map o Set, está bien.

### Gráfico del estado de las traducciones <a id="translation-status-chart"></a>

`python3 scripts/translation-status.py` cuenta cuánto de cada parte abarca cada
idioma (el texto propio de la aplicación, las palabras de Gramps, las fechas, el
editor de relatos, la Tienda de Grampletes y el wiki) y escribe el gráfico de
Administración y ajustes, `images/translation-status.svg` en el wiki; imprime
los mismos números como tabla. Las cifras de la aplicación vienen de
`node scripts/i18n-extract.mjs --status`; las palabras de Gramps se cuentan en
su catálogo más reciente más los archivos po de una copia vecina `../gramps`,
porque el catálogo omite las palabras que un idioma escribe igual que el inglés.
La cifra del wiki son palabras, no páginas: el `translated-from-sha` de cada
traducción indica la versión inglesa de la que se hizo, que el script busca en
el historial de git del wiki, y los párrafos de la página inglesa actual que no
han cambiado desde entonces cuentan como traducidos. Ejecútelo de nuevo cuando
llegue una traducción, con `--wiki DIR` para una copia del wiki distinta de
`../gramps-connect.wiki`.

### Estilo y glosario del alemán <a id="german-style-and-glossary"></a>

[`docs/Translating-German.md`](https://github.com/dsblank/gramps-connect/blob/main/docs/Translating-German.md)
contiene las reglas que sigue el alemán (tutea con «du» y usa los términos de
Gramps cuando Gramps los tiene) y un glosario de términos. Léalo antes de
escribir o revisar alemán, y complételo cuando una revisión fije un término
nuevo.

### Páginas traducidas del wiki <a id="translated-wiki-pages"></a>

`python3 scripts/sync-wiki-translations.py report` enumera las páginas
traducidas del wiki que están anticuadas respecto a su página inglesa, que nunca
se sellaron o que tienen un esquema de títulos distinto, y termina con 1 si hay
alguna. Después de actualizar una traducción, `stamp PAGE LANG` lo registra.
`--wiki DIR` dirige cualquiera de las dos órdenes a una copia del wiki distinta
de `../gramps-connect.wiki`, como un worktree en una rama de una función.

## Contribuir <a id="contributing"></a>

Las conversaciones tienen lugar en el
[foro Discourse de Gramps](https://gramps.discourse.group/); las
incidencias y pull requests en el
[repositorio de gramps-connect](https://github.com/dsblank/gramps-connect)
son bienvenidas.

## Licencia <a id="license"></a>

AGPL-3.0-or-later, igual que `gramps-web-api` y `gramps-web`.
`packages/gramps-date` traduce código del núcleo de Gramps con licencia
GPL-2.0-or-later a la base de código AGPL-3.0-or-later de este proyecto;
consulte su propio README (y [Arquitectura](Architecture.es#repo-layout))
para ver cómo se combinan esas dos licencias.
