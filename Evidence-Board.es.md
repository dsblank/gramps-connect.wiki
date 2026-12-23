<!-- translated-from-sha: 0b75d015225f -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Evidence-Board) · [Deutsch](Evidence-Board.de) · [Français](Evidence-Board.fr) · [Nederlands](Evidence-Board.nl)*
<!-- wiki-i18n:available-in:end -->

# Tablero de pruebas

El tablero de pruebas es un corcho de detective para trabajar en una sola pregunta de
investigación. Fija en él a las personas y los registros que intervienen, los ata con
hilo y guarda cuando el caso se sostiene. Muestra solo los detalles principales de cada
registro y las conexiones entre ellos, con las pruebas en primer plano. La edición
completa sigue en los editores y las listas de siempre.

Nada de lo que hace en el tablero pasa al árbol hasta que guarda. Hasta entonces, cada
cambio espera como un *cabo suelto*, y puede revisar toda la lista, sacar cosas de ella o
descartarla entera.

## Expedientes <a id="case-files"></a>

### Empezar un caso <a id="starting-a-case"></a>

Cada tablero pertenece a un *expediente*. Abra **Expedientes** en la barra lateral y haga
clic en **Nuevo expediente**. Dé un nombre al caso y, si quiere, la pregunta que intenta
responder («¿Quiénes eran los padres de Ruth Carter?»). Los dos se muestran en lo alto del
tablero, después de **Tablero de pruebas**. Haga clic en cualquiera para cambiarlo.

Un tablero nuevo muestra una tarjeta con dos formas de empezar: **Buscar a alguien en el
árbol**, que fija registros existentes, y **¿Tiene una pista?**, que parte de una foto o un
documento (véase [¿Tiene una pista?](#got-a-lead) más abajo).

### Abrir un caso <a id="opening-a-case"></a>

Seleccione un caso en la lista Expedientes y haga clic en **Abrir el tablero de pruebas** en
sus detalles. La lista muestra el nombre de cada caso, su pregunta, su estado, el número de
tarjetas, quién lo empezó y cuándo cambió por última vez.

### Cómo está un caso <a id="where-a-case-stands"></a>

Cada caso tiene un estado: **Abierto** mientras trabaja en él, **Caso sin resolver** cuando
está atascado por ahora y a la espera de pruebas nuevas, o **Cerrado** cuando se ha
respondido. Se establece en **Notas del expediente**, en el tablero. Un caso nuevo empieza
abierto, y uno sin resolver o cerrado se puede volver a poner como Abierto en cualquier
momento para retomarlo.

**Notas del expediente** tiene además un cuadro **Conclusión**, aparte de las notas del caso:
las notas son para ir razonando, y la conclusión es lo que muestran las pruebas, y por qué.
Como el resto del caso, las dos se conservan cuando guarda.

El estado es una columna de la lista Expedientes, y los detalles del caso seleccionado
muestran su estado, sus notas y su conclusión.

Cambiar el estado no cierra el tablero. **Cerrar**, a la derecha de la barra de herramientas,
solo lo lleva de vuelta a la lista (véase [Cerrar el tablero](#closing-the-board) más abajo).

### Qué hay en un caso <a id="whats-in-a-case"></a>

No tiene que abrir el tablero para ver lo que contiene un caso. Selecciónelo en la lista
Expedientes, y sus detalles enumeran **En el tablero**, los registros fijados en él agrupados
por tipo, y sus **Notas adhesivas**.

Haga clic en un registro para ver sus detalles en el panel de abajo, como con uno vinculado
desde cualquier otro sitio. Los nombres son los que tienen los registros ahora, no los que
tenían cuando se guardó el caso. Un registro que alguien ha cambiado desde entonces aparece
marcado como **Cambiado desde que se guardó el expediente**. Uno eliminado figura, tachado, en
**Ya no está en el árbol**. Si no puede ver registros privados, los que no puede ver solo se
cuentan.

Esto muestra el caso tal como se guardó por última vez. El trabajo sin guardar que dejó en este
navegador solo se ve cuando abre el tablero.

### Cerrar el tablero <a id="closing-the-board"></a>

**Cerrar**, a la derecha de la barra de herramientas, lo lleva de vuelta a Expedientes. Si hay
trabajo sin guardar, pregunta primero:

- **Guardar…** abre el diálogo Guardar.
- **Dejar para después** cierra el tablero y conserva su trabajo sin guardar en este navegador, así
  que está todo ahí cuando vuelva a abrir el caso aquí. Nadie más lo ve, y no está en sus otros
  equipos.
- **Descartar los cambios** desecha el trabajo sin guardar.

El tablero también va conservando en el navegador su trabajo sin guardar, así que una pestaña
cerrada o un fallo no lo pierden.

## En el tablero <a id="on-the-board"></a>

### Fijar registros <a id="pinning-records"></a>

**Agregar…** busca en todo el árbol. Elija una persona, un evento, un lugar, una fuente o cualquier
otro registro para fijar su tarjeta en el tablero. El mismo diálogo puede crear un registro nuevo
(**Nuevo Miembro**, **Nuevo evento**, ...), que va al tablero como borrador hasta que guarda.

**Agregar…** usa el índice de búsqueda del árbol. Si el índice aún no se ha creado, el diálogo lo
dice en lugar de no encontrar nada. Los propietarios y administradores tienen ahí mismo un botón
**Crear el índice de búsqueda**; la búsqueda se repite cuando termina.

Cuando hay una tarjeta seleccionada, su barra lateral enumera los registros a los que lleva (la
familia de los padres de una persona, las personas de una foto, el lugar de un evento). **Fijar**
pone uno en el tablero a su lado. **Desfijar**, en lo alto de la barra lateral, quita una tarjeta del
tablero. Desfijar nunca cambia el árbol, y **Deshacer** en el aviso que sigue devuelve la tarjeta a su
sitio.

### Qué relación tienen los hijos de una familia <a id="how-a-familys-children-are-related"></a>

Cuando está seleccionada la tarjeta de una familia, sus pistas enumeran a cada hijo con la palabra
**hijo** al lado cuando lo es por nacimiento de ambos padres, que es lo habitual.

Cuando no, se muestra la relación con cada uno, primero el padre y luego la madre: nacimiento e
hijastro para el hijastro de alguien, o adoptado dos veces para un hijo adoptado por ambos. Pase el
ratón por encima para ver cuál es cuál. Vienen de la relación del hijo con cada uno de los padres en el
registro de la familia.

### Las asociaciones de una persona <a id="a-persons-associations"></a>

La barra lateral de una persona enumera también sus **Asociaciones**: personas ligadas a ella en el árbol
por una relación que no es de familia, como un padrino, un testigo, un vecino o un socio, con esa
relación junto a cada nombre. A menudo son las mejores pistas cuando la propia familia ya no dice nada
más.

**Fijar** pone a esa persona en el tablero a su lado, y **Mostrar** encuentra a una que ya está. Cuando
falta más de una en el tablero, **Fijarlos todos** las fija todas. Fijar nunca cambia el árbol.

### Las asociaciones como hilo <a id="associations-as-yarn"></a>

Cuando las dos personas están en el tablero, su asociación es un hilo morado, rotulado con lo que es
(«Padrino», «Coincidencia de ADN»), o «con asociación» cuando no está registrado. Sirve para las conexiones
que aún no sabe cómo situar, como unos nietos nombrados en una necrológica cuyos padres todavía no se
conocen.

Para agregar una, arrastre desde la chincheta de una persona hasta la de la otra y elija la opción de que
tienen una asociación. Haga clic en el hilo para decir, en su cuadro, qué es la segunda persona para la
primera. **Quitar conexión** retira la asociación cuando guarda, como cualquier otro hilo.

### Las tarjetas y sus tamaños <a id="cards-and-their-sizes"></a>

Cada clase de registro es un papel distinto: una ficha para una persona, un mapa para un lugar, una copia
fotográfica para una foto, una hoja mecanografiada para una fuente. Cada tarjeta tiene tres tamaños,
**Icono**, **Tarjeta** y **Dossier**, que se eligen en lo alto de su barra lateral. Hacer doble clic en una
tarjeta pasa al tamaño siguiente. El tamaño Dossier muestra más detalles, y el de un lugar tiene un pequeño
mapa cuando el lugar tiene coordenadas. El Dossier de una familia es una hoja de grupo familiar: enumera al
padre, a la madre y a todos los hijos, estén o no fijados en el tablero.

La barra lateral de una tarjeta muestra los datos principales del registro. Una foto, o una persona con foto,
muestra además la imagen. En una persona es solo la parte de la foto identificada como ella. Haga clic en la
imagen, o en **Ver a tamaño completo e identificar a personas**, para ver la foto entera.

### Qué significan las marcas de una tarjeta <a id="what-the-marks-on-a-card-mean"></a>

- Un sello rojo que dice **Sin probar**: un evento que nada en el árbol respalda todavía. Átele una cita o una
  fuente.
- **actualizado**, a lápiz en lo alto: el registro cambió en el árbol desde que se guardó este caso por última
  vez.
- **¿fecha?**, a lápiz en la parte inferior: una foto o un documento sin fecha. Véase
  [Fotos y documentos sin fecha](#undated-photos-and-documents).
- Un clip en lugar de una chincheta, y un contorno discontinuo: un registro hecho en el tablero que aún no se ha
  guardado.
- Un número rojo en un círculo, arriba a la derecha en una persona o una familia: cuántos de sus eventos no
  respalda nada todavía. Véase más abajo.

### Eventos sin pruebas <a id="events-with-no-evidence"></a>

La tarjeta de una persona o de una familia muestra un número rojo en un círculo cuando algunos de sus eventos (un
nacimiento, un matrimonio, un censo) no tienen atada ninguna cita. Es una forma rápida de ver dónde le falta
investigación a un caso. Pase el ratón por encima para leer qué cuenta.

Seleccione la tarjeta para ver esos eventos en su barra lateral, en **Eventos sin pruebas**, cada uno con su fecha.
**Fijar** pone un evento en el tablero, con el sello Sin probar, para que pueda atarle una fuente o una cita. Cuando
todos los eventos tienen pruebas, el número desaparece.

Solo se cuentan los eventos que el árbol le permite ver.

### Las pruebas de una tarjeta <a id="a-cards-evidence"></a>

La barra lateral de una tarjeta tiene una sección **Pruebas** que cuenta las citas que hay detrás del registro. En una
persona o una familia cuentan también las de sus propios eventos: una familia cuyo matrimonio está citado está
respaldada, aunque la familia misma no tenga ninguna cita. El recuento dice cuántas están en sus eventos.

También cuentan las citas de las relaciones de un registro: del vínculo de un hijo con la familia de sus padres, de una
asociación, del papel de una persona en un evento o del enlace de una foto (véase
[Citar el vínculo entre padres e hijos](Data-Model-and-Editing.es#citing-a-parent-and-child-relationship)). Se muestran
como «en sus relaciones». El vínculo de una persona con sus padres solo se cuenta cuando el tablero tiene los detalles
de esa familia, por ejemplo cuando está fijada.

Cuando nada del registro tiene cita, la sección dice **Sin probar**. Si algunos de sus eventos son de los que usted no
puede ver, dice solo que nada de lo que puede ver tiene cita, porque quizá haya pruebas de lo demás.

### Cómo se escribe una cita <a id="how-a-citation-is-written"></a>

La tarjeta de una cita, en el tamaño Dossier, y su barra lateral muestran la cita escrita en el formato de citas del
árbol, el mismo texto que **Cita con formato** en la página de la propia cita: la fuente en la primera línea, y luego en
qué parte de ella y cuándo. Si una fuente o una cita tiene su propio formato, o su propio texto manual, se usa ese.
**Copiar**, en la barra lateral, la copia con sus cursivas para pegarla en un documento.

Los cambios hechos en el tablero se ven al momento, tanto en los formatos estándar como en las plantillas de cita propias
del árbol, así que una cita que aún no ha guardado ya se ve como quedará. Una plantilla que hace algo más que leer campos
(una función de GOQL como `len()`) la rellena en cambio el servidor: hasta que guarde, una cita que la usa se muestra en
el formato estándar.

### Lo que dice una cita <a id="what-a-citation-says"></a>

Un documento puede decir varias cosas, y unas son mejor prueba que otras: un certificado de defunción conoce la muerte de
primera mano, pero el nacimiento solo por lo que recordaba la familia. La barra lateral de una cita tiene una sección
**Qué dice** para llevar la cuenta de eso dato por dato.

**Agregar un dato** ofrece las fechas y los lugares de los eventos a los que está atada la cita, y luego otros datos comunes
como el nombre o los padres. Puede escribir cualquier otra cosa. Para cada dato puede hacer clic en:

- **Primaria**, **Secundaria** o **Sin determinar**: si la información viene de alguien que estuvo allí, de alguien que no, o no
  se puede saber;
- **Directa**, **Indirecta** o **Negativa**: si el documento lo dice expresamente, solo lo sugiere, o dice algo al omitirlo.

Las dos cosas son opcionales, y hacer clic otra vez en una la borra. El menú **⋯** junto a un dato tiene una **Confianza** solo
para ese dato (por ejemplo Baja, cuando una buena fuente parece tener una errata) y **¿De quién trata?**, para cuando no está
claro: elija a una persona, o a dos si es una relación.

Cada dato se guarda como un atributo de la cita llamado «Fact», como «Birth date; Secondary; Direct». Se muestra en los atributos
de la cita aquí y en Gramps, y ahí se puede editar. Las palabras se guardan siempre en inglés, y una persona por su ID de Gramps
(«Parents (I0012, I0013)»), así que, si cambia el ID de alguien, cámbielo también en el dato.

### Tipo de fuente <a id="source-type"></a>

La barra lateral de una fuente tiene un **Tipo de fuente**: **Original** (el propio documento), **Derivada** (una copia, una
transcripción o un índice) o **De autor** (el relato propio de alguien, como una historia familiar). Sus citas usan el mismo tipo.
Si una cita difiere del resto de su fuente, establezca el **Tipo de fuente** en esa cita. Se guarda como un atributo llamado
«Source type».

### ¿Y ahora qué? <a id="whats-next"></a>

Como el gramplete equivalente de Gramps, el tablero señala lo que falta, pero solo en los registros de este caso. La barra lateral de
una tarjeta muestra **¿Y ahora qué?** cuando falta algo, y una tarjeta en el tamaño Dossier enumera lo mismo en la parte inferior:

- en una persona: un nombre de pila, un apellido, un nacimiento (o bautismo), los padres, y una defunción para alguien nacido hace
  más de 110 años;
- en una familia: el otro miembro de la pareja y un matrimonio (salvo que la familia esté marcada como no casada);
- en un evento: una fecha y un lugar;
- en un evento cuyas citas [dicen lo que muestran](#what-a-citation-says): información de primera mano, cuando todo lo que hay sobre
  su fecha o su lugar es secundario; y pruebas directas, cuando todo es indirecto o negativo. Basta una cita mejor, y un dato en el que
  eso se dejó sin indicar nunca cuenta en contra.

Tiene en cuenta los cambios sin guardar del tablero, así que conectar a alguien con sus padres en el tablero quita enseguida «padres» de
la lista.

### Actuar sobre lo que falta <a id="acting-on-whats-next"></a>

Lo que falta son botones, tanto en la barra lateral de una tarjeta como en **¿Y ahora qué?** en las notas del expediente. Al hacer clic en
uno se agrega lo que falta, ya atado a la tarjeta, y se selecciona para que lo rellene:

- los de nacimiento, defunción o matrimonio agregan ese evento;
- el de los padres agrega la familia de los padres, con la persona como hijo o hija, encima de su tarjeta;
- el de la pareja agrega a una persona nueva como el otro miembro de la familia.

Como todo lo demás del tablero, cada uno es un cabo suelto hasta que guarda, y **Quitar** lo retira. Lo que se rellena en la propia tarjeta
(un nombre, o la fecha o el lugar de un evento) se muestra en los campos de la tarjeta; en las notas del expediente, al hacer clic en ello se
selecciona esa tarjeta. Los botones solo aparecen para quien puede guardar el tablero.

### Hilo <a id="yarn"></a>

El hilo muestra cómo están conectados los registros en el árbol, y su color dice de qué manera:

- **Rojo**: familia (padres, hijos, parejas).
- **Azul**: cuándo y dónde (los eventos de una persona o familia, el lugar de un evento).
- **Verde**: pruebas. Solo son verdes las citas, las fuentes y los repositorios.
- **Morado**: una asociación (un padrino, una coincidencia de ADN, ...).
- **Gris**: una foto o una nota.

Para atar dos registros, arrastre desde la chincheta de una tarjeta hasta otra y elija cuál es la conexión (que Anna es hija de John y Ruth, que es
prueba de la boda, ...). Suelte el hilo en una parte vacía del tablero para crear un registro nuevo ya atado al primero.

Haga clic en un hilo para ver lo que dice. **Quitar conexión** lo retira cuando guarda. Los dos registros siguen en el árbol, y **Devolverlo** lo
deshace antes de guardar.

### Moverse por el tablero <a id="moving-around"></a>

Arrastre el tablero vacío para moverse, y use la rueda del ratón o dos dedos para acercar y alejar. **Ajustar** muestra todas las tarjetas y notas
adhesivas a la vez. **Poner en orden** endereza las tarjetas y las notas y las acerca entre sí. **Deshacer**, en el aviso que sigue, las devuelve adonde
estaban.

La barra lateral de la derecha se puede hacer más ancha o más estrecha arrastrando su borde izquierdo. Haga doble clic en el borde para devolverla a su
sitio.

### Seleccionar varias tarjetas <a id="selecting-several-cards"></a>

Para trabajar con varias tarjetas a la vez, mantenga pulsada **Ctrl** (**⌘** en un Mac) o **Mayús** y haga clic en cada una. Hacer clic así otra vez en una
seleccionada la saca. O mantenga pulsada **Mayús** y arrastre por el tablero vacío para dibujar un recuadro: se selecciona todo lo que toca. Las notas
adhesivas se pueden seleccionar igual.

Arrastre cualquiera de las tarjetas seleccionadas y se mueven todas juntas, sin cambiar la posición de unas respecto a otras.

La barra lateral enumera lo que está seleccionado. Ahí puede poner todas las tarjetas a la vez como **Icono**, **Tarjeta** o **Dossier**, usar **Ordenar**
para disponer solo esas (véase más abajo), o **Desfijar todo** para quitarlas juntas del tablero. Desfijar deja en el tablero las notas adhesivas
seleccionadas. Como con una sola tarjeta, desfijar nunca cambia el árbol, y **Deshacer** en el aviso las devuelve todas.

Seleccione exactamente a dos personas y la barra lateral muestra en cambio qué parentesco tienen (véase
[Qué parentesco tienen dos personas](#how-two-people-are-related)). Aun así puede arrastrarlas juntas.

### Ordenar el tablero <a id="arranging-the-board"></a>

**Ordenar**, en la barra de herramientas, dispone el tablero por usted de una de dos maneras: **Como árbol genealógico** o **En círculos**.

**Como árbol genealógico**: las personas van en filas, una generación por fila, y cada familia en una fila propia entre los padres y sus hijos. Alguien que
entró en la familia por matrimonio va en la fila de su pareja.

Las demás tarjetas van en una columna junto a la persona o la familia a la que están atadas: un evento junto a su persona, y el lugar y las citas de ese
evento también junto a ella. Una nota adhesiva va al final de la columna de la tarjeta de la que trata (la primera, si sus líneas van a varias). Las tarjetas y
notas que no están atadas a nada van en filas debajo. Dentro de cada fila, las tarjetas conservan su orden de izquierda a derecha donde el árbol lo permite.

**En círculos**: la tarjeta con más ataduras va en el centro. Las que están atadas a ella van en un anillo a su alrededor, las atadas a esas en el siguiente
anillo, etcétera. Cuentan todas las ataduras: el hilo, los padres y los hijos de una familia, y las líneas de una nota adhesiva a las tarjetas de las que trata.
Cada tarjeta se sitúa en el lado de su anillo más cercano a la tarjeta de dentro a la que está atada, así que una cita acaba justo por fuera del evento que
respalda. Los grupos de tarjetas que no están atados entre sí reciben círculos propios, uno al lado del otro, y las tarjetas que no están atadas a nada van en
filas debajo.

El botón de la barra de herramientas ordena siempre el tablero entero. Para ordenar solo algunas tarjetas, selecciónelas (véase
[Seleccionar varias tarjetas](#selecting-several-cards)) y use **Ordenar** en la barra lateral: esas tarjetas, y las notas adhesivas seleccionadas con ellas, se
disponen donde están, y el resto del tablero no se mueve. **Deshacer**, en el aviso que sigue, lo devuelve todo a su sitio.

### Notas adhesivas <a id="sticky-notes"></a>

Una nota adhesiva es una corazonada que quiere tener a la vista, como «¿Podría la Mary del censo de 1880 ser la madre de Ruth?». Agregue una desde **Agregar…**, en
**Solo en este tablero**, y escriba en la barra lateral. Arrastre las notas como si fueran tarjetas. **Desecharla** quita una.

Las notas adhesivas se guardan con el expediente, así que las ve cualquiera que abra el caso. Nunca pasan al árbol, y no se les puede atar hilo.

### De qué trata una nota adhesiva <a id="what-a-sticky-note-is-about"></a>

Una nota puede señalar las tarjetas de las que trata, como «¿No parecen coincidir las firmas?» junto a dos documentos firmados. Arrastre desde la cinta adhesiva de lo
alto de la nota hasta una tarjeta, y las une una línea discontinua a lápiz. Repítalo con cada tarjeta. O elija las tarjetas en la lista **Acerca de estas tarjetas** de la
nota, en la barra lateral, que es también donde se quita una.

Las líneas son solo marcas en el tablero, no conexiones del árbol, así que no se parecen en nada al hilo. Seleccionar la nota, o una de sus tarjetas, oscurece sus
líneas. Desfijar una tarjeta quita también las suyas. En la lista Expedientes, cada nota muestra bajo su texto de qué trata.

## Trabajar con los registros <a id="working-on-the-records"></a>

### Editar en una tarjeta <a id="editing-on-a-card"></a>

La barra lateral de una tarjeta puede cambiar los datos principales de un registro: el nombre y el sexo de una persona, el tipo, la fecha, el lugar y la descripción de un
evento, el nombre de un lugar, el título, el autor y el [tipo](#source-type) de una fuente, [lo que dice una cita](#what-a-citation-says) y el texto de una nota. Cada cambio
pasa a ser un cabo suelto. Todo lo demás se sigue cambiando en los editores del resto de la aplicación.

### Abrir un registro en su lista <a id="opening-a-record-in-its-list"></a>

La barra lateral de una tarjeta tiene un enlace a la lista propia del registro, como **Abrir en Miembros** o **Abrir en Lugares**, con el registro ya seleccionado. Ahí
encontrará su editor completo, todo lo que se refiere a él y su historial. El tablero se queda como lo dejó, así que **Atrás**, en el encabezado, lo trae directamente de
vuelta. Ctrl+clic (⌘+clic en un Mac) abre la lista en una pestaña nueva.

La lista muestra el registro tal como está en el árbol. Si lo ha cambiado en el tablero y aún no ha guardado, una nota bajo el enlace dice que sus cambios todavía no se
verán ahí. Un registro nuevo que no se ha guardado no tiene enlace, porque aún no está en el árbol.

### Buscar en otros sitios web <a id="searching-other-websites"></a>

La barra lateral de una persona tiene un botón **Búsqueda externa**. Abre la misma ventana flotante que **Búsqueda externa** en la página de una persona (véase
[Buscar en otros sitios web de genealogía](Data-Model-and-Editing.es#searching-other-genealogy-websites)), con enlaces a esa persona en FamilySearch, Ancestry, WikiTree y otros
sitios. La ventana sigue abierta mientras trabaja en el tablero, así que puede ir comprobando pistas a medida que fija y conecta registros.

La búsqueda usa a la persona tal como está en el tablero, incluidos los cambios que aún no ha guardado: un nombre corregido, o un nacimiento que acaba de agregar con su fecha y
su lugar. Seleccionar a otra persona y hacer clic otra vez en **Búsqueda externa** cambia la ventana a ella.

### Qué cambia el árbol <a id="what-changes-the-tree"></a>

En cada botón que cambiará el árbol cuando guarde aparece una pequeña marca de árbol: agregar una conexión, quitarla, un registro nuevo, una edición, una cara identificada en una
foto. Los botones sin ella, como **Fijar**, **Desfijar**, mover una tarjeta o una nota adhesiva, solo cambian el tablero.

Cada vez que se agrega algo a sus cabos sueltos, un breve aviso lo dice, y el recuento de cabos sueltos de la barra de herramientas parpadea.

### Las fotos y las personas que aparecen <a id="photos-and-the-people-in-them"></a>

La barra lateral de una foto enumera **En esta foto**: todos los que el árbol tiene en ella, con un recorte de cada cara, más los que haya agregado en el tablero sin guardar
todavía. Un **?** discontinuo significa que la persona está en la foto, pero aún no se ha marcado dónde. El **⋯** junto a una persona tiene **Identificar en la foto…** (o **Cambiar
dónde están…**) y **No aparece en esta foto**.

La barra lateral de una persona tiene una sección de foto: la de su tarjeta, con las mismas opciones. Si aparece también en otras, **Usar en la tarjeta** hace que una de ellas sea la
que muestra su tarjeta.

Para agregar a alguien a una foto, ábrala con **Ver a tamaño completo e identificar a personas** y dibuje un recuadro alrededor de su cara (véase
[Identificar a las personas de una foto](Stories-and-Photos.es#identifying-people-in-a-photo)). En el tablero, eso pasa a ser un cabo suelto como todo lo demás.

### Qué parentesco tienen dos personas <a id="how-two-people-are-related"></a>

Seleccione a una persona y luego haga **Ctrl+clic** (**⌘+clic** en un Mac) en otra. Las dos tarjetas reciben un círculo rojo, y la barra lateral dice qué parentesco tienen, con un diagrama
del camino que las une. También puede elegir en la barra lateral de una persona la opción que pregunta por su parentesco y elegir a otra que esté en el tablero.

El botón que fija a las personas intermedias pone en el tablero a todas las de ese camino, con las familias que las unen, dispuestas entre las dos tarjetas para que el hilo muestre toda la
cadena. **Gráfico** abre el mismo diagrama en su propia ventana.

La búsqueda usa el árbol guardado. Mientras hay cabos sueltos, la barra lateral lo dice: guarde para incluir las conexiones que acaba de hacer en el tablero.

## ¿Tiene una pista? <a id="got-a-lead"></a>

**¿Tiene una pista?**, en la barra de herramientas, convierte un documento o una foto en registros que lo citan, con unas pocas preguntas sencillas en la barra lateral. Puede parar en cualquier
punto y terminar a mano en el tablero, porque cada respuesta se va agregando a él.

1. **Empiece por la propia prueba.** Elija un escaneo o una foto, arrastre el archivo desde su equipo al recuadro discontinuo, busque uno que ya está en los Objetos del árbol escribiendo parte
   de su título o su ruta, o haga clic en **No tengo una copia**. Un archivo nuevo pasa a los Objetos del árbol en cuanto lo elige o lo suelta. Todo lo demás espera a Guardar. **Ponerlo en la
   carpeta** lo archiva en una de las carpetas de la lista de objetos (véase [Carpetas](Stories-and-Photos.es#folders-for-photos-and-documents)), o en una nueva que escriba, como `Census/1900`. La
   guía recuerda la carpeta para la próxima vez.
2. **¿Qué es?** Elija una clase (una foto, un certificado de nacimiento, una página de censo, ...) y póngale un título breve. Eso pasa a ser la fuente, y una cita de ella, que citarán todos los
   datos del documento. Si eligió un archivo, **Adjuntar el archivo a** dice en qué registros va (véase [Adónde va el archivo](#where-the-file-goes) más abajo). **Más detalles para la cita** le
   permite rellenar ahora el resto de la cita (véase [más abajo](#more-details-for-the-citation)).

   Si forma parte de una fuente que ya está en el árbol, como otra página del mismo censo, elija esa fuente en **O parte de una fuente que ya está en el árbol**: se ofrecen las que ya están en el
   tablero y las que visitó hace poco, o busque una. Luego indique **¿En qué parte?** (una página, una entrada). Solo se agrega una cita nueva de esa fuente, y se omite la pregunta siguiente, porque
   la fuente ya dice dónde se conserva. El archivo nunca va a esa fuente, que representa el censo o el registro entero, no esta página.
3. **¿Dónde la consiguió?** Un archivo, una biblioteca o un sitio nuevo como «La colección de la tía Martha». Esto se puede omitir.
4. **¿Quién aparece o se nombra en él?** Primero se ofrece a su familia cercana, deducida de su persona inicial (la guía le pregunta quién es usted si no la ha establecido). En cuanto se nombra a alguien
   del árbol, se ofrece también a su familia cercana (padres, hermanos, parejas, hijos), en **Sus familias**. También puede buscar en el árbol o agregar a alguien nuevo. A alguien nuevo lo ata **¿Qué
   parentesco tienen?**: elija qué es (**Hijo o hija de…**, **Padre o madre de**, **Hermano o hermana de**, **Pareja de**) y de quién, entre los demás del documento, usted o sus padres, y luego **Atar**.
   Un hijo de alguien que tiene pareja va a la familia de esa pareja. **Aún no lo sé** lo deja para más tarde.
5. **¿Cuál es la ocasión?** Una boda, un nacimiento, un bautismo, una graduación, una defunción, un funeral, un censo, una reunión u otra cosa. La clase de documento que eligió en el paso 2 propone una para
   empezar (una página de censo empieza en Censo, un certificado de defunción en Defunción), y puede cambiarla. Si el árbol ya la tiene, la guía pregunta **¿Es el mismo?**. Si lo es, el documento pasa a ser
   prueba de ese evento. Si no, indique la fecha (basta un año) y el lugar. Para otra cosa, **¿Qué fue?** le da nombre si lo sabe; si se deja vacío, se guarda como un evento de tipo desconocido.
6. **¿Qué papel tuvieron los demás?** Testigo, dama de honor, padrino de boda, invitado, oficiante, miembro de la familia u otra cosa.

Al terminar, elija **Guardar…**, empiece **Otro documento** o elija **Cerrar**.

### Adónde va el archivo <a id="where-the-file-goes"></a>

La clase de documento que elige decide a qué registros se adjunta el archivo. Una foto va a la fuente, a la cita, a la ocasión y a todos los que aparecen, así que se ve en sus galerías y puede ser su imagen. Una
página de censo, un certificado o un recorte de periódico va solo a su cita, para que una página de censo no pase a ser la foto de todos. Una carta va a la fuente, a la cita y a las personas que aparecen.

Para cambiarlo, marque o desmarque **La fuente**, **Esta cita**, **La ocasión** y **Las personas que aparecen** en **Adjuntar el archivo a**, en **¿Qué es?**. Su elección vale para el resto de ese documento.

### Más detalles para la cita <a id="more-details-for-the-citation"></a>

En **¿Qué es?**, **Más detalles para la cita** abre los campos que escribe su formato de cita, para que los rellene sobre la marcha en lugar de agregarlos después uno por uno a la fuente y a la cita. Está cerrado salvo
que lo abra, y una vez abierto sigue abierto la próxima vez.

Los campos vienen del propio formato. Con el estándar de Gramps son el autor, la información de publicación y la abreviatura de la fuente, y la página y la fecha de la cita. Con una de las plantillas propias del árbol (véase
[Citas](Citations.es)) es lo que use esa plantilla, como el **Lugar** en la fuente y el elemento y la película en la cita de un registro de archivo. Rellene lo que sepa y deje vacío lo demás.

Bajo los campos, la guía muestra la cita tal como quedará, y la actualiza mientras escribe. En una fuente nueva, cuando el árbol tiene plantillas propias, **Plantilla de cita** muestra la cita escrita con cada una, una al lado de
otra, para que elija por el aspecto. Al elegir una se pide lo que escribe ese formato. Elegir una distinta de la propia del árbol lo registra en la fuente, así que la usan todas sus citas. Para una página de una fuente que ya está
en el árbol, la guía usa el formato de esa fuente y solo pregunta por esta cita; la fuente misma no cambia.

### Partir de un archivo que ya está en el árbol <a id="starting-from-a-file-already-in-the-tree"></a>

Si la foto o el documento ya está en los Objetos del árbol, puede partir del archivo en lugar del tablero. Selecciónelo en la lista de objetos (en la vista de lista o en la de carpetas) y haga clic en **¿Tiene una pista?** encima de sus
detalles.

Se abre un tablero de pruebas nuevo, sin guardar, con el archivo ya fijado y la guía en **¿Qué es?**, así que no tiene que volver a buscarlo. A partir de ahí todo funciona como arriba, y no se guarda nada hasta que use **Guardar…** en
el tablero. El botón solo está para quienes pueden cambiar el árbol.

### Volver atrás y seguir más tarde <a id="going-back-and-picking-up-later"></a>

**← Atrás**, junto a la barra de progreso, va al paso anterior. También puede hacer clic en cualquier parte de la barra por la que ya haya pasado para ir directamente ahí, y hacer clic otra vez para volver.

En un paso que ya ha respondido (el archivo, qué es, dónde lo consiguió, la ocasión), la guía muestra **Su respuesta**. **Continuar** sigue sin cambiar nada. **Responder otra vez** retira lo que agregó esa respuesta, para que pueda dar otra.
Antes dice cuántos cabos sueltos retirará, contando lo que se haya agregado encima desde entonces: responder otra vez **¿Qué es?** retira también a las personas que lo citan. Los pasos sobre quién aparece y qué papel tuvo simplemente le
permiten agregar a más personas o cambiar un papel.

Si deja el tablero a medias, la guía se conserva en su navegador con el trabajo sin guardar del caso. Vuelva a abrir el caso y está donde la dejó. Retirar un cabo suelto desde las notas del expediente o con Ctrl+Z (⌘+Z) quita también su
respuesta de la guía. Una vez guardada, una respuesta está en el árbol, así que la guía la muestra pero no ofrece responderla otra vez; cámbiela en el árbol.

Si descarta el caso antes de guardar, el diálogo Cerrar ofrece eliminar también los archivos que subió para él.

## Guardar <a id="saving"></a>

### Cabos sueltos <a id="loose-ends"></a>

Las **Notas del expediente**, que se muestran en la barra lateral cuando no hay nada seleccionado, enumeran sus cabos sueltos: todos los cambios que esperan a guardarse, por orden. **Mostrar** encuentra uno en el tablero. **Quitar** lo saca, con
todo lo que depende de él. Ctrl+Z (⌘+Z) saca el último.

Las notas del expediente tienen también el nombre, la pregunta y las notas del caso, y **Preguntas abiertas**: las tarjetas que no están atadas a nada, los eventos sin pruebas todavía, lo que falta, y las fotos y documentos sin fecha. **Aún no hay
pruebas** enumera cada evento una vez, tanto si está fijado él mismo como si pertenece a una persona o familia del tablero. **Fijar** pone en el tablero uno que no está, para que pueda atarle una fuente.

### Fotos y documentos sin fecha <a id="undated-photos-and-documents"></a>

Una foto, un escaneo u otro archivo fijado sin fecha propia figura en **¿Cuándo se tomó?** si es una imagen, y en **¿De cuándo es?** si es otra cosa, como un libro, una carta o una grabación.

Un archivo adjunto a un evento o una cita con fecha no figura: su fecha viene de ahí. Solo cuentan los eventos y citas que el tablero ha cargado, así que uno adjunto a un evento de otra parte del árbol puede seguir figurando hasta que ese evento
esté en el tablero o pertenezca a una persona o familia que esté en él.

### Guardar el tablero <a id="saving-the-board"></a>

**Guardar** muestra todos los cabos sueltos, cada uno con una casilla. Desmarque los que aún no tenga claros; se quedan en el tablero para más tarde. **Guardar** pone los marcados en el árbol todos juntos, como un solo cambio en el Historial del
árbol, así que un solo **Deshacer** lo retira todo. El aviso que sigue al guardado también tiene ese Deshacer. Con ello se guarda el propio expediente (su nombre, sus notas, sus tarjetas y sus notas adhesivas).

Si otra persona cambió uno de esos registros desde que abrió el tablero, no se guarda nada y el tablero lo dice, en lugar de sobrescribir su cambio. Vuelva a abrir el tablero para verlo.

Guardar necesita derechos de editor. Cualquiera que pueda ver el árbol puede abrir un caso, fijar registros y ordenar el tablero. Su disposición se conserva en su propio navegador.

### Cuando el árbol cambia bajo un caso <a id="when-the-tree-changes-under-a-case"></a>

Cuando abre un caso, una barra amarilla dice si alguna de sus tarjetas cambió en el árbol desde que se guardó por última vez, o se eliminó (**Desfijarlas** las retira), o si un cambio sin guardar necesita otra mirada porque su registro cambió desde
entonces.

## Compartir un caso <a id="sharing-a-case"></a>

### Conversar sobre un caso <a id="discussing-a-case"></a>

**Conversar sobre este expediente**, en las notas del expediente, empieza una conversación sobre él en [Mensajería](Messaging.es). Cuando ya existe una, el botón dice **Conversar sobre el tablero de pruebas**, y la conversación tiene un enlace de vuelta al
tablero. Un caso tiene que estar guardado para poder conversar sobre él.

### Redactar el caso <a id="writing-up-the-case"></a>

**Redactar el caso**, en las notas del expediente, convierte el tablero en un documento breve que puede seguir editando en otro sitio. Empieza con el nombre del caso, su pregunta, su estado y su conclusión, y sus notas sobre él. Luego vienen **Quiénes
intervienen** (las personas y familias fijadas), **Qué ocurrió** (sus eventos por orden de fecha, con fechas y lugares), las pruebas (las fuentes, citas, fotos y notas fijadas) y sus notas adhesivas.

A cada dato le sigue un pequeño número por cada cita que lo respalda, y las notas finales numeradas escriben esas citas en el formato de citas del árbol. Solo tienen nota final las citas fijadas en el tablero, salvo que marque la casilla que las pide para
todas las citas de estos registros.

Cuando una cita o una fuente fijada tiene datos o un tipo de fuente (véase [Lo que dice una cita](#what-a-citation-says)), la redacción también los cuenta. Véase [Valorar las pruebas](#weighing-the-evidence) más abajo.

La redacción muestra el tablero tal como está ahora, incluidos los cabos sueltos aún sin guardar. **Copiar** la pone en el portapapeles con sus títulos y cursivas, lista para pegarla en un procesador de textos o en un correo. **Guardar como nota** la agrega al
árbol como una nota fijada en el tablero; como cualquier cabo suelto, pasa al árbol cuando guarda, y hasta entonces puede retirarla.

### Valorar las pruebas <a id="weighing-the-evidence"></a>

Cuando las citas de un caso dicen lo que muestran, su redacción lo usa en tres sitios:

- Las pruebas se agrupan en fuentes originales, derivadas y de autor, con los datos de cada cita debajo de ella. Las fotos, los documentos y las notas van al final, en un grupo propio.
- **Los datos y sus pruebas** es una tabla con una fila por cada dato y cita. Las filas de un mismo dato están juntas, así que ve de un vistazo que una fecha de nacimiento, por ejemplo, se apoya solo en información secundaria.
- Cada nota final numerada agrega lo que muestra su cita, por ejemplo que es una fuente original y que da la fecha de defunción con información primaria y prueba directa.

La tabla abarca las mismas citas que las notas finales. Las notas del árbol no pueden contener una tabla, así que con **Guardar como nota** pasa a ser una lista bajo cada dato. Al pegarla en un procesador de textos se conserva la tabla. Un caso en el que no se ha
rellenado nada de esto se redacta sin ello.

### Descargar un caso <a id="downloading-a-case"></a>

**Descargar este expediente**, en las notas del expediente, guarda el caso en un archivo: el tablero, sus notas y una copia de cada registro fijado, para conservarlo o compartirlo. Los cabos sueltos que aún no se han guardado solo se enumeran.
