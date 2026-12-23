<!-- translated-from-sha: bb32295e5c27 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Gramplets) · [Deutsch](Gramplets.de) · [Français](Gramplets.fr) · [Nederlands](Gramplets.nl) · [简体中文](Gramplets.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Grampletes y la Tienda de Grampletes

Los grampletes son los complementos de Gramps Connect: pequeños programas
en Python que consultan el árbol y muestran un resultado, como una tabla,
un diagrama, texto plano o HTML. Para escribir los suyos, vea
[Escribir grampletes](Writing-Gramplets.es).

![Instalar el gramplete «Age at Death by Decade» desde la «Gramplet Store» y ejecutarlo desde el menú «grampletes»: se abre en su propia ventana y dibuja su gráfico](images/gramplets.gif)

## Dos tipos de gramplete <a id="two-kinds-of-gramplet"></a>

- Los **Grampletes** se ejecutan desde el menú **Grampletes**, en una
  ventana propia.
- Los **grampletes de vista** están en un panel bajo una lista (Personas,
  Familias o cualquier otro tipo de registro) y siguen lo que selecciona
  allí.

## Python de verdad, en su navegador <a id="real-python-in-your-browser"></a>

Cada gramplete es Python de verdad, que se ejecuta directamente en la
pestaña de su navegador con [Pyodide](https://pyodide.org/) (CPython
compilado a WebAssembly), sobre wheels compilados localmente del propio
modelo de datos de Gramps, `gramps.gen.lib`. No se instala nada en su
equipo y nada se ejecuta en un servidor. Vea
[Arquitectura](Architecture.es#add-ons-run-python-in-the-browser).

Eso también significa que todo gramplete es editable. Abra uno en el editor
de grampletes de la aplicación y verá su código fuente real, que puede
cambiar: el aspecto de un diagrama, lo que busca una consulta, o un
gramplete nuevo desde cero, todo sin salir de la aplicación.

## Quién puede usar los grampletes <a id="who-can-use-gramplets"></a>

Cualquiera que haya iniciado sesión en el árbol puede **ejecutar** sus
grampletes. Solo el **propietario** del árbol o un **administrador** del
sitio puede **escribirlos**: crear uno, editar su código, o instalar,
actualizar o eliminar uno desde la tienda. Para los demás, la tienda,
**Nuevo gramplete…** y los lápices de edición no aparecen.

| Rol | Ejecutar grampletes | Escribir / instalar grampletes |
|---|---|---|
| Invitado | ✓ (salvo los privados) | — |
| Miembro | ✓ | — |
| Colaborador | ✓ | — |
| Editor | ✓ | — |
| Propietario | ✓ | ✓ |
| Administrador | ✓ | ✓ |

### Por qué escribir requiere derechos de propietario <a id="why-writing-needs-owner-rights"></a>

El código de un gramplete se ejecuta en el navegador de todos los que lo
usan, así que cambiarlo afecta al árbol de todos, no solo a sus propias
ediciones. Eso requiere más que los derechos habituales de un editor.

### Grampletes privados <a id="private-gramplets"></a>

Un gramplete se guarda como un objeto normal con la etiqueta
*gramplete*, así que se aplican las reglas de privacidad habituales: si está
marcado como privado, los invitados no lo ven.

### Grampletes que cambian datos <a id="gramplets-that-change-data"></a>

Solo un propietario o administrador puede activar **Permitir cambios en los
datos** para un gramplete (véase [Cambiar datos](#changing-data)). Cualquiera
puede abrir un gramplete así y ver una **previsualización** de lo que cambiaría,
que no guarda nada. **Guardar** sus cambios requiere derechos de **editor** o
superiores (los permisos de agregar, editar y eliminar del propio servidor), así
que para invitados, miembros y colaboradores el botón **Guardar estos cambios**
está desactivado.

## La tienda de grampletes <a id="the-gramplet-store"></a>

La Tienda es un catálogo dentro de la aplicación: ábrala desde
**Grampletes → Tienda de Grampletes…**. Instale, actualice o quite cualquier
entrada con un clic.

Cada entrada tiene una imagen del gramplete en funcionamiento, para que vea lo
que hace antes de instalarlo. Haga clic en la imagen para verla a tamaño
completo, donde la rueda o dos dedos la acercan; Escape vuelve a la Tienda.

La Tienda muestra la descripción de cada entrada, no su código. Un gramplete solo
se descarga cuando lo instala o lo actualiza, y antes se comprueba con la lista
de la Tienda, así que lo instalado es exactamente lo que se publicó. Para leer el
código de un gramplete, instálelo y ábralo en el editor de grampletes.

Un gramplete instalado desde la Tienda conserva el nombre de quien lo escribió,
que aparece bajo el suyo en el editor de grampletes.

Cada entrada muestra también su licencia, un enlace de ayuda a una página sobre
cómo usarlo y, si la tiene, un enlace a su página principal, donde está su código
y se informa de los problemas. Una entrada que lleva código del repositorio de
otra persona indica qué repositorio es y qué versión exacta (un commit), para que
quede claro que el código es de otros y qué se empaquetó. Una entrada que
necesita un Gramps Connect más nuevo lo dice, y no se puede instalar ni
actualizar hasta que usted actualice.

Quitar o actualizar un gramplete se puede deshacer desde el Historial, como
cualquier otro cambio.

### Encontrar un gramplete en la Tienda <a id="finding-a-gramplet-in-the-store"></a>

La Tienda se abre en **Nuevo o por actualizar**: los grampletes que aún no están
instalados en este árbol y los instalados con una versión más nueva, que van
primero. Elija **Instalado** o **Todos** para ver los demás.

La segunda fila elige para qué es un gramplete. Los de **General** se abren en su
propia ventana desde el menú Grampletes. **Miembros**, **Familias** y los demás
muestran los grampletes de vista que puede agregar bajo esa lista, incluidos los
que funcionan bajo todas.

Las dos filas y el cuadro de búsqueda actúan juntos: **Nuevo o por actualizar**
con **Miembros** muestra solo lo nuevo para la lista de personas. El número junto
a cada opción es cuántos mostraría. **Instalar estos**, **Actualizar estos** y
**Quitar estos** actúan sobre los grampletes que se están mostrando, después de
preguntar.

### Después de instalar <a id="after-installing"></a>

- Un gramplete instalado aparece de inmediato en el menú grampletes,
  agrupado por su categoría.
- Un gramplete de vista instalado se agrega a una lista con el **+** del
  panel grampletes de vista de esa lista.

### Ayuda de un gramplete <a id="help-for-a-gramplet"></a>

Todos los grampletes tienen un botón **?**, en su pestaña bajo una lista y en la
barra de título de su ventana. Abre una breve página de ayuda sobre ese
gramplete: qué hace, cómo usarlo y cómo leer lo que muestra, por ejemplo qué
significan los colores y las marcas de un diagrama. Debajo figuran quién lo
escribió, su versión y un enlace **Más ayuda** cuando tiene una página propia en
otro sitio.

La ayuda está en su idioma cuando el autor del gramplete la ha traducido, y si no,
en inglés. Forma parte del gramplete instalado, así que funciona sin conexión con
la Tienda.

Cuando escriba su propio gramplete, ponga su ayuda en el cuadro **Ayuda** de la
pestaña Configuraciones del editor (véase más abajo). Un gramplete sin ayuda
escrita muestra igualmente su descripción.

### Grampletes nuevos sin actualizar <a id="new-gramplets-without-upgrading"></a>

La tienda se publica por separado de las versiones de Gramps Connect. El
catálogo es contenido estático
([`gramplet-store/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet-store)
en el repositorio) que la aplicación en marcha descarga, no forma parte de
la compilación de la aplicación, así que pueden aparecer grampletes nuevos
sin que nadie actualice Gramps Connect.

### Enterarse de los grampletes nuevos <a id="hearing-about-new-gramplets"></a>

Gramps Connect consulta la Tienda en segundo plano poco después de iniciarse, y
luego una vez al día mientras sigue abierto. Busca los grampletes agregados desde
la última vez que abrió la Tienda y las versiones más nuevas de los instalados en
este árbol. Solo se avisa a quienes pueden instalar grampletes (propietarios y
administradores).

Cuando hay algo nuevo, lo dice un pequeño aviso, con un botón **Abrir la Tienda**
que va directamente a ella. También aparece un punto en el menú **Grampletes**,
con un recuento junto a **Tienda de Grampletes…**. Al abrir la Tienda se borran.

Lo que ya ha visto lo recuerda cada equipo (y cada navegador de él) para cada
árbol. Por eso la primera comprobación en un equipo, o en un árbol que no había
abierto allí, no puede saber qué ha visto en otro sitio. Trata todo lo que ya está
en la Tienda como conocido, para que una instalación nueva no reciba avisos de
todos los grampletes a la vez, y solo informa de las actualizaciones de los
instalados en ese árbol. Los grampletes que se agregan a la Tienda después de esa
primera comprobación son novedades, como siempre.

Para desactivar la comprobación, desactive **Buscar novedades de Gramps Connect**
en **Preferencias → General**. Eso desactiva también la del blog en el menú Ayuda,
y es un ajuste solo de este navegador.

### Para qué listas es un gramplete de vista <a id="which-lists-a-view-gramplet-is-for"></a>

Cada gramplete de vista indica bajo qué listas se puede agregar: una (la mayoría
son para Miembros), unas pocas o todas. La Tienda lo muestra junto a su nombre,
por ejemplo **Miembro**, **Miembro, Familia** o **Todos**.

Cuando escriba el suyo, elíjalas en **Vistas** en el editor de grampletes. Marque
todas las que tengan sentido, o déjelo vacío para todas las listas.

### Diagramas de parentesco en sus propios grampletes <a id="relationship-charts-in-your-own-gramplets"></a>

El [diagrama de Parentesco](Charts.es#relationship-chart) forma parte de la
aplicación, así que cualquier gramplete puede mostrar uno.
`db.get_relationship_paths()` encuentra las cadenas entre dos personas. Cada
cadena enumera a todas las personas que hay en ella, cómo se vincula cada una con
la anterior y un rótulo que dice qué parentesco tiene con la primera.
`relationship_chart(paths)` dibuja una cadena, o varias con botones de página. Hay
opciones para limitar la búsqueda a los parientes de sangre (`blood_only=True`), a
menos enlaces (`depth`) o a menos cadenas (`max_paths`). Una ruta son datos
sencillos, así que un gramplete puede cambiar antes el rótulo de cualquier
tarjeta, o construir una ruta propia. Véase la ayuda **Escribir un gramplete** del
editor.

### Hacer clic en una persona de un dibujo <a id="clicking-a-person-in-a-drawing"></a>

En el dibujo de personas de un gramplete, como un árbol genealógico, al hacer clic
en una persona se abre junto a ella una pequeña ventana. Muestra su nacimiento,
sus matrimonios y su defunción registrados, con fechas y lugares, y dos botones:
**Editar persona** abre su editor, y **Poner a esta persona como raíz** la
selecciona, de modo que un gramplete que sigue la selección se vuelve a dibujar en
torno a ella.

Hacer doble clic en una persona la pone como raíz directamente. Un clic en
cualquier otro sitio, o Escape, cierra la ventana.

### Acercar y alejar un dibujo <a id="zooming-a-drawing"></a>

El dibujo de un gramplete tiene en su esquina botones para alejar (−), acercar (+)
y ajustar (⤢). Para hacerlo con el ratón, mantenga pulsada Ctrl (o ⌘ en un Mac) y
gire la rueda, o use dos dedos en un panel táctil. Arrastre el dibujo para
moverlo.

La rueda sola desplaza el gramplete, como en cualquier otro sitio, y las flechas
arriba y abajo también lo desplazan después de hacer clic en él. Vuelven a mover
por la lista en cuanto hace clic otra vez en la lista.

### Guardar un dibujo como imagen <a id="saving-a-drawing-as-an-image"></a>

El dibujo de un gramplete tiene un botón **Exportar imagen** (⭳) junto a los de
acercar y alejar, el mismo que tienen los diagramas de árbol y de abanico. Guarda
el dibujo como SVG, PNG, JPEG o PDF.

Elija **Diagrama completo** para guardar el dibujo entero, esté como esté en la
pantalla, o **Vista actual** para guardar solo lo que ve.

### Sus propias ventanas y diálogos <a id="your-own-popups-and-dialogs"></a>

Un gramplete puede mostrar su propio contenido cuando se hace clic en una persona
de su dibujo. Dé al dibujo una clave, `html(svg, key="chart")`; en la ejecución
que inicia el clic, esa llamada devuelve el identificador interno de la persona,
en lugar de mostrar la aplicación su ventana.

Para mostrar algo en un diálogo, decore una función con `@st.dialog("Title")`,
como en Streamlit. Lo que escriba la función (`print()`, `html()`, tablas, botones
y otros controles) aparece en un diálogo cuando se la llama:

```python
@st.dialog("Person")
def show(handle):
    person = sync_db.get_person_from_handle(handle)
    print(person.get_primary_name().get_name())

clicked = html(svg, key="chart")
if clicked:
    show(clicked)
```

### Bibliografías en sus propios grampletes <a id="bibliographies-in-your-own-gramplets"></a>

Como el diagrama de Parentesco, una bibliografía la dibuja la aplicación, así que
cualquier gramplete puede mostrar una: `bibliography(citations, title=None)` toma
una cita o una lista de ellas (objetos Citation, registros de `citations()` o sus
identificadores internos) y las enumera como los informes de Gramps imprimen las
notas finales. Cada fuente aparece una vez, numerada, con sus citas debajo
marcadas con letras:

```
1. "St Peter's Parish Register", Leeds
   a. p. 12, no. 96 - 3 May 1820
   b. p. 40, no. 311 - 9 June 1823 [High]
2. Jane Doe, "A History of Leeds", London: Smith & Co., 1890
   a. p. 45
```

Cada cita se escribe exactamente como la muestra su propia cita con formato: su
texto manual, o el formato elegido para ella, para su fuente o para el árbol
(véase [Citas](Citations.es)). Una cita con texto manual es una entrada aparte,
porque su texto ya nombra la fuente.

La lista se ordena igual que **Citas** junto a un registro: las fuentes por su
repositorio y luego por título, y las citas de cada fuente por fecha y luego por
página. Una fuente sin repositorio va después de las que lo tienen, y una cita sin
fecha después de las fechadas. En la cita escrita puede aparecer un número de
catálogo, pero no cambia el orden, como tampoco lo cambia el orden en que el
gramplete pasa las citas. Las repeticiones figuran una sola vez, una cita que
quien mira no puede ver se omite, y **Copiar** copia la lista entera, con sus
cursivas. El número de una fuente y la letra de una cita son enlaces: haga clic en
uno para ver el mismo menú que ofrece un registro en la tabla de un gramplete, por
ejemplo **Abrir en Fuentes** o **Abrir en Citas**. El gramplete de vista
**Bibliografía** de la Tienda es un ejemplo completo.

### Gráficos en sus propios grampletes <a id="charts-in-your-own-gramplets"></a>

Un gramplete puede mostrar gráficos, y la aplicación los dibuja por usted. Para un
gráfico interactivo, construya una figura de
[Plotly](https://plotly.com/python/) y pásela a `print()`:

```python
import plotly.graph_objects as go
fig = go.Figure(go.Bar(x=["Births", "Marriages", "Deaths"], y=[42, 18, 37]))
fig.update_layout(title="Events by type")
print(fig)
```

El gráfico aparece con el zoom, el desplazamiento y la información al pasar el
ratón habituales de Plotly, y se ajusta a su ventana. Para una imagen fija, pase
del mismo modo a `print()` una figura de [Matplotlib](https://matplotlib.org/), o
pase a `html()` el SVG de un gráfico de [pygal](https://www.pygal.org/):

```python
import pygal
chart = pygal.Bar()
chart.title = "Events by type"
chart.add("count", [42, 18, 37])
html(chart.render(is_unicode=True))
```

Además de gráficos, `html(markup)` muestra su propio HTML o SVG con formato, e
imágenes (incluidas las que construya en el gramplete y pase como URL de datos).
Los enlaces de ese contenido también funcionan: un enlace a un registro
(`#/person/…`) lo abre en la aplicación, y uno a una página externa (la dirección
web o el DOI de una fuente, por ejemplo) se abre en una pestaña nueva. El
gramplete **Pygal Charts** de la Tienda es un ejemplo completo.

### Sus Preferencias en sus propios grampletes <a id="your-preferences-in-your-own-gramplets"></a>

Un gramplete que usa el código del propio Gramps muestra los nombres y los
lugares, y decide quién puede seguir vivo, igual que el resto de la aplicación.
Antes de cada ejecución, las Preferencias del árbol se entregan a Gramps como sus
propios ajustes:

- **Personas vivas**: el límite de edad de las personas vivas, que el código de
  Gramps lee como `config.get("behavior.max-age-prob-alive")`.
- **Nombres**: el formato de nombre, para que el presentador de nombres de Gramps
  (`gramps.gen.display.name.displayer`) los escriba igual. También van los
  formatos de nombre propios del árbol, así que un nombre que debe mostrarse de
  una forma concreta lo sigue haciendo.
- **Lugares**: si los lugares se escriben a partir de su jerarquía, y qué formato
  de lugar, para que el presentador de lugares de Gramps
  (`gramps.gen.display.place.displayer`) coincida con los títulos de lugar de la
  aplicación.
- **Fechas**: hasta dónde llega una fecha «hacia»
  (`config.get("behavior.date-about-range")`). El formato de fecha elegido se
  puede leer como `config.get("preferences.date-format")`, pero la presentación
  de fechas del propio Gramps todavía no está disponible en los grampletes.

Gramps de escritorio lee los mismos ajustes de sus propias Preferencias, así que
el código escrito de esta manera se comporta igual en los dos.

## El editor de grampletes <a id="the-gramplet-editor"></a>

La opción de nuevo gramplete del menú Grampletes, **Crear un gramplete de vista
nuevo** en el panel de una lista y el lápiz (✎) de un gramplete existente abren
todos el editor de grampletes.

### Configuraciones y Código <a id="settings-and-code"></a>

El editor tiene dos pestañas. **Configuraciones** contiene el nombre, la clase (un
gramplete en su propia ventana o un gramplete de vista bajo una lista), la
descripción y su **Ayuda**: cómo usarlo, que muestra su botón **?**, escrita en
Markdown (`**bold**`, listas, `[links](https://…)`). Un gramplete tiene ahí además
su categoría y **Permitir cambios en los datos**. Uno de vista tiene sus
**Vistas** y si se vuelve a ejecutar cuando cambia la selección o el filtro.

**Código** contiene el código mismo, **Ejecutar** y el resultado. Un gramplete
nuevo se abre en Configuraciones, para que pueda darle nombre primero, y uno
existente en Código. Si el nombre ya lo tiene otro gramplete, la pestaña
Configuraciones se pone roja y Guardar espera hasta que lo cambie.

### Probarlo con registros <a id="trying-it-on-records"></a>

Encima del código, tres opciones hacen las veces de la lista con la que se
ejecutaría normalmente, para que pueda probar uno que trabaja con un registro
seleccionado sin guardarlo antes:

- **Ejecutar en la lista** elige la lista, por ejemplo Miembros o Familias. Un
  gramplete de vista solo ofrece sus propias Vistas. Uno en su propia ventana
  también se puede ejecutar con **Sin lista**.
- **Seleccionado** elige los registros seleccionados en esa lista. Escriba para
  buscar más. El primero es el que `get_selected()` da al código, y todos ellos
  son `get_selection()`.
- **Filtro** elige el filtro aplicado a la lista, entre sus filtros guardados, los
  incorporados y las reglas personalizadas. Es lo que `get_filter()` da al código.

El editor empieza en la lista desde la que lo abrió cuando allí hay algo
seleccionado o filtrado. Si no, empieza en Miembros, con la persona seleccionada
en esa lista, su persona inicial o, en su defecto, la primera. Las demás listas
empiezan con su propio registro seleccionado o, si no lo hay, con el primero. Cada
lista conserva lo que eligió en ella mientras el editor está abierto. Después de
pulsar **Ejecutar**, cambiar cualquiera de las tres vuelve a ejecutar el código.

## Tablas de resultados <a id="result-tables"></a>

Muchos grampletes muestran su resultado como tabla. Funcionan igual en la pestaña
de un gramplete de vista que en la ventana propia de un gramplete.

### Enlaces a registros <a id="links-to-records"></a>

Un registro en una tabla es un enlace, rotulado como en el resto de la aplicación,
por ejemplo en la lista **Referenciado por** de un registro: primero su ID de
Gramps y luego el nombre de una persona, los padres de una familia, el tipo y la
fecha de un evento, o la fuente y la página de una cita. Los nombres y las fechas
siguen las **Preferencias** del árbol.

El enlace de una familia muestra los nombres de los padres aunque el gramplete
solo haya consultado la familia misma. La aplicación busca los nombres cuando el
gramplete termina, así que los resultados parciales de una ejecución larga pueden
mostrar solo «Familia» hasta entonces.

Haga clic en el enlace para ver un menú que abre el registro en su lista o lo
muestra en el Mapa, el Cronograma o el Árbol.

## El panel grampletes de vista <a id="the-view-gramplets-panel"></a>

En cada lista (Personas, Familias, Eventos, …), los grampletes de vista que
haya agregado aparecen como pestañas en un panel plegable **Grampletes de
vista** bajo la tabla.

El panel empieza plegado, y un gramplete de vista solo se ejecuta mientras
el panel está abierto: desplegarlo ejecuta la pestaña seleccionada.
Mantener el panel plegado no cuesta nada, ya que no se carga Python hasta
que lo abre.

La primera ejecución de una sesión también carga el entorno de Python del
navegador, así que puede tardar unos segundos. Las siguientes son rápidas.

### Una vista más grande de un gramplete de vista <a id="a-bigger-view-of-a-view-gramplet"></a>

Haga clic en ⤢, en el extremo derecho de la fila de pestañas de grampletes de
vista, para abrir el seleccionado en su propia ventana flotante, de la misma clase
que la de un gramplete: arrástrela por la barra de título, cambie su tamaño desde
cualquier borde o esquina, o maximícela. Su navegador recuerda por separado el
tamaño y la posición de la ventana de cada uno.

Minimícela (▾) y se convierte en una ficha en la parte inferior de la pantalla,
junto a las ventanas de grampletes minimizadas. Haga clic en la ficha para
recuperarla.

### Varios grampletes de vista abiertos a la vez <a id="several-view-gramplets-open-at-once"></a>

Cada gramplete de vista tiene su propia ventana, así que puede tener varios
abiertos uno al lado del otro. La ventana se queda en el suyo: pasar a otra
pestaña la deja abierta y muestra la nueva en el panel, donde también puede abrir
esa en su propia ventana. Cada ventana se actualiza cuando lo haría su gramplete
de vista en el panel, por ejemplo al elegir otra fila de la lista.

Puede contraer el panel para devolver el espacio a la lista y dejar las ventanas
abiertas. Cierre una ventana, o haga clic en **Mostrar aquí** en su pestaña, para
que su resultado vuelva al panel. Una ventana también se cierra cuando va a una
lista a la que ese gramplete no está agregado, o cuando lo quita de la lista.

## Grampletes en su propia ventana <a id="gramplets-in-their-own-window"></a>

Un gramplete (a diferencia de un gramplete de vista) no está ligado a
ninguna lista. Elija uno del menú **Grampletes**, agrupado en submenús por
categoría cuando hay más de una, y se abre en una ventana flotante.

### Ejecución <a id="running"></a>

Un gramplete se ejecuta en cuanto se abre su ventana. Uno que necesite
datos primero, como un apellido o un número de generaciones, dibuja sus
propios campos y un botón **Ejecutar**, los mismos widgets que usan los
grampletes de vista.

Los grampletes que cambian datos (marcados con ✎ en el menú) solo muestran una
previsualización hasta que hace clic en **Guardar estos cambios** debajo de ella.
Véase [Cambiar datos](#changing-data).

### La lista que hay detrás <a id="the-list-behind-it"></a>

Si hay una lista abierta en la vista principal, el gramplete ve su registro
seleccionado y su filtro actual, tal como estaban al empezar la ejecución.
Navegar a otro sitio después no cambia una ejecución en curso.

### Progreso y Cancelar <a id="progress-and-cancel"></a>

Un gramplete más largo muestra una barra de progreso mientras trabaja.
**Cancelar** lo detiene en el acto y conserva lo que haya producido hasta
entonces.

### Trabajar mientras se ejecuta <a id="working-while-it-runs"></a>

Minimice una ventana (▾) y se convierte en una pequeña etiqueta en la parte
inferior de la pantalla que muestra cuánto lleva; la ejecución continúa.
Cuando un gramplete minimizado termina, recibe una notificación con un
botón **Mostrar**.

Pueden ejecutarse varios grampletes a la vez (hasta cinco ventanas), cada
uno por su cuenta, y siguen abiertos mientras pasa de una vista a otra.

### Editar su código <a id="editing-its-code"></a>

Para el propietario del árbol o un administrador del sitio, la barra de
título de la ventana tiene un lápiz (✎) que abre el editor de grampletes.
Al guardar, la ventana se reinicia con sus cambios.

### Autocompletado con Tab en las consultas <a id="tab-completion-in-queries"></a>

En el editor de grampletes, las consultas que pasa a `people()`, `families()` y las
demás funciones de registros, y a `filter("Person", ...)`, `count(...)` y
`db.get_number_of(...)`, tienen el mismo autocompletado con Tab que el cuadro de
búsqueda de GOQL (véase
[Búsqueda y filtros](Search-and-Filters.es#tab-completion-in-goql-search)). El tipo de
registro viene de la función, o del primer argumento de `filter()`. La lista se
abre justo en el cursor.

En el resto del código, Tab sangra como siempre. Dentro de una cadena `"..."`, una
comilla sugerida sale como `'`, para que no termine su cadena de Python. Las partes
de una f-string como `{surname}` se tratan como valores.

### Cerrar <a id="closing"></a>

Para volver a ejecutar un gramplete desde el principio, cierre su ventana y
elíjalo de nuevo en el menú. Cerrar una ventana que aún se está ejecutando
pide confirmación, y lo mismo salir de la página o recargarla. Cerrar la
pestaña del navegador detiene todas las ejecuciones.

Los resultados solo se muestran en la ventana; todavía no se guardan en
ningún sitio.

## Cambiar datos <a id="changing-data"></a>

Un gramplete (nunca un gramplete de vista) puede cambiar y eliminar
registros una vez activado **Permitir cambios en los datos**. Estos
grampletes están marcados con ✎ en el menú, y nada de lo que hacen se
guarda hasta que usted lo pida.

### Primero, una previsualización <a id="preview-first"></a>

Al abrir la ventana se muestra una previsualización. No se guarda nada; bajo la
salida, un recuadro amarillo **Previsualización** enumera cada registro que se
agregaría o cambiaría, con el valor anterior y el nuevo de cada campo cambiado, y
cada registro que se eliminaría, con cuántos otros siguen refiriéndose a él. Un
campo que apunta a otro registro, como una etiqueta o un lugar, muestra el nombre
de ese registro, aunque sea uno que crea la misma ejecución (una etiqueta nueva,
por ejemplo).

Cambiar uno de los campos o botones propios del gramplete (una etiqueta que usar,
un nombre que buscar) actualiza la previsualización. Eso nunca guarda nada, ni
siquiera justo después de guardar.

### Guardar estos cambios <a id="save-these-changes"></a>

Cuando haya leído la previsualización, **Guardar estos cambios**, debajo de ella,
guarda exactamente eso: el gramplete se ejecuta otra vez con las mismas elecciones
y la misma lista detrás, esta vez de verdad. Si no cambiaría nada, no hay botón.

Cada grupo de cambios se guarda como una sola transacción, así que aparece como una
única entrada en el historial del árbol. Mientras se muestra el resultado de una
ejecución que guarda, la barra de título dice **Guardar cambios**, y el recuadro
bajo la salida se pone verde y marca cada grupo como *guardado*.

Si el servidor rechaza un grupo, lo más probable porque otra persona
cambió uno de sus registros después de que el gramplete lo leyera, no se
guarda nada de ese grupo, la ejecución se detiene con un error y los
grupos guardados antes siguen guardados.

### Deshacer <a id="undo"></a>

Después de guardar, la ventana muestra cuántos grupos guardó y un botón
**Deshacer** bajo la salida, que los revierte empezando por el último. Deshacer
rechaza un grupo cuyos registros alguien haya cambiado desde entonces, en lugar de
sobrescribir esas ediciones. Solo se ofrece para el resultado actual de la ventana:
cambiar uno de los campos del gramplete, o cerrar su ventana, lo termina.

Para saber cómo escribir un gramplete que cambia datos, vea
[Escribir grampletes](Writing-Gramplets.es#changing-data-from-code).

## Grampletes con varios archivos <a id="gramplets-with-several-files"></a>

La mayoría de los grampletes son un solo fragmento de código, que se escribe y se
cambia en el propio editor de grampletes. Uno más grande puede venir en varios
archivos Python, igual que un complemento de Gramps de escritorio es una carpeta de
archivos. Su código puede entonces importar sus propios archivos por su nombre.

### Agregar uno <a id="adding-one"></a>

Un gramplete así es un archivo zip que contiene `gramplet.json` (su nombre, clase,
vistas y demás ajustes), `gramplet.py` (el código que se ejecuta) y sus otros
archivos. El propietario del árbol o un administrador del sitio lo agrega con
**Grampletes → Subir un ZIP de gramplete…**. Se guarda en el árbol como cualquier
otro, así que lo tienen todos los que usan el árbol, y al ejecutarse no se descarga
nada de otro sitio. Deshágalo desde el Historial como cualquier otro cambio.

Si su `gramplet.json` no nombra un `author`, el autor pasa a ser usted, igual que en
un gramplete que escribe en el editor.

### Cambiar uno <a id="changing-one"></a>

El editor de grampletes cambia su nombre, su descripción, sus vistas y demás
ajustes, y su propio código (`gramplet.py`), igual que en cualquier otro: edítelo,
pruébelo con **Ejecutar** y guárdelo. Al guardar, el cambio se escribe de nuevo en el
zip.

Una lista **Archivo** elige cuál de sus archivos mirar. Los demás se muestran, pero
no se pueden cambiar en el editor. Para cambiar uno de ellos, cambie los archivos y
suba un zip nuevo.

Dos grampletes pueden tener cada uno un archivo con el mismo nombre, como `utils.py`.
Cada uno solo ve el suyo.

## Lo que los grampletes aún no pueden hacer <a id="what-gramplets-cant-do-yet"></a>

Todavía no hay equivalente para otros tipos de complementos de Gramps (herramientas,
informes). Véase [Hoja de ruta y limitaciones conocidas](Roadmap.es) para el estado
actual.
