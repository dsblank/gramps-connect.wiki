<!-- translated-from-sha: 3c10fbb38885 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Stories-and-Photos) · [Deutsch](Stories-and-Photos.de) · [Français](Stories-and-Photos.fr) · [Nederlands](Stories-and-Photos.nl) · [简体中文](Stories-and-Photos.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Relatos y fotos

Formas de contar la historia de su familia: relatos de vida generados,
un blog familiar y fotos que puede comparar y etiquetar.

## Relatos de vida <a id="life-stories"></a>

Para cualquier persona o familia, la aplicación compone una presentación
narrativa de su vida: sus eventos, los lugares donde ocurrieron y las
fotos relacionadas, con una breve descripción escrita para cada momento.
Son editables, no fijos.

![Editar el relato de Jorge VI: elegir la diapositiva de su nacimiento, agregar una frase a su texto y reproducirla a pantalla completa con «Present», donde la nueva frase aparece bajo la foto de York Cottage](images/stories.gif)

### Empezar un relato nuevo <a id="starting-a-new-story"></a>

Hay dos formas de empezar uno:

- **Desde la página Relatos:** haga clic en **Nuevo relato**, elija **Una
  persona** o **Una familia** y búsquela por nombre o ID de Gramps.
- **Desde la persona o la familia:** use el **+** de la sección Relatos de sus
  detalles.

En ambos casos, el relato se crea a partir de sus eventos y se agrega a sus
Relatos, así que figura tanto en la página Relatos como en la persona o familia.
**Nuevo relato** se ofrece a cualquiera que pueda agregar y editar en el árbol.

### Opciones al generar un relato <a id="options-when-generating-a-story"></a>

Al generar un relato se ofrecen antes un par de opciones:

- **Para una persona:** si incluir también a sus familias (cónyuge, hijos,
  padres, hermanos), no solo sus propios eventos.
- **Para una familia:** qué nacimientos y defunciones de sus miembros
  incluir.

### Qué dice un relato generado <a id="what-a-generated-story-says"></a>

Cada diapositiva empieza con una frase, que luego puede reescribir. Las frases se
escriben en inglés, sea cual sea el idioma de la aplicación, así que reescríbalas
con sus propias palabras si escribe en otro. Las personas se nombran como se
dirían en voz alta, con el nombre de pila primero («George V Windsor»), sin ID. Un
sufijo como «Jr» o «III» se conserva, pero un título que una importación GEDCOM
guardó como sufijo («King of England») se omite.

Cuando un momento pertenece a un pariente, la frase dice quién es: «Su
padre, George V Windsor, nació…», «Sus padres, … se casaron…», «Su hija,
… murió…». La diapositiva inicial cuenta los momentos y da los años de la
persona, por ejemplo «13 momentos de la vida de George VI Windsor
(1895–1952).»

Los lugares en las frases omiten las partes vacías del nombre del lugar, códigos
como los postales y una parte que solo repite la anterior, así que
«, Florence, , Florence, Italy» se lee «Florence, Italy». La propia descripción de
un evento se agrega tras la frase, sin las marcas de nota («[124]») que trae el
texto copiado de Wikipedia, y recortada a su primera frase cuando es larga.
Empieza con mayúscula aunque la descripción no lo haga.

### Eventos sin una frase preparada <a id="events-without-a-ready-made-sentence"></a>

Los eventos comunes tienen su propia frase («was born», «were married»,
«retired»). Cualquier otro se nombra, seguido de a quién pertenece: «Cause of
death of Abraham Lincoln on 14 Apr 1865 in Ford's Theater, Washington DC, USA.»
Los tipos de evento propios de Gramps se escriben ahí con las mayúsculas de una
frase corriente («Cause of death», no «Cause Of Death»). Un tipo de evento
personalizado conserva las mayúsculas que usted le dio, porque puede contener un
nombre o una abreviatura.

Los datos administrativos que una importación GEDCOM deja como eventos,
como «_UPD» (cuándo se cambió el registro por última vez), un número de
antepasado o un «Reference Number» sin fecha ni lugar, no tienen
diapositiva.

### Fotos en un relato generado <a id="photos-on-a-generated-story"></a>

Una diapositiva muestra la foto propia del evento si la tiene. Si no,
muestra el retrato de la persona de quien trata el momento y, en un evento
de pareja como un matrimonio, los retratos de ambos cónyuges. Si tampoco
hay, muestra una foto del lugar. Los eventos propios de la persona no
repiten su retrato en cada diapositiva: como cualquier diapositiva sin
foto, muestran la foto de la diapositiva inicial.

### Editar un relato <a id="editing-a-story"></a>

Editar un relato se organiza como el editor de relatos descargados
(véase [Cambiar un relato descargado](#changing-a-downloaded-story)):
las diapositivas en una lista a la izquierda, los campos de la
diapositiva elegida en el centro y el propio relato reproduciéndose a la
derecha. En una pantalla estrecha, los tres se apilan.

Cada fila de la lista muestra la primera foto de la diapositiva y su título, o su
evento si no tiene título propio. Haga clic en una diapositiva para editarla, y
arrastre el tirador (⋮⋮) de su izquierda arriba o abajo en la lista para moverla
(véase [Arrastrar para reordenar](Data-Model-and-Editing.es#dragging-to-reorder) para
pantallas táctiles y teclado). **Relato**, arriba de la lista, contiene los ajustes
propios del relato (véase más abajo).

Una diapositiva tiene un título, un evento, su texto y sus fotos. El evento decide
la fecha y el lugar de la diapositiva, que se toman del árbol cada vez que se
muestra el relato. Junto al encabezado de la diapositiva, **Duplicar** hace una
copia justo detrás y **Eliminar** la quita.
**Agregar diapositiva**, bajo la lista, coloca una diapositiva nueva y vacía justo
después de la que está editando.

### Ajustes del relato <a id="story-settings"></a>

**Relato**, arriba de la lista de diapositivas, tiene el título del
relato y dos ajustes:

- **Idioma**: el idioma en que está escrito el relato, como un código
  corto del tipo `en`, `de` o `fr-CA`. Un relato descargado lo guarda,
  así que los botones del visor están en ese idioma cuando los tiene. Si
  se deja vacío, una descarga usa el idioma configurado en Gramps
  Connect.
- **Mapa**: cómo empieza el mapa cuando se reproduce el relato.
  **Elección del espectador** (de forma predeterminada) y **Mapa actual** empiezan en
  el mapa de hoy, **Mapas históricos para el año de cada diapositiva**
  empieza en el mapa de la época de cada diapositiva, y **Sin mapa**
  reproduce el relato sin él. Los lectores pueden seguir cambiando entre
  el mapa actual y el histórico mientras lo ven.

Ambos se aplican a Presentar, a la vista previa junto al editor y a las
descargas.

### Varias fotos en una diapositiva <a id="several-photos-on-a-slide"></a>

Una diapositiva puede mostrar varias fotos. **Seleccionar existente…** elige una de
los objetos de su árbol, y **Subir foto** agrega otras nuevas desde su equipo (pasan
a ser objetos de su árbol en el acto, aunque después cancele el relato). Arrastre una
foto por su tirador (⋮⋮) para ordenarlas; **Quitar** saca una de la diapositiva y la
deja en su árbol.

Cuando se reproduce el relato, la diapositiva muestra su primera foto,
con una pequeña miniatura de cada foto debajo: haga clic en una para
mostrarla en su lugar. Los relatos descargados conservan todas las
fotos, salvo las que omitan las opciones de privacidad, que se comprueban
foto por foto. En una diapositiva solo aparecen imágenes: un PDF u otro
archivo se puede agregar, pero no se muestra. Una diapositiva sin fotos
propias muestra la primera foto de la diapositiva inicial, como antes.

### Presentar un relato <a id="presenting-a-story"></a>

**Presentar**, bajo el título del relato, lo reproduce a pantalla completa, una
diapositiva cada vez. Use las flechas del teclado o deslice el dedo para pasar de una
a otra. Cuando el relato tiene lugares, un mapa llena el fondo y se desplaza al lugar
de cada diapositiva. Un lugar que solo es un punto se muestra con su región alrededor
(Le Havre con París y Londres a la vista), para que se sepa dónde está. Un lugar con
una forma o una capa de mapa histórico se encuadra a su alrededor, pero nunca más
cerca que la ciudad en que está. Las formas conservan el color y la opacidad de
relleno que se les dio en el editor de capas de mapa, como en la vista Mapa.

La diapositiva inicial muestra dónde transcurre todo el relato: el mapa
abarca todos sus lugares a la vez, con un punto en cada uno. Desde el
primer momento, un alfiler marca el lugar de la diapositiva actual, y una
diapositiva sin lugar deja el mapa donde estaba, con el alfiler atenuado.

### Dar formato al texto de una diapositiva <a id="formatting-a-slides-text"></a>

El texto de una diapositiva puede usar **negrita** y *cursiva* (los
botones sobre el campo de texto, o escribiendo directamente `**negrita**`
y `*cursiva*`). Los saltos de línea que escriba se conservan al
presentar, y una línea en blanco empieza un párrafo nuevo. Nada más se
trata como formato, así que el texto se ve igual en un relato
descargado que aquí.

### Descargar un relato <a id="downloading-a-story"></a>

**Descargar**, junto a **Presentar** en un relato, lo guarda como un
único archivo `.story.zip`: el texto, las fechas y los lugares de cada
diapositiva, sus fotos, y las formas del mapa y capas de mapas
históricos. El archivo no necesita nada más para abrirse: ni Gramps
Connect, ni servidor, ni cuenta. Es una instantánea, así que los cambios
posteriores en su árbol no alteran un relato ya descargado.

Las fotos se reducen para verlas en pantalla y se guardan en un formato
compacto. Sus metadatos ocultos, como los datos de la cámara y la
ubicación GPS, se eliminan. Sus originales del árbol no se tocan.

El formato es abierto y está documentado, así que otros programas también
pueden crear y mostrar relatos. La especificación y los ejemplos están
en el proyecto
[gramps-connect-stories](https://github.com/dsblank/gramps-connect-stories).

### Opciones de privacidad al descargar <a id="privacy-options-when-downloading"></a>

Un archivo descargado deja atrás los controles de acceso de su árbol, así
que el diálogo de descarga pregunta qué incluir:

- **Incluir datos marcados como privados** (desactivado de forma predeterminada).
  Desactivado omite las diapositivas sobre eventos o personas privados,
  las fotos y capas de mapa privadas, y el lugar de cualquier
  diapositiva cuyo lugar sea privado. Solo aparece si puede ver registros
  privados; si no puede, nunca se le enviaron.
- **Incluir personas vivas** (desactivado de forma predeterminada). Desactivado omite
  las diapositivas sobre cualquiera que pueda seguir vivo, y cualquier
  foto en la que aparezca, con la misma regla que las exportaciones del
  propio Gramps.
- **Incluir los ID de los registros** (desactivado de forma predeterminada). Agrega los ID
  de Gramps de los eventos y fotos del relato, para que alguien con
  acceso a su árbol pueda volver a encontrar los registros.

Al cambiar los interruptores, el diálogo muestra cuántas diapositivas y
fotos se incluirán y qué se deja fuera. El texto escrito en una
diapositiva nunca se cambia, así que compruebe que no menciona a nadie que
esté dejando fuera. Un relato que trata él mismo de una persona viva
o privada no se puede descargar hasta que active el interruptor
correspondiente.

### Compartir un relato descargado <a id="sharing-a-downloaded-story"></a>

Un `.story.zip` descargado es un único archivo que puede enviar por
correo, guardar en una memoria USB o compartir con cualquier servicio de
archivos. Quien lo reciba puede abrirlo en el
[Gramps Connect Story Viewer](https://dsblank.github.io/gramps-connect-stories/),
una página web gratuita que lo reproduce exactamente como **Presentar**:
elija o suelte el archivo y use las flechas del teclado o deslice entre
diapositivas. El relato nunca se sube; se queda en su equipo.

Para mostrar un relato en un blog o una web familiar, la página del
Story Viewer tiene un pequeño fragmento de código para pegar.

### Compartir un relato por enlace <a id="sharing-a-story-by-link"></a>

Si guarda el archivo en un sitio web, el Story Viewer puede abrirlo desde
allí. Pegue la dirección del archivo en el campo para un enlace a un
.story.zip, bajo **Abrir un relato…**, y elija **Abrir enlace**. El
relato se abre, y la dirección de la propia página pasa a ser un enlace
directo a él: la dirección del visor con `?src=` y la dirección del
archivo agregadas.

Mientras se reproduce un relato abierto así, **Copiar enlace** en la
barra superior copia ese enlace, incluida la diapositiva en la que está,
para que quien lo abra empiece ahí. Un relato abierto desde un archivo
de su equipo no tiene enlace que compartir, así que el botón no
aparece.

El sitio web que aloja el archivo tiene que permitir que otros sitios lo
descarguen. GitHub y GitHub Pages lo permiten; los enlaces para compartir
de Dropbox, Google Drive y OneDrive normalmente no, porque llevan a una
página de vista previa en lugar de al archivo. Si no se puede descargar,
el visor lo dice.

### Cambiar un relato descargado <a id="changing-a-downloaded-story"></a>

Un relato descargado se puede cambiar sin Gramps Connect, en el
[Story Editor](https://dsblank.github.io/gramps-connect-stories/edit.html),
o con **Editar** mientras un relato está abierto en el Story Viewer.
Puede cambiar títulos, fechas y texto, agregar o cambiar fotos, fijar o
mover el lugar de cada diapositiva en un mapa, dibujar formas y poner
encima escaneos de mapas antiguos, y agregar, quitar o reordenar
diapositivas. La vista previa junto al formulario muestra cada diapositiva
como la verán los lectores.

El Story Editor está en el idioma de su navegador cuando es alemán,
español, francés o neerlandés, y en inglés en los demás casos.

**Guardar** escribe los cambios en el archivo que abrió en Chrome y Edge;
otros navegadores descargan una copia nueva. El trabajo sin guardar se
conserva en el navegador, así que cerrar la pestaña no lo pierde. Como el
visor, el editor funciona por completo en su navegador: el relato nunca
se sube. La única excepción es **Buscar en Wikidata**, que envía el nombre
de un lugar a Wikidata cuando hace clic en él.

Los cambios hechos allí se quedan en ese archivo y nunca vuelven a su
árbol. Descargar de nuevo el relato crea un archivo nuevo a partir de su
árbol tal como esté entonces, sin ellos.

### Pies de foto y créditos <a id="photo-captions-and-credits"></a>

Cuando se reproduce un relato, el pie y el crédito de cada foto
aparecen debajo, unidos por un punto, y el crédito se muestra
exactamente como está escrito. Las versiones anteriores ponían un «©»
delante de cada crédito, lo que era incorrecto para fotos de dominio
público o con licencia libre.

En Gramps Connect, ambos salen del registro de objeto de la foto, cada
vez que se muestra o se descarga el relato:

- **Pie de foto:** la descripción del objeto. Una que en
  realidad es un nombre de archivo, como `York_Cottage.jpg`, se limpia a
  «York Cottage»; un nombre de archivo de cámara, como `IMG_2041`, no da
  pie de foto.
- **Crédito:** Gramps no tiene un campo para esto, así que se lee de los
  atributos del objeto por su nombre. Un atributo **Credit** se
  usa tal como está escrito. Si no, el crédito se compone a partir de
  **Author**, **Photographer**, **Creator**, **Artist** o **Copyright**,
  luego **License** y luego **Source**, por ejemplo «John Fielding · CC
  BY 2.0 · Wikimedia Commons».

En el Story Editor puede escribir usted mismo el pie y el crédito de cada
foto. Escriba el crédito como lo pida la licencia de la foto: por ejemplo
«Jane Smith · CC BY-SA 4.0 · Wikimedia Commons» para una foto con licencia
libre, o «© Jane Smith» para una que tiene permiso para usar.

## Artículos y el blog familiar <a id="articles-and-the-family-blog"></a>

Escriba sus propios artículos, con título, autor, un texto con formato y fotos, y
descárguelos como PDF. Un artículo que quiera que vea la familia se puede mostrar
también en el blog.

La vista **Artículos** de la barra lateral enumera todos los artículos, primero los
más nuevos. Haga clic en Ver para ver uno a pantalla completa. Una marca en la columna
**En el blog** señala los que se muestran en el blog, y solo esos aparecen en la
sección Blog de Inicio.

Por dentro, un artículo es una Fuente corriente con la etiqueta «Article» y su texto
como Nota adjunta, así que se puede buscar y editar como cualquier otro registro. Uno
que se muestra en el blog lleva además la etiqueta «Blog». Los escritos antes de que
hubiera artículos solo tienen esa etiqueta y aparecen en la misma lista, igual que los
que recibieron la etiqueta «Report» mientras los artículos se llamaban informes.

### Mostrar un artículo en el blog <a id="showing-an-article-in-the-blog"></a>

En la parte superior de la página de escritura hay una casilla **Mostrar en el blog**.
Márquela para que el artículo salga en el blog, y desmárquela para retirarlo de él sin
eliminar nada. La misma casilla está ahí al editar.

### Artículos en la lista de fuentes <a id="articles-in-the-sources-list"></a>

Una fuente con la etiqueta «Article» o «Blog» es un artículo dondequiera que la
encuentre, no solo en la lista Artículos. En la lista de fuentes, o después de seguir un
enlace hasta ella, sus detalles tienen los mismos botones **Ver**, **Descarga** y
**Editar**, y **Editar** abre el editor de artículos.

El editor de fuentes normal sigue ahí como **Editar como fuente**, arriba, para los
campos que un artículo no usa, como los datos de publicación y los repositorios. También
está en Artículos.

### Los detalles de un artículo <a id="a-posts-details"></a>

Al seleccionar un artículo se muestra su texto completo, con el ID de Gramps de la nota,
su tipo y su último cambio, encima de sus etiquetas, fotos y notas. Haga clic en el ID de
la nota para abrirla en la lista de notas.

### Escribir un artículo <a id="writing-a-post"></a>

**Nuevo artículo**, en la vista Artículos, abre una página a pantalla completa hecha para
escribir una historia entera: un título grande, el autor, las fotos del artículo y un
espacio amplio para escribir. El texto se escribe con el mismo editor que cualquier nota,
así que puede llevar negrita, cursiva, resaltados, texto de color, enlaces a personas y
otros registros, e imágenes dentro del texto (véase
[Dar formato a una nota](Data-Model-and-Editing.es#formatting-a-note)).

La primera foto de **Objetos** se muestra grande en lo alto del artículo, y las demás como
una fila de miniaturas bajo el texto; arrastre una foto por el tirador (⋮⋮) de su izquierda
para cambiar el orden. Para una imagen en mitad del texto, use en su lugar el botón de
imagen del editor.

### Mostrar parte de una imagen <a id="showing-part-of-a-picture"></a>

Una imagen dentro del texto no tiene por qué ser la foto entera. Para mostrar solo un
detalle, como una línea de una página de censo o una cara de un grupo, haga clic en la
imagen en el editor y elija **Recortar**. La lista muestra los recuadros ya dibujados en
esa foto, en las personas, citas y otros registros que la usan, cada uno con una pequeña
previsualización. Elija uno y el texto muestra esa parte, ampliada, en el artículo y en su
PDF.

La nota no guarda una copia del recuadro, solo de qué registro viene. Cambie el recuadro
donde está dibujado, en la sección Objetos de ese registro, y todos los artículos que lo
usan muestran la parte nueva. Si más tarde se elimina ese recuadro o registro, se muestra la
imagen entera. Para hacer un recuadro nuevo, dibújelo en la sección Objetos del registro al
que pertenece y luego elíjalo aquí. **Mostrar la imagen completa**, en la misma lista, deshace
el recorte.

La foto en sí nunca se modifica.

### Poner un mapa en un artículo <a id="putting-a-map-in-a-post"></a>

Para mostrar dónde ocurrió algo, haga clic en **Mapa** en la barra de herramientas del editor
y elija un lugar; solo se enumeran los que tienen coordenadas. Se agrega al texto una imagen
del mapa en torno a ese lugar, con su marcador y su nombre. Se ve en el artículo, donde al
hacer clic en ella se abre el lugar en Mapas, y en el PDF.

El artículo solo recuerda qué lugar es, así que si se corrigen las coordenadas del lugar, todos
los artículos con ese mapa cambian con ellas. El mapa se acerca según la clase de lugar, más
para una casa que para un país. Un lugar que se ha eliminado, o cuyas coordenadas se quitaron
después, no muestra ningún mapa. En el PDF, un lugar marcado como privado se omite salvo que
elija incluir los datos privados.

Si el lugar tiene capas de mapa, se dibujan sobre él, y el mapa se ajusta para que quepan
(véase [Mapas](Maps.es#pictures-of-a-place-with-overlays)).

### Elegir dónde van las fuentes <a id="choosing-where-the-sources-go"></a>

Cuando un artículo enlaza con citas o fuentes, su PDF las numera en el texto (1a, 2b…) y las
enumera al final bajo un título **Fuentes**. Para poner esa lista en otro sitio, por ejemplo
antes de un párrafo final o delante de las fotos, haga clic en el botón **Bibliografía** de la
barra de herramientas del editor. Agrega una línea que dice `{{bibliography}}`, y la lista se
escribe ahí en lugar de al final. Mueva o elimine la línea como cualquier otra.

Al leer el artículo en pantalla, esa línea aparece como un aviso de que las fuentes se enumeran
en el PDF. Un artículo sin esa línea conserva su lista al final.

### Escribir con previsualización en vivo <a id="writing-with-a-live-preview"></a>

En una ventana ancha, la página de escritura se divide en dos: a la izquierda lo que escribe y a
la derecha el artículo tal como se leerá, que se actualiza mientras escribe. Muestra la foto
principal, las imágenes y sus recortes, el mapa y dónde irán las fuentes. En una ventana más
estrecha, el interruptor **Escribir** y **Previsualización** de arriba muestra uno cada vez.

### Editar un artículo <a id="editing-a-post"></a>

Seleccione un artículo en la vista Artículos y haga clic en **Editar**, junto a **Ver**. El
artículo se abre en la misma página a pantalla completa con la que se escribió, con su título, su
autor, sus fotos y su texto tal como están ahora. **Guardar** pone sus cambios en el mismo
artículo; una foto que conserva se queda como estaba, incluido su recorte.

Una edición no se guarda como borrador, a diferencia de un artículo nuevo. **Cerrar** con cambios
sin guardar pregunta antes de descartarlos. **Editar** solo se ofrece a quien puede editar el
árbol.

### Borradores de un artículo <a id="drafts-of-a-post"></a>

Lo que escribe se va guardando en su navegador, así que **Cerrar**, una recarga o una pestaña
cerrada no lo pierden: el siguiente **Nuevo artículo** continúa donde lo dejó. El borrador se borra
al **Guardar**, o cuando elige **Descartar**. Se guarda por separado para cada árbol y usuario, y
solo en ese navegador.

Escape no cierra esta página, así que un Escape pensado para un menú de la barra de herramientas no
puede cerrar el artículo por accidente.

### Descargar un artículo como PDF <a id="downloading-a-post-as-a-pdf"></a>

Seleccione un artículo en la vista Artículos y haga clic en **Descarga**, junto a **Ver**, para
guardarlo como un PDF que puede conservar, imprimir o enviar a familiares que no usan Gramps
Connect. Mientras lee un artículo a pantalla completa, la flecha de descarga de arriba a la derecha,
junto al botón de cerrar, hace lo mismo. El PDF tiene el título, el autor y la fecha, la foto
principal, el texto con su formato y sus imágenes, y las demás fotos de dos en dos con sus
descripciones.

Elija papel **A4** o **Carta**; la elección empieza en el que sea habitual donde usted está. El PDF se
crea en su navegador (o en la aplicación de escritorio), así que no se envía nada a ningún sitio.

### Las fuentes en un artículo descargado <a id="sources-in-a-downloaded-post"></a>

En papel no se puede hacer clic en los enlaces, así que el PDF escribe las fuentes. Cada enlace del
texto a una cita o a una fuente recibe detrás un pequeño número, y **Fuentes**, al final, las enumera
en el orden en que el artículo las menciona por primera vez, como imprimen las notas finales los
informes de Gramps: cada fuente una vez, con sus citas debajo marcadas con letras (así que una marca
se lee «1a»). Cada una se escribe en el mismo formato que usa su propio panel de cita. Para que se
escriba la fuente de un dato, enlace las palabras con la cita al escribir el artículo.

Un enlace a una página web sigue funcionando al hacer clic, con su dirección impresa detrás. Un enlace
a una persona, un lugar u otro registro es solo su texto.

### Privacidad al descargar un artículo <a id="privacy-when-downloading-a-post"></a>

Si puede ver datos marcados como privados, se ofrece **Incluir los registros marcados como privados**, que
empieza desactivado. Desactivado, omite las fotos y citas marcadas como privadas y las citas de una
fuente privada, y el diálogo dice cuántas omite. Un artículo marcado él mismo como privado solo se puede
descargar con el interruptor activado, porque su texto no se puede omitir. El texto escrito en el
artículo no se modifica, así que compruebe que no menciona nada que prefiera no compartir.

## Las fotos de un registro <a id="photos-on-a-record"></a>

### Elegir qué foto va primero <a id="choosing-which-photo-comes-first"></a>

Una persona, una familia, un lugar u otro registro puede tener varias fotos, y la primera es la imagen
que se usa para ese registro: la foto de la persona en los cuadros de los diagramas y en la página
Inicio, la que usa un relato generado y la que muestra el propio Gramps.

Para cambiar cuál va primero, abra el registro y, en **Objetos** en el panel de al lado, arrastre una
foto por el tirador (⋮⋮) de su izquierda y suéltela arriba. Los tiradores aparecen cuando puede editar y
el registro tiene más de un elemento en **Objetos** (véase
[Arrastrar para reordenar](Data-Model-and-Editing.es#dragging-to-reorder)).

El formulario de edición del registro tiene los mismos tiradores en su lista **Objetos**; ahí el nuevo
orden se conserva al **Guardar**. Mover una foto conserva su región seleccionada (el recorte usado para
una cara), y cada movimiento se puede deshacer desde el Historial del registro como cualquier otro cambio.

### Citas y notas en el enlace de una foto <a id="citations-and-notes-on-a-photos-link"></a>

El enlace entre un registro y una foto o un documento puede llevar sus propias citas, notas y atributos.
Por ejemplo, una nota puede decir quién identificó a la persona en una foto de grupo, o una cita de dónde
salió la copia de un certificado. En Gramps pertenecen al enlace, no al registro ni a la foto.

Haga clic en una foto de **Objetos** en la página de un registro, o en un registro de **Referenciado por**
en la página de una foto. El panel inferior empieza con «**Mary Smith** en **Foto de boda 1920**», una
pequeña imagen de la región seleccionada y **Editar la relación**, seguidos de las citas, notas y atributos
que tenga el enlace.

**Editar la relación** abre un solo diálogo para el enlace: **Cambiar la región** elige otra parte de la imagen
(como el botón ✂ de la fila), y debajo están las citas, notas y atributos del enlace, cada uno con **+**
para agregar. **Guardar** lo guarda todo de una vez (véase
[Editar una relación](Data-Model-and-Editing.es#editing-a-relationship)).

Los cambios se guardan en el registro que contiene la foto, y se pueden deshacer desde su Historial.

### Fotos en la página Inicio <a id="photos-on-the-home-page"></a>

La página Inicio muestra junto a cada registro su primera foto: su persona inicial, y las personas,
familias, lugares y otros registros que figuran en Visitados recientemente, Registro de cambios, Marcadores,
Aniversarios y Blog. Una foto usa la misma región (el recorte elegido para una cara) que en los diagramas.
Un registro sin foto muestra su icono habitual, igual que las conversaciones y los relatos.

Al hacer clic en la foto se abre el registro, igual que al hacer clic en su nombre. Desde ahí puede seguir a
sus diagramas, su mapa, etcétera.

## Comparación de fotos <a id="photo-comparisons"></a>

Coloque dos fotos una encima de otra. Es útil para parejas de «antes y
ahora» o para comparar fotos de la misma persona a distintas edades.

### Agregar una foto para comparar <a id="adding-a-photo-to-compare"></a>

En la página de una foto, haga clic en «+» junto a **Comparaciones**. Busque otra foto que ya esté en el
árbol, o haga clic en **Subir imagen** para agregar una desde su equipo, como un escaneado mejor, una copia
restaurada o la misma casa hoy.

La imagen subida pasa a ser un elemento nuevo de la lista de objetos, vinculado a esta foto como comparación y
listo para el control deslizante. No se agrega a las personas o lugares a los que está adjunta la foto original;
use «+» en sus páginas si también corresponde ahí.

## Etiquetar fotos <a id="tagging-photos"></a>

Dibuje una región en una foto para marcar quién o qué hay en esa parte.
Abra la foto a pantalla completa y haga clic en una cara u objeto
etiquetado para ir directamente a la página de esa persona o registro.

### Identificar a las personas de una foto <a id="identifying-people-in-a-photo"></a>

En la vista a tamaño completo de una foto, el botón redondo junto a los de zoom, **Identificar a alguien en esta
foto**, le permite marcar quién sale en ella. Está disponible para cualquiera que pueda cambiar el árbol.

Activado, el botón se pone amarillo y arrastrar dibuja un recuadro en lugar de mover la foto. Antes puede acercar
la imagen para llegar a una cara pequeña. Dibuje un recuadro alrededor de la cara de alguien y debajo se abre
**¿Quién es?**. Escriba un nombre para buscarlo en el árbol, o elija **Nuevo Miembro** para agregar a alguien que
aún no está; su nombre y su apellido se rellenan con lo que escribió, y puede cambiarlos antes de agregar.

Sigue activado, así que puede marcar a varias personas seguidas. Esc descarta el recuadro que está dibujando,
después lo desactiva y después cierra la foto.

Cada persona se guarda en cuanto la nombra, con un aviso que tiene **Deshacer**. En el
[tablero de pruebas](Evidence-Board.es#photos-and-the-people-in-them), en cambio, espera como un cabo suelto hasta que
se guarda el tablero.

## Carpetas para fotos y documentos <a id="folders-for-photos-and-documents"></a>

La lista de objetos muestra sus fotos y documentos en carpetas, como hace el administrador de archivos de su
equipo. Las carpetas se guardan en el árbol genealógico, así que todos los que trabajan en él ven las mismas.

### Mostrar los objetos como carpetas <a id="showing-media-as-folders"></a>

El árbol de carpetas está a la izquierda, con **Objetos** en lo alto, que contiene todas las demás. Las carpetas y
archivos de la carpeta abierta están en el centro, como imágenes.

Al abrir una carpeta se muestran sus detalles en el panel de la derecha: cuántos archivos tiene, cuántas carpetas
hay dentro y cuántos archivos hay en total, y de qué clases son. **Agregar objetos aquí** le agrega archivos, y
**Seleccionar los archivos** los selecciona todos, listos para moverlos juntos. Haga clic en un archivo para verlo a
él en el panel.

El interruptor de arriba a la derecha de la lista de objetos cambia entre las carpetas y una lista con columnas,
como las demás; **Columnas** está ahí mientras muestra la lista. La aplicación recuerda cómo la dejó y qué carpetas
tenía abiertas.

Ir a un archivo desde otro sitio, como las fotos de una persona o el Historial, abre la carpeta en la que está y lo
muestra.

Haga clic en una carpeta para abrirla; la flecha de al lado la despliega o la pliega sin salir de la carpeta en la
que está. Con el foco en el árbol de carpetas, las flechas del teclado lo recorren e Intro abre una carpeta.

Arrastre la línea entre el árbol de carpetas y los archivos para hacer el árbol más ancho o más estrecho. Haga doble
clic en ella para devolverla a su sitio. El ancho se recuerda en este navegador, aparte del del árbol de Lugares.

Un archivo está en una carpeta porque alguien lo puso ahí. Los que vinieron de Gramps en un equipo con sus propias
carpetas aparecen en ellas, y los nuevos empiezan en **Objetos**, arriba.

Buscar o filtrar en la lista muestra las coincidencias de la carpeta abierta y de las que hay dentro. Abra
**Objetos** para buscar en todas.

### La carpeta Sistema <a id="the-system-folder"></a>

Algunos registros de objetos no son fotos ni documentos de la familia: son cosas que la aplicación guarda por usted,
como grampletes, filtros guardados, reglas personalizadas, columnas de lista, capas de mapa, y los informes y
exportaciones. Van en **Sistema**, en una carpeta para cada clase, cada una con su pequeña imagen, para que no
estorben entre los archivos de la familia. Cada clase se sigue usando desde su sitio habitual (el menú Grampletes, el
diálogo Filtros, la lista Salida, etcétera).

Los archivos de Sistema no se pueden mover, ni se puede mover nada ahí. En la vista de lista se muestran como antes.

### Mover archivos a carpetas <a id="moving-files-into-folders"></a>

Arrastre un archivo a una carpeta: en el árbol de carpetas, en la ruta que hay encima de los archivos o a una carpeta
que esté entre ellos. Arrastrar uno de varios seleccionados los mueve todos. Mientras arrastra, una carpeta cerrada se
abre si mantiene los archivos sobre ella un momento.

También puede seleccionar archivos y usar **Mover a una carpeta…**, que funciona sin ratón y en un teléfono o una
tableta. Haga clic en un archivo, Ctrl+clic (Cmd en un Mac) para agregar más, Mayús+clic para tomar todos los que hay
en medio, o pulse Ctrl+A (Cmd+A) para tomar todos los de la carpeta.

El panel de la derecha muestra la **Carpeta** de un archivo bajo su fecha, tanto en la lista como en las carpetas.
**Mover…**, a su lado, mueve solo ese archivo, sin cambiar a las carpetas.

Un movimiento se guarda como un solo cambio, con un aviso que tiene **Deshacer**, por muchos archivos que haya movido.
Mover necesita derechos de editor o superiores.

### Agregar archivos a una carpeta <a id="adding-files-to-a-folder"></a>

Mientras la lista de objetos muestra carpetas, los archivos nuevos van a la carpeta abierta: **Agregar objetos** en el
panel de la derecha, **Agregar → Objetos…** y los archivos arrastrados a la ventana desde su equipo van todos ahí, y el
aviso dice a qué carpeta fueron. Los agregados mientras está abierta **Sistema** van arriba del todo, a **Objetos**.

En el tablero de pruebas, **¿Tiene una pista?** pregunta en qué carpeta va un escaneado o una foto nuevos, en
**Ponerlo en la carpeta**, y la recuerda para el siguiente.
Un archivo que ya está aquí también puede empezar una: selecciónelo y haga clic en **¿Tiene una pista?** encima de sus
detalles (véase
[Partir de un archivo que ya está en el árbol](Evidence-Board.es#starting-from-a-file-already-in-the-tree)).

Cada archivo que agrega conserva su propio nombre, como *abuela 1923.jpg*, como título y como un atributo llamado
**File name**, aunque el servidor lo guarde con un nombre suyo. Al descargarlo más tarde recupera ese nombre original.
Uno agregado antes de que se conservaran los nombres se descarga con su título, como *Abuela 1923.jpg*, en lugar de la
cadena de letras y números con la que lo guardó el servidor.

En un árbol genealógico
[usado directamente desde Gramps de escritorio](Installing.es#adding-photos-to-a-tree-from-gramps), el archivo de su equipo
conserva también su propio nombre, en una carpeta equivalente.

### Carpetas nuevas <a id="new-folders"></a>

**Nueva carpeta** crea una carpeta dentro de la abierta. **Mover a una carpeta…** también puede crear una: elija una
carpeta y escriba un nombre para otra nueva dentro de ella. Una carpeta nueva solo se conserva cuando mueve archivos a
ella.

### Renombrar y quitar carpetas <a id="renaming-and-removing-folders"></a>

Con una carpeta abierta, el panel de la derecha tiene **Renombrar carpeta…** y **Quitar carpeta…** para cualquiera
que pueda cambiar el árbol.

Al renombrarla, todo lo que hay dentro se queda en su sitio, incluidas las carpetas que contiene. Si ya hay una carpeta
con el nombre nuevo, los archivos se juntan con los de esa.

Quitar una carpeta no elimina ningún archivo: lo que había en ella sube a la carpeta de encima, y también las carpetas que
contenía. En ambos casos se guarda como un solo cambio con un aviso que tiene **Deshacer**.

### Qué cambia una carpeta <a id="what-a-folder-changes"></a>

Poner un archivo en una carpeta no mueve el archivo en el servidor ni en el equipo de nadie, y sigue adjunto a las mismas
personas, lugares y eventos. Gramps guarda la carpeta como un atributo del registro de objeto llamado **Folder**, así que
también aparece en los atributos del editor de objetos, en Gramps Connect y en Gramps.

### Comprobar los archivos de objetos <a id="checking-media-files"></a>

**Herramientas → Comprobar los archivos de objetos…** revisa todos los registros de objetos, como la herramienta Verificar
objetos de Gramps, y enumera lo que necesita atención, cada caso con una forma de arreglarlo. Es para cualquiera que pueda
cambiar el árbol, y solo comprueba cuando la abre, porque encontrar los archivos que faltan significa buscarlos todos.

- **Archivos que no se encuentran**: el registro está, pero el servidor no tiene ningún archivo para él. **Subir el
  archivo** vuelve a poner el mismo archivo donde el registro lo espera; uno distinto se rechaza. **Restaurar varios desde
  un ZIP…** hace muchos a la vez.
- **Archivos guardados con una ruta completa del equipo**, como *C:\Users\…*, a la que el servidor no puede llegar.
  Si los archivos se copiaron a la carpeta de objetos del árbol, o se ha movido una carpeta de archivos, indique el
  principio de sus ubicaciones y en qué debe convertirse: el botón los cambia todos como un solo cambio, luego vuelve a
  comprobar y dice cuántos se encuentran ahora, con **Deshacer**. Los que no están en una carpeta propia aparecen entonces
  en la que nombra su nueva ubicación.
- **El mismo archivo agregado dos veces**: registros que contienen exactamente el mismo archivo. **Comparar y fusionar**
  conserva un registro y pasa a él todo lo que estaba adjunto al otro.

Haga clic en el título de un registro para ir a él en la lista de objetos. Un archivo que no se encuentra también lo indica
en el panel de la derecha, con un enlace a esta comprobación.
