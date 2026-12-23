<!-- translated-from-sha: fb0f4861f9b0 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Architecture) · [Deutsch](Architecture.de) · [Français](Architecture.fr) · [Nederlands](Architecture.nl) · [简体中文](Architecture.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Arquitectura

Gramps Connect es un frontend de React (`app/`) que se comunica con un
backend `gramps-web-api` a través de su API REST: no bifurca ni sustituye
a `gramps-web-api`, es un cliente distinto para el mismo servidor. Dos
mecanismos permiten que ese frontend resulte rápido y colaborativo a la
vez: una caché local primero (local-first) y una ligera capa de
sincronización en vivo por sondeo, montada sobre un endpoint que
`gramps-web-api` ya incluye.

## Caché local primero <a id="local-first-cache"></a>

Una compilación WASM de SQLite se ejecuta dentro del navegador, reflejando
los datos del servidor en tablas locales y guardándolos en
[OPFS](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system)
(el sistema de archivos privado del propio navegador), de modo que una
visita posterior puede omitir la red por completo. Los datos se obtienen
mediante los endpoints rápidos `/api/<type>/query/` de `gramps-web-api`,
que delegan el trabajo en SQL —los mismos endpoints a los que se compilan
las condiciones de [GOQL](GOQL.es) y las cláusulas `where=` de los
[grampletes](Gramplets.es)—, en lugar de paginar respuestas REST completas
objeto por objeto.

La recompensa es lo que describe la [Descripción general](Overview.es#speed):
una vez que ha visto una parte de su árbol, volver a navegar, ordenar y
buscar en esa parte es instantáneo, incluso en árboles con decenas de miles
de personas, donde este tipo de búsqueda podría tardar más de un minuto
contra un backend REST simple sin índices.

Por eso también la versión de escritorio y un
despliegue real en servidor pueden compartir exactamente el mismo código de
frontend sin casos especiales: a la caché solo le importa que está hablando
con una `/api/` con la forma de `gramps-web-api`, no quién la aloja.

**Cómo decide la caché que está obsoleta**: antes de usar las filas en
caché de una vista, el cliente las comprueba con el servidor
(`cacheMeta.ts`): la URL del backend, el árbol, el usuario y la
disposición de columnas con que se crearon; el nombre y el id de la base
de datos; el número de filas, frente a los recuentos de `/api/metadata/`;
y la entrada más reciente del historial de cambios del árbol, de modo que
una edición en esa tabla desde que se escribió la caché obliga a volver a
descargarla. Cualquier discrepancia descarta la copia en caché y la vuelve
a descargar.

Lo que no puede ver es un cambio que deja todo eso igual: por ejemplo, los
datos del árbol sustituidos en el servidor fuera de la API con el mismo
número de filas. Para eso, **Herramientas → Actualizar caché local…**
descarta la copia de este navegador de cada lista y la vuelve a descargar
(véase
[Administración y ajustes](Administration-and-Settings.es#updating-the-local-cache)).

## Sincronización en vivo <a id="live-sync"></a>

El cliente consulta periódicamente, a intervalos cortos, el endpoint
existente `GET /api/transactions/history/` de `gramps-web-api` (el
registro de auditoría/deshacer de ediciones de objetos que ya incluye, no
algo agregado para esto). Por cada objeto que ese endpoint indica como
modificado, Gramps Connect vuelve a obtenerlo y actualiza solo esa fila en
la caché local.

Es deliberadamente simple: no hace falta ninguna conexión persistente al
estilo WebSocket ni captura de cambios específica de Postgres, solo un
`GET` autenticado normal con un temporizador, así que funciona con
*cualquier* backend `gramps-web-api`, no solo con uno basado en Postgres.
Así es como funciona en realidad que «otra persona corrige una fecha y su
pantalla se actualiza sola» (véase la
[Trabajar en equipo](Working-Together.es#changes-appear-as-they-happen)), y también es como los
[entornos de prueba de desarrollo](Development.es#dev-fixtures) pueden
ejercitar la sincronización sin necesitar una instancia real de Postgres:
incluso los que usan SQLite simple la admiten, porque es solo un sondeo.

Lo que la sincronización en vivo *todavía* no hace: no hay capa de
presencia (quién está viendo o editando qué en este momento) ni un
navegador de historial para el usuario; véase
[Hoja de ruta y limitaciones conocidas](Roadmap.es).

## Organización del repositorio <a id="repo-layout"></a>

- **`app/`**: el cliente React de producción: las diez vistas de tipos de
  objeto (persona, familia, evento, lugar, repositorio, fuente, cita,
  objeto (archivo multimedia), nota, etiqueta; véase
  [Modelo de datos y edición](Data-Model-and-Editing.es)), el filtrado con
  `where_expr`/GOQL, una caché SQLite WASM guardada en OPFS y la
  sincronización en vivo, detrás de una capa de almacén basada en
  `useSyncExternalStore` (`app/src/store/`) con `@tanstack/react-virtual`
  para el desplazamiento.
- **`dev-fixtures/`**: backends `gramps-web-api` reales contra los que
  ejecutar `app/` localmente; no forman parte del producto distribuido,
  simplemente hacen posible el desarrollo local sin configurar un servidor
  a mano. Consulte [Desarrollo](Development.es#dev-fixtures) para ver las tres
  variantes (`layer2-local-cache/api-fixture`, `api-fixture-example` y
  `layer3-sync/api-fixture`) y para qué sirve cada una.
- **`packages/gramps-date/`**: una adaptación a TypeScript del modelo
  `Date` de Gramps, la conversión de calendarios y la presentación de
  fechas según la configuración regional, usada por `app/` para poder
  mostrar, analizar o construir una estructura `Date` de Gramps sin un
  lento viaje de ida y vuelta por objeto a través del presentador de
  fechas en Python del propio Gramps para cada fila de una tabla. Abarca
  los diez calendarios de Gramps (incluidos los calendarios lunares
  chino, coreano y vietnamita de Gramps 6.2), la introducción y
  validación estructurada de fechas, y la presentación y el análisis de
  fechas de Gramps en los 43 idiomas de fecha de Gramps (el inglés
  incorporado, el resto cargado bajo demanda), con sus cadenas generadas a
  partir de un Gramps real mediante su `scripts/generate_gramps_locales.py`.
  Es una traducción de Python a TypeScript de los propios
  `gramps/gen/lib/date.py`/`gcalendar.py`/`_datedisplay.py`/
  `_dateparser.py` del núcleo de Gramps, contrastada en su conjunto de
  pruebas con la salida del propio Gramps y con los conjuntos de fechas
  de sus pruebas unitarias; los errores de Gramps que corrige en lugar de
  copiarlos se enumeran en su `GRAMPS_BUGS.md`. Consulte su README para
  conocer toda la historia de su procedencia y su licencia (es código
  GPL-2.0-or-later incorporado a este proyecto AGPL-3.0-or-later, igual
  que ya hace la adaptación `gcalendar.js` de gramps-web).
- **`packages/story/`**: un submódulo git de
  [gramps-connect-stories](https://github.com/dsblank/gramps-connect-stories):
  el formato portátil `.story.zip` para relatos (especificación, JSON Schema,
  ejemplos) y el paquete `@gramps-connect/story`, que lo lee, lo escribe y lo
  valida. Sus cambios se confirman en ese repositorio y luego se recogen aquí
  confirmando el puntero actualizado del submódulo. Véase
  [Relatos y fotos](Stories-and-Photos.es).
- **`standalone/`**: la compilación de gramps-connect-desktop basada en
  PyInstaller: un lanzador en Python (`launcher.py`) que empaqueta el
  frontend compilado de `app/` con `gramps-web-api` y SQLite en una única
  aplicación con ventana nativa (o, en su defecto, en el navegador).
  Véase [Instalación](Installing.es).
- **`deploy/`**: los despliegues en contenedores: el conjunto multiusuario
  (`app/` + `gramps-web-api` + Postgres + Caddy + Redis/Celery) y tiny-host,
  todo en un solo contenedor con SQLite. Véase
  [Despliegue](Deploying.es).
- **`gramplet_examples/`** y **`gramplet-store/`**: grampletes de ejemplo
  y el contenido fuente del catálogo de la tienda de grampletes incorporada
  en la aplicación. Véase [grampletes](Gramplets.es).

Un espacio de trabajo npm en la raíz (`packages/*`, `app`) une `app/`,
`packages/gramps-date` y `packages/story` como dependencias reales del
espacio de trabajo.
Los endpoints rápidos `/query/` de los que depende `app/` están en el
propio `gramps-web-api` (un repositorio aparte, ampliado en el sitio y
compatible con versiones anteriores) mediante
[gramps-object-query-language](https://github.com/dsblank/gramps-object-query-language),
la implementación de GOQL, no en este repositorio.

## Los complementos ejecutan Python en el navegador <a id="add-ons-run-python-in-the-browser"></a>

Los [grampletes](Gramplets.es) —los complementos de la aplicación— se ejecutan
con [Pyodide](https://pyodide.org/) (CPython compilado a WebAssembly)
directamente en la pestaña del navegador, sobre wheels compiladas
localmente de `gramps.gen.lib` (el propio modelo de datos de Gramps, de
modo que el código Python de un gramplete ve objetos
`Person`/`Family`/... reales, no una reimplementación). Nada se ejecuta en
el servidor y no se instala nada en su equipo; consulte
[Desarrollo](Development.es#building-gramplet-wheels) para ver cómo se
compilan esas wheels, y [grampletes](Gramplets.es) para ver cómo se compone la
API aislada (`people()`, `filter()`, `db`, `row()`, `html()`, ...).
