<!-- translated-from-sha: 41de42d8be69 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Data-Model-and-Editing) · [Deutsch](Data-Model-and-Editing.de) · [Français](Data-Model-and-Editing.fr) · [Nederlands](Data-Model-and-Editing.nl) · [简体中文](Data-Model-and-Editing.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Modelo de datos y edición

Gramps Connect trabaja con el mismo modelo de objetos que el propio
Gramps. Hay diez tipos de registro, cada uno con su propia vista de lista,
su propio cuadro de búsqueda (texto simple por defecto, o [GOQL](GOQL.es)
mediante una casilla) y su propio endpoint REST en `gramps-web-api`:

| Tipo | Vista de lista | Endpoint de consulta |
|---|---|---|
| Persona | Personas | `/api/people/query/` |
| Familia | Familias | `/api/families/query/` |
| Evento | Eventos | `/api/events/query/` |
| Lugar | Lugares | `/api/places/query/` |
| Repositorio | Repositorios | `/api/repositories/query/` |
| Fuente | Fuentes | `/api/sources/query/` |
| Cita | Citas | `/api/citations/query/` |
| Objeto multimedia | Objetos | `/api/media/query/` |
| Nota | Notas | `/api/notes/query/` |
| Etiqueta | Etiquetas | `/api/tags/query/` |

Como un árbol puede pasar libremente entre Gramps Desktop, gramps-web y
Gramps Connect (véase la
[Descripción general](Overview.es#part-of-the-gramps-family)), estos son
exactamente los tipos de registro y los campos que ya contienen Gramps XML
y GEDCOM: Gramps Connect no añade ni quita ninguno.

## Navegación <a id="browsing"></a>

Elija un registro de una lista y todo lo relacionado con él (eventos,
familia, fotos, notas, fuentes) aparece a su lado. Haga clic en
cualquiera de ellos y sus propios detalles se abren debajo, mientras la
lista y su selección original permanecen donde estaban, por mucho que
profundice (véase [Búsqueda y filtros](Search-and-Filters.es#drilling-down-without-losing-your-place)).

### Marcar un registro <a id="bookmarking-a-record"></a>

La estrella junto al nombre de un registro lo añade a los marcadores
compartidos de Gramps del árbol, que muestra **Ver → Marcadores**.
Cambiarla requiere permiso para editar el árbol (véase
[Búsqueda y filtros](Search-and-Filters.es#bookmarks)).

### Buscar en otros sitios web de genealogía <a id="searching-other-genealogy-websites"></a>

La página de una persona tiene un botón **Búsqueda externa** junto a
Mapa, Cronología y Diagramas. Abre una lista de sitios web, cada uno un
enlace que abre en una pestaña nueva los resultados de búsqueda de ese
sitio para esta persona:

- colecciones de registros: FamilySearch, Ancestry, MyHeritage y
  Findmypast
- árboles compartidos: WikiTree, Geni y Geneanet
- tumbas: Find A Grave y BillionGraves
- libros y el resto de la web: búsquedas de texto completo en los libros
  escaneados de Internet Archive y HathiTrust (directorios, historias
  locales y familiares), y Google

Cada sitio indica si sus registros están abiertos a todos, requieren una
cuenta gratuita o una suscripción.

La parte superior del diálogo muestra lo que se va a buscar: el nombre y
el apellido de la persona, los años de nacimiento y defunción, y el lugar
de nacimiento (o el de defunción si no hay lugar de nacimiento). Haga clic
en **Editar** para cambiar cualquiera de ellos solo para esta búsqueda,
por ejemplo para probar otra grafía o quitar un lugar erróneo. El registro
de la persona no cambia. Al buscar, estos datos se envían al sitio en el
que hace clic, como parte del enlace.

**Personalizar…** le permite desactivar los sitios que no usa y añadir
los suyos. Un buscador personalizado es un nombre más una URL de búsqueda
con marcadores como `{{name_surname}}` o `{{birth_year}}`. Haga clic en
un marcador para insertarlo, y use **Probar con esta persona** para
comprobar el enlace antes de añadirlo. Los marcadores son los mismos que
los de Gramps Web, así que una URL personalizada de allí funciona aquí
sin cambios. Estas preferencias se guardan solo en su navegador, sin
compartirse con otros usuarios ni con otros dispositivos.

### Sitios regionales sugeridos <a id="suggested-regional-sites"></a>

La lista principal solo tiene sitios que cubren todo el mundo.
**Personalizar…** también ofrece algunos regionales en **Sitios
sugeridos**: CompGen (Alemania), Open Archives (Países Bajos y Bélgica) y
los avisos familiares de Trove (Australia). **Añadir** coloca uno en la
lista junto a sus buscadores personalizados, y quitarlo de ahí hace que
vuelva a estar disponible para añadir.

## Edición <a id="editing"></a>

![Editar a Jorge VI en su formulario completo: abrir «Details», añadir un enlace web a Wikipedia y guardar; luego abrir «History», donde la entrada más reciente muestra el enlace añadido](images/editing.gif)

### Formularios de edición completos <a id="full-editing-forms"></a>

Al hacer clic en el botón de edición de cualquier registro se abre su
formulario de edición completo, para los datos propios del registro (un
nombre, una fecha, una descripción) o sus conexiones con otros registros:
por ejemplo, la relación exacta de un hijo con sus padres.

### Vínculos rápidos con «+» y «−» <a id="quick-links-with--and-"></a>

Para cambios más pequeños y cotidianos, los botones «+» y «−» son un
atajo: adjunte una cita, foto o persona existente sin abrir un formulario
completo, o quite una ya vinculada. Solo cambian aquello con lo que está
conectado un registro, no sus propios datos.

El «+» de cada sección está justo al lado de su encabezado (pase el ratón
por encima para ver qué añade, por ejemplo «Añadir un hijo»), así que un
registro con secciones casi vacías sigue siendo compacto. Las etiquetas
también se muestran en la línea de su encabezado, junto a su propio «+».

### Tipos de enlace web <a id="web-link-types"></a>

La casilla Tipo de un enlace web sugiere los tipos de enlace integrados de
Gramps: "E-mail", "Web Home", "Web Search" y "FTP". Haga clic en la casilla
vacía para verlos todos, o empiece a escribir para acotarlos.

Puede seguir escribiendo su propia etiqueta, que se guarda como tipo
personalizado. Si deja la casilla vacía, el enlace se guarda como
"Unknown", el valor predeterminado del propio Gramps.

## Lo que hoy es totalmente editable <a id="whats-fully-editable-today"></a>

Los registros de **Persona** y **Familia** son los más completos, con una
excepción notable: las ordenanzas SUD son totalmente de solo lectura, sin
editar, añadir ni desvincular.

## Lo que es parcialmente editable, por tipo <a id="whats-partially-editable-by-type"></a>

### Lugar <a id="place"></a>

#### Lugares contenedores desde Wikidata <a id="enclosing-places-from-wikidata"></a>

La jerarquía de lugares contenedores de un lugar puede rellenarse con una
búsqueda en Wikidata: busque por nombre, confirme una coincidencia, y se
crea o vincula la cadena ciudad/condado/estado/país, cada nivel con sus
propias coordenadas. Todavía no hay forma de añadir, quitar o reordenar a
mano un lugar contenedor, independientemente de Wikidata.

#### Tipos de lugar <a id="place-types"></a>

El campo Tipo de cada nivel también se deduce de Wikidata, a partir de una
tabla de unas 2700 clases de divisiones administrativas y asentamientos de
la mayoría de los países (no solo la estructura estadounidense de
ciudad/condado/estado/país). Una clase no reconocida deja Tipo vacío en la
pantalla de confirmación para que lo rellene a mano.

#### Títulos de los lugares buscados <a id="titles-for-looked-up-places"></a>

Cada nivel que crea la búsqueda recibe su propio nombre y un título
escrito en el formato de lugar activo del árbol. Vea
[Mapas](Maps.es#names-and-titles-from-wikidata) para saber cómo se eligen los
nombres, los títulos y sus idiomas.

#### Títulos de lugar en los que se puede buscar <a id="place-titles-you-can-search"></a>

Un lugar tiene un **Nombre** («Indianapolis») y un **Título** guardado
(«Indianapolis, Marion County, Indiana, United States»). El editor de
lugares muestra ambos. La tabla de Lugares muestra el título guardado, y
su cuadro de búsqueda busca en él, así que una búsqueda de «Marion»
encuentra todos los lugares cuyo título dice Marion County, y la lista
muestra por qué coincidió cada uno.

El botón **Reconstruir** del campo Título vuelve a escribir el título en
el formato de lugar activo (véase **Preferencias**) a partir del nombre y
sus lugares contenedores. Úselo después de mover un lugar a otro lugar
contenedor, o para un título anterior a la jerarquía del lugar. Aparece en
gris mientras la lista de lugares aún se está cargando, y cuando el título
ya está al día.

Escribir un nombre nuevo reconstruye el título por usted, siempre que el
título siguiera al nombre: vacío, el nombre sin más o un título
reconstruido. Un título que haya escrito usted se deja como está. El
nombre en sí sigue siendo solo el nombre propio del lugar, para que los
títulos automáticos de otros sitios no repitan los lugares contenedores.

#### Añadir un lugar nuevo <a id="adding-a-new-place"></a>

El editor de un lugar totalmente nuevo pregunta primero si añadirlo
manualmente o desde Wikidata, en lugar de mostrar la búsqueda como un
campo más entre los manuales. Un lugar ya guardado que se vuelve a editar
conserva la búsqueda como un simple botón para completar datos.

#### Contornos de Wikidata <a id="outlines-from-wikidata"></a>

La misma búsqueda también puede obtener un contorno de Wikidata (una
casilla en la pantalla de confirmación, activada por defecto), para cada
nivel recién creado *y* para el lugar que se añade. El mapa muestra
entonces el límite real del lugar en lugar de solo un alfiler en sus
coordenadas.

El contorno se adjunta igual que una forma dibujada a mano en el mapa, así
que después puede editarse o quitarse desde la vista Multimedia como
cualquier otro adjunto. Se colorea según el tipo de lugar y su ID de
Wikidata, para que no todos los lugares tengan el mismo relleno. Los
niveles de la jerarquía que ya existían, o que se reutilizaron, no reciben
uno.

Volver a buscar el mismo lugar no añade una segunda copia de su
contorno: si el lugar ya tiene el contorno de ese elemento de Wikidata, se
conserva tal cual (incluidos los cambios que le haya hecho) y no se
descarga uno nuevo.

#### Nombres de lugar con fecha <a id="dated-place-names"></a>

El nombre propio (principal) de un lugar puede llevar una fecha y un
idioma, con el mismo editor de fechas que los eventos y las citas. Es lo
que lee la visibilidad por fechas de las superposiciones del mapa (véase
[Mapas](Maps.es#when-an-overlay-appears)).

#### Comprobar las coordenadas mientras escribe <a id="checking-coordinates-as-you-type"></a>

Los cuadros Latitud y Longitud se comprueban mientras escribe, de la
misma forma en que los lee el mapa (véase
[Mapas](Maps.es#coordinates-in-any-gramps-format)). Bajo un valor que puede
leer, una línea pequeña lo muestra en decimal, como `= 42.698611° N`. La
letra ahí es siempre la inglesa, así que una letra de dirección escrita en
el idioma equivocado se nota enseguida: p. ej. una `O` alemana (este)
se previsualiza como `E`.

Un valor que no puede leer se marca en rojo con unos cuantos formatos de
ejemplo, y rellenar solo uno de los dos cuadros indica que el lugar
necesita ambos para aparecer en el mapa. Como en Gramps de escritorio, un
valor en rojo se puede guardar igualmente, para que corregir otro campo de
un lugar con coordenadas importadas defectuosas no quede bloqueado.

#### Pegar coordenadas desde un sitio de mapas <a id="pasting-coordinates-from-a-map-site"></a>

Pegar un par «latitud, longitud», tal como lo copian Google Maps u
OpenStreetMap (`42.69861, 2.89556`), en cualquiera de los dos cuadros
rellena ambos. Lo que no sea un par se pega con normalidad. Un único
valor con coma decimal como `42,5` se deja tal cual en lugar de dividirse
en latitud 42 y longitud 5.

#### Lo que aún falta <a id="still-missing"></a>

- Nombres alternativos: la lista `alt_names` de un lugar se muestra en
  solo lectura, sin forma de añadir, editar o quitar entradas. Cada
  entrada es un nombre con su propia fecha e idioma, por ejemplo para
  registrar un nombre antiguo y la época en que se usó.
- Ubicaciones históricas.
- Código.

### Nota <a id="note"></a>

Falta: el formato del texto y los enlaces (las notas son solo texto
plano), y el indicador de formato (Fluido/Formateado).

### Multimedia <a id="media"></a>

#### Lo que se puede editar <a id="what-you-can-edit"></a>

La descripción, la fecha y la privacidad se editan con un botón Editar. El
archivo en sí, su tipo y su suma de comprobación siguen siendo los que el
servidor obtuvo de la subida. Los atributos, citas, notas y etiquetas se
editan con las mismas secciones de registros relacionados que usan los
demás tipos de registro.

#### Ver archivos en el navegador <a id="viewing-files-in-the-browser"></a>

Las fotos se abren a tamaño completo al hacer clic. Un elemento de
Multimedia (o de Salida) cuyo archivo es un PDF, vídeo, audio, SVG o un
formato de texto (HTML, JSON, texto plano, CSV, GEDCOM, KML/XML, ...)
tiene en su lugar un botón Ver, que abre el archivo en el navegador en
lugar de obligar a descargarlo.

Las vistas previas HTML se muestran aisladas (sin scripts), de modo que el
formato de un informe generado se ve sin ejecutar nunca nada de su
contenido. Eso sí, los recursos enlazados por ruta relativa no se cargan,
ya que solo está disponible ese archivo, no una carpeta con sus vecinos.

#### Descargar un archivo <a id="downloading-a-file"></a>

Cada objeto multimedia tiene un botón Descargar junto a Ver, también los
archivos que el navegador no puede mostrar en absoluto, como un zip, donde
es la única forma de obtener el archivo. Los elementos de Salida conservan
su propio botón Descargar en la parte superior del panel, que entonces
pregunta si se quiere conservar el archivo generado.

El visor de fotos a pantalla completa y el visor de archivos también
tienen un botón Descargar en la esquina superior derecha, junto al botón
de cerrar. Guarda el archivo que ya está en pantalla, así que nada se
descarga dos veces.

El archivo se guarda con su nombre original: el nombre que se le dio a un
informe o exportación generados, si no el nombre propio del archivo según
su ruta guardada (sin carpetas), y si no el handle del registro.

## Trabajar con muchos registros <a id="working-with-many-records"></a>

### Seleccionar varios registros <a id="selecting-several-records"></a>

Haga clic en una fila para seleccionarla. Ctrl/Cmd+clic añade o quita
una fila más, y Mayús+clic selecciona todas las filas entre la última en
la que hizo clic y esta, por muy separadas que estén. Si se detiene un
momento sobre la lista, aparece un recordatorio de esto.

Con dos filas seleccionadas, el panel derecho muestra ambas una al lado
de la otra, con Fusionar, Eliminar y Etiqueta encima. Con tres o más,
enumera lo seleccionado (los 100 primeros y luego cuántos más) con
Eliminar y Etiqueta. Cada uno se nombra como en su propio encabezado: una
persona por su nombre, un evento por su tipo y fecha (p. ej.
«Nacimiento: 1990»).

### Seleccionar todo lo que muestra una lista <a id="selecting-everything-a-list-shows"></a>

Ctrl/Cmd+A (cuando no está escribiendo en un cuadro) selecciona todas
las filas de la lista: todo lo que muestra su búsqueda o filtro actual, o
la lista entera si no hay ninguno. En una lista grande que todavía se
está cargando, el panel muestra «Seleccionando… 12.000 de 48.000» y la
selección se completa cuando han llegado todas las filas.

Así se elimina o etiqueta todo lo que encuentra un filtro: filtre, pulse
Ctrl/Cmd+A y luego Eliminar o Etiqueta.

### Eliminar muchos registros <a id="deleting-many-records"></a>

El diálogo indica cuántos registros va a eliminar. Para más de 500,
primero le pide su contraseña (salvo que haya iniciado sesión en los
últimos 15 minutos aproximadamente) como protección contra borrar el
conjunto equivocado por error, p. ej. un Ctrl/Cmd+A con el filtro
equivocado.

Una eliminación grande muestra su progreso y no se puede cerrar hasta que
termina. En Gramps Web API 3.25.0 o posterior se ejecuta en el servidor
como un único cambio. En servidores más antiguos va en lotes de 500, así
que si algo falla a medio camino, el diálogo dice cuántos se han
eliminado ya y la lista muestra lo que queda.

Al eliminar lugares, cualquier lugar que contuvieran se vuelve a enlazar
al lugar más cercano que siga existiendo, por muchos que se eliminen a la
vez.

Como cualquier eliminación,
[no se puede deshacer desde Gramps Connect](#no-undo-yet).

### Etiquetar muchos registros <a id="tagging-many-records"></a>

El etiquetado añade la etiqueta a cada registro seleccionado de uno en
uno. Para más de 50, el diálogo muestra cuántos van hechos y tiene un
botón Cancelar; lo que ya se ha etiquetado sigue etiquetado.

## Fusionar registros duplicados <a id="merging-duplicate-records"></a>

Todos los tipos de registro salvo Etiqueta pueden fusionarse: seleccione
dos registros del mismo tipo (ctrl/cmd+clic en una lista) y después
Fusionar.

### Qué registro se conserva <a id="which-record-survives"></a>

Elija cuál se conserva. Se mantienen sus campos definitorios (nombre,
título, fecha, etc., según el tipo) y se descartan los del otro, mientras
que lo que tiene forma de lista, como notas, citas, multimedia y
atributos, se combina de ambos.

### Referencias al registro fusionado <a id="references-to-the-merged-record"></a>

Todas las demás referencias al registro que no se conserva se redirigen al
que sí se conserva, antes de eliminarlo.

### Familias con padres distintos <a id="families-with-different-parents"></a>

Familia es el único tipo cuyos dos registros pueden discrepar en un
progenitor. Cuando ocurre, se le pregunta, por función (padre/madre), qué
lado conservar.

### Fusionar etiquetas <a id="merging-tags"></a>

Gramps no tiene forma de fusionar etiquetas, así que la aplicación lo hace
por su cuenta: todo lo etiquetado con la etiqueta descartada pasa a
llevar la que se conserva, y la descartada se elimina después.

## Ver el historial de ediciones <a id="viewing-edit-history"></a>

Cada registro tiene un botón Historial junto a sus enlaces de
Mapa/Cronología/Grafo. Abre un registro de los cambios de ese registro
(quién hizo cada uno, cuándo, y si fue un alta, una modificación o un
borrado), del más reciente al más antiguo, página a página.

Haga clic en cualquier entrada para ver exactamente qué cambió: una
comparación antes/después campo por campo, no solo el hecho de que algo
cambió.

Es el complemento a posteriori de la sincronización en vivo (véase
[Arquitectura](Architecture.es#live-sync)), que solo muestra las ediciones a
medida que llegan. Ambos leen del mismo registro de transacciones de
`gramps-web-api`.

### Elementos añadidos y eliminados <a id="added-and-removed-items"></a>

Cuando una edición añade un elemento completo a una lista o elimina uno (un
enlace web, un atributo, una dirección, una referencia a un evento), la
comparación muestra ese elemento en una sola línea con sus campos rellenados,
por ejemplo `path: https://en.wikipedia.org/wiki/George_VI, desc: Wikipedia`.

Los campos vacíos se omiten, los tipos y las fechas se muestran por su
nombre, y un elemento privado aparece marcado como privado.

### Todavía no hay deshacer <a id="no-undo-yet"></a>

Revertir un cambio significa volver a editar el registro a mano. Un
registro eliminado tampoco se puede recuperar desde Gramps Connect. El
servidor sigue guardando cada cambio, eliminaciones incluidas, en el
historial del árbol, y por eso los diálogos de eliminación dicen «Esto no
se puede deshacer desde aquí». Vea
[Hoja de ruta y limitaciones conocidas](Roadmap.es) para saber cómo va.

## Carencias generales <a id="cross-cutting-gaps"></a>

### Los campos GrampsType son sobre todo texto libre <a id="grampstype-fields-are-mostly-free-text"></a>

El tipo de relación de una familia y el tipo y el origen de un nombre
tienen una lista desplegable con los valores integrados de Gramps, y el
tipo de un enlace web sugiere sus tipos integrados sin dejar de aceptar
una etiqueta propia (véase [Tipos de enlace web](#web-link-types)). Los
demás campos GrampsType, entre ellos el tipo de un atributo, son texto
plano, todavía sin sugerencias ni validación.

### Las ediciones simultáneas se detectan, no se fusionan <a id="concurrent-edits-are-caught-not-merged"></a>

Si un registro cambió en el servidor después de que abriera su formulario
de edición (otra persona, u otra pestaña suya), el guardado se rechaza con
un error en lugar de sobrescribir sin avisar el cambio ajeno. Todavía no
hay forma de ver qué cambió ni de fusionar las dos ediciones; tiene que
volver a abrir el formulario y rehacer la suya.

Vea [Hoja de ruta y limitaciones conocidas](Roadmap.es) para saber en qué
punto está el trabajo sobre esto.
