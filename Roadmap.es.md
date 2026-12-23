<!-- translated-from-sha: f156c4becd2d -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Roadmap) · [Deutsch](Roadmap.de) · [Français](Roadmap.fr) · [Nederlands](Roadmap.nl) · [简体中文](Roadmap.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Hoja de ruta y limitaciones conocidas

Gramps Connect está en desarrollo activo. Esta página es un relato honesto
de lo que todavía no está, extraído de la propia lista de tareas pendientes
del proyecto: útil para decidir si ya cubre lo que necesita, o para elegir
dónde contribuir.

## Las mayores carencias hoy <a id="biggest-gaps-today"></a>

- **La edición no está completa.** Las ordenanzas SUD de
  personas y familias todavía son de solo lectura. Consulte [Modelo de datos y edición](Data-Model-and-Editing.es)
  para ver el desglose completo, tipo por tipo.

La fusión de registros duplicados está disponible para todos los tipos
excepto Etiqueta (que se fusiona en el cliente); véase
[Modelo de datos y edición](Data-Model-and-Editing.es#merging-duplicate-records).

## Arquitectura y dirección del producto <a id="architecture-and-product-direction"></a>

- **Una capa de presencia** (quién está viendo o editando qué en este
  momento) está prevista como un mecanismo deliberadamente efímero, en
  memoria/Redis, separado de la ruta de sincronización duradera basada en
  el historial de transacciones que se describe en
  [Arquitectura](Architecture.es#live-sync).
- **La experiencia de fusión/conflictos** ante ediciones realmente
  simultáneas del mismo objeto es una cuestión de diseño abierta, aún sin
  resolver; el entorno de prueba `dev-fixtures/layer3-sync/` (véase
  [Desarrollo](Development.es#dev-fixtures)) existe precisamente para
  ejercitar este escenario. Al guardar, ahora se detecta si un registro
  cambió en el servidor desde que se abrió su formulario de edición y se
  rechaza sobrescribirlo (véase
  [Modelo de datos y edición](Data-Model-and-Editing.es#cross-cutting-gaps)),
  pero eso es *detección* de conflictos, no resolución: todavía no hay
  forma de ver las dos versiones lado a lado ni de fusionarlas.
- **Una carencia de delegación de filtros en `gramps-web-api`**: el
  endpoint más antiguo `GrampsObjectsResource.get()` sigue cargando
  incondicionalmente todos los objetos antes de aplicar
  `filter`/`rules`/`gql`/`oql`, un problema de rendimiento conocido en
  árboles muy grandes. Un endpoint más nuevo, `ObjectQueryResource` (del
  que dependen los propios endpoints `/query/` de Gramps Connect y
  [GOQL](GOQL.es)), ya delega realmente en SQL por otra ruta de código; si
  eso hace innecesario corregir el endpoint antiguo sigue siendo una
  cuestión abierta.

## Ideas de funciones y pendientes <a id="feature-ideas-and-backlog"></a>

- Admitir más tipos de complementos de Gramps además de los grampletes:
  herramientas, informes.
- Generar formularios PDF (necesitaría un importador de PDF).
- Trasladar el proyecto a la organización `gramps-project` de GitHub;
  entre otras cosas, esto podría abrir la puerta a traducciones mediante
  la infraestructura de Weblate que ya tiene Gramps.
- Elementos visitados recientemente.
- **Deshacer eliminaciones más tarde.** La mayoría de los cambios se pueden
  deshacer desde el aviso que aparece justo después o desde el Historial de
  un registro (véase
  [Modelo de datos y edición](Data-Model-and-Editing.es#undoing-a-change-from-history)),
  pero un registro eliminado no tiene Historial del que partir, así que una
  eliminación múltiple, o una cuyo aviso ya desapareció, todavía no se puede
  deshacer. Para eso hace falta una lista de cambios de todo el árbol.
- Enlaces `<a href>` reales para la navegación dentro de la aplicación (el
  título de un registro, «Abrir en su página de lista», ...) en lugar de
  los clics con aspecto de botón de hoy, para que funcionen el clic
  derecho nativo del navegador «Abrir en una pestaña nueva» y el clic
  central: útil para comparar dos registros lado a lado.
- Un vínculo real, a nivel de Gramps, entre una capa de imagen
  sobre el mapa y el lugar al que está asociada. Hoy el KML de la
  capa incrusta el identificador interno de la imagen de origen de una forma
  interna de la aplicación que el propio Gramps no puede ver, así que no
  aparecerá en una búsqueda de «referenciado por» y la herramienta de
  eliminar objetos no utilizados de Gramps de escritorio no sabrá que
  están relacionados; si la imagen se desvincula más tarde de todo lo
  demás que la referencia, la capa se rompería sin aviso.
- La edición de nombres alternativos de Lugar (véase
  [Modelo de datos y edición](Data-Model-and-Editing.es#whats-partially-editable-by-type))
  también permitiría que la visibilidad por fechas de una capa
  del mapa se leyera de un nombre alternativo concreto en lugar de exigir
  un registro de lugar distinto por época; hoy, dos capas con
  distintos rangos de fechas en el mismo punto físico necesitan cada una
  su propio lugar, ya que la fecha de un lugar está en su nombre
  (principal).

- En el [tablero de pruebas](Evidence-Board.es): una hoja de indicios que date
  una foto por lo que se ve en ella (el tipo de foto, la ropa, los coches);
  importar un expediente descargado; conversar sobre una sola tarjeta;
  soltar un escaneo directamente en el tablero; «¿Cómo lo sabe?» desde una
  tarjeta sin probar; y una barra lateral que funcione en un teléfono.

## CI y control de compilaciones <a id="ci-and-build-gating"></a>

Ahora se ejecuta un flujo de trabajo `CI` en cada push y pull request:
pruebas, comprobación de tipos y una compilación, de modo que un commit
roto se detecta automáticamente en lugar de depender de que alguien
ejecute todo esto a mano. `build-docker.yml` y `build-standalone.yml`
siguen siendo de activación manual (necesitan subir imágenes a un
registro o runners específicos de cada plataforma, y no vale la pena
gastarlos en cada commit). Todavía no hay ningún linter (ESLint/Prettier)
configurado en el repositorio; si agregar uno se sigue como trabajo
pendiente. Consulte [Desarrollo](Development.es#testing) para ver los
comandos de pruebas y de comprobación de tipos que ejecuta la CI.

## Dónde vive esta lista <a id="where-this-list-lives"></a>

Esta página es una instantánea. La versión de referencia, actualizada de
forma continua, es `TODO.md` en el
[repositorio de gramps-connect](https://github.com/dsblank/gramps-connect):
consúltela allí (y en el gestor de incidencias del repositorio) para
conocer el estado actual antes de suponer que algo de esta lista sigue
pendiente.
