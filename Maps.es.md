<!-- translated-from-sha: edb952b19de3 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Maps) · [Deutsch](Maps.de) · [Français](Maps.fr) · [Nederlands](Maps.nl) · [简体中文](Maps.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Mapas

Vea dónde ocurrieron los eventos, dibuje en el mapa y superponga mapas
antiguos al terreno real.

![Los lugares de Jorge VI en el mapa; luego «In context» agrega los de todos los demás, se aleja hasta Europa, se cambia a «Historical» y se arrastra de 1952 a 1553, cuando las fronteras muestran el Reino de Francia y la Corona polaca](images/maps.gif)

## Eventos en el mapa <a id="events-on-the-map"></a>

El mapa muestra dónde ocurrieron los eventos de su árbol.

### Las listas filtradas no ocultan nada <a id="filtered-lists-dont-hide-anything"></a>

El mapa y el cronograma abarcan siempre todo el árbol. Buscar o filtrar en la
lista de eventos, de lugares o de objetos reduce solo esa lista: los marcadores del
mapa y los eventos del cronograma se quedan como estaban, y borrar el filtro no
cambia nada en ellos.

Lo mismo vale para los diagramas, incluido el de Parentesco. Una persona, una
familia o un ascendiente que queda fuera de una lista filtrada de personas o de
familias se sigue mostrando con su nombre y sus fechas.

### Coordenadas en cualquier formato de Gramps <a id="coordinates-in-any-gramps-format"></a>

La latitud y la longitud de un lugar pueden escribirse en cualquiera de
las formas que acepta Gramps de escritorio: grados decimales (`42.6986`),
grados, minutos y segundos (`42° 41′ 55″ N`, `N42º41'55"`), minutos
decimales (`42°41.92'N`) o notación con dos puntos (`42:41:55`). Cada una
se coloca exactamente donde la pone Gramps, signos de sur y oeste
incluidos.

Las letras de dirección también pueden ser las del idioma de su interfaz,
igual que Gramps de escritorio las lee en su idioma: `O` para oeste en
francés, `O` para este en alemán, `С`/`Ю`/`В`/`З` en ruso, `北纬`/`东经`
en chino, etc. Como la misma letra puede significar cosas distintas en
idiomas distintos, se leen en el idioma en que esté configurado Gramps
Connect en ese momento. Las N, S, E y W inglesas funcionan siempre, en
todos los idiomas.

### Mostrar solo los lugares de ciertos años <a id="show-only-the-places-from-certain-years"></a>

Active **Lugares con eventos en** encima del mapa y arrastre los dos extremos de su
control deslizante para elegir un intervalo de años. En el mapa solo quedan los
lugares donde ocurrió algo en esos años. El mapa de debajo no cambia.

## Mapas históricos <a id="historical-maps"></a>

Cambie el aspecto del mapa al que tenía la zona en un periodo histórico,
en lugar de un mapa moderno.

Elija **Histórico** encima del mapa y establezca el **Año del mapa** con su control
deslizante o escribiendo un año. Las fronteras y los caminos pasan a ser los de ese
año, y también las [capas que tienen fechas](#when-an-overlay-appears). No se oculta
ningún lugar.

Esto es independiente de **Lugares con eventos en**, así que puede usar los dos: por
ejemplo, los lugares de 1850 a 1900 sobre un mapa de 1840.

El año del mapa abarca los años de los eventos que hay en el mapa. Cuando selecciona
un lugar cuyas capas tienen fechas anteriores o posteriores, llega también a ellas.

## Capas del mapa <a id="map-overlays"></a>

Una capa es algo dibujado en el mapa: el límite de una granja
familiar, una ruta que alguien recorrió, o un mapa topográfico antiguo o
una foto colocados sobre su ubicación real.

### Las capas pertenecen a lugares <a id="overlays-belong-to-places"></a>

Toda capa pertenece al menos a un lugar, y se agrega desde la
sección **Capas del mapa** de ese lugar. Un botón ofrece tanto
dibujar una capa nueva como adjuntar una existente.

Una capa puede pertenecer a varios lugares a la vez (un límite o
una ruta que abarca más de uno, por ejemplo). Lo único que no puede es
adjuntarse dos veces al mismo lugar.

### Empezar desde un archivo de mapa <a id="starting-from-a-map-file"></a>

También puede empezar desde un archivo de mapa, como el track GPS de un paseo hasta
una tumba familiar o el límite de una parroquia descargado de un sitio de mapas. En
la sección Capas de mapa del lugar, **+ → Subir archivo de mapa** elige uno o varios
archivos `.kml`, `.kmz`, `.geojson` o `.gpx`.

Cada archivo se guarda exactamente como lo subió, en la lista Objetos
normal del lugar, y a partir de él se crea una capa de mapa. La
capa es lo que se dibuja en el mapa y lo que usted edita. Esto
requiere Gramps Web API 3.24 o posterior para reconocer los tipos de
archivo.

#### Archivos de mapa que ya están en su árbol <a id="map-files-already-in-your-tree"></a>

Un archivo de mapa que ya está en su árbol (subido como un objeto normal
o adjuntado en Gramps de escritorio) tiene en su lugar un botón **Crear
capa de mapa**. Agrega la nueva capa a todos los lugares
a los que está adjunto el archivo.

#### Qué se conserva del archivo <a id="whats-kept-from-the-file"></a>

Las capas conservan todo lo que tenía el archivo: nombres,
descripciones, los tiempos de un track GPS, formas de varias partes y los
colores propios del archivo cuando los define. Las altitudes no se
conservan.

Las imágenes que hay dentro de un archivo `.kmz`, como un mapa escaneado colocado
sobre el terreno, se omiten, y un mensaje se lo indica. Para mostrar una en el mapa,
agréguela a sus objetos y colóquela como [capa de imagen](#image-overlays).

Una forma a la que el archivo no dio color sigue sin él cuando guarda en
el editor de capas, así que siempre se dibuja con el color
propio del mapa (que cambia con el modo claro y oscuro) hasta que le elija
uno. El editor también la muestra en ese color.

Una forma que el editor no puede cambiar, como una región con un agujero o
una cuyo contorno se cruza consigo mismo, se muestra con trazo
discontinuo y se guarda exactamente como estaba.

### Buscar el contorno de un lugar <a id="finding-a-places-outline"></a>

Puede poner en el mapa el límite real de un condado, un estado, un país u otro lugar
sin buscar un archivo de mapa. Abra el lugar y, en su sección Capas de mapa, elija
**+ → Buscar un contorno**.

Se abre con el nombre del lugar ya buscado, en dos fuentes a la vez:

- **Atlas**: condados, estados y territorios de Estados Unidos, con todas las
  versiones de sus límites. Véase [más abajo](#us-county-and-state-outlines-over-time).
- **Wikidata**: lugares de todo el mundo. Suelen ser los límites actuales, y lo
  indican. Los condados, estados y países suelen tener uno, pero la mayoría de los
  pueblos y municipios no.

Cada resultado dice de cuál de las dos es y de cuándo o de dónde, y primero van los que
coinciden con el sitio donde está su lugar. Si el que busca no está, escriba otro nombre
y agregue un estado o un país para acotarlo.

Elija un resultado para verlo dibujado, con un punto donde están las coordenadas del
lugar. **Agregar contorno** lo pone en el lugar, y el mensaje que sigue tiene un
**Deshacer**.

Antes de que agregue uno, la ventana le indica:

- qué capas tiene ya el lugar. Un contorno que vino de la misma fuente aparece marcado
  como **Ya agregado** y no se puede agregar dos veces.
- cuándo un contorno parece de otro lugar. Decatur Township, en Indiana, está en el
  condado de Marion, así que elegir el contorno del condado de Decatur, en otra parte del
  estado, da una advertencia. Aun así puede agregarlo. Esta comprobación solo conoce
  condados y estados de Estados Unidos, y necesita que en su árbol el lugar esté dentro
  de su condado o estado.
- cuándo las coordenadas del lugar no están dentro del contorno.

Si ninguna fuente tiene un contorno, puede [dibujar uno](#drawing-and-editing) o subir un
archivo de mapa.

### Contornos de condados y estados de EE. UU. a lo largo del tiempo <a id="us-county-and-state-outlines-over-time"></a>

Los condados de Estados Unidos se dividieron, se unieron y cambiaron de nombre, algunos
decenas de veces, y los estados surgieron de territorios mucho mayores. Los contornos del
Atlas en **Buscar un contorno** tienen todas las versiones de un límite y cambian con el
año del mapa histórico.

Se sugiere el que lleva el nombre del lugar, y para distinguir los muchos Washington y
Jefferson se usan el tipo del lugar, el estado en que está o sus coordenadas. Si no es el
que quiere, escriba un nombre; uno antiguo también sirve, así que «Cass, Georgia»
encuentra el condado de Bartow.

La previsualización muestra cómo cambió el límite. Mueva el control deslizante para
recorrer sus versiones, cada una con sus fechas y lo que ocurrió («CASS renamed BARTOW»).
**Agregar contorno** las agrega entonces todas al lugar como una sola capa.

Para verlo, abra el lugar en el mapa, cambie el mapa a Histórico y mueva el año. Un mapa
que no muestra un año concreto tiene la versión más reciente.

El contorno de un estado empieza con el territorio o la república que fue antes, así que
Iowa empieza como el Territorio de Iowa, que llegaba hasta Canadá. Los territorios que se
dividieron o cambiaron de nombre tienen contornos propios: pruebe con «Dakota Territory»,
«Northwest Territory», «Orleans Territory» o «Louisiana Purchase».

Conviene saber:

- Los estados y territorios empiezan en 1783, al terminar la guerra de Independencia. No hay
  contornos de las colonias británicas en su conjunto, pero sí de muchos condados
  coloniales, algunos desde la década de 1630.
- Los contornos vienen del
  [Atlas of Historical County Boundaries](https://publications.newberry.org/ahcb/) de la
  Newberry Library. Termina en 2000, así que no incluye cambios ni condados más recientes.
- Están simplificados, y suelen quedar a unos 80 metros de los detallados del propio Atlas.
  Sirven para ver en qué condado estaba un pueblo, pero no para decidir a qué lado de una
  línea se encontraba una casa.
- Se descargan de
  [un sitio web en GitHub](https://github.com/dsblank/historical-county-outlines), que solo
  sabe qué contorno está mirando usted.

### Parcelas del catastro de EE. UU. <a id="us-land-survey-parcels"></a>

Las concesiones de tierras y muchas escrituras de Estados Unidos no dan una dirección.
Describen una granja por su posición en la medición oficial de tierras del gobierno: «the
NW¼ of the SW¼ of Section 14, Township 5 North, Range 5 East of the 3rd Principal
Meridian». Puede convertir eso en un contorno sobre el mapa.

Abra el lugar de la granja y, en su sección Capas de mapa, elija
**+ → Parcela del catastro de EE. UU.** Pegue la descripción, o rellene usted el estado, el
«township», el «range», la sección y la parte. El estado se rellena solo cuando el lugar de
la granja está dentro de uno. El dibujo muestra la parcela en su sección, con un punto donde
están las coordenadas del lugar, y **Agregar contorno** la pone en el lugar.

- La **parte** es un cuarto o una mitad, o varios, como los escribe la escritura: «SE¼»,
  «NW¼ SW¼» (el cuarto noroeste *del* cuarto suroeste), «N½ SE¼» o «Lot 3». Déjela vacía para
  la sección entera, y deje vacía también la sección para el «township» entero.
- El **meridiano** aparece cuando un estado tiene más de un «township» con los mismos
  números. Si ni la descripción ni las coordenadas del lugar dicen cuál es, lo elige usted.
- **Agregar otra parcela** es para una granja formada por varias. Se agregan juntas como una
  sola capa. De una descripción que nombra más de una solo se lee la primera, así que agregue
  las demás una por una.
- Si el lugar no tiene coordenadas, se ponen en el centro de la primera parcela, salvo que lo
  desmarque.

El mensaje que sigue tiene un **Deshacer**, que retira el contorno y las coordenadas que puso.
En el mapa, el panel Capas muestra cada parcela con la descripción que pegó.

Conviene saber:

- Los contornos vienen de la
  [Bureau of Land Management](https://gis.blm.gov/arcgis/rest/services/Cadastral/BLM_Natl_PLSS_CadNSDI/MapServer)
  (la oficina federal de tierras), que recibe el «township» y la sección que busca, pero nada
  más de su árbol.
- En muchos sitios solo tiene secciones enteras. Un cuarto o una mitad se calcula entonces
  dividiendo la sección por igual, y se marca como **Aproximado**.
- Un lote numerado solo se encuentra donde la oficina tiene su contorno. Donde no lo tiene,
  puede agregar en su lugar la sección entera.
- Es la medición tal como está cartografiada hoy, que puede diferir un poco de la original. No
  la use para resolver un pleito de lindes.
- Así se midieron 30 estados. No las trece colonias originales, Texas, Kentucky, Tennessee y
  algunos otros, ni tampoco las tierras descritas por sus esquinas y vecinos («beginning at a
  white oak…»).

### Dibujar y editar <a id="drawing-and-editing"></a>

El editor de dibujo coloca líneas, formas e imágenes. Hace falta una
descripción para poder guardar una capa.

### Capas de imagen <a id="image-overlays"></a>

Arrastre las cuatro esquinas de una imagen de forma independiente
(deformación libre) para alinearla con el terreno real. Cada capa
de imagen tiene su propia opacidad y orden de apilamiento, que decide cuál
queda encima cuando varias se solapan, como un mapa antiguo del condado
bajo un levantamiento más detallado de un municipio.

Una imagen recién agregada empieza con el nombre de su propia descripción de objeto, que es con
el que la enumera el panel Capas. Cámbielo o bórrelo en el cuadro de nombre de la capa.

### El panel Capas <a id="the-overlays-panel"></a>

Una vez guardado, un panel en vivo sobre el mapa muestra cada
capa, región dibujada y línea (una ruta o un track GPS) del lugar
abierto *y* de todo lo que contiene. Abrir un estado muestra su propia
capa junto a las de cada uno de sus condados.

Si el nivel inferior no tiene capas propias (por ejemplo, un
país cuyas regiones no tienen contorno pero sus divisiones más pequeñas
sí), el panel sigue bajando hasta encontrar un número razonable de
capas o quedarse sin lugares.

En el panel puede:

- ocultar cualquier capa,
- probar otra opacidad durante el resto de la sesión, una forma rápida de
  comparar un mapa moderno con uno antiguo sin tocar los ajustes
  guardados,
- hacer clic en una capa para llevar el mapa a su extensión
  completa.

Bajar del todo la opacidad de una región dibujada, al 0 %, deja solo su contorno, lo que ayuda
cuando se superponen varios (un país, sus estados y sus condados) y los rellenos ocultarían el
mapa de debajo.

Primero se enumeran las imágenes, luego las regiones dibujadas y luego las líneas. Las regiones y
las líneas siguen el orden en que se dibujan en el mapa: primero el lugar abierto y luego los que
contiene, nivel por nivel (un país, después sus estados, después los condados de estos).

Cada fila muestra el nombre propio del elemento. Los archivos de mapa subidos no suelen tener
nombres en sus formas, así que un elemento sin nombre usa la descripción del objeto de su capa (por
ejemplo, «Indiana 1817»). Si un archivo tiene varios elementos sin nombre, se numeran: «Indiana 1817
(1)», «(2)», etcétera.

La forma o imagen de un lugar hijo se dibuja encima de la de su padre, de
modo que una capa más pequeña nunca desaparece bajo una más
grande que la contiene.

### Cuándo aparece una capa <a id="when-an-overlay-appears"></a>

Las formas y las imágenes siguen el año del mapa histórico de maneras distintas:

- **Una forma** (una región, una línea o un punto) puede tener años propios. Selecciónela en el editor
  de dibujo y rellene los años en que se muestra: un año, o un intervalo como «from 1850 to 1880». Si se
  deja vacío, la forma se muestra siempre.
- **Una imagen** sigue la fecha del nombre del lugar al que pertenece. Un mapa antiguo en un lugar cuyo
  nombre está fechado de 1850 a 1880 solo se muestra en esos años, y uno en un lugar sin fecha se muestra
  siempre.

Las imágenes de épocas distintas en el mismo sitio necesitan sus propios registros de lugar (uno para el
nombre de la época del condado y otro para el de la época del municipio, por ejemplo), porque la fecha está
en el nombre del lugar.

El panel Capas da los años junto a cada elemento, y dice «oculto ahora» en uno que no está en el mapa por
ellos. Todas las versiones de [un límite que cambió](#a-boundary-that-changed-over-time) comparten una fila,
que da los años, y el nombre anterior si lo hubo, de la versión que está en el mapa.

#### Un límite que cambió con el tiempo <a id="a-boundary-that-changed-over-time"></a>

Una sola capa puede contener todas las versiones de un límite. Dé a cada versión el mismo nombre y sus propios
años, y el mapa muestra la de su año. En el año en que cambió un límite, es la nueva. Un mapa que no muestra un
año concreto tiene la versión más reciente.

Los archivos de mapa que ya tienen fechas en sus formas, como los del
[Atlas of Historical County Boundaries](https://publications.newberry.org/ahcb/), funcionan así en cuanto los
sube. Un estado entero es una capa muy grande, así que para los condados de EE. UU. es más fácil
[agregarlos uno por uno](#us-county-and-state-outlines-over-time).

### Coordenadas rellenadas automáticamente <a id="coordinates-filled-in-for-you"></a>

Un lugar no necesita latitud y longitud antes de darle una capa. Guardar un dibujo, subir un archivo de mapa,
adjuntar una capa existente o agregar un contorno encontrado las rellena cuando el lugar no las tiene, con el
centro de la capa. Agregar [parcelas del catastro de EE. UU.](#us-land-survey-parcels) usa el centro de la
primera. Un lugar creado solo para contener el límite de una granja o una ruta acaba en el mapa sin que usted
tenga que buscar dónde está.

En un límite que cambió con el tiempo, es el centro de la versión más reciente. Retirar un contorno con
**Deshacer** borra también las coordenadas que rellenó.

Cuando varios lugares comparten una capa, cada uno se reparte
ligeramente alrededor de ese centro, de modo que siguen apareciendo como
marcadores separados. Nunca se sobrescriben las coordenadas existentes.

## Una imagen del mapa en el panel lateral de un lugar <a id="a-map-picture-in-a-places-side-panel"></a>

Un lugar con coordenadas muestra una pequeña imagen del mapa bajo su nombre en el panel lateral, con un marcador
en el punto, para que vea dónde está sin abrir Mapas. Haga clic en la imagen para abrir el lugar en Mapas.

La imagen se acerca según el tipo del lugar, igual que en el tablero de pruebas: un país muestra el país entero, y
un pueblo sus calles. Un lugar sin tipo, o con uno personalizado, se muestra más o menos a la escala de un pueblo.
Uno sin coordenadas se muestra en el centro de sus [capas de mapa](#map-overlays). Sin ninguna de las dos cosas, no
hay imagen.

### Imágenes de un lugar con capas <a id="pictures-of-a-place-with-overlays"></a>

Cuando el lugar tiene capas de mapa (un mapa antiguo colocado encima o un contorno dibujado a su alrededor), la
imagen las muestra y se encuadra en ellas, acercada o alejada lo que haga falta para que quepan, en lugar de usar el
tipo del lugar. El marcador sigue en el punto propio del lugar, en el centro, así que una capa que queda muy a un
lado hace que la imagen se aleje un poco más.

Esto vale para esos mismos mapas pequeños dondequiera que aparezcan: el panel lateral, los mosaicos de la jerarquía de
lugares, Lugares en el tiempo, el tablero de pruebas y el mapa de un artículo. Una imagen se dibuja una vez por
visita, así que, después de cambiar una capa, recargue la página para ver la nueva.

## Un mapa de los lugares que contiene un lugar <a id="a-map-of-the-places-inside-a-place"></a>

Un lugar que contiene otros muestra en cambio un mapa de esos lugares: un marcador por cada uno que tiene coordenadas,
con el punto propio del lugar (cuando lo tiene) como un anillo azul. Está en el panel lateral del lugar, y encima de los
mosaicos cuando abre el lugar en la jerarquía. Los marcadores solo muestran dónde están los lugares; haga clic en la
imagen para abrir el lugar en Mapas.

El mapa se ajusta a los marcadores, pero no se acerca más de lo que necesita el más extenso de los lugares: un condado con
un solo pueblo con coordenadas sigue mostrando la zona del condado, no una calle.

Una línea bajo el mapa le dice qué falta o qué es raro:

- cuántos de los lugares no tienen coordenadas, para que sepa qué rellenar;
- cualquier lugar alejado de todos los demás, que suele ser una coordenada escrita con el signo equivocado (un pueblo de
  Indiana que cae en China);
- con más de 300 lugares, los marcadores se omiten y el mapa solo muestra la zona que abarcan.

## Buscar un lugar en Wikidata <a id="looking-up-a-place-on-wikidata"></a>

Al agregar un lugar nuevo, primero se pregunta cómo quiere agregarlo:
manualmente o desde Wikidata. Wikidata abre la búsqueda en el acto; manual
va directamente a los campos habituales. Al editar un lugar *existente*,
la búsqueda en Wikidata se ofrece como un botón.

### Qué rellena una búsqueda <a id="what-a-lookup-fills-in"></a>

Busque por nombre y confirme una coincidencia. Gramps Connect rellena las
coordenadas del lugar y crea o vincula de una vez toda su jerarquía de
lugares contenedores (ciudad, condado, estado, país), cada uno con sus
propias coordenadas, en lugar de que usted cree y conecte cada nivel a
mano.

Las coordenadas que el lugar ya tiene se conservan. Cuando las de Wikidata son distintas, la pantalla de confirmación ofrece
bajo el lugar una casilla para reemplazarlas, desactivada de forma predeterminada.

### Encontrar el lugar correcto en los resultados <a id="finding-the-right-place-in-the-results"></a>

La búsqueda busca primero lugares cuyo nombre, o uno de sus nombres alternativos en Wikidata, *empieza por* lo que escribió.
Escribir un ID de Wikidata como `Q2161311` encuentra exactamente ese lugar.

Cuando nada que sea un lugar empieza por lo que escribió, como con «Hamilton Indiana» (el pueblo es solo «Hamilton»), la
búsqueda lo intenta de nuevo con más amplitud. Busca lugares cuyo nombre *o descripción* mencionan sus palabras, así que
cuenta «town in Indiana». Una nota encima de los resultados indica cuándo ha ocurrido. Esta búsqueda más amplia solo
devuelve cosas de las que Wikidata tiene coordenadas, lo que deja fuera a personas y películas, pero también cualquier lugar
que en Wikidata aún no tenga ubicación. Busca cuando deja de escribir, no con cada letra.

Cada búsqueda trae hasta 50 coincidencias, primero las más relevantes: los lugares que se llaman exactamente como escribió van
antes, y luego otros lugares. Las palabras que escribió además del nombre y que aparecen en la descripción de un resultado
también lo suben. Dentro de cada grupo, los resultados conservan el orden de Wikidata.

Las coincidencias que no son lugares (personas, apellidos, películas, equipos deportivos) se ocultan, según cómo las describe
Wikidata («town in Indiana» es un lugar; «British racing driver» no). El recuento de debajo de la lista dice cuántas se
ocultaron, con un botón para recuperarlas, por si un lugar estaba descrito de una forma que no lo parecía. Esto solo funciona con
las descripciones en inglés: buscar en otro idioma no oculta nada.

Cuando Wikidata tiene más coincidencias, un botón **Más resultados** debajo de la lista trae las 50 siguientes y las ordena junto
con las que ya se muestran.

### Páginas de desambiguación <a id="disambiguation-pages"></a>

Algunas coincidencias de Wikidata no son lugares, sino páginas de desambiguación, como «Richland Township, Indiana», que solo dice
que trece municipios de Indiana comparten ese nombre. Siempre se enumeran, con una insignia **Desambiguación**, aunque lo que no
son lugares esté oculto.

Elegir una no construye un lugar a partir de ella. En cambio, la lista pasa a los lugares con los que enlaza su página de
Wikipedia, cada uno con el nombre completo de su artículo («Richland Township, Benton County, Indiana») y una breve descripción,
primero los más relevantes. Elija el correcto para seguir como siempre. **Abrir la página** muestra la propia página de Wikipedia,
y **Volver a los resultados** regresa a la búsqueda.

Se usa la página de Wikipedia en el idioma de la búsqueda cuando la hay, y si no, en inglés. Los enlaces que apuntan a una página de
desambiguación más amplia se conservan, para que pueda abrirlas a su vez. Otros, como el estado o «U.S. state», bajan al final o se
ocultan con lo demás que no son lugares.

### Nombres y títulos de Wikidata <a id="names-and-titles-from-wikidata"></a>

Cada lugar recibe solo su propio nombre («Indianapolis»), nunca toda la
jerarquía, de modo que los títulos de lugar automáticos lo muestran
correctamente en cualquier formato de lugar de **Preferencias**. Su título
guardado se escribe en el formato de lugar activo, así que se lee igual
cuando los títulos automáticos están desactivados.

Los nombres se obtienen en el idioma del formato de lugar activo, o en el
idioma de la interfaz cuando ese formato no tiene ninguno. Cada uno de los
demás idiomas que usan sus formatos de lugar se agrega como nombre
alternativo, cuando Wikidata tiene un nombre distinto en ese idioma, así
que al cambiar a un formato en alemán se muestra «München» en lugar de
«Munich». La búsqueda también se hace en ese primer idioma. Un idioma para
el que Wikidata no tiene nombre recurre a uno neutro o en inglés.

### Reconocer lugares que ya están en su árbol <a id="recognizing-places-already-in-your-tree"></a>

Antes de crear nada, cada nivel de la jerarquía se comprueba con su árbol. Un lugar ya vinculado a esa entrada de Wikidata se marca
como **Existente**. Si no, un lugar con el mismo nombre se ofrece como **Posible coincidencia**, que puede aceptar o rechazar con
**Coincidencia incorrecta, crear uno nuevo**. Al aceptarla, el lugar se vincula a Wikidata, así que la próxima búsqueda lo encuentra
como Existente.

Entre los nombres comparados están los otros nombres que da Wikidata a un lugar, como «KY» para Kentucky y «USA» para Estados Unidos,
así que un árbol que usa abreviaturas sigue coincidiendo, en lugar de recibir un segundo Kentucky.

Cuando el lugar que busca ya está dentro de otros, primero se comprueban esos lugares contenedores, también con sus nombres
alternativos, y las mayúsculas y la puntuación no cuentan: «Washington DC» coincide con «Washington, D.C.». Solo después se busca en
el resto del árbol, y ahí el nombre tiene que coincidir exactamente.

### Los lugares reutilizados reciben primero el contenedor confirmado <a id="reused-places-get-the-confirmed-parent-first"></a>

Un nivel marcado como **Existente** se reutiliza tal como está, pero al aplicar la búsqueda se asegura de que esté dentro del nivel de
encima, y ese lugar contenedor se pone el *primero* de su lista. Los títulos siguen el primer lugar contenedor sin fecha, así que esto
corrige un condado existente que también estaba vinculado al estado equivocado («Benton County, MO» para un pueblo de Arkansas).

Los demás lugares contenedores que tenía se conservan después del confirmado, no se quitan, porque pueden ser deliberados, como un cambio
de límites con fecha. Quite el que no quiera de la lista **Lugares contenedores** de ese lugar.

### Sustituir el nombre de un lugar por el de Wikidata <a id="replacing-a-places-name-from-wikidata"></a>

Buscar un lugar que ya tiene nombre nunca cambia ese nombre por sí solo:
puede ser deliberadamente distinto del de Wikidata («La granja de la
abuela cerca de Indianápolis»). Cuando el nombre existente difiere del
lugar que eligió, la pantalla de confirmación ofrece una casilla
**Sustituir el nombre «…» por «…»** bajo el propio lugar (desmarcada por
defecto).

Marcarla da al lugar el nombre de Wikidata y un título nuevo en el formato
de lugar activo. El nombre antiguo no se pierde: se guarda como nombre
alternativo, así que sigue apareciendo en la búsqueda y en la lista de
nombres del lugar.

El nombre nuevo toma el idioma del antiguo (normalmente ninguno) en lugar del de Wikidata, para que los títulos muestren el nuevo. El
nombre de Wikidata se conserva además como nombre alternativo en su propio idioma. Los lugares reemplazados antes de que funcionara así
se pueden corregir con **Herramientas > Corregir los idiomas de los nombres de lugar…** (véase
[Modelo de datos y edición](Data-Model-and-Editing.es#fixing-place-name-languages)).

### Contornos de Wikidata <a id="outlines-from-wikidata"></a>

Cuando Wikidata tiene un contorno del lugar, la pantalla de confirmación tiene debajo una casilla **Agregar su contorno al mapa**, activada
de forma predeterminada. Un estado o un país agregado así muestra en el mapa su límite real en lugar de solo un marcador, como una capa
dibujada a mano. Si también se crean lugares contenedores y tienen contornos, otra casilla agrega los suyos.

Un lugar que ya tiene una capa de mapa indica cuál y empieza con la casilla desactivada, así que solo recibe una segunda si usted la
quiere. Si ya tiene este mismo contorno, no hay casilla.

El contorno del lugar se agrega cuando guarda el lugar, y hasta entonces lo indica una línea del editor, con **No agregarlo** por si cambia
de idea. Cancelar la edición no agrega nada a ese lugar. Los lugares contenedores nuevos son distintos: **Aplicar** los crea enseguida, con
sus contornos.

No tiene que volver a buscar un lugar solo por su contorno: use [Buscar un contorno](#finding-a-places-outline).

Cada contorno se rellena con un color: un tono por tipo de lugar (país,
estado, condado, ciudad, ...), para que cada condado se lea como de la
misma familia junto al contorno de un estado, matizado según el ID de
Wikidata del lugar para que los lugares vecinos del mismo tipo sigan
distinguiéndose. El contorno lleva el nombre del lugar, tanto en la
descripción del objeto de la capa como en el panel
Capas.
