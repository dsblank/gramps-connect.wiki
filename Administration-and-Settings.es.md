<!-- translated-from-sha: df59a48ee375 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Administration-and-Settings) · [Deutsch](Administration-and-Settings.de) · [Français](Administration-and-Settings.fr) · [Nederlands](Administration-and-Settings.nl) · [简体中文](Administration-and-Settings.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Administración y ajustes

Esta página trata de sus preferencias, de los ajustes que gestiona el
propietario de un árbol, de las copias de seguridad, de las claves que
permiten a otros programas abrir su árbol y del menú Ayuda.

## Administración (propietarios del árbol) <a id="administration-tree-owners"></a>

El propietario de un árbol tiene un diálogo **Administración** en el menú
de usuario.

### Mi árbol <a id="my-tree"></a>

La pestaña **Mi árbol** muestra el nombre del árbol y su uso frente a las
cuotas de personas y objetos configuradas.

### Usuarios <a id="users"></a>

La pestaña **Usuarios** gestiona las cuentas de ese árbol.

### Vincular un usuario a una persona <a id="linking-a-user-to-a-person"></a>

**Editar**, en un usuario de la pestaña **Usuarios**, tiene **Persona del
árbol**: elija la persona que ese usuario es en el árbol. Esa persona pasa a
ser su [persona inicial](Search-and-Filters.es#the-person-linked-to-your-account)
en todos los equipos y navegadores donde inicie sesión, así que un familiar
que es nuevo en el árbol empieza por sí mismo sin tener que buscar su propia
entrada. Aun así puede elegir otra persona inicial en su propio navegador.

**Quitar** elimina el vínculo. Solo los propietarios pueden establecerlo o
cambiarlo; los usuarios no pueden vincularse a sí mismos. Si la persona
vinculada se fusiona con otra en Gramps Connect, el vínculo pasa a la persona
que queda; si se elimina (o se fusiona en Gramps de escritorio), el vínculo
desaparece.

Los administradores del sitio pueden vincular a los usuarios del árbol en el
que tienen la sesión iniciada. Vincular necesita un servidor Gramps Web API
3.27 o posterior; con uno más antiguo, el campo no se muestra.

### Ajustes de todo el servidor <a id="server-wide-settings"></a>

Los ajustes de todo el servidor (correo/SMTP, `BASE_URL`, `FRONTEND_URL`)
no se editan en la aplicación. Se definen en las variables de entorno o en
el archivo de configuración del servidor (vea [Instalación](Installing.es) y
[Despliegue](Deploying.es)).

gramps-web-api está retirando los ajustes guardados en su base de datos. Si
todavía queda alguno, Ayuda → Información del sistema los muestra con una
advertencia.

## Preferencias <a id="preferences"></a>

**Preferencias** es la primera opción del menú de usuario, para todos. Tiene
dos pestañas. **General** contiene sus propias elecciones, solo para usted en
este navegador. La segunda lleva el nombre del árbol que tiene abierto y
contiene los ajustes compartidos de ese árbol (véase
[Preferencias del árbol](#tree-preferences)).

Las dos pestañas se ven y funcionan igual. Sus partes se enumeran a la
izquierda, y se ve una cada vez. En **General** son **Apariencia**,
**Idioma**, **Notificaciones** y **Barra lateral**. La última de cada pestaña,
bajo una línea, sirve para traer o llevar todos los ajustes de una vez:
**Importar y exportar** en General, **Importar** en la del árbol. La ventana
conserva su tamaño en todas las pestañas, y una parte larga se desplaza.

### Modo claro u oscuro e idioma <a id="lightdark-mode-and-language"></a>

En la pestaña **General**, **Apariencia** elige el modo **Claro**, **Oscuro**
o **Automático**, e **Idioma** el idioma en que se muestra Gramps Connect.
**Automático**, la elección de partida, sigue el ajuste claro u oscuro de su
propio equipo. Ambos se aplican enseguida, sin Guardar.

Son solo para usted, en este navegador: otra persona que use el mismo árbol
conserva los suyos.

### Ayudar con una traducción <a id="helping-with-a-translation"></a>

Si una palabra de su idioma suena mal, o sigue en inglés, puede corregirla
desde la propia aplicación. En la pestaña **General**, en **Idioma**, active
**Ayudar a traducir** (hace falta un idioma distinto del inglés). Aparece
entonces un interruptor **Traducir** en la barra de estado, en la parte
inferior de la ventana, en todas las pantallas. Mientras hay un diálogo
abierto, el mismo interruptor flota encima, así que también puede traducir los
textos del diálogo.

Mientras **Traducir** está activado, al hacer clic en cualquier texto se abre
un panel en lugar de ocurrir lo que ese texto hace normalmente; el puntero se
convierte en una cruz como recordatorio. Desactívelo para usar la aplicación
como siempre, y vuelva a activarlo para el siguiente texto. Hacer clic en un
botón que abre un menú o una lista podría significar «traducir este botón» o
«abrirlo», así que su panel tiene un botón **Abrir su menú**: púlselo, el menú
se abre como siempre y entonces puede hacer clic en los textos que contiene. El
panel muestra el original en inglés, de dónde viene la traducción actual (de la
propia aplicación, de Gramps, de Gramps Web o de ninguna parte todavía) y un
cuadro para su redacción. **Guardar** la usa enseguida, para que la vea en su
sitio; **Restablecer** vuelve a la anterior. Las palabras que vienen del propio
Gramps se corrigen mejor en las traducciones de Gramps, lo que ayuda a todos;
el panel enlaza con ellas, y aun así puede sugerir otra redacción para esta
aplicación.

Algunos textos tienen un hueco que rellena la aplicación, como un nombre o un
número. El panel los muestra con el hueco entre llaves, como en «Escrita con la
plantilla del árbol ({name}).» Conserve `{name}` en su redacción, en el lugar
de la frase que le corresponda, y servirá para cualquier nombre. **Guardar**
espera hasta que esté.

Sus sugerencias se quedan en este navegador, y no se agrega nada a su árbol. En
los ajustes, en **Idioma**, una tabla enumera cada una con el texto en inglés,
la traducción anterior, su redacción, la pantalla en la que estaba al guardarla
y un **Restablecer** para cada una. El nombre de la pantalla va también en el
texto copiado, como pista para quien lo lea cuando una palabra inglesa necesita
redacciones distintas en sitios distintos. **Copiar mis sugerencias**, en
**Idioma** en los ajustes, las pone en el portapapeles como texto para pegarlo
en una incidencia de GitHub o en un mensaje del foro de Gramps, donde se revisa
cada una antes de incorporarla. Desactivar **Ayudar a traducir** oculta el
interruptor **Traducir** y conserva sus sugerencias.

Sus sugerencias se muestran en lugar del texto de la aplicación hasta que las
restablezca. **Restablecer todas mis sugerencias**, junto al botón de copiar,
borra de una vez todas las del idioma actual, por ejemplo después de que una
versión nueva traiga una traducción completa. Si cambia de idea, **Deshacer**,
junto al mensaje, las devuelve; está ahí hasta que cierre los ajustes.

Cuando una palabra inglesa significa cosas distintas en sitios distintos, el
panel enumera cada significado por separado, con un breve rótulo bajo el inglés
que dice cuál es, para que cada uno pueda tener su redacción. **Copiar mis
sugerencias** incluye el idioma, el rótulo y la pantalla en la que estaba en
cada caso.

El nombre y la descripción de un gramplete se pueden traducir igual: haga clic
en ellos mientras **Traducir** está activado. No forman parte del texto propio
de la aplicación (pertenecen a la entrada de la Tienda de Grampletes), así que
su redacción se muestra en la Tienda y en el gramplete y, cuando se revisan sus
sugerencias, pasa a esa entrada, donde la reciben todos los usuarios. Una
traducción que la entrada ya tiene prevalece sobre una sugerencia, y un
gramplete que usted haya renombrado conserva su nombre.

Una versión nueva de Gramps Connect cuida de su lista. Una sugerencia que la
traducción oficial ya dice exactamente se quita, porque se ha incorporado. Si el
texto oficial cambió desde que usted la guardó, se queda, con una nota en la
tabla que da la nueva redacción, para que decida si conserva la suya o pulsa
**Restablecer**. Lo mismo vale para un texto que ha perdido su traducción, lo
que suele significar que cambió el inglés.

### Lo completo que está cada idioma <a id="how-complete-each-language-is"></a>

Gramps Connect se puede mostrar en todos los idiomas que tiene Gramps, pero lo
que está traducido varía mucho. El gráfico siguiente muestra, para cada idioma,
cuánto hay hecho de cada parte:

- **App's own text** (texto propio de la aplicación): todo lo que dice el propio
  Gramps Connect, desde los botones hasta los textos de ayuda.
- **Gramps words** (palabras de Gramps): las compartidas con Gramps, como
  Miembro, Nacimiento y Cancelar. Vienen de la traducción del propio Gramps, y
  por eso la mayoría de los idiomas ya las tienen. Para llenar los huecos, ayude
  a traducir Gramps en
  [Weblate](https://hosted.weblate.org/projects/gramps-project/): así mejoran
  tanto en Gramps como aquí.
- **Dates** (fechas): si se pueden escribir y mostrar fechas en ese idioma, como
  hace Gramps.
- **Story editor** (editor de relatos): las palabras del editor de relatos.
- **Gramplet Store** (Tienda de Grampletes): el nombre y la descripción de cada
  gramplete en la Tienda, y su página de ayuda.
- **Wiki**: cuánto de esta documentación se puede leer en ese idioma tal como
  está hoy. Un párrafo traducido cuenta si el inglés no ha cambiado desde que se
  tradujo; uno nuevo o reescrito todavía no cuenta, ni tampoco una página sin
  traducción. Las páginas largas cuentan más que las cortas.

Lo que aún no está traducido se muestra en inglés. Un idioma con poco del texto
propio de la aplicación hecho es un buen sitio para empezar con **Ayudar a
traducir**.

![Un gráfico con una fila por idioma y una columna por parte: el alemán está completo casi en todo; el francés y el español lo tienen todo menos unos dos tercios del wiki; el neerlandés tiene el editor de relatos y alrededor de un tercio del wiki; casi todos los idiomas tienen la mayoría de las palabras de Gramps y las fechas; el texto propio de la aplicación está completo en alemán, francés, español, polaco, italiano, neerlandés y portugués de Brasil, y por debajo del 5 % en todos los demás](images/translation-status.svg)

### Colores y texto <a id="colors-and-text"></a>

Gramps Connect usa un solo conjunto de colores, el mismo en la aplicación, sus
relatos, el blog y el sistema de diseño del proyecto, elegido para que el texto
se lea bien tanto en modo Claro como en Oscuro.

- En modo Oscuro, los botones y la fila resaltada usan un azul más vivo, para
  que destaquen sobre el fondo oscuro.
- El texto secundario, como fechas, pies y pistas, es lo bastante oscuro (lo
  bastante claro en modo Oscuro) para leerse con comodidad, también en los
  relatos.
- Los botones rojos, como Eliminar, usan un rojo más intenso, para que su texto
  blanco se lea bien. Los botones e insignias de color eligen texto negro o
  blanco según su color.
- Todos los azules de la aplicación son el mismo azul, y los títulos usan el
  mismo tipo de letra que todo lo demás.

### Notificaciones de escritorio <a id="desktop-notifications"></a>

En la parte **Notificaciones** de la pestaña **General**, **Notificaciones de
escritorio** muestra los avisos como notificaciones de su equipo, además de
dentro de la página. Entre ellos están un mensaje nuevo, una invitación a una
conversación o un informe, una exportación o una descarga que han terminado.

Al activarlo, primero se pide permiso a su navegador. Solo funciona mientras
Gramps Connect está abierto en una pestaña. El interruptor estaba antes en el
menú de usuario.

Cuando las notificaciones no pueden funcionar, el interruptor dice por qué: el
navegador las ha bloqueado para este sitio (permítalas en los ajustes del sitio
en el navegador y vuelva a activar el interruptor), o la página no está en una
conexión segura `https://`, donde los navegadores no las ofrecen.

### Novedades de Gramps Connect <a id="gramps-connect-news"></a>

**Buscar novedades de Gramps Connect**, en **General → Notificaciones**, está
activado de forma predeterminada. Una vez al día, Gramps Connect mira los sitios
del propio proyecto y le hace saber qué hay de nuevo:

- Los artículos nuevos del blog de Gramps Connect, como un punto en el menú
  **Ayuda** (véase
  [El blog y las visitas guiadas de Gramps Connect](#the-gramps-connect-blog-and-tours)).
- Para propietarios y administradores, que pueden instalar grampletes: los
  grampletes nuevos de la Tienda y las actualizaciones de los instalados (véase
  [Enterarse de los grampletes nuevos](Gramplets.es#hearing-about-new-gramplets)).

Desactivarlo detiene las dos comprobaciones y oculta sus puntos y recuentos. Si
había desactivado la antigua comprobación de novedades de la Tienda de
Grampletes, este interruptor también empieza desactivado.

### Ordenar la barra lateral <a id="arranging-the-sidebar"></a>

La lista de **General → Barra lateral** establece el orden de los iconos del
lado izquierdo de la ventana. Arrastre un icono por su tirador para moverlo, por
ejemplo para poner arriba Relatos, Artículos y Expedientes si son los que más
abre.

Desmarque un icono que no use para ocultarlo de la barra lateral. Una parte
oculta de la aplicación sigue funcionando: los enlaces, los menús y la página
Inicio lo llevan a ella igualmente. Todas las vistas de la barra lateral están
además en el menú **Ver**, así que una que haya ocultado sigue a un clic: las
listas habituales de Gramps (Miembros, Familias, Eventos y las demás) están en
**Ver → Listas**, y debajo siguen Salida, Relatos, Artículos y las demás listas
de la aplicación.
**Restablecer la barra lateral** devuelve todos los iconos, en el orden
habitual.

La elección es suya, en este navegador, y es la misma para todos los árboles que
abra. Inicio se queda siempre en lo alto de la barra lateral, y ya no desaparece
al desplazarse cuando la ventana es demasiado baja para todos los iconos.

### Exportar, importar y restablecer sus ajustes <a id="exporting-importing-and-resetting-your-settings"></a>

**General → Importar y exportar** tiene tres botones. **Exportar los ajustes**
guarda sus ajustes de este navegador en un archivo `.json`. **Importar
ajustes…** vuelve a leer un archivo así, por ejemplo para preparar un segundo
equipo de la misma manera. **Restablecer los ajustes…** lo deja todo como estaba
cuando abrió Gramps Connect por primera vez.

El archivo abarca el modo claro u oscuro, el idioma, las notificaciones, los
anchos de columna y los tamaños de los paneles, dónde estaban el mapa y las
ventanas flotantes, sus sitios de Búsqueda externa, las opciones de exportación
de diagramas, el orden de la barra lateral, qué vistas muestran cada gramplete,
su persona inicial, su familia inicial y cualquier borrador de artículo del blog
sin enviar. No incluye su inicio de sesión, su historial de Visitados ni las
preferencias propias del árbol en las otras pestañas, que se guardan en el
servidor.

Importar se suma a lo que ya tiene: un ajuste que no está en el archivo se queda
como está. Tanto Importar como Restablecer preguntan antes de cambiar nada y
luego recargan la página para que todos los ajustes surtan efecto; la sesión
sigue iniciada.

## Preferencias del árbol <a id="tree-preferences"></a>

La pestaña de Preferencias que lleva el nombre de su árbol establece cómo se
escriben las fechas, los nombres, los lugares y las citas de este árbol, para
todos los que lo usan en Gramps Connect, y los ID que reciben los registros
nuevos. Todos pueden ver estos ajustes, pero solo el propietario del árbol (o un
administrador del sitio) puede cambiarlos; para los demás son de solo lectura, y
cada pestaña lo indica.

### Una pestaña por parte <a id="one-tab-per-part"></a>

A la izquierda de la pestaña del árbol hay una pestaña para cada parte:
**Fechas**, **Nombres**, **Lugares**, **Citas**, **Personas vivas** y
**Registros nuevos**, y luego **Importar** para quienes pueden cambiar los
ajustes. Que la pestaña lleve el nombre del árbol deja claro qué árbol está
cambiando, y separa estos ajustes de los suyos de **General**, que no tiene
botón Guardar porque sus elecciones se aplican enseguida.

Los cambios se conservan al pasar de una pestaña a otra, incluso a **General** y
de vuelta. Una pestaña con cambios sin guardar muestra un punto («Citas •»), y
también la del árbol. La barra Guardar de la parte inferior de cada pestaña los
enumera («Cambios sin guardar: Fechas, Citas»), y un solo **Guardar** los guarda
todos juntos. La ventana conserva su tamaño en todas las pestañas: una larga se
desplaza, y la barra Guardar sigue a la vista debajo.

Cerrar Preferencias con cambios sin guardar pregunta primero y nombra las
pestañas donde están, para que pueda volver y guardarlos. Antes estas pestañas
estaban en una fila junto a **General**, donde también se mostraba Guardar.

### Fechas <a id="dates"></a>

Elija un formato de fecha. Las fechas lo siguen en toda la aplicación:
tablas, detalles, el Cronograma, relatos, resultados de búsqueda y los
diagramas de árbol, abanico y familia. Los campos de fecha de los diálogos
de edición muestran y aceptan el mismo formato.

#### Fechas «hacia» <a id="about-dates"></a>

**Alcance de las fechas «hacia»** es cuántos años a cada lado abarca una fecha
escrita «hacia 1850» (o «estimado 1850»): 50 de forma predeterminada, como la
preferencia equivalente de Gramps de escritorio, es decir, de 1800 a 1900. El
control **Años** de la jerarquía de lugares lo usa para decidir qué nombres de
lugar y qué lugares contenedores estaban vigentes (véase
[Los lugares tal como eran en un año](Data-Model-and-Editing.es#places-as-they-were-in-a-year)).
Las importaciones desde Gramps de escritorio lo traen.

#### Fechas en su propio idioma <a id="dates-in-your-own-language"></a>

Las fechas se escriben en el idioma de su interfaz, como las escribe Gramps
de escritorio en ese idioma: con sus nombres de meses, sus palabras para
«hacia», «entre … y» y similares, y sus propias disposiciones (alemán
«12. März 1854», francés «12 mars 1854», inglés británico 12/3/1854). Los
campos de fecha también aceptan fechas escritas en ese idioma.

La lista de formatos de fecha es la propia lista de Gramps para su idioma,
con un ejemplo de cada uno, como en las Preferencias de Gramps de
escritorio. La mayoría de los formatos existen en todos los idiomas («Día
Mes Año» y similares), y elegir uno lo fija para todos, cada uno en su
propio idioma.

Un formato que solo tiene su idioma (alemán «Numerisch mit führenden
Nullen», francés «JJ/MM/AAAA») se aplica solo a quienes usan ese idioma.
Los demás conservan el formato compartido, que el ajuste muestra debajo.

#### Todos los idiomas en los que Gramps escribe fechas <a id="every-language-gramps-writes-dates-in"></a>

Esto abarca los 43 idiomas en los que Gramps escribe fechas, incluidos
aquellos cuyos nombres de meses cambian de forma según las palabras que los
rodean. El ruso escribe «март 1789» pero «до 4 марта 1789», y el checo, el
finés, el croata, el eslovaco, el esloveno y el ucraniano funcionan igual.

Cuando Gramps de escritorio escribe una fecha que luego no puede leer, o
falla con ella, Gramps Connect la escribe correctamente. Solo se descarga
su propio idioma, la primera vez que se necesita.

#### Calendarios lunares <a id="lunar-calendars"></a>

Las fechas de los calendarios lunares chino, coreano y vietnamita (nuevos
en Gramps 6.2) también se muestran y se leen, escritas de la forma
tradicional en chino, coreano y vietnamita («2024年正月1日», «2024년 정월
1일», «Năm 2024 Tháng Giêng Ngày 1», con 闰/윤 para un mes intercalar).

Cuando el servidor ejecuta Gramps 6.2 o posterior, el editor completo de
fechas ofrece esos calendarios, con un interruptor «Mes intercalar» junto
al mes. Un servidor más antiguo no puede formatearlos ni ordenarlos, así
que allí solo se ofrecen para una fecha que ya usa uno de ellos.

### Nombres <a id="names"></a>

Elija un formato de nombre: los estándar de Gramps más cualquier formato
personalizado guardado en el árbol. El predeterminado es «Apellido, Nombre
Sufijo», como en Gramps de escritorio.

Los nombres siguen el formato en todos los sitios donde se listan: la
columna Nombre de la lista de personas, el padre y la madre de una familia,
los detalles, los selectores, Inicio, los resultados de búsqueda y el
sujeto del Mapa/Cronograma. Siguen exactamente las reglas de Gramps de
escritorio, incluida la omisión de una coma o de paréntesis junto a una
parte que falta.

Algunas cosas conservan su propia disposición:

- Los diagramas de Árbol, Abanico y Familia y el texto de los relatos conservan
  su disposición con el nombre de pila primero.
- Los padres de una familia, los cónyuges y los participantes de un evento en
  los resultados de búsqueda y en la tarjeta Registro de cambios de Inicio (y en
  Ver > Registro de cambios) usan el formato de nombre del propio servidor,
  porque no se le puede pedir otro a su búsqueda. Marcadores y Visitados siguen
  el suyo. Las personas mismas siguen su formato igualmente.

### Ordenar a las personas por el formato de nombre <a id="sorting-people-by-the-name-format"></a>

La lista de personas también se ordena por el formato de nombre, como en Gramps
de escritorio. Con «Apellidos, Nombre Sufijo» se ordena por apellido y luego por
nombre de pila. Con «Nombre de pila» o «Nombre Apellidos Sufijo» se ordena por
nombre de pila y luego por apellido. Hacer clic en el encabezado de la columna
Nombre invierte ese mismo orden. Los selectores de personas de los diálogos de
edición las enumeran en el mismo orden.

El orden sigue las partes del nombre tal como las escribe el formato. Deciden el
apellido y el nombre de pila. Las demás partes (sufijo, título, apodo) solo
cuentan cuando un formato personalizado empieza por una de ellas; por ejemplo,
un formato que empieza por el apodo ordena por apodo. Ordenar por esas otras
partes es más lento en un árbol grande.

Cambiar el formato en Preferencias reordena la lista enseguida, salvo que haya
hecho clic en otra columna para ordenar por ella.

### El formato de visualización propio de un nombre <a id="a-names-own-display-format"></a>

Un nombre concreto puede pasar por alto el formato de nombre del árbol. En el
editor de nombres de una persona, abra **Visualización y grupo de apellidos** y
elija **Mostrar como**. Por ejemplo, elija «Nombre Apellidos Sufijo» para una
persona cuyo nombre se lee raro con el apellido primero. «Predeterminado»
significa el formato del árbol, y la lista ofrece también los formatos
personalizados del árbol. La sección se abre sola cuando el nombre ya tiene su
propio formato o un grupo de apellidos.

Como en Gramps de escritorio, ese nombre se muestra entonces en su propio formato
dondequiera que se aplicaría el del árbol: listas, selectores, detalles, Inicio
y el sujeto del Mapa y del Cronograma. Un formato que ya no existe, o uno
personalizado que se desactivó en Gramps de escritorio, vuelve al del árbol.

Los nombres que da formato el servidor no tienen en cuenta el formato propio de
un nombre: los padres y cónyuges de una persona en los paneles de detalles, más
los resultados de búsqueda y las entradas del Registro de cambios mencionados
arriba.

El editor de nombres no tiene **Clasificar como**: aquí todos ordenan por el
formato de nombre del árbol. Uno establecido en Gramps de escritorio se conserva
sin cambios al guardar.

### Grupos de apellidos <a id="surname-groups"></a>

Las variantes ortográficas de un apellido se pueden agrupar, como en Gramps de
escritorio: por ejemplo, Smyth y Smythe agrupados como Smith. Buscar «Smith» en
la lista de personas encuentra entonces también a los Smyth y Smythe. Buscar
«Smyth» sigue encontrando solo a los Smyth.

Para agrupar un nombre, abra su editor, despliegue **Visualización y grupo de
apellidos** y escriba el grupo en **Agrupar como**. Los editores (y papeles
superiores) tienen además la opción de agrupar a todos los que se apellidan
Smyth como Smith, que agrupa de una vez a todos los Smyth del árbol. Un apellido
que ya está agrupado lo indica bajo el campo, con un botón para dejar de
agruparlo.

Agrupar a todos, o dejar de hacerlo, ocurre cuando guarda la persona. Hasta
entonces, el editor de nombres muestra lo que cambiará, con un botón
**Deshacer**, y cancelar la edición lo descarta. (Gramps de escritorio lo aplica
en cuanto se cierra el editor de nombres.) Una vez guardado, no figura en el
historial de cambios, así que no se puede deshacer allí.

Los detalles de una persona muestran **Agrupado como** cuando su nombre tiene un
grupo distinto de su propio apellido.

Los grupos que otra persona crea mientras tiene la aplicación abierta le llegan
cuando vuelve a la pestaña o abre un editor de nombres. Los grupos establecidos
en un solo nombre se mantienen al día por sí mismos.

Los selectores de personas de los diálogos de edición (al elegir un cónyuge, por
ejemplo) siguen los grupos igual que la lista de personas. Una búsqueda escrita
antes de que la aplicación termine de consultar los grupos se actualiza sola
cuando llegan.

### Las partes del nombre en los detalles de una persona <a id="name-parts-in-a-persons-details"></a>

Los detalles de una persona enumeran las partes de su nombre que el formato de
nombre omite: **Título**, **Sufijo**, **Nombre corto**, **Apodo** y **Apodo de
familia**. Con el formato predeterminado («Apellidos, Nombre Sufijo»), un apodo o
un nombre corto aparece aquí en lugar de perderse.

Una parte que el formato ya muestra no se repite. Por ejemplo, un sufijo solo
aparece aquí cuando el nombre se muestra en un formato que no lo lleva, como
«Nombre de pila».

El tipo del nombre también aparece cuando no es un nombre de nacimiento (por
ejemplo, un nombre de casada), y también la fecha del nombre cuando la tiene.

### Lugares <a id="places"></a>

Aquí están también los formatos de lugar de Gramps:

- títulos de lugar automáticos activados o desactivados,
- qué formato usar,
- una lista de formatos a la que puede agregar. Cada uno elige qué niveles
  de la jerarquía de lugares mostrar, un idioma, cómo se une un número de
  casa a su calle y si se invierte el orden, con un ejemplo de cada uno
  sobre un lugar de su árbol.

Los títulos de lugar siguen el formato en la tabla de Eventos, los
detalles, el Mapa, el Cronograma, los relatos y los resultados de
búsqueda. La tabla de Lugares es la excepción: muestra el título guardado
de cada lugar, que es el texto en el que busca su cuadro de búsqueda
(véase
[Títulos de lugar en los que se puede buscar](Data-Model-and-Editing.es#place-titles-you-can-search)).
El lugar de un evento se nombra como se llamaba en la fecha del evento,
usando los nombres de lugar con fecha y los lugares contenedores de
Gramps.

La tabla de Lugares ordena por el nombre propio de cada lugar y luego por
su título guardado, de modo que coincide con los títulos automáticos que
empiezan por el nombre del lugar, como hace el formato estándar
«Completo».

La primera vez que se muestran lugares con títulos automáticos, Gramps
Connect descarga la lista de lugares una vez más para obtener la
información adicional que necesita.

### Informes y exportaciones <a id="reports-and-exports"></a>

Los informes nuevos empiezan con los mismos formatos de fecha y nombre.
Las exportaciones, y el formato de lugar de un informe, conservan los
ajustes de Gramps del propio servidor.

### ID de Gramps para registros nuevos <a id="gramps-ids-for-new-records"></a>

En **Registros nuevos**, defina el formato de ID de Gramps para cada tipo
de registro, como el `I%04d` del propio Gramps (I0001, I0002, ...). **Usar
los ID predeterminados de Gramps** rellena los nueve.

Gramps Connect da a un registro nuevo el siguiente número después del más
alto ya en uso. A diferencia de Gramps de escritorio, no vuelve atrás para
rellenar huecos. Si otra persona toma el mismo ID en el mismo momento,
simplemente lo intenta de nuevo. Un tipo que se deje vacío recibe ID
estándar de Gramps (I0001, F0001, ...) del servidor.

Estos formatos se aplican a los registros creados en Gramps Connect, no a
los archivos importados. Las importaciones conservan los ID del archivo
(el @I12@ de un GEDCOM se convierte en I0012), y solo se renumera un ID que
ya está ocupado.

### Límite de edad de las personas vivas <a id="living-age-limit"></a>

En **Personas vivas**, el **Límite de edad de las personas vivas** (110 de forma
predeterminada, como en Gramps) es cuánto tiempo después de su nacimiento alguien
sin defunción registrada sigue contando como vivo. Los aniversarios de la
página de Inicio lo usan para **Solo vivos**. Es el mismo ajuste que
«Edad máxima probable de vida» de Gramps de escritorio, y se importa desde
él (véase abajo).

### Plantillas de citas <a id="citation-templates"></a>

La pestaña **Citas** contiene, por orden:

- **Plantilla de visualización predeterminada**: cómo se escriben las citas en
  la parte superior de cada cita y fuente, salvo que una pida otra:
  **Heredado** (el propio de Gramps, el predeterminado), **Mejorado**, una de las
  del árbol o una de las que vienen con Gramps Connect (Find a Grave,
  FamilySearch y otras generales para registros en línea, archivos, libros,
  periódicos y lápidas). Debajo de la elección hay una descripción de la elegida
  y algunas citas del árbol escritas con ella.
- **Elementos de la cita**: los nombres con los que se escriben las plantillas, y
  en los que se dividen las citas pegadas.
- **Plantillas**: cada plantilla con sus dos líneas, la predeterminada marcada
  como **Predeterminado**, y **Nueva plantilla**.
- **Reconocer citas pegadas**: lo segura que debe ser una coincidencia para que
  una cita pegada se divida sin preguntar.

Cómo funcionan las plantillas, los elementos y el pegado se explica en la página
[Citas](Citations.es).

### Importar ajustes desde Gramps de escritorio <a id="importing-settings-from-gramps-desktop"></a>

La pestaña **Importar** de los ajustes del árbol, mediante **Importar de Gramps
de escritorio…**, copia los mismos ajustes, incluidos los formatos de ID, el
límite de edad de las personas vivas, el alcance de las fechas «hacia» y el
formateador de citas, desde Gramps en su equipo:

1. Elija su `gramps.ini` (Linux y macOS: `~/.config/gramps/gramps60/`;
   Windows: `%APPDATA%\gramps\gramps60\`).
2. Si ha creado sus propios formatos de lugar, agregue `place_formats.xml`
   de la carpeta superior.
3. Elija el idioma en el que funciona su Gramps de escritorio, ya que
   Gramps numera sus formatos de fecha de forma distinta en cada idioma.

Una previsualización muestra cada ajuste encontrado, en qué se convertiría y cuál
es ahora. Los ajustes que nunca cambió en el escritorio aparecen marcados como
«Predeterminado de Gramps» y sin seleccionar. No se guarda nada hasta que pulse
Guardar: después de la importación, las pestañas que cambió quedan marcadas con
un punto y se abre la primera de ellas, para que las revise antes de guardar.

## Su perfil <a id="your-profile"></a>

**Menú de usuario → Perfil** muestra su nombre y correo electrónico, y le
permite cambiar la contraseña.

### Cambiar la contraseña <a id="changing-your-password"></a>

Introduzca su contraseña actual una vez y la nueva dos veces. En Gramps
Web API 3.25.0 o posterior, cambiar la contraseña cierra la sesión en
todos los demás sitios donde la tenga iniciada (otros navegadores, otros
dispositivos, otras ventanas de la aplicación), pero esta ventana sigue
conectada. En servidores más antiguos, sus otras sesiones continúan.

## Claves de API <a id="api-keys"></a>

**Menú de usuario → Claves de API…** muestra las claves que permiten a
Gramps en su equipo, o a otro programa, abrir su árbol, con la fecha en
que se creó y se usó por última vez cada una.

### Crear una clave <a id="creating-a-key"></a>

Cree una con un nombre como «Gramps en mi portátil», cópiela una vez y
péguela donde el programa pida una clave de la API de Gramps Web
(`GRAMPS_WEB_API_KEY`). Una clave puede leer y editar el árbol, pero no
cambiar su cuenta.

### Eliminar una clave <a id="removing-a-key"></a>

Eliminar una clave corta el acceso solo a ese programa u equipo, por
ejemplo un portátil perdido. Las claves que Gramps Web Sync crea para sí
mismo también aparecen aquí.

### Servidores más antiguos <a id="older-servers"></a>

En un servidor anterior a gramps-web-api 3.23.0, el diálogo ofrece en su
lugar copiar la clave de su sesión actual. Esa clave tiene acceso total,
nunca caduca y no se puede eliminar después; en esos servidores ni
siquiera cambiar la contraseña la anula.

## Copias de seguridad <a id="backups"></a>

### Hacer una copia de seguridad <a id="make-backup"></a>

**Árboles genealógicos → Hacer copia de seguridad…** guarda el árbol entero como
archivo Gramps XML (`.gramps`), incluidos los registros privados y las personas
vivas, sea cual sea la última configuración del diálogo Exportar. Es el archivo
que lee **Restaurar desde una copia de seguridad**, y Gramps de escritorio
también puede importarlo. Como cualquier exportación, el archivo terminado
aparece en Salida, donde puede descargarlo.

### Lo que un archivo de copia deja fuera <a id="what-a-backup-file-leaves-out"></a>

Un archivo `.gramps` contiene los registros del árbol, pero no todo lo que hay a
su alrededor. El diálogo de la copia de seguridad enumera lo que falta, con un
botón de descarga para cada parte que se puede descargar:

- **Archivos de objetos**: fotos y documentos, y también el contenido de los
  filtros guardados, las reglas personalizadas, los grampletes y las capas de
  mapa, que se guardan como archivos de objetos. **Descargar objetos** los guarda
  todos en un solo `.zip`.
- **Los ajustes de este navegador**: disposición, anchos de columna, posiciones
  de las ventanas, sitios de búsqueda y borradores. **Exportar los ajustes**
  guarda el mismo archivo que Preferencias → General → Importar y exportar (véase
  [Exportar, importar y restablecer sus ajustes](#exporting-importing-and-resetting-your-settings)).
- **Las preferencias del árbol** (formatos de fecha y de lugar, plantillas de
  citas) y las **cuentas de usuario** se guardan en el servidor y no están en
  ninguna descarga.

### Restaurar desde una copia de seguridad <a id="restore-from-backup"></a>

**Árboles genealógicos → Restaurar desde una copia de seguridad…** deja el árbol
entero igual que un archivo de copia `.gramps`: los registros que no están en el
archivo se eliminan y el resto se sobrescribe. Muestra de antemano lo que se
agregaría, sobrescribiría y eliminaría, y no se puede deshacer. Los archivos de
objetos se recuperan aparte, con **Árboles genealógicos → Importar → Objetos…** y
el `.zip` de Descargar objetos.

### Copias de seguridad de Gramps Connect Desktop <a id="backing-up-gramps-connect-desktop"></a>

En Gramps Connect Desktop, todo lo que la aplicación guarda en su equipo está en
la carpeta `~/.gramps-connect-desktop`: los árboles, los objetos, las cuentas de
usuario y las preferencias de cada árbol. Copiar esa carpeta con la aplicación
cerrada es la copia más completa, y volver a ponerla en su sitio lo restaura todo.

Es posible que los ajustes de su navegador no estén en esa carpeta (en Linux, la
aplicación se abre en su navegador habitual, que los guarda en su propio perfil),
así que use también **Exportar los ajustes**. Juntos, la carpeta y el archivo de
ajustes abarcan lo que los usuarios de Gramps de escritorio copian como su base
de datos, `custom_filters.xml` y los archivos `.ini`.

## Actualizar la caché local <a id="updating-the-local-cache"></a>

Gramps Connect guarda una copia de su árbol en el navegador para que las
listas se abran rápido, y la comprueba con el servidor cada vez que abre
una lista. Si una lista sigue pareciendo desactualizada, por ejemplo
después de que el árbol se haya sustituido o movido en el servidor,
**Herramientas → Actualizar caché local…** descarta la copia de este
navegador y vuelve a descargar el árbol.

No cambia nada en el servidor, así que cualquiera puede usarlo, sea cual
sea su rol. En un árbol grande la descarga tarda un rato, y las listas se
van llenando a medida que llega.

## El menú Ayuda <a id="the-help-menu"></a>

### Información del investigador <a id="researcher-information"></a>

**Ayuda → Investigador** muestra los datos de contacto del investigador
del árbol (nombre, dirección, teléfono, correo), los datos que suelen
llevar las cabeceras de exportación GEDCOM. Cualquiera en el árbol puede
verlos; el botón Editar solo aparece para el propietario del árbol.

### Información del sistema para informes de errores <a id="system-information-for-bug-reports"></a>

**Ayuda → Información del sistema** muestra las versiones de todo lo que
interviene (Gramps, Gramps Web API, Gramps Connect, Gramps Object Query
Language) y las funciones del servidor que afectan a lo que ve, como si el
correo está configurado y qué archivos tienen miniaturas. Un botón Copiar
lo copia todo para pegarlo en un informe de error.

Un administrador del sitio, o el propietario de un servidor con un solo
árbol, ve además una sección Advertencias con los ajustes del servidor
obsoletos y qué usar en su lugar.

### Foro de debate <a id="discussion-forum"></a>

**Ayuda → Foro de debate** abre la categoría gramps-connect del
[foro Discourse de Gramps](https://gramps.discourse.group/c/gramps-connect/35)
en una pestaña nueva del navegador. Es el lugar para hacer preguntas,
compartir consejos o comentar un problema antes de abrir un informe de
error.

### El blog y las visitas guiadas de Gramps Connect <a id="the-gramps-connect-blog-and-tours"></a>

**Ayuda → Blog y visitas guiadas de Gramps Connect** abre el
[blog de Gramps Connect](https://dsblank.github.io/gramps-connect/blog/) en una
pestaña nueva del navegador. Allí se publican las novedades de cada versión y
artículos sobre las funciones nuevas. Es el blog del propio proyecto, no el Blog
de su árbol del menú Ver.

El enlace **Tours** del blog lleva a las
[visitas guiadas](https://dsblank.github.io/gramps-connect/tour/): recorridos
narrados (en inglés) que avanzan solos, como un panorama de lo que puede hacer
Gramps Connect y una visita por sus primeros diez minutos con la aplicación de
escritorio. Cada una tiene un enlace **All tours** para volver a la lista.

Cuando sale un artículo nuevo, aparece un pequeño punto en el menú **Ayuda**, y
**Blog y visitas guiadas de Gramps Connect** muestra cuántos no ha visto. Abrir
el blog desde ahí lo borra. Gramps Connect busca artículos nuevos una vez al día.
La primera vez solo toma nota de los que ya hay, así que no le avisa de los
antiguos. Lo que ha visto se recuerda en este navegador.

Para detenerlo, desactive **Buscar novedades de Gramps Connect** en
**Preferencias → General → Notificaciones** (véase
[Novedades de Gramps Connect](#gramps-connect-news)).

### Este wiki, dentro de la aplicación <a id="this-wiki-inside-the-app"></a>

**Ayuda → Documentación** abre las páginas de este wiki dentro de la
aplicación, con navegación lateral, enlaces entre páginas e imágenes, en
lugar de cambiar a una pestaña del navegador. Un enlace «Abrir en GitHub»
sigue llevando a la página real del wiki para quien quiera editarla o
comentarla. El enlace «Leer la descripción general» de Ayuda → Acerca de
abre este wiki directamente en una pestaña nueva.

### Apoyar Gramps Connect <a id="supporting-gramps-connect"></a>

**Ayuda → Acerca de** termina con un enlace a las formas de apoyar el desarrollo
de Gramps Connect. Abre
[¿Cómo puedo apoyar Gramps Connect?](FAQ.es#how-can-i-support-gramps-connect) en una
pestaña nueva, que enumera las opciones actuales, para que puedan cambiar sin una
versión nueva de la aplicación.

### Buscar en el wiki <a id="searching-the-wiki"></a>

El cuadro de búsqueda de la parte superior de la barra lateral de
Documentación busca en todas las páginas de este wiki, en el idioma en que
lo está leyendo. Los resultados muestran la página y la sección con las
palabras coincidentes resaltadas; haga clic en uno para ir directamente a
esa sección, donde las coincidencias siguen resaltadas hasta que siga un
enlace o vuelva atrás. La búsqueda no distingue mayúsculas ni acentos, así que
«eintrage» encuentra «Einträge», y las frases en chino, japonés y coreano
se buscan tal como están escritas. Pulse Esc para vaciarlo.

### Páginas traducidas <a id="translated-pages"></a>

Si una página tiene traducción al idioma actual de la aplicación,
Documentación muestra esa traducción, y recurre al inglés para cualquier
página aún sin traducir. Las traducciones son páginas hermanas normales del
wiki, por ejemplo `Home.de.md`. La barra lateral se traduce igual.

El wiki tiene traducciones al alemán, francés, español, neerlandés y chino
simplificado; hay más idiomas previstos.
