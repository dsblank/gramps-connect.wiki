<!-- translated-from-sha: 54717b9cebd7 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Overview) · [Deutsch](Overview.de) · [Français](Overview.fr) · [Nederlands](Overview.nl) · [简体中文](Overview.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Descripción general

Gramps Connect es una forma basada en HTML de trabajar en un árbol
genealógico creado con [Gramps](https://gramps-project.org/), el software
libre de genealogía. Sigue la misma disposición y el mismo vocabulario que
el propio Gramps, así que si ya ha usado Gramps, debería resultarle
familiar y no un programa distinto que tenga que volver a aprender. Dos
cosas lo distinguen: sigue siendo rápido incluso con árboles muy grandes,
y está pensado para que varias personas trabajen en el mismo árbol al
mismo tiempo.

Existe en dos formas. Una versión independiente se ejecuta por completo en
su propio equipo: una verdadera alternativa a Gramps Desktop para el
trabajo diario en su propio árbol, no una vista previa limitada de otra
cosa, y nada de lo que haga en ella se envía a ningún sitio (véase
[Instalación](Installing.es)). Una versión compartida y alojada permite que
toda una familia inicie sesión y trabaje junta en un árbol, que es donde
las funciones de colaboración en vivo que se describen más abajo
demuestran su valor (véase [Despliegue](Deploying.es)). En ambos casos la
interfaz es la misma: la única diferencia es si hay alguien más en el
árbol con usted.

## Trabajar en equipo <a id="working-together"></a>

Varias personas pueden trabajar en un árbol a la vez. Ven los cambios de
los demás en cuanto ocurren, cada registro guarda un historial de quién
cambió qué, y las conversaciones pueden vincularse a los registros de los que
tratan.

Vea [Trabajar en equipo](Working-Together.es) y [Mensajería](Messaging.es).

## Contar la historia familiar <a id="telling-the-story"></a>

Genere un relato de vida editable para cualquier persona o familia,
lleve un blog familiar, compare dos fotos y etiquete a las personas de una
foto para que un clic le lleve a ellas.

Vea [Relatos y fotos](Stories-and-Photos.es).

## Trabajar en una pregunta de investigación <a id="working-on-a-research-question"></a>

El tablero de pruebas es el corcho de un detective para una sola pregunta,
como «¿Quiénes fueron los padres de Ruth Carter?». Fije en él las personas y
los registros relacionados, únalos con hilo, convierta una foto o un
documento en registros que lo citen y guarde cuando el caso se sostenga.
Hasta entonces, nada entra en el árbol.

Véase [Tablero de pruebas](Evidence-Board.es).

## Explorar su árbol <a id="exploring-your-tree"></a>

- **Navegar y buscar.** Profundice desde una lista en todo lo relacionado
  con un registro sin perder su sitio, busque en todo el árbol a la vez y
  cree filtros eligiendo reglas de una lista en lugar de escribir consultas. Vea
  [Búsqueda y filtros](Search-and-Filters.es), y [GOQL](GOQL.es) para el
  lenguaje de consulta que hay detrás.
- **Diagramas.** Diagramas de ascendientes y descendientes, un diagrama en
  abanico que puede sombrear según la duración de la vida y girar, y un
  diagrama de Generaciones que muestra filas completas de hermanos.
  Exporte cualquiera como PNG, JPEG, SVG o PDF. Vea [Diagramas](Charts.es).
- **Mapas.** Vea dónde ocurrieron los eventos, cambie a un mapa histórico,
  dibuje límites y rutas, superponga mapas antiguos al terreno y busque
  lugares en Wikidata. Vea [Mapas](Maps.es).

## Ajustes y administración <a id="settings-and-administration"></a>

El propietario de un árbol define cómo se escriben las fechas, los nombres
y los lugares para todos, gestiona los usuarios y elige los formatos de ID
de Gramps; los ajustes pueden importarse desde Gramps de escritorio.
También puede crear claves de API para otros programas, y el menú Ayuda
tiene información del sistema para informes de errores y este wiki.

Vea [Administración y ajustes](Administration-and-Settings.es).

## Edición <a id="editing"></a>

### Formularios de edición completos <a id="full-editing-forms"></a>

Al hacer clic en el botón de edición de cualquier registro se abre su
formulario de edición completo: una persona, familia, evento, etc. Úselo
para cambiar los datos propios del registro (un nombre, una fecha, una
descripción) o sus conexiones con otros registros, como la relación exacta
de un hijo con sus padres.

### Crear registros nuevos <a id="creating-new-records"></a>

El botón para crear un registro nuevo del tipo que está viendo (una
persona nueva, un lugar nuevo, etc.) está justo al lado de los botones
Editar/Eliminar del registro, así que agregar uno y actuar sobre el que está
viendo están en el mismo sitio.

### Agregar objetos <a id="adding-media"></a>

Un objeto nuevo siempre parte de un archivo. El botón **Agregar objetos** de la lista Objetos, o **Agregar → Agregar objetos…**
desde cualquier sitio, abre el selector de archivos de su equipo, y cada
archivo que elija (puede elegir varios) se convierte en su propio objeto.

También puede soltar archivos en cualquier parte de la aplicación. Se
adjuntan al registro que tiene abierto o seleccionado, o se suman a la
lista Objetos si no hay ninguno.

### Vínculos rápidos con «+» y «−» <a id="quick-links-with--and-"></a>

Para cambios más pequeños y cotidianos, los botones «+» y «−» adjuntan una
cita, una foto o una persona sin abrir un formulario completo, o quitan una
ya vinculada. «+» puede adjuntar un registro existente o crear uno nuevo. En
ambos casos no cambian los datos propios del registro, solo aquello con lo
que está conectado.

El «+» de cada sección está junto a su encabezado (pase el ratón por
encima para ver qué agrega, por ejemplo «Agregar un hijo»), así que un
registro con secciones casi vacías sigue siendo compacto. Las etiquetas
también se muestran en la línea de su encabezado, junto a su propio «+».

### Fusionar duplicados <a id="merging-duplicates"></a>

Seleccione dos registros del mismo tipo y elija Fusionar. Vea
[Modelo de datos y edición](Data-Model-and-Editing.es#merging-duplicate-records)
para saber cómo se resuelven los conflictos.

Todavía no todos los campos de todos los tipos de registro son editables.
Vea [Modelo de datos y edición](Data-Model-and-Editing.es) para saber
exactamente qué se cubre hoy.

## Complementos de la comunidad, escritos y editables en Python <a id="community-add-ons-written-and-editable-in-python"></a>

Junto a las funciones incorporadas hay un catálogo de pequeñas herramientas
que otras personas han escrito y compartido: calculadoras de parentesco,
estadísticas, búsquedas personalizadas y más. Explórelo desde la propia
aplicación e instale, actualice o elimine cualquiera con un clic.

Cada complemento es un programa Python de verdad que se ejecuta en su
navegador, sin instalar nada y sin servidor. Puede abrir el código de
cualquier complemento en la aplicación y cambiarlo, o escribir uno nuevo
desde cero.

Algunos están en un panel bajo una lista y siguen lo que selecciona allí;
otros se ejecutan desde el menú **Grampletes** en su propia ventana, y
pueden seguir ejecutándose minimizados mientras trabaja. Vea
[grampletes](Gramplets.es), y [Escribir grampletes](Writing-Gramplets.es) para
crear los suyos.

## Velocidad <a id="speed"></a>

En cuanto ha visto una parte de su árbol, la aplicación la recuerda, así
que navegar, ordenar y buscar son instantáneos a partir de entonces,
incluso en árboles con decenas de miles de personas. Vea
[Arquitectura](Architecture.es#local-first-cache) para saber cómo lo hace
posible la caché local.

## Todavía en crecimiento <a id="still-growing"></a>

Gramps Connect está en desarrollo activo, y algunas cosas aún no existen.
Vea [Hoja de ruta y limitaciones conocidas](Roadmap.es) para el panorama
completo.

## Parte de la familia Gramps <a id="part-of-the-gramps-family"></a>

Gramps Connect lee y escribe los mismos formatos de archivo que Gramps
Desktop y gramps-web (GEDCOM y Gramps XML), así que un árbol puede pasar
libremente de uno a otro.

![El ecosistema de Gramps](images/gramps-repo-map.svg)
