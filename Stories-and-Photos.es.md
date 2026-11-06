<!-- translated-from-sha: e2a95e9ac4ed -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Stories-and-Photos) · [Deutsch](Stories-and-Photos.de) · [Français](Stories-and-Photos.fr) · [Nederlands](Stories-and-Photos.nl) · [简体中文](Stories-and-Photos.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Historias y fotos

Formas de contar la historia de su familia: historias de vida generadas,
un blog familiar y fotos que puede comparar y etiquetar.

## Historias de vida <a id="life-stories"></a>

Para cualquier persona o familia, la aplicación compone una presentación
narrativa de sus vidas: sus eventos, los lugares donde ocurrieron y las
fotos relacionadas, con una breve descripción escrita para cada momento.
Son editables, no fijas.

![Editar la historia de Jorge VI: elegir la diapositiva de su nacimiento, añadir una frase a su texto y reproducirla a pantalla completa con «Present», donde la nueva frase aparece bajo la foto de York Cottage](images/stories.gif)

### Opciones al generar una historia <a id="options-when-generating-a-story"></a>

Al generar una historia se ofrecen antes un par de opciones:

- **Para una persona:** si incluir también a sus familias (cónyuge, hijos,
  padres, hermanos), no solo sus propios eventos.
- **Para una familia:** qué nacimientos y defunciones de sus miembros
  incluir.

### Qué dice una historia generada <a id="what-a-generated-story-says"></a>

Cada diapositiva empieza con una frase, que luego puede reescribir. Las
personas se nombran como se dirían en voz alta, con el nombre de pila
primero («George V Windsor»), sin ID. Un sufijo como «Jr» o «III» se
conserva, pero un título que una importación GEDCOM guardó como sufijo
(«King of England») se omite.

Cuando un momento pertenece a un pariente, la frase dice quién es: «Su
padre, George V Windsor, nació…», «Sus padres, … se casaron…», «Su hija,
… murió…». La diapositiva inicial cuenta los momentos y da los años de la
persona, por ejemplo «13 momentos de la vida de George VI Windsor
(1895–1952).»

Los lugares en las frases omiten las partes vacías del nombre del lugar,
códigos como los postales y una parte que solo repite la anterior, así
que «, Florence, , Florence, Italy» se lee «Florence, Italy». La propia
descripción de un evento se añade tras la frase, sin las marcas de nota
(«[124]») que trae el texto copiado de Wikipedia, y recortada a su
primera frase cuando es larga.

Los datos administrativos que una importación GEDCOM deja como eventos,
como «_UPD» (cuándo se cambió el registro por última vez), un número de
antepasado o un «Reference Number» sin fecha ni lugar, no tienen
diapositiva.

### Fotos en una historia generada <a id="photos-on-a-generated-story"></a>

Una diapositiva muestra la foto propia del evento si la tiene. Si no,
muestra el retrato de la persona de quien trata el momento y, en un evento
de pareja como un matrimonio, los retratos de ambos cónyuges. Si tampoco
hay, muestra una foto del lugar. Los eventos propios de la persona no
repiten su retrato en cada diapositiva: como cualquier diapositiva sin
foto, muestran la foto de la diapositiva inicial.

### Editar una historia <a id="editing-a-story"></a>

Editar una historia se organiza como el editor de historias descargadas
(véase [Cambiar una historia descargada](#changing-a-downloaded-story)):
las diapositivas en una lista a la izquierda, los campos de la
diapositiva elegida en el centro y la propia historia reproduciéndose a la
derecha. En una pantalla estrecha, los tres se apilan.

Cada fila de la lista muestra la primera foto de la diapositiva y su
título, o su evento si no tiene título propio. Haga clic en una
diapositiva para editarla y arrástrela arriba o abajo en la lista para
moverla. **Historia**, arriba de la lista, contiene los ajustes propios de
la historia (véase abajo).

Una diapositiva tiene un título, un evento, su texto y sus fotos. El
evento decide la fecha y el lugar de la diapositiva, que se toman del
árbol cada vez que se muestra la historia. Junto al encabezado de la
diapositiva, ↑ y ↓ la mueven, **Duplicar** hace una copia justo detrás y
**Eliminar** la quita. **Añadir diapositiva**, bajo la lista, coloca una
diapositiva nueva y vacía justo después de la que está editando.

### El editor de historias en su idioma <a id="the-story-editor-in-your-language"></a>

El editor de historias, los controles de Presentar y las herramientas de
dibujo y la ayuda del editor de superposiciones del mapa están en el
propio idioma de Gramps Connect cuando es alemán, español, francés o
neerlandés, los idiomas que tiene el visor de historias. Los demás botones
del editor de superposiciones siguen al resto de la aplicación. En
cualquier otro idioma, todo esto usa las traducciones que tiene el resto
de la aplicación, que por ahora son pocas.

Esto es solo el idioma de los botones y etiquetas. El texto propio de una
historia se queda como se escribió, y su ajuste **Idioma** (abajo) es
aparte: es el idioma en que está escrita la historia, no el idioma en que
la edita.

### Ajustes de la historia <a id="story-settings"></a>

**Historia**, arriba de la lista de diapositivas, tiene el título de la
historia y dos ajustes:

- **Idioma**: el idioma en que está escrita la historia, como un código
  corto del tipo `en`, `de` o `fr-CA`. Una historia descargada lo guarda,
  así que los botones del visor están en ese idioma cuando los tiene. Si
  se deja vacío, una descarga usa el idioma configurado en Gramps
  Connect.
- **Mapa**: cómo empieza el mapa cuando se reproduce la historia.
  **Elección del espectador** (por defecto) y **Mapa actual** empiezan en
  el mapa de hoy, **Mapas históricos para el año de cada diapositiva**
  empieza en el mapa de la época de cada diapositiva, y **Sin mapa**
  reproduce la historia sin él. Los lectores pueden seguir cambiando entre
  el mapa actual y el histórico mientras la ven.

Ambos se aplican a Presentar, a la vista previa junto al editor y a las
descargas.

### Varias fotos en una diapositiva <a id="several-photos-on-a-slide"></a>

Una diapositiva puede mostrar varias fotos. **Seleccionar existente…**
elige una de los objetos multimedia de su árbol, y **Subir foto** añade
otras nuevas desde su ordenador (pasan a ser multimedia de su árbol en el
acto, aunque después cancele la historia). ↑ y ↓ las ordenan y
**Quitar** saca una de la diapositiva, dejándola en su árbol.

Cuando se reproduce la historia, la diapositiva muestra su primera foto,
con una pequeña miniatura de cada foto debajo: haga clic en una para
mostrarla en su lugar. Las historias descargadas conservan todas las
fotos, salvo las que omitan las opciones de privacidad, que se comprueban
foto por foto. En una diapositiva solo aparecen imágenes: un PDF u otro
archivo se puede añadir, pero no se muestra. Una diapositiva sin fotos
propias muestra la primera foto de la diapositiva inicial, como antes.

### Ver una historia mientras la edita <a id="seeing-a-story-as-you-edit-it"></a>

El lado derecho del editor reproduce la historia en la diapositiva que
está editando, y se pone al día un momento después de cada cambio: texto
nuevo, otro evento u otras fotos, o diapositivas añadidas y movidas. Sus
flechas recorren las diapositivas, y el editor las sigue. **Presentar**,
arriba, reproduce la historia a pantalla completa desde la diapositiva que
está editando.

### Deshacer y rehacer al editar una historia <a id="undo-and-redo-while-editing-a-story"></a>

**Deshacer** (↶) y **Rehacer** (↷), arriba del editor, recorren hacia
atrás y hacia adelante los cambios hechos desde que abrió la historia para
editarla, incluidas las diapositivas añadidas, quitadas y movidas. Ctrl+Z
y Ctrl+Mayús+Z (o Ctrl+Y) hacen lo mismo, salvo mientras escribe en un
campo, donde deshacen lo que ha tecleado como siempre. Escribir en un
campo cuenta como un solo paso. **Cancelar** sigue descartando todo lo que
haya cambiado.

### Presentar una historia <a id="presenting-a-story"></a>

**Presentar** reproduce una historia a pantalla completa, una diapositiva
cada vez. Use las flechas del teclado o deslice para pasar de una
diapositiva a otra. Cuando la historia tiene lugares, un mapa llena el
fondo y se desplaza al lugar de cada diapositiva. Un lugar que solo es un
punto se muestra con su región alrededor (Le Havre con París y Londres a
la vista), para que se sepa dónde está. Un lugar con una forma o una
superposición de mapa histórico se encuadra a su alrededor, pero nunca más
cerca que la ciudad en que está. Las formas conservan el color y la
opacidad de relleno que se les dio en el editor de superposiciones, como
en la vista Mapa.

La diapositiva inicial muestra dónde transcurre toda la historia: el mapa
abarca todos sus lugares a la vez, con un punto en cada uno. Desde el
primer momento, un alfiler marca el lugar de la diapositiva actual, y una
diapositiva sin lugar deja el mapa donde estaba, con el alfiler atenuado.

### El selector de mapa en una pantalla pequeña <a id="the-map-switch-on-a-small-screen"></a>

Mientras se reproduce una historia, el selector de mapa **Auto**,
**Estándar** e **Histórico** está en el centro de la barra superior.
Cuando la ventana es demasiado estrecha para que quepa entre el título de
la historia y los botones de la derecha, como en un teléfono, pasa a una
fila propia justo debajo de la barra, y la diapositiva baja para dejarle
sitio, de modo que nada se solapa.

### Dar formato al texto de una diapositiva <a id="formatting-a-slides-text"></a>

El texto de una diapositiva puede usar **negrita** y *cursiva* (los
botones sobre el campo de texto, o escribiendo directamente `**negrita**`
y `*cursiva*`). Los saltos de línea que escriba se conservan al
presentar, y una línea en blanco empieza un párrafo nuevo. Nada más se
trata como formato, así que el texto se ve igual en una historia
descargada que aquí.

### Descargar una historia <a id="downloading-a-story"></a>

**Descargar**, junto a **Presentar** en una historia, la guarda como un
único archivo `.story.zip`: el texto, las fechas y los lugares de cada
diapositiva, sus fotos, y las formas del mapa y superposiciones de mapas
históricos. El archivo no necesita nada más para abrirse: ni Gramps
Connect, ni servidor, ni cuenta. Es una instantánea, así que los cambios
posteriores en su árbol no alteran una historia ya descargada.

Las fotos se reducen para verlas en pantalla y se guardan en un formato
compacto. Sus metadatos ocultos, como los datos de la cámara y la
ubicación GPS, se eliminan. Sus originales del árbol no se tocan.

El formato es abierto y está documentado, así que otros programas también
pueden crear y mostrar historias. La especificación y los ejemplos están
en el proyecto
[gramps-connect-stories](https://github.com/dsblank/gramps-connect-stories).

### Opciones de privacidad al descargar <a id="privacy-options-when-downloading"></a>

Un archivo descargado deja atrás los controles de acceso de su árbol, así
que el diálogo de descarga pregunta qué incluir:

- **Incluir datos marcados como privados** (desactivado por defecto).
  Desactivado omite las diapositivas sobre eventos o personas privados,
  las fotos y superposiciones de mapa privadas, y el lugar de cualquier
  diapositiva cuyo lugar sea privado. Solo aparece si puede ver registros
  privados; si no puede, nunca se le enviaron.
- **Incluir personas vivas** (desactivado por defecto). Desactivado omite
  las diapositivas sobre cualquiera que pueda seguir vivo, y cualquier
  foto en la que aparezca, con la misma regla que las exportaciones del
  propio Gramps.
- **Incluir los ID de registro** (desactivado por defecto). Añade los ID
  de Gramps de los eventos y fotos de la historia, para que alguien con
  acceso a su árbol pueda volver a encontrar los registros.

Al cambiar los interruptores, el diálogo muestra cuántas diapositivas y
fotos se incluirán y qué se deja fuera. El texto escrito en una
diapositiva nunca se cambia, así que compruebe que no menciona a nadie que
esté dejando fuera. Una historia que trata ella misma de una persona viva
o privada no se puede descargar hasta que active el interruptor
correspondiente.

### Compartir una historia descargada <a id="sharing-a-downloaded-story"></a>

Un `.story.zip` descargado es un único archivo que puede enviar por
correo, guardar en una memoria USB o compartir con cualquier servicio de
archivos. Quien lo reciba puede abrirlo en el
[Gramps Connect Story Viewer](https://dsblank.github.io/gramps-connect-stories/),
una página web gratuita que lo reproduce exactamente como **Presentar**:
elija o suelte el archivo y use las flechas del teclado o deslice entre
diapositivas. La historia nunca se sube; se queda en su ordenador.

Para mostrar una historia en un blog o una web familiar, la página del
Story Viewer tiene un pequeño fragmento de código para pegar.

### Compartir una historia por enlace <a id="sharing-a-story-by-link"></a>

Si guarda el archivo en un sitio web, el Story Viewer puede abrirlo desde
allí. Pegue la dirección del archivo en el campo para un enlace a un
.story.zip, bajo **Abrir una historia…**, y elija **Abrir enlace**. La
historia se abre, y la dirección de la propia página pasa a ser un enlace
directo a ella: la dirección del visor con `?src=` y la dirección del
archivo añadidas.

Mientras se reproduce una historia abierta así, **Copiar enlace** en la
barra superior copia ese enlace, incluida la diapositiva en la que está,
para que quien lo abra empiece ahí. Una historia abierta desde un archivo
de su ordenador no tiene enlace que compartir, así que el botón no
aparece.

El sitio web que aloja el archivo tiene que permitir que otros sitios lo
descarguen. GitHub y GitHub Pages lo permiten; los enlaces para compartir
de Dropbox, Google Drive y OneDrive normalmente no, porque llevan a una
página de vista previa en lugar de al archivo. Si no se puede descargar,
el visor lo dice.

### Cambiar una historia descargada <a id="changing-a-downloaded-story"></a>

Una historia descargada se puede cambiar sin Gramps Connect, en el
[Story Editor](https://dsblank.github.io/gramps-connect-stories/edit.html),
o con **Editar** mientras una historia está abierta en el Story Viewer.
Puede cambiar títulos, fechas y texto, añadir o cambiar fotos, fijar o
mover el lugar de cada diapositiva en un mapa, dibujar formas y poner
encima escaneos de mapas antiguos, y añadir, quitar o reordenar
diapositivas. La vista previa junto al formulario muestra cada diapositiva
como la verán los lectores.

El Story Editor está en el idioma de su navegador cuando es alemán,
español, francés o neerlandés, y en inglés en los demás casos.

**Guardar** escribe los cambios en el archivo que abrió en Chrome y Edge;
otros navegadores descargan una copia nueva. El trabajo sin guardar se
conserva en el navegador, así que cerrar la pestaña no lo pierde. Como el
visor, el editor funciona por completo en su navegador: la historia nunca
se sube. La única excepción es **Buscar en Wikidata**, que envía el nombre
de un lugar a Wikidata cuando hace clic en él.

Los cambios hechos allí se quedan en ese archivo y nunca vuelven a su
árbol. Descargar de nuevo la historia crea un archivo nuevo a partir de su
árbol tal como esté entonces, sin ellos.

### Pies de foto y créditos <a id="photo-captions-and-credits"></a>

Cuando se reproduce una historia, el pie y el crédito de cada foto
aparecen debajo, unidos por un punto, y el crédito se muestra
exactamente como está escrito. Las versiones anteriores ponían un «©»
delante de cada crédito, lo que era incorrecto para fotos de dominio
público o con licencia libre.

En Gramps Connect, ambos salen del registro multimedia de la foto, cada
vez que se muestra o se descarga la historia:

- **Pie de foto:** la descripción del objeto multimedia. Una que en
  realidad es un nombre de archivo, como `York_Cottage.jpg`, se limpia a
  «York Cottage»; un nombre de archivo de cámara, como `IMG_2041`, no da
  pie de foto.
- **Crédito:** Gramps no tiene un campo para esto, así que se lee de los
  atributos del objeto multimedia por su nombre. Un atributo **Credit** se
  usa tal como está escrito. Si no, el crédito se compone a partir de
  **Author**, **Photographer**, **Creator**, **Artist** o **Copyright**,
  luego **License** y luego **Source**, por ejemplo «John Fielding · CC
  BY 2.0 · Wikimedia Commons».

En el Story Editor puede escribir usted mismo el pie y el crédito de cada
foto. Escriba el crédito como lo pida la licencia de la foto: por ejemplo
«Jane Smith · CC BY-SA 4.0 · Wikimedia Commons» para una foto con licencia
libre, o «© Jane Smith» para una que tiene permiso para usar.

## Un blog familiar <a id="a-family-blog"></a>

Escriba sus propias entradas, con título, autor, texto libre y fotos.

La vista **Blog** de la barra lateral muestra cada entrada en un feed
navegable al estilo de una revista. Haga clic en Ver para ver una a
pantalla completa. La entrada más reciente aparece también en Inicio.

Por dentro, una entrada es una Fuente normal con la etiqueta «Blog» y su
texto como Nota adjunta, así que se puede buscar y editar como cualquier
otro registro.

## Comparación de fotos <a id="photo-comparisons"></a>

Coloque dos fotos una encima de otra. Es útil para parejas de «antes y
ahora» o para comparar fotos de la misma persona a distintas edades.

## Etiquetar fotos <a id="tagging-photos"></a>

Dibuje una región en una foto para marcar quién o qué hay en esa parte.
Abra la foto a pantalla completa y haga clic en una cara u objeto
etiquetado para ir directamente a la página de esa persona o registro.
