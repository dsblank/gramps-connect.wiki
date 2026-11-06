<!-- translated-from-sha: cfc4aa624cab -->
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

Cuando otra persona corrige una fecha o añade a alguien, su pantalla se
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
ediciones de ese registro (quién, cuándo, añadido/actualizado/eliminado),
de la más reciente a la más antigua. Haga clic en cualquier entrada para
ver una comparación antes/después campo por campo.

Los cambios en vivo le muestran las ediciones mientras ocurren; el
Historial le permite mirar atrás más tarde. Vea
[Modelo de datos y edición](Data-Model-and-Editing.es#viewing-edit-history)
para más detalles.

## Discusiones y mensajes <a id="discussions-and-messages"></a>

Discuta un registro concreto con un clic y siga conversando en una ventana
flotante mientras navega. Nunca ocupa la página en la que estaba.

También puede abrir la vista Discusiones y empezar una discusión desde
cero, vinculando las Personas, Fuentes, Citas y Repositorios de los que
depende una pregunta de investigación. Una discusión puede convertirse en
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
como objeto multimedia en el árbol (**Guardar**, en verde) o no (**No
guardar**, sin color). Guardar, o simplemente cerrar el diálogo, es la
opción segura por defecto. En cualquier caso, el archivo se puede volver a
generar en un momento, así que la elección no tiene mucha importancia.

### Ver en lugar de descargar <a id="viewing-instead-of-downloading"></a>

La mayoría de los archivos generados, como cualquier otro objeto
multimedia, pueden verse en el navegador con un botón Ver. Vea
[Modelo de datos y edición](Data-Model-and-Editing.es#whats-partially-editable-by-type)
para saber qué formatos.

### Los invitados y los miembros reciben el archivo directamente <a id="guests-and-members-get-the-file-directly"></a>

Guardar un archivo terminado en el árbol significa añadir un registro, y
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
guardar elimina esa nota junto con el archivo. Esto requiere gramps-web-api
v3.23.0 o posterior. Para un archivo que va directamente a las descargas
(véase arriba), es el aviso el que enumera lo que se omitió.

## Saber dónde está <a id="knowing-where-you-are"></a>

### En qué árbol está <a id="which-tree-youre-in"></a>

La cabecera muestra el nombre del árbol activo junto al logotipo de Gramps
Connect. Si ha iniciado sesión en más de un árbol, o comparte una instancia
alojada con otros árboles familiares, siempre está claro cuál está viendo.

### Cuándo se ha actualizado la aplicación <a id="when-the-app-has-been-updated"></a>

En una instancia alojada, una pestaña abierta desde hace tiempo puede
acabar ejecutando una versión más antigua que la que sirve ahora el
servidor. Gramps Connect lo detecta y muestra una notificación descartable
«Actualización disponible» con un botón Recargar. Nunca recarga la página
por usted, ya que podría tener ediciones sin guardar abiertas.
