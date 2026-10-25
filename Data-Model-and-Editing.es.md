<!-- translated-from-sha: 7390e6de6388 -->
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

#### Nombres de lugar con fecha <a id="dated-place-names"></a>

El nombre propio (principal) de un lugar puede llevar una fecha y un
idioma, con el mismo editor de fechas que los eventos y las citas. Es lo
que lee la visibilidad por fechas de las superposiciones del mapa (véase
[Mapas](Maps.es#when-an-overlay-appears)).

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

Revertir un cambio significa volver a editar el registro a mano. Vea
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
