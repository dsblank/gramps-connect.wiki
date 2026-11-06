<!-- translated-from-sha: cc9ab0f05462 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Gramplets) · [Deutsch](Gramplets.de) · [Français](Gramplets.fr) · [Nederlands](Gramplets.nl) · [简体中文](Gramplets.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gramplets y la tienda de complementos

Los Gramplets son los complementos de Gramps Connect: pequeños programas
en Python que consultan el árbol y muestran un resultado, como una tabla,
un diagrama, texto plano o HTML. Para escribir los suyos, vea
[Escribir Gramplets](Writing-Gramplets.es).

![Instalar el Gramplet «Age at Death by Decade» desde la «Gramplet Store» y ejecutarlo desde el menú «Gramplets»: se abre en su propia ventana y dibuja su gráfico](images/gramplets.gif)

## Dos tipos de Gramplet <a id="two-kinds-of-gramplet"></a>

- Los **Gramplets** se ejecutan desde el menú **Gramplets**, en una
  ventana propia.
- Los **Gramplets de vista** están en un panel bajo una lista (Personas,
  Familias o cualquier otro tipo de registro) y siguen lo que selecciona
  allí.

## Python de verdad, en su navegador <a id="real-python-in-your-browser"></a>

Cada Gramplet es Python de verdad, que se ejecuta directamente en la
pestaña de su navegador con [Pyodide](https://pyodide.org/) (CPython
compilado a WebAssembly), sobre wheels compilados localmente del propio
modelo de datos de Gramps, `gramps.gen.lib`. No se instala nada en su
equipo y nada se ejecuta en un servidor. Vea
[Arquitectura](Architecture.es#add-ons-run-python-in-the-browser).

Eso también significa que todo Gramplet es editable. Abra uno en el editor
de Gramplets de la aplicación y verá su código fuente real, que puede
cambiar: el aspecto de un diagrama, lo que busca una consulta, o un
Gramplet nuevo desde cero, todo sin salir de la aplicación.

## Quién puede usar los Gramplets <a id="who-can-use-gramplets"></a>

Cualquiera que haya iniciado sesión en el árbol puede **ejecutar** sus
Gramplets. Solo el **propietario** del árbol o un **administrador** del
sitio puede **escribirlos**: crear uno, editar su código, o instalar,
actualizar o eliminar uno desde la tienda. Para los demás, la tienda,
**Nuevo Gramplet…** y los lápices de edición no aparecen.

| Rol | Ejecutar Gramplets | Escribir / instalar Gramplets |
|---|---|---|
| Invitado | ✓ (salvo los privados) | — |
| Miembro | ✓ | — |
| Colaborador | ✓ | — |
| Editor | ✓ | — |
| Propietario | ✓ | ✓ |
| Administrador | ✓ | ✓ |

### Por qué escribir requiere derechos de propietario <a id="why-writing-needs-owner-rights"></a>

El código de un Gramplet se ejecuta en el navegador de todos los que lo
usan, así que cambiarlo afecta al árbol de todos, no solo a sus propias
ediciones. Eso requiere más que los derechos habituales de un editor.

### Gramplets privados <a id="private-gramplets"></a>

Un Gramplet se guarda como un objeto multimedia normal con la etiqueta
*Gramplet*, así que se aplican las reglas de privacidad habituales: si está
marcado como privado, los invitados no lo ven.

### Gramplets que cambian datos <a id="gramplets-that-change-data"></a>

Solo un propietario o administrador puede activar **Permitir cambios en
los datos** para un Gramplet (vea [Cambiar datos](#changing-data)).
Cualquiera puede hacer una **prueba** de un Gramplet así, que no guarda
nada. **Guardar** sus cambios requiere derechos de **editor** o superiores
(los permisos de añadir, editar y eliminar del propio servidor), así que
para invitados, miembros y colaboradores el botón **Ejecutar** está
desactivado.

## La tienda de Gramplets <a id="the-gramplet-store"></a>

La tienda es un catálogo dentro de la aplicación: ábrala desde
**Gramplets → Tienda de Gramplets…**. Tiene dos pestañas, **Gramplets** y
**Gramplets de vista**. Instale, actualice o elimine cualquier entrada con
un clic.

### Después de instalar <a id="after-installing"></a>

- Un Gramplet instalado aparece de inmediato en el menú Gramplets,
  agrupado por su categoría.
- Un Gramplet de vista instalado se añade a una lista con el **+** del
  panel Gramplets de vista de esa lista.

### Gramplets nuevos sin actualizar <a id="new-gramplets-without-upgrading"></a>

La tienda se publica por separado de las versiones de Gramps Connect. El
catálogo es contenido estático
([`gramplet-store/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet-store)
en el repositorio) que la aplicación en marcha descarga, no forma parte de
la compilación de la aplicación, así que pueden aparecer Gramplets nuevos
sin que nadie actualice Gramps Connect.

### Gramplets en la tienda <a id="gramplets-in-the-store"></a>

Estos se ejecutan desde el menú Gramplets:

| Gramplet | Qué hace |
|---|---|
| Age at Death by Decade | Diagrama de la mediana de la edad al morir para cada década de nacimiento o defunción |
| Mark Unsourced People Private | Marca como privadas a todas las personas sin ninguna fuente; cambia datos, así que abrirlo es una prueba que enumera quién cambiaría, y **Ejecutar** lo guarda (véase [Cambiar datos](#changing-data)) |
| People Without Sources | Todas las personas sin ninguna cita propia ni en ninguno de sus eventos (un recorrido de todo el árbol con barra de progreso) |
| Possible Duplicate People | Personas con el mismo nombre nacidas con pocos años de diferencia, para revisarlas y fusionarlas |
| Tag People | Añade una etiqueta que usted elige de una lista a todas las personas del filtro de Personas actual; cambia datos, así que es una prueba hasta que pulse **Ejecutar** |

### Gramplets de vista en la tienda <a id="view-gramplets-in-the-store"></a>

Estos están bajo una lista:

| Gramplet de vista | Qué hace |
|---|---|
| Age-at-Death Histogram | Histograma interactivo de plotly de la edad al fallecer en todo el árbol (o en la lista filtrada actual) |
| All Relationships to Home Person | Todas las formas en que la persona seleccionada está emparentada con su persona inicial, con los antepasados comunes por los que pasa cada una |
| Attributes / Backlinks / Children / Citations / Coordinates / Events / Gallery / Notes | Paneles de detalles al estilo de los Gramplets de escritorio para el registro seleccionado |
| Born In | Búsqueda por lugar de nacimiento |
| Crossing Relationships | Consultas que cruzan registros: personas nacidas y fallecidas en el mismo lugar, personas bien documentadas sin notas, familias con más de 4 hijos |
| GOQL Query | Escriba una cláusula where de GOQL en bruto y elija expresiones de campo como columnas |
| Hello Table | El ejemplo inicial mínimo |
| People Search | Una búsqueda en vivo de Personas mientras escribe, por nombre, sexo y fecha de defunción |
| Phonebook Surname Sort | Ordenación de apellidos que ignora los acentos (p. ej. «Müller» se ordena junto a «Muller») |
| Relationship to Home Person | Cómo está emparentada la persona seleccionada con su persona inicial, con un diagrama de las personas intermedias (véase abajo) |
| Selected Record | Reacciona al registro que esté abierto en ese momento |
| To-Do / Todo Tracker | Lleva el control de las tareas de investigación pendientes en todo el árbol |
| Tree Statistics | Un tablero con recuentos de registros y porcentajes derivados |

### El diagrama de parentesco <a id="the-relationship-chart"></a>

**Relationship to Home Person** dice cómo está emparentada la persona
seleccionada con su persona inicial, con las mismas palabras que usa la
barra de estado de Gramps de escritorio («primo
segundo»). Debajo dibuja las personas por las que pasa el parentesco.

El diagrama es la habitual «V invertida» de la genealogía. El antepasado
común está arriba, o la pareja de antepasados uno al lado del otro. La
línea de su persona inicial baja por la izquierda y la de la persona
seleccionada por la derecha, una fila por generación. En un parentesco con
diferencia de generaciones, un lado simplemente tiene una fila más. Cada
tarjeta muestra el nombre de la persona (en el formato de nombre de su
árbol), sus años y cómo está emparentada con su persona inicial; pase el
ratón por encima de una tarjeta para ver las fechas completas. Haga clic
en una tarjeta para tener las mismas opciones que con una persona en una
tabla de Gramplet: abrirla en Personas o mostrarla en el Mapa, la
Cronología o el Árbol.

Un cónyuge aparece como dos tarjetas unidas una al lado de la otra, y un
antepasado o descendiente directo es una sola columna.

### Parientes políticos <a id="in-laws"></a>

La calculadora de parentesco de Gramps, a la que gramps-connect pide la
redacción, solo da parientes de sangre (incluidos los parentescos por
segundas nupcias y los medios hermanos) y cónyuges, así que la barra de
estado de Gramps de escritorio no muestra nada para el padre de su
esposa. Gramps de escritorio solo encuentra a los parientes políticos en
su vista rápida **Todas las relaciones**.

El diagrama los encuentra del mismo modo: cuando no hay parentesco de
sangre, busca a través de un matrimonio en un extremo o en ambos. Eso
cubre a los parientes de su cónyuge («padre de la esposa»), a los
cónyuges de sus parientes («esposa del hermano») y a los cónyuges de los
parientes de su cónyuge («esposa del hermano de la esposa»). Cada persona
que entró por matrimonio aparece junto a su cónyuge, unida por anillos, y
las tarjetas más allá de un matrimonio dicen cómo están emparentadas a
través de él.

### Diagramas de parentesco en sus propios Gramplets <a id="relationship-charts-in-your-own-gramplets"></a>

El diagrama forma parte de la aplicación, no lo dibuja el Gramplet, así
que cualquier Gramplet puede mostrar uno. `db.get_relationship_paths()`
encuentra las personas entre dos personas, cada una etiquetada con su
parentesco con la primera, y `relationship_chart(path)` dibuja uno de esos
caminos. Un camino son datos simples, así que un Gramplet puede cambiar
antes la etiqueta de cualquier tarjeta o construir un camino propio. Vea
la ayuda **Writing a Gramplet** del editor.

## El panel Gramplets de vista <a id="the-view-gramplets-panel"></a>

En cada lista (Personas, Familias, Eventos, …), los Gramplets de vista que
haya añadido aparecen como pestañas en un panel plegable **Gramplets de
vista** bajo la tabla.

El panel empieza plegado, y un Gramplet de vista solo se ejecuta mientras
el panel está abierto: desplegarlo ejecuta la pestaña seleccionada.
Mantener el panel plegado no cuesta nada, ya que no se carga Python hasta
que lo abre.

La primera ejecución de una sesión también carga el entorno de Python del
navegador, así que puede tardar unos segundos. Las siguientes son rápidas.

## Gramplets en su propia ventana <a id="gramplets-in-their-own-window"></a>

Un Gramplet (a diferencia de un Gramplet de vista) no está ligado a
ninguna lista. Elija uno del menú **Gramplets**, agrupado en submenús por
categoría cuando hay más de una, y se abre en una ventana flotante.

### Ejecución <a id="running"></a>

Un Gramplet se ejecuta en cuanto se abre su ventana. Uno que necesite
datos primero, como un apellido o un número de generaciones, dibuja sus
propios campos y un botón **Ejecutar**, los mismos widgets que usan los
Gramplets de vista.

Los Gramplets que cambian datos (marcados con ✎ en el menú) hacen una
prueba al abrirse, y tienen botones **Prueba** / **Ejecutar** y
**Deshacer**. Vea [Cambiar datos](#changing-data).

### La lista que hay detrás <a id="the-list-behind-it"></a>

Si hay una lista abierta en la vista principal, el Gramplet ve su registro
seleccionado y su filtro actual, tal como estaban al empezar la ejecución.
Navegar a otro sitio después no cambia una ejecución en curso.

### Progreso y Cancelar <a id="progress-and-cancel"></a>

Un Gramplet más largo muestra una barra de progreso mientras trabaja.
**Cancelar** lo detiene en el acto y conserva lo que haya producido hasta
entonces.

### Trabajar mientras se ejecuta <a id="working-while-it-runs"></a>

Minimice una ventana (▾) y se convierte en una pequeña etiqueta en la parte
inferior de la pantalla que muestra cuánto lleva; la ejecución continúa.
Cuando un Gramplet minimizado termina, recibe una notificación con un
botón **Mostrar**.

Pueden ejecutarse varios Gramplets a la vez (hasta cinco ventanas), cada
uno por su cuenta, y siguen abiertos mientras pasa de una vista a otra.

### Mover y redimensionar <a id="moving-and-resizing"></a>

Arrastre una ventana por su barra de título, cambie su tamaño desde la
esquina o maximícela (⤢, o doble clic en el título). Cada Gramplet
recuerda el tamaño y la posición de su ventana en su navegador.

### Editar su código <a id="editing-its-code"></a>

Para el propietario del árbol o un administrador del sitio, la barra de
título de la ventana tiene un lápiz (✎) que abre el editor de Gramplets.
Al guardar, la ventana se reinicia con sus cambios.

### Cerrar <a id="closing"></a>

Para volver a ejecutar un Gramplet desde el principio, cierre su ventana y
elíjalo de nuevo en el menú. Cerrar una ventana que aún se está ejecutando
pide confirmación, y lo mismo salir de la página o recargarla. Cerrar la
pestaña del navegador detiene todas las ejecuciones.

Los resultados solo se muestran en la ventana; todavía no se guardan en
ningún sitio.

## Cambiar datos <a id="changing-data"></a>

Un Gramplet (nunca un Gramplet de vista) puede cambiar y eliminar
registros una vez activado **Permitir cambios en los datos**. Estos
Gramplets están marcados con ✎ en el menú, y nada de lo que hacen se
guarda hasta que usted lo pida.

### Primero, una prueba <a id="dry-run-first"></a>

Al abrir la ventana se hace una prueba. No se guarda nada; bajo la salida,
un recuadro amarillo **Prueba** muestra cada registro que cambiaría, con
los valores antiguo y nuevo de cada campo cambiado, y cada registro que se
eliminaría, con cuántos otros registros siguen haciendo referencia a él.

### Después, Ejecutar <a id="then-run"></a>

**Ejecutar** guarda los cambios, cada grupo como una transacción, así que
aparece como una sola entrada en el historial del árbol. Mientras se
muestra el resultado de una ejecución real, la barra de título dice
**Guardando cambios**, y el recuadro bajo la salida se vuelve verde y
marca cada grupo como *guardado*.

Si el servidor rechaza un grupo, lo más probable porque otra persona
cambió uno de sus registros después de que el Gramplet lo leyera, no se
guarda nada de ese grupo, la ejecución se detiene con un error y los
grupos guardados antes siguen guardados.

### Deshacer <a id="undo"></a>

Tras una ejecución real, la ventana muestra cuántos grupos guardó y un
botón **Deshacer**, que los revierte, empezando por el último. Deshacer
rechaza un grupo cuyos registros alguien haya cambiado desde entonces, en
lugar de sobrescribir esas ediciones. Solo se ofrece para el resultado
actual de la ventana: volver a ejecutar el Gramplet, o cerrar su ventana,
lo termina.

Para saber cómo escribir un Gramplet que cambia datos, vea
[Escribir Gramplets](Writing-Gramplets.es#changing-data-from-code).

## Lo que los Gramplets aún no pueden hacer <a id="what-gramplets-cant-do-yet"></a>

Los Gramplets pueden cambiar y eliminar registros, pero aún no crear
registros nuevos. Tampoco hay todavía equivalente para otros tipos de
complementos de Gramps (herramientas, informes). Vea
[Hoja de ruta y limitaciones conocidas](Roadmap.es) para el estado actual.
