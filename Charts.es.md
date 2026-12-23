<!-- translated-from-sha: fd02af7e76d9 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Charts) · [Deutsch](Charts.de) · [Français](Charts.fr) · [Nederlands](Charts.nl) · [简体中文](Charts.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Diagramas

Gramps Connect dibuja tres tipos de diagrama de árbol genealógico:
diagramas de ascendientes y descendientes, un diagrama circular en abanico
y un diagrama de Generaciones que muestra filas completas de hermanos. Un
cuarto, el diagrama de Parentesco, muestra qué relación tiene una persona
con su persona inicial. Para los lugares, el diagrama Lugares en el tiempo
muestra de qué formaba parte un lugar, y qué contenía, a lo largo de los
años.

![Jorge VI en los tres gráficos: el árbol arrastrado hasta sus antepasados, el abanico sombreado por edad al morir y ampliado una generación, y el gráfico de Generaciones mostrando a sus padres con su botón +](images/charts.gif)

### Abrir un diagrama <a id="opening-a-chart"></a>

**Ver → Gráficos, persona inicial** abre los diagramas en su persona
inicial (véase [La persona inicial](Search-and-Filters.es#the-home-person)).
Si no ha elegido una, primero le pide que elija a una persona. El botón
Gráficos de una persona o familia abre los diagramas en esa persona, o
en el padre de la familia (en la madre si no hay padre). El botón Gráficos de
un lugar abre el diagrama [Lugares en el tiempo](#places-in-time) en ese
lugar.

## Diagramas de ascendientes y descendientes <a id="ancestor-and-descendant-charts"></a>

La disposición clásica en árbol, subiendo por los ascendientes de una
persona o bajando por sus descendientes. Haga clic y arrastre en cualquier
parte del diagrama para desplazarlo. Puede exportarse como el diagrama en
abanico (vea [Exportar un diagrama](#exporting-a-chart)).

### Expandir y contraer ramas <a id="expanding-and-collapsing-branches"></a>

Un cuadro situado en el borde de lo que se muestra, con más ascendientes o
descendientes detrás, tiene un «+» relleno en su lado exterior. Haga clic en
él para mostrar la siguiente generación de esa rama.

Un cuadro que ya muestra a sus padres o hijos tiene en el mismo sitio un «−»
con contorno. Haga clic en él para plegar esa rama y volver a un «+». No se
pierde nada: al hacer clic otra vez en el «+», la rama vuelve enseguida, tan
desplegada como estaba.

Contraer solo pliega el cuadro en el que hizo clic. Si la misma persona
aparece dos veces en el árbol (por ejemplo, por un matrimonio entre primos),
la otra copia se queda como está.

### Hijos adoptados, hijastros y en acogida <a id="adopted-step-and-foster-children"></a>

Los hijos adoptados, los hijastros y los hijos en acogida se muestran en el
árbol como cualquier otro. La línea que los une a ese padre o madre es
discontinua en lugar de continua, así que los distingue a simple vista de los
hijos biológicos. Lo mismo vale para un ascendiente: si su vínculo con uno de
sus padres no es de nacimiento, la línea que sube hasta él es discontinua.

A veces el mismo hijo figura en dos de las familias de uno de sus padres. Por
ejemplo, el hijo de una mujer puede figurar con su padre biológico y otra vez
con el hombre con quien ella se casó después, que lo adoptó. Aun así se
muestra una sola vez bajo ella, en la familia donde ambos son sus padres
biológicos, con sus propios hijos y nietos debajo. Si se parte del padre
adoptivo, se muestra al mismo hijo bajo él, con una línea discontinua.

### Colorear los cuadros <a id="coloring-the-boxes"></a>

La barra de color del borde izquierdo de cada cuadro muestra de forma
predeterminada el género. El menú **Color** de la barra de estado puede
cambiarla a **Etiqueta**, **Atributo** o **Filtro**, que funcionan como en el
diagrama en abanico (véanse
[Colorear por etiqueta o atributo](#coloring-by-tag-or-attribute) y
[Colorear por un filtro](#coloring-by-a-filter)): la barra toma el color de
la etiqueta de la persona, el valor de su atributo o su coincidencia con el
filtro, y aparece una leyenda encima de los controles. El resto del cuadro no
cambia, así que las fotos y los nombres se leen igual de bien que antes.

Si ha elegido un atributo o un filtro en un diagrama, se conserva al cambiar
entre Árbol, Abanico y Generaciones. La elección de Color de cada diagrama se
recuerda además en este navegador, así que seguirá ahí la próxima vez que
abra Gráficos.

## Diagrama en abanico <a id="fan-chart"></a>

Un «abanico» circular con los ascendientes de una persona.

### Sombreado según la duración de la vida <a id="shading-by-lifespan"></a>

Una opción sombrea la porción de cada persona según cuánto vivió
realmente, de modo que las vidas largas y cortas se ven de un vistazo.

### Colorear por etiqueta o atributo <a id="coloring-by-tag-or-attribute"></a>

El menú **Color** de la barra de estado también puede colorear a cada persona
por algo registrado sobre ella. **Etiqueta** usa el color de la etiqueta de
cada persona, así que destacan las que haya etiquetado como «ToDo» o «Brick
wall». Si alguien tiene varias etiquetas, gana la más alta en el orden de
etiquetas (véase [Ordenar las etiquetas](Data-Model-and-Editing.es#ordering-tags)),
como en Gramps, y al pasar el ratón por una porción se enumeran todas. Una
etiqueta sin color propio (como ToDo de Gramps) se muestra en gris oscuro,
para que sus personas sigan destacando de las que no tienen etiqueta.

**Atributo** colorea a las personas por uno de sus atributos; un segundo menú
elige el tipo, entre los que realmente tienen las personas del abanico. Los
tipos que solo contienen un identificador, con un texto distinto para cada
persona (como un _UID o RIN importado), no se ofrecen, porque no hay nada que
comparar. Los números van de claro a oscuro, lo que conviene a un nivel de
investigación, como de 1 a 6 según lo investigado que esté cada ascendiente.
Los demás valores, como una ocupación, reciben cada uno su color: los ocho
más comunes, y el resto se muestra como «Otro».

Una leyenda encima de los controles muestra cada color y cuántas personas del
abanico lo tienen, más un «Sin etiqueta» o «Sin registrar» gris para todas las
demás. Los nombres de cada porción pasan de texto oscuro a claro para que se
lean sobre cualquier color que use una etiqueta.

### Colorear por un filtro <a id="coloring-by-a-filter"></a>

**Filtro**, en el menú **Color**, resalta a las personas que coinciden con un
filtro: se ponen azules y todas las demás grises, con una leyenda que cuenta
«Coincidencias» y «Otros». Un segundo menú enumera los filtros guardados de
personas del árbol y los incorporados, como «Lagunas de la investigación»
(véase [Búsqueda y filtros](Search-and-Filters.es)), así que cualquier filtro
que haya creado para la lista de personas, como «sin fecha de nacimiento» o
«nacidos en Ohio», se puede mostrar también en el diagrama. Un filtro que no
se puede usar ahora (por ejemplo, porque usa una regla que ya se eliminó)
aparece atenuado en el menú.

La última opción de ese menú, **GOQL…**, abre un cuadro para escribir una
consulta, como `birth.date.sortval < Date('1850')` para todos los nacidos
antes de 1850. <Tab> completa los nombres de campo como en el cuadro de
búsqueda de las listas. El diagrama se actualiza al pulsar Intro o salir del
cuadro. Si la consulta tiene un error, el cuadro indica cuál es y el diagrama
conserva su último coloreado correcto.

El diagrama solo pregunta al servidor por las personas que muestra, y vuelve
a preguntar cuando se muestran más generaciones.

### Más o menos generaciones <a id="more-or-fewer-generations"></a>

La barra de estado tiene botones «+» y «−» para aumentar o reducir cuántas
generaciones se muestran. Reducir nunca vuelve a descargar nada, así que
volver a ampliar es instantáneo.

### Nombres y fechas en cada porción <a id="names-and-dates-in-each-wedge"></a>

Cada porción muestra el nombre de la persona con sus fechas de nacimiento
y defunción debajo, tanto como quepa, cada línea curvada a lo largo de su
anillo.

- Un nombre demasiado largo para una línea se divide en dos: nombres de
  pila y luego apellido.
- Donde solo cabe una línea, se conserva el nombre de pila, ya que es lo
  que distingue unas generaciones de otras.
- En las porciones estrechas de las generaciones lejanas, el texto gira
  para ir desde el centro hacia fuera, y cabe mucho más de cada nombre.

Con **Voltear etiquetas** activado (lo predeterminado), el texto que de
otro modo quedaría al revés, en la mitad inferior del abanico o allí donde
lo haya girado, se gira para leerse del derecho.

### Girar el abanico <a id="rotating-the-fan"></a>

Ctrl+arrastrar (o Cmd+arrastrar) en cualquier parte del abanico, en
cualquiera de los dos modos de sombreado, lo hace girar sobre su propio
centro, para llevar una rama concreta arriba.

- Mantenga pulsado también Mayús para girarlo en pasos de 15°.
- Un arrastre que se suelta a pocos grados de la vertical queda
  exactamente derecho.
- Mientras el abanico está girado, un pequeño botón de brújula en su
  esquina superior derecha muestra hacia dónde apunta. Haga clic en él
  para devolver el abanico suavemente a su orientación original.

## Diagrama de Generaciones <a id="generations-chart"></a>

El diagrama de Generaciones muestra los padres de una persona y su fila
completa de hermanos, incluidos medios hermanos, hermanastros y hermanos
adoptivos, para los que el diagrama de ascendientes normal no tiene sitio.
Una línea horizontal marca el límite entre generaciones.

Además de las barras de desplazamiento, puede hacer clic y arrastrar en
cualquier parte del diagrama para desplazarlo, como en los otros
diagramas.

### Expandir y plegar <a id="expanding-and-folding"></a>

Un «+» sigue expandiendo hacia fuera. En cada generación hasta la que
expande aparece una fila completa de hermanos, no solo en la persona de la
que partió.

Un «−» gris atenuado aparece junto a cualquier «+» cuya rama ya se ha
mostrado, para volver a plegarla. Los datos siguen cargados, así que
expandirla de nuevo es instantáneo.

### Medios hermanos y hermanastros <a id="half-and-step-siblings"></a>

Los hermanos de padre y madre se agrupan con un «+» compartido, ya que
siempre se expanden hacia los mismos padres. Una rama de medios hermanos o
hermanastros tiene su propio grupo y etiqueta, cada uno con su propia línea
hasta su propio padre y su propia madre, en lugar de una línea ambigua en
el medio.

Un grupo se etiqueta como «medio» solo cuando comparte un progenitor
biológico. Un grupo que no comparte ningún progenitor biológico (por
ejemplo, los hijos propios de un cónyuge posterior de un matrimonio
anterior) se etiqueta como «hermanastro», aunque el registro familiar de
ese matrimonio posterior parezca en lo demás igual que uno de medios
hermanos.

### Cónyuges <a id="spouses"></a>

Seleccione una persona y elija **Mostrar cónyuges** en su tarjeta de
detalle para mostrar sus cónyuges junto a su propia tarjeta, dondequiera
que aparezca en el gráfico. Cada cónyuge se muestra como su propio grupo
completo de hermanos, con su propio «+» para seguir expandiendo.

Cuando se muestran los cónyuges de una persona, el mismo botón dice **Ocultar
cónyuges**. Elíjalo para quitar esas tarjetas y volver al diagrama que tenía
antes.

Una vez expandido el cónyuge, la línea de sus hijos se conecta con ambos
progenitores, en lugar de solo con la persona mostrada al principio.

Un cónyuge que ya tiene una tarjeta en el diagrama, por ejemplo una primera
esposa que ya figura como uno de los padres de arriba, no se muestra otra vez.
Solo se agregan los cónyuges que todavía no están en el diagrama.

### Hijos de varios matrimonios <a id="children-from-several-marriages"></a>

Una persona con hijos de más de un matrimonio tiene un recuadro de hijos
por matrimonio, cada uno con su propia línea de conexión hasta los dos
progenitores de ese matrimonio.

### Hijos que figuran en más de una familia <a id="children-listed-in-more-than-one-family"></a>

A veces el mismo hijo figura en dos de las familias de uno de sus padres. Un
caso común es el de un viudo que se vuelve a casar y agrega a sus hijos a la
nueva familia como hijastros de su segunda esposa. Aun así, cada hijo se
muestra una sola vez, bajo la familia donde nació (con ambos padres
biológicos), con sus propios hijos y nietos debajo.

El cuadro de la otra familia los nombra, en cambio, en una breve nota, por
ejemplo «También figura aquí (Hijastro): John Smith». Haga clic en la nota
para seleccionarlos.

### Quién es el otro padre o la otra madre <a id="who-the-other-parent-is"></a>

Cuando solo está en el diagrama la tarjeta de uno de los dos miembros de una
pareja, la línea baja desde esa persona hasta el cuadro de los hijos. El
cuadro indica entonces en su parte superior quién es el otro padre o la otra
madre, por ejemplo «con Jane Brown \*1850 †1910», para que distinga varios
matrimonios sin expandir los cónyuges de nadie.

En cuanto usa **Mostrar cónyuges** y el otro padre o madre recibe su propia
tarjeta, ese texto desaparece, porque ahora las dos líneas llegan al cuadro.

### La tarjeta de detalles <a id="the-details-card"></a>

Al hacer clic en una tarjeta se abren los detalles de esa persona abajo a la
izquierda. Cuando al moverse por el diagrama esa persona sale de él, por
ejemplo al poner a otra como raíz o al plegar su rama con «−», la tarjeta de
detalles también se cierra, así que nunca muestra a alguien que ya no está en
el diagrama.

### Insignias de relación <a id="relationship-badges"></a>

Toda tarjeta cuyo vínculo con su progenitor no sea una simple relación de
nacimiento, sea hermano o hijo, lleva una pequeña insignia que lo indica:
Adoptado, Hijastro, Acogido, Apadrinado o Desconocido. Son los mismos
términos de relación de Gramps que se usan en el resto de la aplicación.

### Disposición compacta <a id="compact-layout"></a>

Una casilla **Compacto**, junto a las instrucciones del diagrama, está
activada de forma predeterminada:

- quita la foto de cada tarjeta,
- pone las fechas de nacimiento y defunción junto al nombre en lugar de
  debajo,
- muestra un grupo de hermanos o hijos como una pila vertical en lugar de
  uno al lado de otro.

Así una fila ancha de hermanos sigue siendo manejable. Desmárquela para ver
las tarjetas grandes con fotos.

### Colorear las tarjetas <a id="coloring-the-cards"></a>

Las tarjetas de Generaciones no llevan color de forma predeterminada. El menú
**Color**, junto a **Compacto**, puede agregar una fina barra de color al
borde izquierdo de cada tarjeta, por **Etiqueta**, **Atributo** o **Filtro**,
las mismas opciones que en el diagrama en abanico (véanse
[Colorear por etiqueta o atributo](#coloring-by-tag-or-attribute) y
[Colorear por un filtro](#coloring-by-a-filter)), con una leyenda encima de
los controles. Al pasar el ratón por una tarjeta se indica por qué tiene ese
color. Vuelva a **Ninguno** para quitar el color.

## Diagrama de Parentesco <a id="relationship-chart"></a>

**Parentesco**, la cuarta opción junto a Árbol, Abanico y Generaciones,
muestra qué relación tienen dos personas: una frase que dice, por ejemplo,
que Mary Flora es prima política de Douglas Blank, y debajo las personas que
hay entre ambas, dibujadas como un árbol genealógico.

### Elegir a las dos personas <a id="picking-the-two-people"></a>

Dos cuadros en la parte superior contienen a las personas que se comparan. El
primero empieza con su [persona inicial](Search-and-Filters.es#the-home-person)
y el segundo con la persona en la que está el diagrama. Haga clic en
cualquiera de ellos para buscar a otra.

La frase describe a la segunda persona con respecto a la primera. El botón de
intercambio entre los cuadros le da la vuelta, para que pueda leer el
parentesco desde cualquiera de los dos lados.

Elegir a alguien aquí solo cambia este diagrama; los de Árbol, Abanico y
Generaciones siguen en su persona. El primer cuadro conserva su elección
mientras lleva el diagrama a otra persona, así que puede comparar a una con
varias. El segundo vuelve a la nueva persona del diagrama.

### Comparar desde alguien del diagrama <a id="comparing-from-someone-in-the-chart"></a>

Haga clic en una persona del diagrama para ver **Usar como primera persona** o
**Usar como segunda persona**. Eso la pone en ese cuadro y vuelve a dibujar el
diagrama, de modo que puede seguir una conexión persona a persona sin buscar a
cada una.

### Nombres para parientes políticos lejanos <a id="names-for-distant-in-laws"></a>

Cuando Gramps no tiene una sola palabra para alguien, por ejemplo una persona
emparentada por medio de dos matrimonios, la frase y las tarjetas la nombran a
partir de la última persona a la que Gramps pudo nombrar, como un primo del
tío político. Cada matrimonio posterior agrega un paso, así que el nombre
sigue siendo corto por muchas generaciones que recorra la línea.

### Más de una conexión <a id="more-than-one-connection"></a>

Cuando las dos personas están conectadas de más de una forma (hasta cinco),
unos botones de página encima del diagrama las recorren, cada una con lo que
hace de la persona del diagrama. La búsqueda se ejecuta en gramps-web-api y
sigue a padres, hijos, hermanos y matrimonios hasta 15 enlaces.

## Lugares en el tiempo <a id="places-in-time"></a>

Las fronteras se mueven, los lugares cambian de nombre y un pueblo puede
pertenecer a un condado durante un siglo y a otro después. El diagrama Lugares
en el tiempo muestra todo eso para un lugar. Abra un lugar y elija
**Gráficos**.

El lugar del que partió está en el centro. Encima están los lugares dentro de
los que estaba, hasta arriba del todo, y debajo los que hay dentro de él. Cada
línea lleva las fechas de ese enlace, como «antes de 1945» o «desde 1945». Una
tarjeta muestra el nombre del lugar, sus otros nombres entre paréntesis, un
pequeño mapa si el lugar tiene coordenadas, su tipo y su ID de Gramps.

### Ver un año, o unos pocos <a id="seeing-one-year-or-a-few"></a>

El control deslizante de encima del diagrama elige un intervalo de tiempo.
Arrástrelo, o active **Seleccionar intervalo**, y el diagrama muestra el lugar
tal como era en esos años: el nombre que tenía y los lugares dentro de los que
estaba. Separe los dos extremos para abarcar varios años. Desactive
**Seleccionar intervalo** para volver a ver todos los enlaces, de cualquier
fecha. Las marcas del control son los años en que cambia algo en el diagrama,
y ◀ y ▶ saltan al anterior o al siguiente. Las fechas siguen las mismas reglas
que el intervalo de la jerarquía de lugares (véase
[Los lugares tal como eran en un año](Data-Model-and-Editing.es#places-as-they-were-in-a-year)).

### Mostrar más o menos <a id="showing-more-or-less"></a>

Los círculos **+** y **−** de los bordes superior e inferior de una tarjeta
muestran u ocultan los lugares de encima y de debajo; el diagrama se mueve, y
se aleja un poco si hace falta, para que los lugares que aparecen queden en la
pantalla. Un lugar con muchísimos lugares dentro muestra las primeras docenas;
haga clic en la tarjeta de «más lugares» para ver el resto.

Cuando un lugar contiene muchos otros, se disponen en filas debajo de él, como
los estantes de una librería, todos colgados de una misma línea, para que el
diagrama no se salga mucho por los lados de la pantalla. Un lugar de esas filas
que usted abra más, o que esté también dentro de otro lugar del diagrama, sale
de las filas y se coloca al lado.

Haga clic en una tarjeta para ver su tarjeta de detalles, en la misma esquina
que en los demás diagramas. Enumera todos los nombres del lugar, los lugares
dentro de los que estaba y los que contenía, cada uno con sus fechas; un enlace
de ahí lo lleva a ese lugar del diagrama. Haga doble clic en una tarjeta, o
elija **Poner este lugar como raíz**, para colocarlo en el centro. **Abrir en
Lugares** va a él en Lugares.

Arrastre para moverse, y use la rueda o dos dedos para acercar y alejar. Muy
de lejos, las tarjetas se reducen a sus nombres. **Exportar imagen** guarda el
diagrama, como en los demás (véase
[Exportar un diagrama](#exporting-a-chart)).

## Exportar un diagrama <a id="exporting-a-chart"></a>

Todos los diagramas de la vista Gráficos (Árbol, Abanico, Generaciones y
Parentesco) tienen un icono de exportación (⭳) que guarda el diagrama como
PNG, JPEG, SVG o PDF, como la exportación de diagramas de Gramps de
escritorio. El diálogo recuerda sus últimas opciones.

### Diagramas de Generaciones y Parentesco <a id="generations-and-relationship-charts"></a>

Estos dos diagramas suelen ser más grandes que la pantalla, así que exportarlos
es la forma más fácil de ver uno entero o de imprimirlo. Como en los demás, el
icono está en el extremo derecho de la fila que hay bajo el diagrama.

La imagen se ve como el diagrama en pantalla: las mismas tarjetas, nombres,
fechas, fotos y líneas, sin los botones «+» y «−». Cuando dos personas están
conectadas de más de una forma, se exporta la conexión que hay en pantalla.

### Qué se exporta <a id="what-gets-exported"></a>

De forma predeterminada se exporta el diagrama completo, por mucho que lo
haya ampliado o desplazado en pantalla. Puede elegir solo la vista actual.
Las exportaciones usan colores claros, aptos para imprimir, incluso en
modo oscuro.

Cuando un diagrama está coloreado por etiqueta o atributo, su leyenda va con
él: una fila de colores y rótulos bajo el diagrama, para que una copia impresa
siga diciendo qué significan los colores.

### Tamaño y papel <a id="size-and-paper"></a>

- PNG y JPEG se guardan con el tamaño en píxeles que elija.
- SVG y PDF se mantienen nítidos a cualquier tamaño.
- PDF le permite elegir el tamaño de papel (A0–A5, B3–B5, Letter, Legal,
  Tabloid, ANSI C/D), la orientación y el margen.

### Nombres en otras escrituras <a id="names-in-other-scripts"></a>

Los nombres en escritura latina, griega o cirílica siguen siendo texto
real y seleccionable en el PDF. Un diagrama con nombres en otras
escrituras (chino, árabe, hebreo, …) se guarda en su lugar como una imagen
de alta resolución dentro del PDF.
