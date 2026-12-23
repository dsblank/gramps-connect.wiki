<!-- translated-from-sha: 00b3c5b1aa9b -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Working-Together) · [Deutsch](Working-Together.de) · [Français](Working-Together.fr) · [Nederlands](Working-Together.nl) · [简体中文](Working-Together.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Trabajar en equipo

Gramps Connect está pensado para que varias personas trabajen en el mismo
árbol al mismo tiempo. Casi todo lo de esta página importa en una instancia
compartida y alojada (vea [Despliegue](Deploying.es)), en la que toda una
familia inicia sesión en un mismo árbol. El historial de ediciones y los
resultados compartidos también son útiles en la versión independiente.

## Ver los cambios de los demás <a id="seeing-each-others-changes"></a>

### Los cambios aparecen en cuanto ocurren <a id="changes-appear-as-they-happen"></a>

Cuando otra persona corrige una fecha o agrega a alguien, su pantalla se
actualiza sola. No hay que recargar, y no hay riesgo de trabajar con una
copia del árbol que ya ha quedado desfasada. Vea
[Arquitectura](Architecture.es#live-sync) para saber cómo funciona por dentro.

### Quién está trabajando ahora <a id="whos-working-right-now"></a>

Quien haya cambiado algo en los últimos minutos aparece como un avatar
junto al menú de usuario, así que puede ver quién más está trabajando
activamente en el árbol.

![Otra persona pone una etiqueta a Jorge VI mientras usted lo está viendo: la etiqueta aparece en su pantalla sin recargar, y su avatar aparece junto al menú de usuario](images/working-together.gif)

## Mirar atrás: historial de ediciones <a id="looking-back-edit-history"></a>

Cada registro tiene un botón Historial. Ábralo para ver un registro de las
ediciones de ese registro (quién, cuándo, agregado/actualizado/eliminado),
de la más reciente a la más antigua. Haga clic en cualquier entrada para
ver una comparación antes/después campo por campo.

Los cambios en vivo le muestran las ediciones mientras ocurren; el
Historial le permite mirar atrás más tarde. Vea
[Modelo de datos y edición](Data-Model-and-Editing.es#viewing-edit-history)
para más detalles.

## Conversaciones y mensajes <a id="discussions-and-messages"></a>

Discuta un registro concreto con un clic y siga conversando en una ventana
flotante mientras navega. Nunca ocupa la página en la que estaba.

También puede abrir la vista Conversaciones y empezar una conversación desde
cero, vinculando las Personas, Fuentes, Citas y Repositorios de los que
depende una pregunta de investigación. Una conversación puede convertirse en
un verdadero punto de encuentro para una línea de investigación, no solo en
un hilo de comentarios.

Los mensajes privados funcionan igual, solo que sin vínculo con nada. Vea
[Mensajería](Messaging.es) para más detalles.

## Informes y exportaciones compartidos <a id="shared-reports-and-exports"></a>

Cuando alguien genera un informe o exporta el árbol, el archivo terminado
aparece donde todos pueden encontrarlo y descargarlo, no solo en la carpeta
de esa persona.

### Descargar un archivo <a id="downloading-a-file"></a>

Al hacer clic en Descargar, un aviso dentro de la aplicación lo confirma en
cuanto el guardado pasa al navegador o al sistema operativo. Esto ayuda en
el escritorio, donde el diálogo nativo de guardado que se abre puede pasar
desapercibido.

### Conservar el archivo en el árbol <a id="keeping-the-file-in-the-tree"></a>

Tras una descarga, Gramps Connect pregunta si conservar el archivo generado
como objeto en el árbol (**Guardar**, en verde) o no (**No
guardar**, sin color). Guardar, o simplemente cerrar el diálogo, es la
opción segura de forma predeterminada. En cualquier caso, el archivo se puede volver a
generar en un momento, así que la elección no tiene mucha importancia.

### Eliminar más tarde un elemento de Salida <a id="deleting-an-output-item-later"></a>

Cualquier elemento de Salida se puede eliminar en cualquier momento con el
botón **Eliminar** de la parte superior de su panel, el mismo que tienen
todas las demás vistas. Primero pide confirmación, y la nota de «omitidos»
de una exportación (véase más abajo) se elimina con él. Como con No guardar,
esto no se puede deshacer, pero el archivo siempre se puede volver a generar
a partir del árbol.

### Ver en lugar de descargar <a id="viewing-instead-of-downloading"></a>

La mayoría de los archivos generados, como cualquier otro objeto, pueden verse en el navegador con un botón Ver. Vea
[Modelo de datos y edición](Data-Model-and-Editing.es#whats-partially-editable-by-type)
para saber qué formatos.

### Los invitados y los miembros reciben el archivo directamente <a id="guests-and-members-get-the-file-directly"></a>

Guardar un archivo terminado en el árbol significa agregar un registro, y
eso no pueden hacerlo los invitados ni los miembros. Cuando uno de ellos
ejecuta un informe o una exportación, el archivo va directamente a sus
descargas, y el diálogo lo indica antes de empezar. El informe de un
invitado omite los registros privados, como hace el servidor con
cualquiera que no pueda verlos.

Igual que uno guardado, la descarga sobrevive a cambiar de página o a
cerrar la pestaña. Si la pestaña se cierra antes de que el archivo esté
listo, se descarga la próxima vez que esa persona abra Gramps Connect,
dentro de un día.

### Exportaciones que tuvieron que omitir algo <a id="exports-that-had-to-leave-something-out"></a>

Algunas exportaciones no pueden contener todo lo que hay en el árbol. La
exportación GEDCOM 7, por ejemplo, informa de los datos para los que GEDCOM
7 no tiene sitio. Cuando ocurre, un aviso amarillo «Exportación lista» lo
indica, y la lista completa se adjunta al archivo exportado como nota, de
modo que quien lo abra en la vista Salida vea lo que falta. Elegir No
guardar, o eliminar el elemento más tarde, elimina esa nota junto con el
archivo. Esto requiere gramps-web-api v3.23.0 o posterior. Para un archivo
que va directamente a las descargas (véase arriba), es el aviso el que
enumera lo que se omitió.

### Exportar una parte del árbol <a id="exporting-part-of-the-tree"></a>

**Árboles genealógicos → Exportar…** exporta a todas las personas del árbol,
salvo que elija otra cosa en **Miembros**:

- **Descendientes**: una persona y todos los que descienden de ella.
- **Descendientes y sus cónyuges**: lo mismo, más los cónyuges de cada
  descendiente.
- **Ascendientes**: una persona y todos sus ascendientes.
- **Personas que comparten un antepasado**: todos los emparentados con una
  persona por medio de un antepasado común.

Cada opción parte de una persona, que aparece en **A partir de**, y la
incluye. Al principio es su persona inicial; **Cambiar…** elige a otra. Son
las mismas opciones que ofrece la exportación de Gramps de escritorio para
la persona activa.

Elegir una de ellas activa también **Excluir los registros a los que nada
enlaza** en **Opciones**, de modo que el archivo contiene a las personas
elegidas con sus familias y solo los eventos, lugares, fuentes, notas y
objetos a los que enlazan. Sin ello, se exportarían igualmente todos los del
árbol. Desactívelo en Opciones si los quiere todos.

## Saber dónde está <a id="knowing-where-you-are"></a>

### Enlaces hechos para Gramps Web <a id="links-made-for-gramps-web"></a>

Los enlaces escritos para Gramps Web, como `https://su-sitio/media/O0123` o
`/person/I0044`, también funcionan aquí. Gramps Connect abre el registro con
ese ID de Gramps, después de que inicie sesión si hace falta. Esto incluye
los enlaces que guardó desde Gramps Web y los que escriben otras
herramientas, como la «Gramps URL» que Bifrost pone en los documentos de
Paperless.

Funciona con personas, familias, eventos, lugares, fuentes, citas,
repositorios, notas y objetos. Si el árbol no tiene ningún registro con ese
ID, un breve aviso lo indica y usted se queda en Inicio.
