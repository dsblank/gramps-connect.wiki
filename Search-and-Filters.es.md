<!-- translated-from-sha: cd5b671ae5cc -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Search-and-Filters) · [Deutsch](Search-and-Filters.de) · [Français](Search-and-Filters.fr) · [Nederlands](Search-and-Filters.nl) · [简体中文](Search-and-Filters.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Búsqueda y filtros

Cómo encontrar cosas en su árbol: recorrer registros relacionados, buscar
y crear filtros sin aprender un lenguaje de consulta.

## Profundizar sin perder su sitio <a id="drilling-down-without-losing-your-place"></a>

Elija una persona (o familia, lugar, evento...) de una lista, y todo lo
relacionado con ella aparece al lado: sus eventos, familia, fotos, notas y
fuentes. Haga clic en cualquiera de ellos y sus detalles se abren debajo,
mientras la lista y su selección original se quedan exactamente donde
estaban, por mucho que profundice.

### Atrás y Adelante <a id="back-and-forward"></a>

Las dos flechas junto al nombre Gramps Connect en la parte superior de
cada página recorren hacia atrás y hacia adelante los sitios por los que
ha pasado: cada registro que eligió, cada lista a la que cambió y cada
mapa, cronología, diagrama o página de búsqueda que abrió. Aparecen en
gris cuando no hay adónde ir.

Siguen el mismo historial que los botones Atrás y Adelante del propio
navegador, así que funciona cualquiera de los dos. La diferencia es que
la flecha Atrás de la aplicación se detiene en la primera página que abrió
en Gramps Connect en lugar de sacarle del sitio. En la aplicación de
escritorio, que no tiene barra de herramientas del navegador, estas
flechas son la forma de volver atrás.

## Buscar en todo el árbol <a id="searching-the-whole-tree"></a>

Un único cuadro de búsqueda busca en todos los tipos de registro
(personas, familias, eventos, lugares, fuentes) a la vez. Los resultados se
presentan como los de un buscador, ordenados por lo bien que encaja cada
uno, con un fragmento de contexto.

### El menú Ver <a id="the-view-menu"></a>

**Ver → Buscar en todo** es el primer elemento del menú Ver. Debajo
están las formas de volver a registros que ya conoce: **Marcadores**,
**Visitados** y **Registro de cambios**.

Tras un separador vienen las imágenes del árbol entero. **Mapa de todo**
y **Cronología de todo** muestran todos los registros, a diferencia de
los botones Mapa y Cronología de un registro concreto, que muestran solo
ese. **Diagramas, persona inicial** abre los diagramas del árbol en su
[persona inicial](#the-home-person), o le pide que elija a alguien si no
ha elegido una.

Un último grupo, tras otro separador, abre las listas propias de la
aplicación: **Salida**, **Discusiones**, **Historias** y **Blog**, las
mismas listas que en la barra lateral.

### Primero las mejores coincidencias <a id="best-matches-first"></a>

La coincidencia más cercana está siempre arriba. Gramps Web API 3.25.0
cambió la forma de puntuar los resultados de búsqueda, y la aplicación
lee cualquiera de los dos tipos de puntuación, así que el orden es el
mismo sea cual sea la versión de su servidor.

### Buscar en su idioma <a id="searching-in-your-language"></a>

La búsqueda usa el idioma que ha elegido para la aplicación. Los datos
bajo cada resultado (fechas, tipos de evento) aparecen en ese idioma. En
Gramps Web API 3.25.0 o posterior también puede buscar tipos estándar por
su nombre en su idioma: con la aplicación en español, «Bautismo»
encuentra bautismos.

### Cuando el índice de búsqueda aún no está creado <a id="when-the-search-index-isnt-built-yet"></a>

La búsqueda en todo el árbol necesita el índice de búsqueda del servidor,
que se crea aparte del propio árbol. Un servidor con una cola de tareas
en segundo plano lo crea por sí solo. Sin ella, queda vacío hasta que
alguien lo crea, por ejemplo tras actualizar a Gramps Web API 3.25.0, que
sustituyó el índice antiguo por uno nuevo.

Cuando el índice está vacío, la página de búsqueda lo dice en lugar de
simplemente no encontrar nada. Los propietarios del árbol y los
administradores ven ahí mismo un botón **Crear índice de búsqueda**; en
cuanto termina, la búsqueda que escribió se vuelve a ejecutar. A los demás
se les indica que se lo pidan al propietario del árbol, que también puede
crearlo desde **Herramientas → Reconstruir índice de búsqueda**. Mientras
el servidor está creando el índice por sí solo, la página también lo dice
y le pide que vuelva a intentarlo en unos minutos.

### Registros cambiados recientemente <a id="recently-changed-records"></a>

**Ver → Registro de cambios** muestra todos los registros del árbol con
el cambiado más recientemente primero, lo haya cambiado quien lo haya
cambiado, agrupados en Hoy, Ayer, Últimos 7 días, Últimos 30 días y Más
antiguos. Cada uno se ve como un resultado de búsqueda, con una miniatura
y una línea de detalle, y al hacer clic se abre ese registro. Las
pestañas de arriba limitan la lista a un tipo de registro, como solo
personas o solo lugares.

Tres columnas a la derecha de cada registro cuentan más sobre su último
cambio:

- **Cuándo:** la fecha y hora, y cuánto tiempo hace de eso.
- **Quién:** la persona que lo hizo.
- **Qué:** si el registro se añadió o se actualizó, qué campos cambiaron
  y cuántos cambios ha tenido en total.

Las columnas Quién y Qué vienen del historial de cambios del registro, el
mismo que muestra su botón **Historial**. Un registro cambiado por última
vez antes de que el servidor guardara historial, o solo desde Gramps de
escritorio, muestra ahí «No registrado». En una ventana estrecha, las
columnas pasan debajo de cada registro.

La página muestra veinte cada vez; **Cargar más** al final trae los
veinte siguientes. Las discusiones, historias y mensajes de chat se
omiten, ya que tienen sus propias páginas. Es la versión completa de la
tarjeta **Registro de cambios** de la página de Inicio, cuyo enlace
**Ver todos los cambios** la abre.

Lee el mismo índice de búsqueda que la búsqueda en todo el árbol, así que
muestra el mismo aviso y el mismo botón **Crear índice de búsqueda**
cuando el índice no se ha creado.

### Registros que ha visitado <a id="records-youve-visited"></a>

**Ver → Visitados** muestra los registros que ha abierto, el más reciente
primero, agrupados en Hoy, Ayer, Últimos 7 días, Últimos 30 días y Más
antiguos. Cada uno se ve como un resultado de búsqueda y muestra cuándo
lo abrió por última vez y cuándo cambió por última vez. Volver a abrir un
registro lo sube de nuevo arriba en lugar de listarlo dos veces. Las
pestañas de arriba limitan la lista a un tipo de registro.

Un registro cuenta como visitado cuando lo elige en una lista y se queda
en él un segundo, para que recorrer rápido una lista con las flechas del
teclado no llene la página. Seguir un enlace a un registro, un resultado
de búsqueda, o Atrás y Adelante también cuenta. El primer registro que
una lista selecciona por sí sola al abrirla no cuenta.

La lista se guarda en su navegador, no en el servidor, así que es solo
suya y solo en ese ordenador: la aplicación de escritorio y un navegador
web guardan cada uno la suya. Guarda sus últimos 200 registros, con una
lista aparte para cada árbol y cada persona que inicia sesión. Los
registros eliminados desde que los abrió desaparecen de la lista.
**Borrar historial** arriba la vacía.

La tarjeta **Visitados recientemente** de la página de Inicio muestra los
últimos ocho, con **Ver todos los visitados** para abrir esta página.

### Marcadores <a id="bookmarks"></a>

La estrella junto al nombre de un registro en sus detalles lo marca como
marcador; haga clic otra vez para quitar el marcador. **Ver →
Marcadores** los muestra todos, con una sección para cada tipo de
registro (personas, familias, lugares, etc.) en el orden en que se
añadieron, y cuándo cambió por última vez cada registro. Las pestañas de
arriba muestran solo un tipo.

Son los propios marcadores de Gramps, guardados en el propio árbol, así
que todos los que trabajan en el árbol ven la misma lista, y también
Gramps de escritorio si abre la misma base de datos. Añadir o quitar uno
requiere permiso para editar el árbol. Los demás solo ven la estrella en
los registros que ya tienen marcador, y no pueden cambiarla. Las
etiquetas no pueden tener marcador, ya que Gramps no tiene marcadores
para ellas.

La página carga la lista de nuevo cada vez que la abre, así que recoge
los marcadores que otros han añadido desde entonces. Un marcador cuyo
registro se ha eliminado no se muestra, pero sigue en la lista
compartida; la línea al final de la página cuenta cuántos hay así.

La tarjeta **Marcadores** de la página de Inicio muestra los ocho
primeros, con **Ver todos los marcadores** para abrir esta página.

### Aniversarios <a id="anniversaries"></a>

La tarjeta **Aniversarios** de la página de Inicio muestra los
nacimientos, matrimonios y defunciones cuyo día y mes caen en los
próximos 7 días, los más cercanos primero, con las fechas que abarca
(«4 – 10 nov») en la esquina de la tarjeta. Cada fila muestra el evento y
a quién pertenece, la fecha original, cuántos años se cumplen y cuánto
falta: «hoy», «mañana», «dentro de 5 días». Haga clic en una fila para
abrir a esa persona, o a la pareja en un matrimonio.

### Los eventos recientes ganan en una semana llena <a id="recent-events-win-a-busy-week"></a>

La tarjeta muestra ocho. Cuando la semana tiene más, los eventos más
recientes se quedan con los puestos, de modo que el 14.º aniversario de
boda de una hermana gana a la muerte de un tatarabuelo en 1890, y una
fecha sin año va al final. Esos ocho siguen ordenados por cercanía (en el
mismo día, el más reciente primero), y una línea debajo indica cuántos
más tiene la semana.

### Aniversarios anteriores y posteriores <a id="earlier-and-later-anniversaries"></a>

Las flechas **‹** y **›** mueven la tarjeta una semana atrás o adelante
cada vez. **‹** desde el principio muestra la semana que se acaba de
perder, con «ayer» o «hace 5 días» y los años que cumplía cada uno
entonces. Las flechas llegan a un año en cada sentido.

Las ventanas que ya ha visto vuelven al instante. Una nueva muestra la
lista actual atenuada, con un pequeño indicador de carga junto a las
flechas, hasta que llega.

### Solo vivos <a id="only-living"></a>

Marque **Solo vivos** bajo el título de la tarjeta para omitir a quien
haya fallecido. Las defunciones desaparecen, un nacimiento solo aparece
cuando esa persona está viva, y un matrimonio solo cuando ambos cónyuges
lo están. Un evento que no está vinculado a nadie también se omite.

Se considera que alguien ha fallecido cuando tiene una defunción
registrada (un entierro o una cremación también cuentan), o cuando nació
hace más tiempo que el **Límite de edad de los vivos** del árbol, 110
años salvo que se cambie en
[Preferencias](Administration-and-Settings.es#living-age-limit). Un bautismo
sustituye a un nacimiento que falta. Alguien sin defunción ni año de
nacimiento registrados cuenta como vivo.

El mismo límite se aplica al propio evento: un matrimonio de hace más
tiempo que el límite de edad de los vivos se omite aunque no conste el
nacimiento ni la defunción de ninguno de los cónyuges, ya que no pueden
seguir vivos los dos.

La casilla se recuerda en este navegador. Con ella marcada, la tarjeta
puede decir «…y quizá más» en lugar de un número exacto, ya que deja de
comprobar en cuanto tiene ocho.

### Qué fechas cuentan <a id="which-dates-count"></a>

Solo cuentan las fechas exactas. Se omite una fecha marcada como
aproximada, antes de, después de o estimada, un rango o periodo, una a la
que le falta el día o el mes, o una en un calendario distinto del
gregoriano. Una fecha con día y mes pero sin año se incluye, solo que sin
el número de años.

La tarjeta abarca a todos los del árbol, vivos o no. Los eventos privados
solo se muestran a quienes pueden ver registros privados.

La tarjeta se carga aparte del resto de la página de Inicio y muestra
«Buscando aniversarios…» hasta que llega su lista, para que las demás
tarjetas no la esperen. En un árbol muy grande eso puede tardar varios
segundos para alguien que ha iniciado sesión como invitado.

## Buscar en una lista <a id="searching-one-list"></a>

Cada lista tiene además su propio cuadro de búsqueda.

### Búsqueda de texto simple <a id="plain-text-search"></a>

De forma predeterminada, el cuadro hace una búsqueda rápida de texto simple
en los campos habituales de ese tipo de registro.

### Búsqueda GOQL <a id="goql-search"></a>

Una casilla junto al cuadro lo cambia a [GOQL](GOQL.es), un pequeño lenguaje
de consulta para preguntas mucho más concretas: todas las personas con un
apellido dado nacidas en cierto lugar antes de cierto año, por ejemplo, o
todas las familias en las que la madre murió antes que el padre.

### Su selección no se mueve <a id="your-selection-stays-put"></a>

Escribir una búsqueda nueva, borrarla, aplicar un filtro o hacer clic en el
encabezado de una columna para ordenar mantienen el registro que tenía
seleccionado, siempre que siga en los resultados. Si no está, la selección
pasa a la primera fila de lo que se muestra ahora.

## Filtros <a id="filters"></a>

Un botón **Filtros** junto al título de cada lista principal (Personas,
Familias, Eventos, Lugares, Repositorios, Fuentes, Citas, Multimedia,
Notas; todas las listas salvo Etiquetas) abre un diálogo para elegir un
filtro guardado o crear el suyo.

![Crear un filtro en la lista de Personas con dos reglas, «Females» y «People with media»: al aplicarlo, la lista se reduce a 34 personas y el encabezado indica el filtro; al quitarlo, vuelve la lista completa](images/filters.gif)

### Elegir un filtro guardado <a id="picking-a-saved-filter"></a>

**Cargar un filtro guardado…** vuelve a cargar un filtro con nombre que
guardó antes. Su primera entrada, vacía, empieza de cero.

El resto del diálogo queda oculto tras un conmutador plegado **▸ Opciones
de edición**, así que elegir un filtro guardado y pulsar Aplicar lleva dos
clics, con el editor completo a un clic de distancia.

### Crear un filtro <a id="building-a-filter"></a>

Al abrir **Opciones de edición** aparecen el botón **Reglas
personalizadas** y, bajo un pequeño encabezado «Constructor de filtros»,
un editor de reglas.

#### Reglas integradas <a id="built-in-rules"></a>

**+ Añadir regla** abre una lista con búsqueda de reglas cotidianas
agrupadas por categoría; haga clic en una regla para añadirla. Cuando el filtro está vacío la lista ya está
abierta, así que aplicar una sola regla no requiere ningún clic extra.
Ejemplos:

- Mujeres / Hombres
- sin fecha de nacimiento registrada
- sin padres
- tiene multimedia
- etiquetado con un nombre que usted escribe (cualquier etiqueta del árbol)
- nacido o fallecido entre dos fechas que usted escribe (cualquier fecha
  que Gramps entienda, no solo un año)

Hay decenas más, equivalentes a las reglas de filtros personalizados de la
aplicación de escritorio. La lista integrada cubre por ahora Personas y
Familias, como el propio conjunto de reglas de la aplicación de
escritorio. Las demás listas tienen igualmente el diálogo completo, con
reglas propias y guardado y carga de filtros, solo que con una lista
integrada vacía de partida.

#### Combinar reglas: AND, OR y NOT <a id="combining-rules-and-or-and-not"></a>

Combine varias reglas con AND u OR, y anide un grupo de reglas dentro de
otro para mezclar ambos. Niegue cualquier regla o grupo completo con su
propia casilla. No hay que crear un filtro «no» aparte, a diferencia de la
aplicación de escritorio.

Por dentro, el diálogo construye el mismo GOQL que usa el modo GOQL del
cuadro de búsqueda, que se muestra debajo en solo lectura, dentro de
Opciones de edición.

### Cambiar un filtro guardado <a id="changing-a-saved-filter"></a>

Para cambiar un filtro guardado, cárguelo y edite sus reglas en Opciones
de edición. Mientras lo hace, aparece una nota «Cambios sin guardar» junto
al desplegable.

Cambiar a otro filtro guardado (o volver al vacío) mientras se muestra esa
nota pide confirmación primero, de modo que una edición en curso nunca se
pierde por elegir otra cosa en el desplegable.

### Guardar un filtro <a id="saving-a-filter"></a>

- **Guardar** (activo en cuanto ha cambiado algo) guarda sus cambios en el
  filtro cargado.
- **Copiar…** deja intacto el original y crea un filtro aparte, llamado
  de entrada «nombre de ese filtro (copia)».
- **Guardar…** (cuando no hay nada cargado) da nombre a un filtro nuevo
  por primera vez.

Copiar y Guardar rechazan un nombre que ya usa otro filtro guardado de la
misma lista, en el propio diálogo de nombre, para que un segundo filtro no
pueda ocultar al primero.

### Eliminar un filtro <a id="deleting-a-filter"></a>

**Eliminar** borra el filtro guardado cargado y vacía el Constructor de
filtros. Está en la fila de botones inferior, junto a Limpiar, Guardar y
Aplicar, y está desactivado cuando no hay nada cargado («Nuevo filtro»).

### Cerrar sin guardar <a id="closing-without-saving"></a>

No hay botón Cancelar. El diálogo no escribe nada hasta que hace clic en
Aplicar, Guardar o Copiar, así que cerrarlo de cualquier otra forma (la ×
o un clic fuera) ya cancela.

### Reglas personalizadas <a id="custom-rules"></a>

¿Necesita una regla que no está en la lista integrada? **Reglas
personalizadas**, dentro de Opciones de edición, abre un pequeño gestor
donde da nombre y guarda un fragmento de GOQL en bruto. Es el único lugar
de Filtros que acepta texto de consulta en bruto. Una «i» en un círculo a
su lado abre la misma referencia de sintaxis GOQL que usa el cuadro de
búsqueda.

El fragmento se ejecuta contra su árbol en segundo plano mientras escribe,
así que **Crear** y **Guardar** solo se activan cuando es válido. Una
errata se detecta en el momento, no la próxima vez que se use la regla.

Edite o elimine cualquier regla que haya creado. Cada una aparece desde
entonces como una regla normal y reutilizable en **+ Añadir regla**.

#### Reglas con parámetros <a id="rules-with-parameters"></a>

Una regla personalizada puede tener sus propios parámetros con nombre y
tipo, como las reglas integradas de etiqueta y fecha. Añada uno o más
parámetros (Texto o Entero) y haga referencia a cada uno como `{name}` en
el GOQL. Una vez guardada, la regla muestra un campo para rellenar el
valor en **+ Añadir regla**.

### Ver el filtro activo <a id="seeing-the-active-filter"></a>

Siempre que haya un filtro activo, el encabezado de la lista muestra un
resumen en lenguaje sencillo junto al botón Filtros y su botón para
quitarlo (×), por ejemplo «Mujeres AND NOT (Viudas OR Divorciadas)», para
que sepa qué hay aplicado sin abrir el diálogo.

### Actuar sobre todo lo que encuentra un filtro <a id="acting-on-everything-a-filter-finds"></a>

Para eliminar o etiquetar todos los registros que encuentra un filtro o
una búsqueda, pulse Ctrl/Cmd+A en la lista para seleccionarlos todos y
luego use Eliminar o Etiqueta. Véase
[Seleccionar todo lo que muestra una lista](Data-Model-and-Editing.es#selecting-everything-a-list-shows).

## La persona inicial <a id="the-home-person"></a>

Defina una persona concreta como su propio punto de referencia en el
árbol. La página de Inicio y algunos complementos de la comunidad se basan
en ella.

Al abrir la lista de Personas por primera vez en una sesión, la persona
inicial aparece seleccionada en lugar de la primera fila, salvo que haya
llegado con una persona concreta ya elegida.
