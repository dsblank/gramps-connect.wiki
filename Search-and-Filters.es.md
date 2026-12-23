<!-- translated-from-sha: 023687ce4570 -->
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

### Lo que ofrece el panel inferior <a id="what-the-lower-pane-offers"></a>

El panel inferior muestra un registro al que llegó siguiendo un enlace, así que no
tiene botón **Agregar**. Para agregar una persona, una familia, un evento u otro
registro, use el botón de agregar del panel superior o el menú **Agregar**.
**Editar**, **Eliminar** y los demás botones del registro siguen ahí.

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

### Los enlaces nombran su árbol <a id="links-name-their-tree"></a>

La dirección de cada página incluye el árbol al que pertenece, como
`#/t/<tree ID>/` antes del resto. Un enlace que copia y envía a alguien apunta a ese
árbol, no a aquel en el que la otra persona tenga la sesión iniciada. Los enlaces
antiguos sin árbol siguen funcionando: se abren en su árbol actual, y a la dirección
se le agrega el árbol.

Si abre un enlace hecho en otro árbol, Gramps Connect no lo sigue, porque sus
registros no existen en el árbol en el que tiene la sesión iniciada. En su lugar, un
mensaje dice que el enlace es de otro árbol. Un administrador del sitio ve además el
nombre de ese árbol. **Quedarse aquí** cierra el mensaje.
**Iniciar sesión en ese árbol** cierra su sesión y conserva el enlace, para que se
abra en cuanto la inicie con una cuenta de ese árbol.

## Buscar en todo el árbol <a id="searching-the-whole-tree"></a>

Un único cuadro de búsqueda busca en todos los tipos de registro
(personas, familias, eventos, lugares, fuentes) a la vez. Los resultados se
presentan como los de un buscador, ordenados por lo bien que encaja cada
uno, con un fragmento de contexto.

### El cuadro de búsqueda de arriba <a id="the-search-box-at-the-top"></a>

Arriba a la derecha de cada página hay un cuadro **Buscar en todo**. Escriba lo que
busca y pulse Intro para ver lo que coincide en todo el árbol. Es la misma búsqueda
que **Ver > Buscar en todo**, y no aparece en esa página, que tiene su propio cuadro.

En una ventana estrecha el cuadro no se muestra; use ahí **Ver > Buscar en todo**.

### El menú Ver <a id="the-view-menu"></a>

**Ver → Buscar en todo** es el primer elemento del menú Ver. Debajo
están las formas de volver a registros que ya conoce: **Marcadores**,
**Visitados** y **Registro de cambios**.

Tras un separador vienen las imágenes del árbol entero. **Ver todos en el mapa**
y **Todos en el cronograma** muestran todos los registros, a diferencia de
los botones Mapa y Cronograma de un registro concreto, que muestran solo
ese. **Gráficos, persona inicial** abre los diagramas del árbol en su
[persona inicial](#the-home-person), o le pide que elija a alguien si no
ha elegido una.

Un último grupo, tras otro separador, abre las listas propias de la
aplicación: **Salida**, **Conversaciones**, **Relatos** y **Blog**, las
mismas listas que en la barra lateral.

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
administradores ven ahí mismo un botón **Crear el índice de búsqueda**; en
cuanto termina, la búsqueda que escribió se vuelve a ejecutar. A los demás
se les indica que se lo pidan al propietario del árbol, que también puede
crearlo desde **Herramientas → Reconstruir el índice de búsqueda**. Mientras
el servidor está creando el índice por sí solo, la página también lo dice
y le pide que vuelva a intentarlo en unos minutos.

### Cuando al índice de búsqueda le faltan la mayoría de los registros <a id="when-the-search-index-is-missing-most-records"></a>

Un índice también puede estar solo en parte lleno. Cada registro que guarda en Gramps
Connect se agrega al índice, incluso cuando este nunca se creó. Por eso un árbol con el
índice sin crear puede contener igualmente unos pocos registros, como un expediente que
guardó en el tablero de pruebas. Las búsquedas encuentran entonces esos pocos registros y
se les escapa todo lo demás.

Cuando el índice contiene menos de la mitad de los registros del árbol, la página de
búsqueda muestra un aviso. Los propietarios y administradores del árbol tienen ahí mismo un
botón **Reconstruir el índice de búsqueda**; a los demás se les dice que se lo pidan al
propietario. El cuadro **Agregar al tablero** del tablero de pruebas y
**Ver > Registro de cambios** muestran el mismo aviso.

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
- **Qué:** si el registro se agregó o se actualizó, qué campos cambiaron
  y cuántos cambios ha tenido en total.

Las columnas Quién y Qué vienen del historial de cambios del registro, el
mismo que muestra su botón **Historial**. Un registro cambiado por última
vez antes de que el servidor guardara historial, o solo desde Gramps de
escritorio, muestra ahí «No registrado». En una ventana estrecha, las
columnas pasan debajo de cada registro.

La página muestra veinte cada vez; **Cargar más** al final trae los
veinte siguientes. Las conversaciones, los relatos y los mensajes de chat se
omiten, ya que tienen sus propias páginas. Es la versión completa de la
tarjeta **Registro de cambios** de la página de Inicio, cuyo enlace
**Ver todos los cambios** la abre.

Lee el mismo índice de búsqueda que la búsqueda en todo el árbol, así que
muestra el mismo aviso y el mismo botón **Crear el índice de búsqueda**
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
suya y solo en ese equipo: la aplicación de escritorio y un navegador
web guardan cada uno la suya. Guarda sus últimos 200 registros, con una
lista aparte para cada árbol y cada persona que inicia sesión. Los
registros eliminados desde que los abrió desaparecen de la lista.
**Borrar el historial** arriba la vacía.

La tarjeta **Visitados recientemente** de la página de Inicio muestra los
últimos ocho, con **Ver todos los visitados** para abrir esta página.

La lista de arriba es la pestaña **Registros**. La pestaña **Actividad**, a su lado en lo
alto de la página, muestra en cambio su investigación paso a paso.

### La actividad de su investigación <a id="your-research-activity"></a>

**Ver > Visitados > Actividad** enumera todos los pasos de su investigación en el orden en
que los dio, primero el más reciente. Incluye los registros que abre, las listas, mapas,
cronogramas y gráficos que mira, las búsquedas en una lista o en Buscar en todo, los filtros
que aplica, los sitios que abre desde Búsqueda externa, la ventana de parentesco, los
informes, los grampletes y sus propias ediciones. A diferencia de la pestaña Registros, uno
que abre tres veces aparece tres veces.

Los pasos se agrupan en sesiones. Una pausa de media hora o más empieza una nueva. El
encabezado de cada sesión muestra su día, su hora de inicio y de fin, cuánto duró y cuántos
pasos tuvo. Cada paso muestra la hora a la que lo dio y, a la derecha, cuánto le dedicó más o
menos: el tiempo hasta el paso siguiente. No se cuenta el tiempo en que la pestaña de la
aplicación estuvo en segundo plano.

Haga clic en un paso para volver a él. Un registro o un diagrama se abre de nuevo, una
búsqueda se repite con las mismas palabras, un filtro se aplica otra vez y un sitio externo se
abre con la misma búsqueda. Los informes y los grampletes se enumeran, pero no se pueden
repetir desde aquí. Un registro eliminado desde entonces aparece como «(eliminado)».

Varios registros de la misma clase abiertos seguidos se pliegan en una sola línea, y también
varias ediciones de un mismo registro. Haga clic en la línea para ver cada paso.

Sus pasos se guardan solo en este navegador, como la pestaña Registros, con una lista aparte
para cada árbol y cada persona que inicia sesión. Conserva los últimos 3000. Sus ediciones son
distintas: vienen del historial de cambios del propio árbol, así que aquí aparecen también las
que hizo en otro equipo. Alguien con el papel de invitado no ve ediciones. **Borrar la
actividad** vacía la lista de pasos, pero deja sus ediciones en el historial del árbol.

La tarjeta **Actividad reciente** de la página Inicio muestra sus últimos ocho pasos, cada uno
con el tiempo que ha pasado. Omite los registros que abrió, porque ya los muestra la tarjeta
**Visitados recientemente**. Haga clic en uno para volver a él, igual que en esta página. **Ver
toda la actividad** abre la pestaña Actividad.

### Marcadores <a id="bookmarks"></a>

La estrella junto al nombre de un registro en sus detalles lo marca como
marcador; haga clic otra vez para quitar el marcador. **Ver →
Marcadores** los muestra todos, con una sección para cada tipo de
registro (personas, familias, lugares, etc.) en el orden en que se
agregaron, y cuándo cambió por última vez cada registro. Las pestañas de
arriba muestran solo un tipo.

Son los propios marcadores de Gramps, guardados en el propio árbol, así
que todos los que trabajan en el árbol ven la misma lista, y también
Gramps de escritorio si abre la misma base de datos. Agregar o quitar uno
requiere permiso para editar el árbol. Los demás solo ven la estrella en
los registros que ya tienen marcador, y no pueden cambiarla. Las
etiquetas no pueden tener marcador, ya que Gramps no tiene marcadores
para ellas.

La página carga la lista de nuevo cada vez que la abre, así que recoge
los marcadores que otros han agregado desde entonces. Un marcador cuyo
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
hace más tiempo que el **Límite de edad de las personas vivas** del árbol, 110
años salvo que se cambie en
[Preferencias](Administration-and-Settings.es#living-age-limit). Un bautismo
sustituye a un nacimiento que falta. Alguien sin defunción ni año de
nacimiento registrados cuenta como vivo.

El mismo límite se aplica al propio evento: un matrimonio de hace más
tiempo que el límite de edad de las personas vivas se omite aunque no conste el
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

En la lista de personas, una palabra también coincide con el grupo de un apellido, así que buscar
«Smith» encuentra a un Smyth agrupado como Smith. Véase
[Grupos de apellidos](Administration-and-Settings.es#surname-groups).

En la lista de eventos, una palabra coincide con el lugar del evento por su título o por su propio
nombre. Los árboles que usan el formato automático de lugares de Gramps dejan vacíos los títulos de
lugar, así que es el nombre lo que los encuentra, igual que en la búsqueda de la lista de lugares.
Solo se compara el nombre propio del lugar: buscar un estado no encuentra los eventos de sus
pueblos.

### Buscar por tipo <a id="searching-by-type"></a>

En las listas cuyos registros tienen un tipo, el cuadro también coincide con el tipo por su nombre:
Eventos (Censo, Nacimiento), Lugares (Ciudad, Condado), Familias (Casados, Unión civil),
Repositorios (Biblioteca, Archivo), Notas (Investigación, Transcripción) y Objetos (Imagen,
Documento, Gramplete, Archivo de mapa). Escribir «censo» en la lista de eventos encuentra todos los
censos, además de cualquier evento cuya descripción o cuyo lugar lo mencione.

El tipo se tiene que nombrar con palabras enteras, en inglés o en el idioma que muestra la
aplicación: «matrimonio» encuentra Matrimonio y los demás tipos que contienen esa palabra, y
«service» encuentra Military Service, pero «mar» no coincide con ningún tipo. Así, buscar un nombre
como Margarita no trae también todas las familias de casados.

Un tipo propio (uno que escribió en Gramps en lugar de elegirlo de su lista, como «Tax list») se
encuentra al escribir su nombre completo, con mayúsculas o sin ellas.

En la lista de objetos, los tipos son los que muestra su columna Tipo, así que «imagen» encuentra
imágenes y «gramplete» encuentra grampletes.

### Búsqueda GOQL <a id="goql-search"></a>

Una casilla junto al cuadro lo cambia a [GOQL](GOQL.es), un pequeño lenguaje
de consulta para preguntas mucho más concretas: todas las personas con un
apellido dado nacidas en cierto lugar antes de cierto año, por ejemplo, o
todas las familias en las que la madre murió antes que el padre.

### Usar el nombre de una columna en GOQL <a id="using-a-columns-name-in-goql"></a>

En lugar de escribir el GOQL que hay detrás de una columna, puede nombrar la columna entre acentos
graves. En Familias, `` "Fred" in `Father` `` encuentra todas las familias en las que el nombre del
padre contiene «Fred». En Miembros, con una columna titulada «Grandchildren», `` `Grandchildren` > 5 ``
encuentra a las personas con más de cinco. Los nombres no distinguen mayúsculas de minúsculas.

Sirve cualquier columna de la lista: las incorporadas (`Father`, `Birth`, `Gramps ID`), las columnas
compartidas del árbol aunque su lista no las muestre, y las que se guardan en este navegador. Justo
antes de ejecutar la búsqueda, cada nombre se reemplaza por el GOQL de esa columna, así que una
búsqueda siempre usa la columna tal como está ahora. Cuando la columna es una simple ruta, puede seguir
leyendo desde ella: `` `Birth`.sortval `` es `birth.date.sortval`.

Un nombre que no coincide con ninguna columna detiene la búsqueda y dice cuál es. El autocompletado con
Tab ofrece los nombres de las columnas de la lista donde podría ir un campo, y después de un acento grave
solo ofrece nombres de columnas.

### La persona inicial, la familia inicial y los marcadores en GOQL <a id="the-home-person-home-family-and-bookmarks-in-goql"></a>

Una búsqueda puede nombrar a la persona inicial, a la [familia inicial](#the-home-family) y a sus
marcadores en lugar de enumerar identificadores internos: `handle == Env.HOME_PERSON` encuentra a la
persona inicial, en Familias `handle == Env.HOME_FAMILY` encuentra la familia inicial, y
`handle in Env.BOOKMARKED_PEOPLE` a las personas que ha marcado. Hay un nombre para cada clase de
marcador: `Env.BOOKMARKED_FAMILIES`, `Env.BOOKMARKED_EVENTS`, `Env.BOOKMARKED_PLACES`,
`Env.BOOKMARKED_SOURCES`, `Env.BOOKMARKED_CITATIONS`, `Env.BOOKMARKED_REPOSITORIES`,
`Env.BOOKMARKED_MEDIA` y `Env.BOOKMARKED_NOTES`.

Se rellenan cada vez que se ejecuta la búsqueda, así que un filtro guardado o una columna que los usa
sigue sus marcadores a medida que cambian. También funcionan dentro de las funciones de familia:
`handle in ancestors(handle=Env.BOOKMARKED_PEOPLE)` encuentra a los ascendientes de todos los que ha
marcado. Si no hay persona inicial, una búsqueda que usa `Env.HOME_PERSON` se detiene y lo dice, y lo
mismo ocurre con `Env.HOME_FAMILY` si no hay familia inicial.

El autocompletado con Tab ofrece estos nombres después de `Env.`, y ofrece `Env` después de `handle in` y
dondequiera que un valor deba ser un registro.

### Autocompletado con Tab en la búsqueda GOQL <a id="tab-completion-in-goql-search"></a>

En modo GOQL, la pista del cuadro vacío termina con «<Tab> completa» como recordatorio. Pulse Tab para
terminar la palabra que está escribiendo. Si solo encaja una, se rellena. Si encajan varias, el cuadro
completa la parte que comparten y las enumera. Siga escribiendo para reducir la lista, use las flechas
para recorrerla y pulse Tab o Intro para elegir una. Escape cierra la lista.

Las sugerencias se ajustan al punto de la expresión en el que está. Al principio, o después de `and`,
`or`, `not` o `(`, aparecen campos y funciones. Después de un campo, lo que puede seguirle: `==`, `<`,
`in`, `and`, etcétera. Después de `==` u otra comparación, valores: campos, `None`, `True`, `Date(...)` y
valores con nombre como `Person.MALE`. Un `<` a medio escribir ofrece `<` y `<=`.

Dentro de una función solo aparece lo que ese argumento puede ser. `Date(` ofrece únicamente `"`, porque
una fecha siempre se escribe entre comillas. `like(` y `regex(` ofrecen campos, y después de la coma `"`
para el patrón. `len(` ofrece `[` para empezar una comprensión de lista, además de las listas que tiene un
registro. Después de `for e in` aparece lo que se puede recorrer uno por uno, como `events`, `children` o
`alternate_names`. Después de `gender in` aparece `[` para empezar una lista de valores. Después de un
campo de lista seguido de `[`, como `address_list[`, aparece `0` para el primer elemento; lo que no es una
lista no ofrece nada ahí.

Si la palabra que ha escrito ya está completa pero siempre le sigue algo, Tab lo agrega por usted y enumera
lo que puede venir después:

- un `.` después de un registro, un objeto o un grupo de valores con nombre: `primary_name.date` + Tab pasa a
  ser `primary_name.date.` con los campos de la fecha enumerados.
- un `[` después de una lista: `address_list` + Tab pasa a ser `address_list[`.
- un `(` después de una función: `any` + Tab pasa a ser `any(`.
- un espacio después de `and`, `or`, `not`, `in`, `is` o una comparación como `==`.

`Date` después de `==` puede ser `Date(` (una fecha que usted escribe) o `Date.` (un valor con nombre como
`Date.MOD_ABOUT`), así que se enumeran los dos.

### Valores que encajan con el campo <a id="values-that-fit-the-field"></a>

Algunos campos guardan un código en lugar de texto: el género de una persona, la confianza de una cita, el
modificador o la calidad de una fecha. Después de `==` (o dentro de `in [...]`) en uno de ellos, Tab ofrece solo
el grupo de valores con nombre que corresponde. `gender == ` + Tab pasa a ser `gender == Person.` y enumera los
géneros (`MALE`, `FEMALE`, ...). `birth.date.modifier == ` + Tab pasa a ser `Date.` con solo los modificadores
(`MOD_ABOUT`, `MOD_BEFORE`, ...), no los demás valores con nombre de la fecha.

Los campos de texto y los de sí o no funcionan igual. Después de `surname == ` (o de cualquier otro campo de
texto), Tab agrega la `"` de apertura, porque el texto casi siempre se compara con algo entre comillas. Escriba
antes una letra si quiere comparar con otro campo (`father.surname == mother.su`). Después de `private == `, Tab
ofrece `True` y `False`.

Un tipo también se puede comparar con su nombre (véase
[Comparar un tipo con su nombre](GOQL.es#comparing-a-type-with-its-name)). Después de `type == ` o `type in [`, Tab
ofrece la `"` de apertura, y dentro de las comillas enumera los nombres de ese tipo que coinciden con lo que ha
escrito, sin importar las mayúsculas: `type == "cen` + Tab pasa a ser `type == "Census"`. La comilla de cierre se
agrega si no estaba ya. Funciona con todos los campos que contienen un tipo: `birth.type`, `primary_name.type` o
`c.frel` dentro de `any(... for c in child_ref_list)`.

Dentro de `any(...)`, el tipo de la variable solo se conoce cuando se ha escrito la parte `for e in events`.

El autocompletado sabe lo que viene después de un punto. Después de `birth.` ofrece los campos del evento, después de
`primary_name.surname_list[0].` los de un apellido, y después de `Person.` o `EventType.` los valores con nombre
(`MALE`, `BIRTH`, ...). Dentro de `any(e.date.sortval > 0 for e in events)`, `e.` ofrece los campos de un evento cuando
ya se ha escrito la parte `for e in events`. Cada sugerencia dice qué es: el tipo de un campo, adónde lleva una relación
(`→ Event`) o qué contiene una lista (`[Event]`).

Aparte de los nombres de un tipo, no se sugiere nada dentro de un texto entre comillas. En modo GOQL, Tab se queda
siempre en el cuadro, aunque no haya nada que completar; use Mayús+Tab para salir de él. La búsqueda de texto simple no
usa el autocompletado, así que ahí Tab funciona como siempre.

### Completar ancestors() y descendants() <a id="completing-ancestors-and-descendants"></a>

`ancestors(...)` y `descendants(...)` encuentran toda la línea de una persona en una búsqueda:
`handle in ancestors(gramps_id='I0001')` en la lista de personas muestra a todos los que están por encima de ella, y en
la lista de familias `father in descendants(gramps_id='I0001')` muestra las familias en las que un descendiente es el
padre. El autocompletado con Tab las conoce. Después de `in`, Tab las ofrece junto a `[` dondequiera que la palabra
anterior a `in` represente a una persona: `handle` en la lista de personas, o `father`, `mother` o
`parent_families[0].father`.

Dentro de los paréntesis, Tab ofrece primero las dos formas de nombrar a la persona de partida, `gramps_id=` y
`handle=`, y luego los ajustes que aún no ha dado: `generations=` (hasta dónde llegar; todas las generaciones si se
omite), `min_generations=` (la generación más cercana que se conserva, así que `min_generations=2` empieza en los
abuelos) y `blood_only=` (sigue solo los vínculos de nacimiento, no los de adopción, padrastros o acogida).
`descendants(...)` admite además `with_spouses=`, que agrega a los cónyuges y parejas de todos los encontrados. Después
de `blood_only=` o `with_spouses=`, Tab ofrece `True` y `False`.

Otras dos funciones dan un solo paso: `spouses_of(...)`, todos los que forman familia con la persona, y
`siblings_of(...)`, los demás hijos de las familias de la persona. `siblings_of(..., half=True)` agrega a los hijos que
solo comparten uno de los padres; después de `half=`, Tab ofrece también `True` y `False`. Sus nombres terminan en `_of`
porque `siblings` a secas ya es la lista de hermanos y hermanas de cada persona, como en `len(siblings) > 3`.

Las cuatro pueden partir de varias personas a la vez. Ponga sus ID entre corchetes:
`handle in descendants(gramps_id=['I0001', 'I0002'])` muestra a todos los que descienden de cualquiera de las dos.
Después de `gramps_id=`, Tab ofrece `[` además de `'`. Una búsqueda puede partir de hasta 1000 personas. Es más rápido
que unir con `or` una búsqueda por persona, porque la familia que comparten solo se recorre una vez.

Un enlace como `father` o `birth` también se puede usar solo, como el identificador interno de ese registro, así que
`father` + Tab enumera tanto `father` como `father.`.

### Completar enclosed_by() y encloses() <a id="completing-enclosed_by-and-encloses"></a>

`enclosed_by(...)` y `encloses(...)` hacen lo mismo con los lugares. `enclosed_by(gramps_id='P0042')` son todos los
lugares dentro de P0042, a cualquier profundidad (los pueblos de un condado y las aldeas de esos pueblos), y
`encloses(...)` todos los que rodean a uno (su condado, su estado y su país). En la lista de eventos,
`place in enclosed_by(gramps_id='P0042')` encuentra todos los eventos ocurridos en cualquier parte de ese condado, y en
la lista de personas `birth.place in enclosed_by(gramps_id='P0042')` a todos los nacidos allí.

Después de `in`, Tab las ofrece junto a `[` dondequiera que la palabra anterior a `in` represente un lugar: `handle` en
la lista de lugares, `place` en la de eventos o `birth.place` en la de personas. Dentro de los paréntesis, Tab ofrece
`gramps_id=` y `handle=`; no hay más ajustes.

Un lugar tiene también un campo `enclosed_by`: el único lugar que está justo por encima, como en
`enclosed_by.title == 'Cook County'`. Escrito solo, Tab sigue completando ese campo. Con los paréntesis es la búsqueda de
todos los lugares que hay dentro. Si omite los paréntesis después de `in` (`handle in enclosed_by`), la búsqueda le dice
que los agregue.

### Autocompletado para bucles dentro de bucles <a id="completion-for-loops-inside-loops"></a>

Después de `for x in`, Tab también sigue una ruta hasta una lista, no solo las listas que tiene el propio registro. En la
lista de familias, `for s in father.` ofrece lo que lleva a una lista desde el padre, y `father.primary_name.` ofrece
entonces `surname_list`. También se ofrece `[`, porque un bucle puede recorrer una comprensión de lista:
`any(s.given_name == "Ann" for s in [c for c in children if ...])`.

Cuando un bucle sigue a otro, el segundo recorre algo que pertenece al primero. En
`any(... for f in parent_families for c in f.`, Tab ofrece solo las listas de `f`, como `children`, y después `c.` ofrece
los campos de una persona.

Tab solo sugiere la variable de bucle que se puede usar en ese punto. En la parte anterior a `for`, es la del último
bucle. Dentro de un `if`, es la del `for` inmediatamente anterior. Fuera de todos los bucles no se sugiere ninguna.

`backlinks[` ofrece `"`, y dentro de las comillas enumera las clases de registro: `backlinks["Pe` + Tab pasa a ser
`backlinks["Person"]`.

### Autocompletado para las personas de un evento y la familia de un hijo <a id="completion-for-an-events-people-and-a-childs-family"></a>

En la lista de eventos, `event_refs` son las personas y familias a las que pertenece un evento, cada una con un papel.
Después de `for r in event_refs`, `r.` ofrece el papel y los demás campos del enlace, más `referrer`, la propia persona o
familia. Después de `r.referrer.`, Tab enumera lo que tiene una persona o una familia (`primary_name`, `birth`, `father`,
`children[`, ...), y el punto siguiente sigue a la que corresponda ese nombre: `r.referrer.primary_name.` ofrece los
campos de un nombre.

Aquí los valores también encajan. `r.role == "` enumera los papeles (`Primary`, `Witness`, `Family`, ...), y
`r.referrer.gender == ` ofrece `Person.`. En la lista de personas, `child_refs` funciona igual, y su `c.referrer.` es la
familia en la que la persona es hijo o hija.

Un bucle sobre un solo tipo de entrada también se completa: después de `for a in attribute_list['Occupation']`, `a.`
ofrece los campos de un atributo, y `for r in event_refs['Primary']` ofrece lo mismo que `event_refs`.

`backlinks['Person']` son las personas que apuntan a un registro (una nota, una fuente, un evento, ...), y cualquier otra
clase de registro funciona igual entre los corchetes. Después de `for p in backlinks['Person']`, `p.` ofrece los campos de
una persona, y también `backlinks['Person'].`, que lee una de ellas.

## Las columnas de una lista <a id="a-lists-columns"></a>

El engranaje del extremo derecho de la fila del título de una lista abre su diálogo Columnas. Qué columnas muestra una lista,
su orden y cuáles están ocultas se guarda en este navegador, por separado para cada árbol y cada lista, así que las listas de
los demás se quedan como estaban. Las columnas que agrega se comparten con el árbol (véase
[Columnas compartidas con el árbol](#columns-shared-with-the-tree)).

### Reordenar y ocultar columnas <a id="reordering-and-hiding-columns"></a>

El diálogo enumera todas las columnas de la lista, las incorporadas y las suyas, en el orden en que la lista las muestra. Cada
fila muestra el nombre de la columna y cómo ordena la lista al hacer clic en su encabezado (por ejemplo, «Ordena por
Nacimiento, luego Nombre»).

Arrastre el tirador de una columna para moverla, y desmárquela para ocultarla. Al menos una tiene que quedar a la vista. Ocultar
la columna por la que está ordenada la lista conserva ese orden; solo que no puede hacer clic en su encabezado hasta que vuelva a
mostrarla.

Reordenar y ocultar surten efecto en cuanto guarda, sin recargar nada.

### Los detalles de una columna <a id="a-columns-details"></a>

Haga clic en la fila de una columna para abrir debajo sus detalles; haga clic otra vez para cerrarlos. Puede haber varios abiertos a
la vez.

Los detalles muestran el **Título** de la columna, su **Valor** (el [GOQL](GOQL.es) que lee) y su **Después ordenar por** (véase
[Ordenar por dos cosas a la vez](#sorting-by-two-things-at-once)). Debajo están **Duplicar como columna nueva** y, en sus propias
columnas, un botón para quitar la columna de la lista.

El título y el valor de una columna incorporada no se pueden cambiar. Para tener una que lea algo un poco distinto, use **Duplicar
como columna nueva**: la copia aparece justo debajo con el mismo valor, lista para editar, y la original se oculta. Su «Después
ordenar por» sí se puede cambiar directamente.

Si al guardar se encuentra un problema en una columna, como una errata en su valor, su fila dice «Hay que corregirlo» y sus detalles
se abren en el error.

### Columnas que empiezan ocultas <a id="columns-that-start-hidden"></a>

**ID de Gramps** y **Último cambio** están ocultas al principio en las listas de personas, familias, eventos, lugares, fuentes, citas,
repositorios, objetos, notas y etiquetas. Eso deja más sitio para los nombres, las fechas y los lugares. El ID de Gramps de un registro
se sigue mostrando en el panel de la derecha cuando lo selecciona.

Para mostrar cualquiera de las dos, márquela en el diálogo Columnas. **Restablecer los valores predeterminados** las oculta de nuevo. Las
listas en las que lo importante es la fecha, como Blog, Temas, Relatos, Expedientes y Elementos generados, siguen mostrando **Último
cambio**.

### Agregar una columna propia <a id="adding-a-column-of-your-own"></a>

**Agregar columna** agrega una fila al final con sus detalles abiertos: un **Título**, un **Valor** (una expresión [GOQL](GOQL.es)) y un
**Después ordenar por** (véase [Ordenar por dos cosas a la vez](#sorting-by-two-things-at-once)). El valor puede ser cualquier cosa que
esta lista pueda mostrar de un registro, como `birth.place.title`, `primary_name.nick` o `len(citations)` (cuántas citas tiene la propia
persona). Tab completa los nombres de campo, como en el cuadro de búsqueda. Sin título, el encabezado de la columna es la propia
expresión. Una fila que se deja sin valor se descarta al guardar.

Como el nombre de una columna se puede usar en GOQL (véase
[Usar el nombre de una columna en GOQL](#using-a-columns-name-in-goql)), dos columnas de una lista no pueden tener el mismo nombre, y un
título o una expresión no puede contener un acento grave (`` ` ``). Al guardar se indica qué nombre está ocupado.

Al guardar, cada expresión nueva o cambiada se comprueba antes con el servidor, así que una errata muestra su error en los detalles de esa
columna en lugar de estropear la lista.
Luego la lista se recarga desde el servidor para traer la columna nueva; en un árbol grande tarda lo mismo que la primera carga de la lista.

Una columna muestra un valor por fila: texto, un número o un sí o no. Las fechas (`birth.date`) y los nombres (`primary_name`) se muestran en
el formato del árbol, y los tipos, como el de un evento, muestran su nombre. Una ruta que termina en `.change` (`birth.place.change`) se
muestra como la columna Último cambio: cuánto tiempo hace, con la hora exacta al pasar el ratón.

No se acepta una expresión que llega a un registro entero (`birth`), a una lista (`tag_list`) o a otro grupo de valores (`address_list[0]`),
porque solo podría mostrarse como datos en bruto. El diálogo dice por qué y sugiere en su lugar un valor único: uno de sus campos, un
elemento de una lista (`tag_list[0]`) o un recuento (`len(tag_list)`).

### Columnas compartidas con el árbol <a id="columns-shared-with-the-tree"></a>

Una columna que agrega se guarda en el árbol, para todos los que lo usan, si usted puede editarlo. Los demás no la ven de inmediato en sus
listas: aparece bajo «Agregar columna» en su diálogo Columnas, debajo de «Nueva columna…», y la eligen si la quieren. Su propia lista conserva
exactamente las columnas que eligió.

Cambiar el valor, el título o el «Después ordenar por» de una columna compartida lo cambia para todos los que la muestran; sus detalles lo
indican en cuanto la modifica. Las listas de los demás recogen el cambio solas, unos segundos después. Para cambiarla solo para usted,
duplíquela y cambie la copia. **Quitar de esta lista (sigue en el árbol)** solo la quita de su lista; queda en el árbol para los demás.

Cada columna compartida es un objeto con la etiqueta «List Column», así que aparece en la lista de objetos, con «columna de lista» como su Tipo.
Eliminarla ahí la quita del árbol y de las listas de todos y, como cualquier otro cambio, se puede deshacer desde el Historial.

Si no puede editar el árbol, las columnas que agrega se guardan solo en este navegador, como dice lo alto del diálogo, y las del árbol se muestran
pero no se pueden cambiar (duplique una para tener su propia copia). Las columnas creadas en un navegador antes de que se compartieran se agregan
al árbol la próxima vez que alguien que puede editarlo guarda en ese navegador el diálogo Columnas de esa lista.

### Columnas de registros vinculados <a id="columns-from-linked-records"></a>

Una columna puede mostrar un valor de otro registro siguiendo un enlace: `birth.place.title` desde el nacimiento de una persona,
`father.primary_name` desde el padre de una familia. Una entrada de una lista de enlaces funciona igual cuando se da su posición:
`parent_families[0]` son los padres principales de una persona (la primera familia de origen de Gramps), así que
`parent_families[0].father.primary_name` y `parent_families[0].mother.primary_name` agregan a su padre y a su madre a la lista de personas.
`families[0].children[0].primary_name` es el primer hijo de su primera familia, y `citations[0].source.title` la fuente de la primera cita de un
registro. Tab ofrece estas listas después de un `.`, y `0` después de su `[`.

Para elegir una entrada por lo que contiene y no por su posición, escriba una comprensión de lista y tome una de sus entradas:
`[a.value for a in attribute_list if a.type == "Occupation"][0]` muestra el primer atributo Ocupación de una persona, y
`[f for f in parent_families if f.father.surname == "Smith"][0].mother.primary_name` a la madre en su primera familia de origen cuyo padre es un
Smith. Cuando nada coincide, la celda queda vacía. Tab ofrece los campos de la entrada después de `][0].`.

Una columna también puede calcular: `death.date.dateval[2] - birth.date.dateval[2]` muestra la edad de cada persona al morir según los años, y
`(death.date.sortval - birth.date.sortval) // 365` los años enteros entre las fechas exactas. Queda vacía para quien no tiene nacimiento y defunción
con fecha y, como cualquier columna de números, se puede ordenar. Véase [Aritmética](GOQL.es#arithmetic).

Un recuento puede llevar una condición, escrita como una comprensión. En la lista de familias,
`len([c for c in child_ref_list if c.frel == "Birth" and c.mrel == "Birth"])` cuenta los hijos que lo son por nacimiento de ambos padres, y deja fuera
a los adoptados y a los hijastros.

### Contar valores distintos <a id="counting-different-values"></a>

`distinct(...)` cuenta cada valor distinto una sola vez. En la lista de personas, `len(distinct([f.father for f in parent_families]))` es cuántos
padres distintos tiene una persona en sus familias de origen. Un hombre que figura como padre en dos de ellas cuenta una vez, y una familia sin padre
registrado no cuenta. Reste uno, `len(distinct([f.father for f in parent_families])) - 1`, para los «otros padres» además de uno; muestra -1 para quien
no tiene ningún padre registrado.

Lo mismo sirve para cualquier campo: `len(distinct([e.place for e in events]))` es en cuántos lugares distintos ocurrieron los eventos de una persona. Sin
`distinct`, `len([f.father for f in parent_families])` cuenta las familias que tienen padre, así que restar los dos,
`len([f.father for f in parent_families]) - len(distinct([f.father for f in parent_families]))`, encuentra a un padre que figura en más de una de las
familias de origen de alguien, lo que suele ser una familia duplicada. Los dos funcionan también en una búsqueda, por ejemplo
`len(distinct([f.father for f in parent_families])) > 1`.

`distinct` necesita un campo que comparar (`f.father`, no solo `f`), y por ahora solo se puede contar, dentro de `len(...)`. Tab ofrece `distinct` después
de `len(`. Necesita un servidor con GOQL 0.5.19 o posterior; uno más antiguo muestra un error en la columna.

### Las personas de un evento <a id="an-events-people"></a>

Un evento no guarda a quién pertenece: es cada persona o familia la que lo enumera, con un papel (Primario, Testigo, Familia, ...). En la lista de eventos,
`event_refs` le da la vuelta, y `referrer` es la persona o familia de cada enlace. `event_refs['Primary'].referrer.primary_name` es la persona principal del
evento, la misma que Gramps muestra como participante principal.

Con eso se hace una columna con la edad de la persona en el evento:
`(date.sortval - event_refs['Primary'].referrer.birth.date.sortval) // 365`. Busque `type == 'Death'` para verla como edad de defunción, o agregue
`and (date.sortval - event_refs['Primary'].referrer.birth.date.sortval) // 365 > 90` para encontrar a todos los que murieron con más de 90. La edad cuenta
años de 365 días, así que cerca de un cumpleaños puede salir un año de más; dividir por `365.25` se acerca más. La celda queda vacía cuando la persona no tiene
un nacimiento con fecha, o cuando el evento pertenece a una familia.

Con varias personas de papel Primario, la columna elige una, siempre la misma. Use para esto `event_refs`, no `backlinks['Person']`: `backlinks` incluye a los
testigos y a cualquier otro vinculado al evento, sin distinguirlos. Necesita un servidor con GOQL 0.5.21 o posterior; uno más antiguo muestra un error en la
columna.

### Un atributo por su tipo <a id="an-attribute-by-its-type"></a>

Los atributos tienen una forma abreviada: ponga el nombre del tipo entre los corchetes. `attribute_list['Occupation'].value` muestra la primera Ocupación de
una persona, y en la lista de citas `source.attribute_list['Film'].value` muestra el atributo «Film» de la fuente citada. Sirven tanto los tipos propios de Gramps
(Occupation, Age, Nickname, ...) como los que haya inventado usted, escritos como los escribe Gramps. Funciona igual en una búsqueda, por ejemplo
`attribute_list['Occupation'].value == 'Farmer'`. Tab ofrece los campos del atributo después de `['Occupation'].`.

### Ordenar una lista <a id="sorting-a-list"></a>

Haga clic en el encabezado de cualquier columna para ordenar la lista por ella, y otra vez para invertir el orden. También funciona con sus propias columnas.

Las fechas se ordenan por fecha. Los eventos sin fecha, y las personas sin nacimiento o defunción, van primero en orden ascendente. Los nombres se ordenan como la
columna Nombre de la lista de personas: por apellido y luego por nombre de pila, o al revés, según el formato de nombre del árbol. Eso abarca las columnas Padre y
Madre de la lista de familias y cualquier columna de nombres suya. El Lugar de un evento se ordena como la lista de lugares, por el nombre propio del lugar y luego
por su título.

Unas pocas columnas no se pueden ordenar, y hacer clic en su encabezado no hace nada. Entre ellas están los tipos, como el de un evento. Gramps guarda un tipo como un
número, y esos números no están en orden alfabético (Matrimonio va antes que Nacimiento), así que ordenar por ellos parecería un error. Lo mismo ocurre con la columna
Tipo de la lista de objetos y con los títulos de las conversaciones y los relatos. En el diálogo Columnas, una columna que muestra un tipo dice «No se puede ordenar».

### Ordenar por dos cosas a la vez <a id="sorting-by-two-things-at-once"></a>

Cada columna que se puede ordenar tiene un **Después ordenar por** en sus detalles, en el diálogo Columnas. Hacer clic en el encabezado de la columna ordena primero por
ella, y las filas con el mismo valor por lo que elija ahí. Así se agrupan los registros por una cosa y se ordena cada grupo por otra. En la lista de personas, una columna
`birth.place.title` con **Nacimiento** como su «Después ordenar por» reúne a todos los nacidos en cada lugar, primero los más antiguos. Una columna con la edad de
defunción y **Nombre** enumera a las personas por edad, y por orden alfabético dentro de cada edad.

Elija otra de las columnas de la lista, o **Expresión personalizada…** para escribir una expresión GOQL propia, como `len(citations)`; Tab completa los nombres de campo, como
en el cuadro del valor. **Nada más** deja solo el orden habitual de la lista. Debajo, **Orden completo** detalla toda la ordenación, que termina con el orden habitual de la lista
(«Lugar de nacimiento, luego Nacimiento, luego Nombre»), que decide lo que siga empatado.

Las fechas se ordenan por fecha y los nombres siguen el formato de nombre del árbol, como en una columna. La segunda ordenación va en el mismo sentido que la columna: al
invertir la columna se invierte también.

En sus propias columnas, «Después ordenar por» forma parte de la columna, así que el de una compartida también se comparte. En una incorporada se guarda en este navegador, como el
orden de la lista, y **Restablecer los valores predeterminados** lo devuelve a su estado. Algunas columnas incorporadas ya traen uno: la columna Fecha de la lista de eventos ordena
los de la misma fecha por su descripción, y la columna Fuente de la lista de citas, por página.

No se pueden usar tipos, por la misma razón por la que no se pueden ordenar, ni tampoco un registro entero o una lista; el cuadro dice por qué al guardar. Si la expresión lee algo
que ninguna columna muestra todavía, como `birth.place.title`, al guardar la lista se recarga para traerlo.

### Ordenar listas grandes <a id="sorting-big-lists"></a>

Ordenar por un valor que está dentro de cada registro obliga al servidor a leer todos los registros de la lista para cada página que envía, lo que en un árbol grande tarda minutos y
ralentiza el servidor para todos. Por eso las columnas como las de fechas, padres, el lugar de un evento, la fuente de una cita, el texto de una nota y la mayoría de las suyas solo
ordenan mientras la lista tiene como máximo 5000 filas. En una más grande, el encabezado no responde, y al pasar el ratón por él se indica por qué; reduzca antes la lista con una
búsqueda o un filtro. Si una lista ordenada pasa de ese tamaño, por ejemplo al borrar la búsqueda, vuelve a su orden habitual y lo dice.

Las columnas que se guardan como un campo propio de cada registro, como ID de Gramps, Descripción, Página o Último cambio, ordenan con cualquier tamaño, y también la columna por la que
la lista está ordenada normalmente (Nombre en Miembros, Título en Lugares).

### Mantener sus columnas al día <a id="keeping-your-columns-up-to-date"></a>

Una columna que lee otro registro, como `birth.place.title`, se actualiza cuando se edita ese registro, igual que la columna incorporada Nacimiento sigue la edición de un nacimiento, y
`parent_families[0].father.primary_name` sigue la edición del padre. También lo hace un recuento de los eventos, citas, hijos, etcétera, del propio registro:
`len([e for e in events if e.type == "Burial"])` cambia cuando se edita uno de los eventos de la persona.

Si la lista está ordenada por un valor así (Nacimiento, Padre o una columna suya), editar el registro vinculado también mueve la fila a su nuevo sitio en la lista.

Unas pocas expresiones leen registros que la lista no puede vigilar: las referencias desde otros registros (`backlinks`) y un enlace dentro de la condición de un recuento, como
`len([e for e in events if e.place.title == "Chicago"])` (se vigilan los eventos, no sus lugares). Contar `f.father` en las familias de origen se vigila (se guarda en las familias), pero
`len(distinct([f.father.primary_name.first_name for f in parent_families]))` lee los registros propios de los padres, que no se vigilan. El diálogo las señala. Después de editar esos
registros, la columna puede quedar anticuada, incluso tras recargar la página, hasta que la lista se vuelva a traer del servidor: cuando busca, ordena o guarda el diálogo Columnas, o cuando
cambia el propio registro de esa fila.

## Filtros <a id="filters"></a>

Un botón **Filtros** junto al título de cada lista principal (Miembros, Familias, Eventos, Lugares, Repositorios, Fuentes, Citas, Objetos, Notas; todas las listas salvo Etiquetas) abre un
diálogo para reducir la lista.

Un filtro está hecho de **reglas**, como «Mujeres», «Personas con objetos» o «Fecha de nacimiento entre». Cada regla funciona como filtro por sí sola: elíjala y pulse Aplicar. Cuando una
no basta, un filtro puede combinar varias con Y, O y NO, y puede guardar esa combinación con un nombre para volver a usarla.

![Crear un filtro en la lista de personas con dos reglas, «Females» y «People with media»: al aplicarlo, la lista se reduce a 34 personas y el encabezado indica el filtro; al quitarlo, vuelve la lista completa](images/filters.gif)

### Elegir un filtro <a id="picking-a-filter"></a>

**Elegir un filtro…**, en lo alto del diálogo, enumera todo lo que puede aplicar a la lista en la que está:

- **Filtros guardados**: las combinaciones guardadas en este árbol
- **Filtros incorporados**: combinaciones ya hechas que vienen con Gramps Connect
- todas las **reglas** de esta lista, agrupadas por categoría (en Miembros, Relaciones, y luego Fechas, Propiedades, Asociaciones, Etiquetas, Privacidad)
- **Reglas personalizadas**: las escritas para este árbol

Escriba unas letras en el cuadro para encontrar una, elíjala y pulse Aplicar. En la lista no cambia nada hasta que pulsa Aplicar. La primera entrada, «Nuevo filtro», empieza de cero sin nada
elegido.

Una regla que necesita algo de usted, como «Fecha de nacimiento entre» o «Etiquetado», muestra sus cuadros justo debajo de la lista, listos para escribir. Rellénelos y pulse Aplicar.

El resto del diálogo queda recogido tras un conmutador plegado **▸ Editar opciones**, así que a la mayoría le basta con elegir algo y pulsar Aplicar. El editor completo para combinar reglas
está a un clic de distancia.

### Filtrar por parientes <a id="filtering-by-relatives"></a>

Para ver a la familia de alguien en la lista de personas, selecciónelo y use **Filtrar por parientes ▾** en el panel inferior. Está ahí para una persona y para una selección de varias, hasta
1000. El menú ofrece **Ascendientes**, **Descendientes**, **Padres**, **Hijos**, **Cónyuges y parejas** y **Hermanos y hermanas**.

Al elegir una opción se abre el diálogo Filtros con esa regla rellenada para las personas que seleccionó, resaltada un momento para que vea lo que se agregó. Pulse Aplicar para verlas. En la lista
no cambia nada hasta entonces.

La regla nueva se agrega al filtro que ya tiene, unida con Y. Si la lista muestra solo mujeres y elige Descendientes, obtiene a las mujeres de entre esos descendientes. Para obtener a todos los que
encuentran entre las dos reglas, cambie el grupo a O en el Generador de filtros. Para empezar de nuevo solo con los parientes, quite las demás reglas.

La regla nombra a las personas que seleccionó, no a los parientes encontrados, así que el filtro se mantiene al día: aplíquelo de nuevo después de agregar un hijo al árbol y el hijo estará incluido.
Se puede guardar como cualquier otro filtro. Las reglas y sus opciones se describen en [Reglas de parentesco](#relationship-rules).

El encabezado del menú nombra a las personas de las que parte: «Parientes de Thomas Hale:», o los de Thomas Hale y 2 más en una selección. Un nombre largo se corta; mantenga el puntero sobre él para
leerlo entero.

### Parientes de las personas que muestra una lista <a id="relatives-of-the-people-a-list-shows"></a>

Cuando la lista de personas está filtrada por una sola regla que dice a quién muestra, **Filtrar por parientes ▾** tiene una segunda sección que parte de esas personas en lugar de las seleccionadas. Esa
regla puede ser **En marcadores**, **Persona inicial** o una de las reglas de parentesco. Con la lista filtrada por En marcadores, la sección ofrece los parientes de las personas en marcadores; filtrada por
los ascendientes de la persona inicial, los parientes de esos ascendientes.

Elegir en esta sección reemplaza la regla de la lista en lugar de agregarse a ella, y la nueva conserva dentro la anterior. Su ficha nombra a las personas en marcadores, o a los ascendientes de la persona
inicial, y se calcula de nuevo cada vez que se ejecuta el filtro: marque a alguien más y la próxima vez se encontrarán también sus parientes.

Paso a paso, esto recorre el árbol hasta donde quiera. Filtre por sus marcadores, elija Ascendientes con Desde la generación 2 para obtener a los abuelos, y luego Hijos en la segunda sección para obtener a sus
hijos: los tíos y tías, y los padres. Una cadena puede tener hasta cuatro reglas de profundidad.

Una regla contenida en otra no puede tener marcado **Incluir a estas personas**, y tiene que partir de una sola cosa: personas elegidas una por una, un grupo u otra regla. Cuando la regla de la lista no encaja, o
el filtro tiene más de una regla, la segunda sección no aparece. Para cambiar las opciones de la regla de dentro, quite su ficha y construya la cadena de nuevo.

### Filtros incorporados <a id="built-in-filters"></a>

Todos los árboles empiezan con unos pocos filtros ya hechos, en «Filtros incorporados» de **Elegir un filtro…**:

- **Lagunas de la investigación**: personas sin fecha de nacimiento, a las que les falta uno de los padres o sin fuentes
- **Personas sin fuentes**
- **Personas incompletas**: personas con el nombre incompleto, sin fecha de nacimiento o con un evento al que le falta la fecha o el lugar
- **Familias sin fuentes** y **Eventos sin fuentes**, en esas listas

Vienen con la aplicación en lugar de guardarse en su árbol, así que los ven todos, incluidos los invitados, y pueden mejorar en versiones posteriores.

### Cambiar un filtro incorporado <a id="changing-a-built-in-filter"></a>

Elija un filtro incorporado, cambie sus reglas en **Editar opciones** y pulse **Guardar**. Eso guarda su versión en el árbol, donde ocupa el lugar del incorporado para todos. En la lista lleva detrás del nombre una
indicación de que está editado. Todo lo que lo usa, como una regla que coincide con un filtro guardado, usa desde entonces su versión.

**Restaurar el original**, en la parte inferior del diálogo, elimina su versión y devuelve la que venía con la aplicación. Justo después, un aviso ofrece **Deshacer**, por si cambia de idea.

Si una versión posterior de Gramps Connect cambia un filtro incorporado que usted ha editado, al elegirlo se muestra una nota que lo dice. **Conservar lo mío** mantiene su versión y la nota desaparece; **Usar la
versión nueva** restaura el original.

Para empezar un filtro aparte a partir de uno incorporado, use **Copiar…**.

### Ocultar un filtro incorporado <a id="hiding-a-built-in-filter"></a>

Un filtro incorporado no se puede eliminar, pero **Ocultar** (donde suele estar Eliminar) lo saca de la lista. Ocultar es solo para usted, en este navegador, y no cambia el árbol. **Mostrar los filtros incorporados
ocultos**, junto a la lista, los devuelve todos. Un filtro que usa uno oculto sigue funcionando.

### Las reglas incorporadas <a id="the-built-in-rules"></a>

Hay decenas de reglas incorporadas, que corresponden a las reglas de los filtros personalizados de la aplicación de escritorio. Ejemplos para Miembros:

- Mujeres / Hombres
- sin fecha de nacimiento registrada
- sin padres
- tiene objetos
- etiquetado con un nombre que usted escribe (cualquier etiqueta del árbol)
- nacido o fallecido entre dos fechas que usted escribe (cualquier fecha
  que Gramps entienda, no solo un año)

#### Reglas de parentesco <a id="relationship-rules"></a>

En la lista de personas, las reglas de **Relaciones** encuentran a personas por su parentesco con las que usted elija: **Ascendientes de**, **Descendientes de**, **Padres de**, **Hijos de**, **Cónyuges y parejas de** y
**Hermanos y hermanas de**. **Agregar una persona…** busca a alguien para agregarlo. Cada persona aparece como una ficha con su nombre y su ID de Gramps, y una regla puede partir de hasta 1000. De una que se ha eliminado
desde entonces se indica que no se encuentra.

Encima de la búsqueda, **La persona inicial** y **Personas en marcadores** agregan un grupo en lugar de una sola persona. Un grupo se calcula cada vez que se ejecuta el filtro, así que la regla sigue los cambios de persona
inicial o de marcadores. Los grupos no cuentan para las 1000.

Cada regla tiene unas pocas opciones:

- **Generaciones** (Ascendientes y Descendientes): hasta dónde llegar. Si se deja en «Todos», todas las generaciones.
- **Desde la generación** (Ascendientes y Descendientes): la generación más cercana que se conserva. Es 1, los padres o los hijos, salvo que la cambie; 2 empieza en los abuelos o los nietos. Alguien emparentado de dos
  maneras cuenta por la más cercana.
- **Solo padres biológicos** (Ascendientes y Padres): deja fuera a los padres adoptivos, padrastros y padres de acogida.
- **Con sus cónyuges** (Descendientes e Hijos): agrega a los cónyuges y parejas de todos los encontrados.
- **Incluir medio hermanos y medio hermanas** (Hermanos y hermanas): desactivada, encuentra a los hijos de los mismos padres, como en Gramps; activada, agrega a los que solo comparten uno.
- **Incluir a estas personas**: agrega al resultado a las personas que eligió. Sin ella quedan fuera, salvo que una esté emparentada con otra en la misma regla, como dos hermanos elegidos juntos en Hermanos y hermanas.

Un filtro puede encontrar como máximo 10 000 personas con estas reglas. Si se pasa, el diálogo lo dice y sugiere menos generaciones o menos personas.

Un invitado solo ve a las personas que no son privadas, así que para él estas reglas se detienen en una persona privada: no se encuentran ascendientes a través de un padre o una madre privados.

#### Reglas incorporadas en todas las listas <a id="built-in-rules-on-every-list"></a>

Todas las listas con un botón Filtros (todas menos Etiquetas) tienen un conjunto básico de reglas incorporadas. Cada una recibe las que tienen sentido para ese tipo:

- **Etiquetado** (con un nombre de etiqueta que usted escribe), **Privado** y **No privado**, en todas las listas
- con notas, en todas menos Notas
- con objetos, en Familias, Eventos, Lugares, Fuentes y Citas
- con fuentes, en Familias, Eventos, Lugares y Objetos
- con atributos, en Miembros, Familias, Eventos, Fuentes, Citas y Objetos
- **Personas sin usar**, **Familias sin usar**, **Eventos sin usar**, etcétera, una en cada lista (véase [Encontrar registros sin usar](#finding-unused-records))

#### Reglas de cada tipo <a id="rules-for-each-type"></a>

Todas las listas menos Miembros tienen además la mayoría de las reglas propias de la aplicación de escritorio para su tipo, con un valor que rellenar:

- **Familias:** el nombre de pila contiene, el apellido contiene y el ID de Gramps coincide con una expresión regular, cada una para el padre, la madre o cualquier hijo;
  El tipo de relación es; Número de hijos; Tiene un evento de familia del tipo (opcionalmente entre dos fechas); Tiene un evento de familia cuyo nombre de lugar o cuya descripción contiene; Tiene el atributo; Cita la fuente
  con el ID de Gramps; Tiene una cita cuyo volumen o página contiene; Número de ordenanzas SUD
- **Eventos:** El tipo de evento es, Fecha del evento entre, La descripción contiene, Tiene el atributo (un tipo de atributo y parte de su valor)
- **Lugares:** El tipo de lugar es, El nombre contiene (el nombre propio del lugar o uno alternativo), El código contiene, Lugares sin coordenadas
- **Fuentes:** El título, el autor, la abreviatura o la información de publicación contiene, Número de repositorios, El número de catálogo del repositorio contiene, Tiene el atributo
- **Citas:** El volumen o la página contiene, Confianza de al menos, Fecha entre, El ID de Gramps de la fuente es o coincide con una expresión regular, El título o el autor de la fuente contiene, Tiene el atributo
- **Objetos:** El título, el tipo de medio o la ruta contiene, Fecha entre, Tiene el atributo, Cita la fuente con el ID de Gramps, Tiene una cita cuyo volumen o página contiene
- **Repositorios:** El nombre contiene, El tipo de repositorio es, La dirección contiene, La dirección web contiene
- **Notas:** El texto contiene, El texto coincide con una expresión regular, El tipo de nota es

#### Reglas que comparten esas listas <a id="rules-shared-by-those-lists"></a>

Esas ocho listas comparten además estas reglas:

- **El ID de Gramps es**, **El ID de Gramps coincide con una expresión regular**, **Cambiado desde** y **Número de referencias** (más de, menos de o exactamente una cantidad), en las ocho
- **Las notas contienen el texto**, **Las notas coinciden con una expresión regular** y **Tiene una nota del tipo**, en todas menos Notas
- **Tiene una cita con confianza de al menos**, en Familias, Eventos, Lugares y Objetos

#### Rellenar los valores <a id="filling-in-values"></a>

Un valor de tipo (de evento, lugar, nota, repositorio, relación o atributo) ofrece los tipos estándar de Gramps mientras escribe, y también acepta el nombre de uno personalizado. Los atributos de fuentes y citas son siempre
personalizados en Gramps, así que escriba simplemente el nombre. Las coincidencias de texto y de expresiones regulares no distinguen mayúsculas de minúsculas, como en la aplicación de escritorio. **Cambiado desde** toma una
fecha como 2024-05-01, con una hora opcional como 2024-05-01 14:30, en su propia zona horaria.

#### Diferencias con la aplicación de escritorio <a id="differences-from-the-desktop-app"></a>

Unas pocas reglas de escritorio funcionan aquí de otra manera:

- Las reglas de **fecha entre** usan un simple intervalo de fechas. La de escritorio cuenta también como coincidentes las fechas «hacia» y «antes de».
- **El nombre contiene**, en Lugares, y la del nombre de lugar de los eventos de familia no buscan en el título completo del lugar, formado con los lugares que lo contienen.
- Las reglas de nombres de los miembros de una familia miran el primer apellido de cada nombre. Es el apellido principal, salvo que una persona con varios haya marcado como principal uno posterior.
- **La dirección contiene**, en Repositorios, busca en cada parte de una dirección (calle, ciudad, país, ...) por separado, así que un texto que abarca dos partes, como «Main St, Springfield», no coincide.
- **El ID de Gramps de la fuente es**, en Citas, encuentra lo que dice. La misma regla en la aplicación de escritorio (Gramps 6.0) nunca coincide con nada.
- Las reglas de **Relaciones** parten de personas que usted elige, hasta 1000 en una regla. Las de ascendientes y descendientes de escritorio parten de una sola. Sus reglas de padres, hijos, cónyuges y hermanos parten solo de las
  personas que coinciden con otro filtro, así que para encontrar ahí a los hermanos de una persona hay que crear antes un filtro para ella.
- **Hermanos y hermanas de** mira todas las familias en las que una persona es hijo o hija, y puede incluir a los medio hermanos. La regla de hermanos de escritorio mira solo la primera familia de origen.
- **Desde la generación** cuenta a cada persona por su parentesco más cercano. Las reglas de escritorio de «al menos <N> generaciones» cuentan todos los caminos por los que alguien está emparentado, así que, si hubo un matrimonio
  entre primos, alguien que es a la vez abuelo y bisabuelo coincide ahí con «desde la generación 3», pero aquí no.

Miembros tiene sus propias reglas, descritas arriba. Las demás reglas de escritorio para personas aún no están aquí; mientras tanto, puede escribir las suyas como reglas personalizadas.

#### Marcadores, persona inicial y filtros guardados <a id="bookmarks-home-person-and-saved-filters"></a>

Tres reglas usan lo que ya está establecido en la aplicación en lugar de un valor que usted escribe:

- **En marcadores**, en todas las listas, coincide con los registros señalados con una estrella como [marcadores](#bookmarks). Son los marcadores compartidos del árbol, así que encuentra los mismos registros para todos.
- **Persona inicial**, en Miembros, coincide con su [persona inicial](#the-home-person). Está atenuada hasta que establezca una. La versión de escritorio de esta regla usa la persona predeterminada de la base de datos, que puede
  ser otra.
- La regla que coincide con un filtro guardado aparece en **+ Agregar regla**, en **Filtros guardados**, una vez por cada filtro guardado de la misma clase. Coincide con lo que coincida ese filtro, así que puede partir de uno
  que ya guardó, o usar NO para encontrar a todos los que deja fuera. Un filtro guardado puede usar otro. El que está editando aparece atenuado en la lista, porque un filtro no puede usarse a sí mismo.

Estas reglas usan los marcadores, la persona inicial y los filtros guardados tal como están cuando hace clic en **Aplicar**. Si más tarde cambia un marcador o un filtro guardado, aplique el filtro de nuevo para recogerlo.

### Combinar reglas en un filtro <a id="combining-rules-into-a-filter"></a>

Abra **Editar opciones** para ver el **Generador de filtros**. Lo que haya elegido en **Elegir un filtro…** ya está ahí, así que puede empezar con una regla y agregar más.

**+ Agregar regla** abre una lista de las mismas reglas, agrupadas igual y con búsqueda; haga clic en una para agregarla. Cuando el filtro está vacío, la lista ya está abierta.

Combine varias reglas con Y u O, y anide un grupo de reglas dentro de otro para mezclar ambos. Niegue cualquier regla o grupo completo con su propia casilla **NO**. No hay que crear un filtro «no» aparte, a diferencia de la
aplicación de escritorio.

Por dentro, el diálogo construye el mismo GOQL que usa el modo GOQL del cuadro de búsqueda, que se muestra en solo lectura debajo del Generador de filtros.

#### Cuando no hay reglas que agregar <a id="when-there-are-no-rules-to-add"></a>

Si una lista no tiene nada que elegir, ni reglas incorporadas ni reglas personalizadas, **+ Agregar regla** no muestra un cuadro de búsqueda vacío. Dice que aún no hay reglas para esa lista y señala el botón **Reglas
personalizadas**, justo encima del Generador de filtros. En cuanto guarda ahí una regla personalizada, aparece en **+ Agregar regla** con el cuadro de búsqueda habitual.

### Cambiar un filtro guardado <a id="changing-a-saved-filter"></a>

Para cambiar un filtro guardado, elíjalo y edite sus reglas en Editar opciones. Mientras lo hace, aparece una nota «Cambios sin guardar» junto al desplegable.

Si elige otra cosa en **Elegir un filtro…** mientras se muestra esa nota, antes se le pide confirmación, así que una edición a medias nunca se descarta sin más. Pasar de una regla sola a otra no pregunta, porque volver a
elegir la regla es un clic.

### Guardar un filtro <a id="saving-a-filter"></a>

- **Guardar** (activo en cuanto ha cambiado algo) guarda sus cambios en el filtro cargado.
- **Copiar…** deja intacto el original y crea un filtro aparte, llamado de entrada «nombre de ese filtro (copia)».
- **Guardar…** (cuando no hay ningún filtro guardado elegido) da nombre a un filtro nuevo por primera vez, así que también se puede guardar una sola regla con sus valores rellenados.

Copiar y Guardar rechazan un nombre que ya usa otro filtro guardado de la
misma lista, en el propio diálogo de nombre, para que un segundo filtro no
pueda ocultar al primero.

### Eliminar un filtro <a id="deleting-a-filter"></a>

**Eliminar** borra el filtro guardado elegido y vacía el Generador de filtros. Está en la fila de botones inferior, junto a Limpiar, Guardar y Aplicar, y está desactivado salvo que haya un filtro guardado elegido. Las reglas
incorporadas y las personalizadas no se pueden eliminar desde aquí. En un filtro incorporado, el botón es **Ocultar**, o **Restaurar el original** si se ha editado (véase [Filtros incorporados](#built-in-filters)).

### Reglas personalizadas <a id="custom-rules"></a>

¿Necesita una regla que no está en la lista incorporada? **Reglas
personalizadas**, dentro de Opciones de edición, abre un pequeño gestor
donde da nombre y guarda un fragmento de GOQL en bruto. Es el único lugar
de Filtros que acepta texto de consulta en bruto. Una «i» en un círculo a
su lado abre la misma referencia de sintaxis GOQL que usa el cuadro de
búsqueda.

El fragmento se ejecuta contra su árbol en segundo plano mientras escribe,
así que **Crear** y **Guardar** solo se activan cuando es válido. Una
errata se detecta en el momento, no la próxima vez que se use la regla.

El cuadro del fragmento tiene el mismo autocompletado con Tab que el cuadro de búsqueda GOQL (véase [Autocompletado con Tab en la búsqueda GOQL](#tab-completion-in-goql-search)). Un parámetro como `{minAge}` cuenta como un
valor, así que `birth.date.sortval < {minAge} ` + Tab sigue ofreciendo `and` y `or`.

Edite o elimine cualquier regla que haya creado. Desde entonces está en **Elegir un filtro…**, en Reglas personalizadas, para usarla sola, y en **+ Agregar regla** para combinarla con otras.

#### Nombres de columnas en las reglas <a id="column-names-in-rules"></a>

Una regla puede nombrar una columna entre acentos graves, como en el cuadro de búsqueda (véase [Usar el nombre de una columna en GOQL](#using-a-columns-name-in-goql)). La regla queda vinculada a la columna: cambie la expresión
de la columna, y todas las reglas que la nombran, y todos los filtros guardados que usan esas reglas, siguen el cambio la próxima vez que se ejecutan. Cambiar el nombre de la columna no rompe la regla; al editarla se ve el
nombre nuevo.

Las reglas se comparten con todos los que usan el árbol, así que una regla solo puede nombrar columnas incorporadas y columnas compartidas con el árbol, no las que se guardan solo en su navegador. Si se elimina del árbol una
columna que nombra una regla, al usar la regla se indica qué regla y qué columna.

#### Reglas con parámetros <a id="rules-with-parameters"></a>

Una regla personalizada puede tener sus propios parámetros con nombre y tipo, como las reglas incorporadas de etiqueta y fecha. Agregue uno o más parámetros (Texto o Entero) y haga referencia a cada uno como `{name}` en el GOQL.
Una vez guardada, al elegir la regla se muestra un cuadro para cada valor, igual que en una regla incorporada que necesita uno.

### Dónde se guardan los filtros y las reglas <a id="where-filters-and-rules-are-kept"></a>

Los filtros guardados y las reglas personalizadas se guardan en el árbol, así que puede usarlos cualquiera que lo use. Cada uno es un objeto con la etiqueta «Saved Filter» o «Custom Rule», y así aparece en la lista de objetos.
Su columna Tipo dice «Filtro guardado» o «Regla personalizada» en lugar de «Documento», para que se distingan de los documentos de verdad.

Cámbielos en Filtros, como se describe arriba, no desde la lista de objetos. Eliminar uno ahí lo quita para todos y, como cualquier otro cambio, se puede deshacer desde el Historial.

### Encontrar registros sin usar <a id="finding-unused-records"></a>

Cada lista tiene una regla incorporada que encuentra los registros que nada más usa en el árbol: **Personas sin usar**, **Familias sin usar**, **Eventos sin usar**, **Lugares sin usar**, **Repositorios sin usar**, **Fuentes sin
usar**, **Citas sin usar**, **Objetos sin usar** y **Notas sin usar**. Están en **Asociaciones**, en **+ Agregar regla**. Juntas hacen el trabajo de la herramienta de escritorio que elimina los objetos no usados, que los
muestra todos en una ventana.

Un registro cuenta como sin usar cuando nada apunta a él. Un evento que no es de nadie, una nota que no está adjunta a nada, una fuente sin citas, un lugar sin eventos y sin lugares dentro. Una familia sin usar no tiene a nadie. Una
persona sin usar no pertenece a ninguna familia y no tiene asociaciones, ni con nadie ni de nadie. Una nota que enlaza con un registro, como una imagen puesta en el texto de una nota, cuenta como que lo usa.

Algunos registros están pensados para ir sueltos, así que estas reglas los dejan fuera: las notas de tareas pendientes y de enlaces (como hace la herramienta de escritorio), las conversaciones, los mensajes, los relatos, los
expedientes del tablero de pruebas y sus redacciones, los artículos del blog y los objetos propios de la aplicación: grampletes, filtros guardados, reglas personalizadas, columnas de lista, capas de mapa, e informes y
exportaciones generados.

Una foto o un evento usados en un relato, y un registro fijado en un tablero de pruebas, cuentan como usados (véase
[Relatos y expedientes en Referenciado por](Data-Model-and-Editing.es#stories-and-case-files-in-referenced-by)). Un relato o un expediente guardado antes de que se agregara esto solo cuenta cuando se edita y se guarda de nuevo. Hasta
entonces, lo que muestra puede aparecer como sin usar.

Eliminar registros sin usar puede dejar a otros sin uso. Cuando haya eliminado las citas sin usar, puede que a sus fuentes no les quede ninguna, así que ejecute después **Fuentes sin usar** otra vez. La herramienta de escritorio
funciona igual.

Para eliminar lo que encuentra una regla, véase [Actuar sobre todo lo que encuentra un filtro](#acting-on-everything-a-filter-finds). Una eliminación se puede deshacer: véase
[Deshacer una eliminación](Data-Model-and-Editing.es#undoing-a-delete).

### Actuar sobre todo lo que encuentra un filtro <a id="acting-on-everything-a-filter-finds"></a>

Para eliminar o etiquetar todos los registros que encuentra un filtro o
una búsqueda, pulse Ctrl/Cmd+A en la lista para seleccionarlos todos y
luego use Eliminar o Etiqueta. Véase
[Seleccionar todo lo que muestra una lista](Data-Model-and-Editing.es#selecting-everything-a-list-shows).

## La persona inicial <a id="the-home-person"></a>

Defina una persona concreta como su propio punto de referencia en el
árbol. La página de Inicio y algunos complementos de la comunidad se basan
en ella.

Al abrir la lista de personas por primera vez en una sesión, la persona
inicial aparece seleccionada en lugar de la primera fila, salvo que haya
llegado con una persona concreta ya elegida.

### Cambiar o quitar la persona inicial <a id="changing-or-clearing-the-home-person"></a>

En la tarjeta **Persona y familia iniciales** de la página Inicio, el lápiz junto al nombre de su persona inicial elige a otra. El mismo diálogo tiene una opción para no tener ninguna, que la quita y deja la página Inicio, los
diagramas y la lista de personas como están para quien nunca ha establecido una.

Su elección se guarda en este navegador, así que otro equipo o navegador empieza sin ella, salvo que el propietario del árbol haya vinculado su cuenta a una persona (véase más abajo).

### La persona vinculada a su cuenta <a id="the-person-linked-to-your-account"></a>

El propietario del árbol puede vincular su cuenta a la persona que es usted en el árbol (véase [Vincular un usuario a una persona](Administration-and-Settings.es#linking-a-user-to-a-person)). Esa persona es entonces su persona inicial en
todos los equipos y navegadores donde inicie sesión, sin que usted establezca nada.

Aun así puede elegir a otra, o ninguna; esa elección vale solo en ese navegador. Cuando es distinta de la persona vinculada a su cuenta, el mismo diálogo tiene **Volver a mí**, que regresa a esa persona.

Solo el propietario puede establecer o cambiar el vínculo, así que, si está mal, pídaselo. Necesita un servidor Gramps Web API 3.27 o posterior.

### La persona inicial propia del árbol <a id="the-trees-own-home-person"></a>

Un árbol también puede tener su propia persona inicial: la que se establece en Gramps con **Editar → Establecer la persona inicial**, que viene con él cuando abre un árbol desde Gramps o importa una copia de seguridad de Gramps. Cuando no
ha elegido a nadie en este navegador y su cuenta no está vinculada a una persona, esa es su persona inicial. Elegir a otra no cambia la propia del árbol, que Gramps sigue mostrando.

### Ir a la persona inicial <a id="going-to-the-home-person"></a>

El botón de la casa, en el extremo derecho del encabezado de la lista de personas, frente a **Filtros**, salta directamente a su persona inicial: la selecciona en la lista y muestra sus detalles, esté donde esté en la lista.

Si aún no ha establecido una, el botón convierte en su persona inicial a la que está seleccionada, como **Editar → Establecer la persona inicial** en Gramps. Sin nadie seleccionado, está atenuado.

### La familia inicial <a id="the-home-family"></a>

La familia inicial es un marcador con nombre: una familia a la que vuelve a menudo, como la pareja de la que descienden todos los primos de un proyecto. Está en la página Inicio, en la tarjeta **Persona y familia iniciales**.

Empieza siendo la propia familia de su persona inicial (la primera, si tiene varias), o la de sus padres si no tiene una propia. Después se queda como está, aunque cambie de persona inicial.

El lápiz de al lado elige otra familia; o elija **Usar la familia de la persona inicial** en el mismo diálogo para establecerla a partir de su persona inicial actual. Como la persona inicial, se guarda en este navegador, por separado
para cada árbol, y nadie más nota la diferencia.

El botón de la casa, en el extremo derecho del encabezado de la lista de familias, salta a ella, como hace el de Miembros con la persona inicial. Si no hay familia inicial, el botón convierte en ella a la familia seleccionada.

Las búsquedas, los filtros y los grampletes pueden usarla por su nombre (véase
[La persona inicial, la familia inicial y los marcadores en GOQL](#the-home-person-home-family-and-bookmarks-in-goql)).

### El parentesco con su persona inicial <a id="relationship-to-your-home-person"></a>

Cuando selecciona a una persona en Miembros, una línea justo debajo de los botones de lo alto del panel derecho dice qué parentesco tiene con su persona inicial, por ejemplo que Xena Cousin es prima segunda de Hal Home, o que es su
suegra. **Gráfico** muestra a las personas que hay en medio en la [ventana de parentesco](Data-Model-and-Editing.es#the-relationship-window). Con dos personas seleccionadas, la misma frase las relaciona entre sí (véase
[Qué parentesco tienen dos personas seleccionadas](Data-Model-and-Editing.es#how-two-selected-people-are-related)).

La búsqueda sigue a padres, hijos, hermanos y matrimonios hasta 15 enlaces; más allá, la línea dice que no son parientes. De la propia persona inicial dice que lo es. Espera un momento después de que selecciona a alguien, así que pasar
deprisa por la lista no busca en cada fila del camino.
