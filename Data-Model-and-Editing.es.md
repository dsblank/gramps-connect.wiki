<!-- translated-from-sha: 6f0128cb8368 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Data-Model-and-Editing) · [Deutsch](Data-Model-and-Editing.de) · [Français](Data-Model-and-Editing.fr) · [Nederlands](Data-Model-and-Editing.nl) · [简体中文](Data-Model-and-Editing.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Modelo de datos y edición

Gramps Connect trabaja con el mismo modelo de objetos que el propio
Gramps. Hay diez tipos de registro, cada uno con su propia vista de lista,
su propio cuadro de búsqueda (texto simple de forma predeterminada, o [GOQL](GOQL.es)
mediante una casilla) y su propio endpoint REST en `gramps-web-api`:

| Tipo | Vista de lista | Endpoint de consulta |
|---|---|---|
| Persona | Personas | `/api/people/query/` |
| Familia | Familias | `/api/families/query/` |
| Evento | Eventos | `/api/events/query/` |
| Lugar | Lugares | `/api/places/query/` |
| Repositorio | Repositorios | `/api/repositories/query/` |
| Fuente | Fuentes | `/api/sources/query/` |
| Cita | Citas | `/api/citations/query/` |
| Objeto | Objetos | `/api/media/query/` |
| Nota | Notas | `/api/notes/query/` |
| Etiqueta | Etiquetas | `/api/tags/query/` |

Como un árbol puede pasar libremente entre Gramps Desktop, gramps-web y
Gramps Connect (véase la
[Descripción general](Overview.es#part-of-the-gramps-family)), estos son
exactamente los tipos de registro y los campos que ya contienen Gramps XML
y GEDCOM: Gramps Connect no agrega ni quita ninguno.

## Navegación <a id="browsing"></a>

Elija un registro de una lista y todo lo relacionado con él (eventos,
familia, fotos, notas, fuentes) aparece a su lado. Haga clic en
cualquiera de ellos y sus propios detalles se abren debajo, mientras la
lista y su selección original permanecen donde estaban, por mucho que
profundice (véase [Búsqueda y filtros](Search-and-Filters.es#drilling-down-without-losing-your-place)).

### Marcar un registro <a id="bookmarking-a-record"></a>

La estrella junto al nombre de un registro lo agrega a los marcadores
compartidos de Gramps del árbol, que muestra **Ver → Marcadores**.
Cambiarla requiere permiso para editar el árbol (véase
[Búsqueda y filtros](Search-and-Filters.es#bookmarks)).

### Citas con formato <a id="formatted-citations"></a>

Una cita seleccionada empieza con **Cita con formato**: su fuente escrita como
referencia, con la página, la fecha y la confianza en la línea de abajo, tal como
imprime Gramps las notas finales de un informe. Una fuente muestra la primera línea
como **Fuente con formato**, y **Copiar** pone el texto en el portapapeles.

Los editores pueden elegir otra plantilla para las citas de una fuente con
**Plantilla**. Una cita copiada de un sitio web se puede pegar con **Pegar una
cita…** y dividirla en los campos de su fuente y de la cita. Todo lo relativo a cómo
se escriben las citas, incluidas las plantillas propias del árbol, está en la página
[Citas](Citations.es), que se abre con la (i) junto a Cita con formato.

### Las citas de un registro <a id="citations-on-a-record"></a>

**Citas**, en el panel junto a un registro, enumera sus propias citas y las de las
cosas que le pertenecen. En una persona son las de sus nombres, eventos, direcciones,
atributos, asociaciones, ordenanzas SUD y fotos. En una familia, las de sus eventos y
sus hijos. Es el mismo conjunto que muestra el gramplete de citas de Gramps de
escritorio.

Las citas se agrupan bajo su fuente, para que vea qué registros respaldan lo que sabe.
Las fuentes se ordenan por su repositorio y luego por título, y las que no tienen
repositorio van detrás. Dentro de cada fuente, las citas se ordenan por fecha y luego
por página, con las que no tienen fecha al final. La bibliografía de un gramplete usa el
mismo orden.

Cada cita muestra su página, su fecha y su confianza, salvo que sea Normal. Una que no
está en el propio registro dice dónde está, por ejemplo en un nacimiento de 1850, y ese
enlace abre el evento. El **−** que quita una cita solo está en las citas propias del
registro. Para quitar una de un evento, abra ese evento.

La sección empieza cerrada y solo muestra cuántas citas hay. Al abrirla se cargan. Se
queda abierta o cerrada para todos los registros que vea después, en este navegador, hasta
que la cambie.

### Citas agrupadas por repositorio <a id="citations-grouped-by-repository"></a>

Cuando alguna de las fuentes de un registro tiene repositorio, **Citas** muestra cada
repositorio como encabezado, con sus fuentes y las citas de estas debajo. Así es más fácil
ver dónde se conserva cada prueba y por qué las fuentes van en ese orden. Haga clic en el
nombre de un repositorio para abrirlo.

Una fuente solo figura bajo su primer repositorio, el que determina el orden. Las que no
tienen ninguno van al final, bajo **(sin repositorio)**. Si ninguna fuente del registro
tiene repositorio, la lista muestra solo fuentes y citas, sin encabezados.

### Otros repositorios de una fuente <a id="other-repositories-for-a-source"></a>

Cuando una fuente se conserva en más de un repositorio, una breve línea **También en:** bajo
su nombre enumera los demás. Por ejemplo, un libro que leyó una vez en una biblioteca y del
que ahora tiene un ejemplar puede figurar bajo su propio repositorio, con la biblioteca en
**También en:**. Haga clic en un nombre para abrir ese repositorio.

Para elegir bajo qué repositorio figura una fuente, ábrala y arrastre ese repositorio a lo alto
de su lista **Repositorios**. El primero es también el que nombra una cita con formato, así que
una buena costumbre es poner primero el archivo que conserva el original y después cualquier
editor (un servicio en línea que lo copió).

Cada evento de **Eventos** muestra un recuento de las citas y notas que tiene el propio evento,
como 2 citas y 1 nota. Las citas y notas del vínculo de la persona o la familia con él se
cuentan aparte, después de un 🔗. Otras filas, como las de hijos y asociaciones, muestran igual
los recuentos 🔗 de sus vínculos.

### De quién es un evento, en Referenciado por <a id="who-an-event-is-about-in-referenced-by"></a>

**Referenciado por**, en la parte inferior del panel junto a un registro, enumera los registros
que apuntan a él. Los eventos de esa lista nombran a las personas de las que tratan, después de su
tipo y su fecha, por ejemplo «Nacimiento: 1850 · Smith, John». Un evento de familia nombra a la
pareja, cada uno por su propio nombre. No se enumeran los testigos ni otros con un papel menor;
abra el evento para ver a todos.

Los nombres tardan un momento en aparecer: se buscan para todos los eventos de la lista a la vez,
cuando el resto del panel ya se ha cargado.

### Asociaciones en Referenciado por <a id="associations-in-referenced-by"></a>

Cuando alguien tiene una asociación con la persona que está viendo, aparece en **Referenciado por**
con la clase de asociación entre paréntesis, por ejemplo «Doe, Jane (Madrina)». Una asociación sin
descripción muestra solo el nombre.

### Relatos y expedientes en Referenciado por <a id="stories-and-case-files-in-referenced-by"></a>

Un [relato](Stories-and-Photos.es#life-stories) cuenta como que usa los eventos y las fotos de sus
diapositivas, y un expediente del [tablero de pruebas](Evidence-Board.es) como que usa todos los
registros fijados en él. Esos registros enumeran el relato o el expediente en **Referenciado por**, por
su título. Haga clic en él para abrirlo.

Eso evita también que se los trate como [sin usar](Search-and-Filters.es#finding-unused-records), y
sobrevive a una fusión. Si un registro de un tablero o de un relato se fusiona con otro, el tablero o el
relato muestra el que se conservó.

Un relato o un expediente hecho antes de que se agregara esto empieza a contar la próxima vez que se edita
y se guarda.

### Buscar en otros sitios web de genealogía <a id="searching-other-genealogy-websites"></a>

La página de una persona tiene un botón **Búsqueda externa** junto a Mapa, Cronograma y Gráficos, y también
la barra lateral de una persona en el [tablero de pruebas](Evidence-Board.es#searching-other-websites). Abre una
lista de sitios web, cada uno un enlace que abre en una pestaña nueva los resultados de búsqueda de ese sitio
para esta persona:

- colecciones de registros: FamilySearch, Ancestry, MyHeritage y
  Findmypast
- árboles compartidos: WikiTree, Geni y Geneanet
- tumbas: Find A Grave y BillionGraves
- libros y el resto de la web: búsquedas de texto completo en los libros
  escaneados de Internet Archive y HathiTrust (directorios, historias
  locales y familiares), y Google

Cada sitio indica si sus registros están abiertos a todos, requieren una
cuenta gratuita o una suscripción.

La parte superior de la ventana muestra lo que se va a buscar: el nombre y el apellido de la persona, los años
de nacimiento y defunción, y el lugar de nacimiento (o el de defunción si no hay lugar de nacimiento). Haga clic
en **Editar** para cambiar cualquiera de ellos solo para esta búsqueda, por ejemplo para probar otra grafía o
quitar un lugar erróneo. El registro de la persona no cambia. Al buscar, estos datos se envían al sitio en el
que hace clic, como parte del enlace.

**Personalizar…** le permite desactivar los sitios que no usa y agregar
los suyos. Un buscador personalizado es un nombre más una URL de búsqueda
con marcadores como `{{name_surname}}` o `{{birth_year}}`. Haga clic en
un marcador para insertarlo, y use **Probarlo con esta persona** para
comprobar el enlace antes de agregarlo. Los marcadores son los mismos que
los de Gramps Web, así que una URL personalizada de allí funciona aquí
sin cambios. Estas preferencias se guardan solo en su navegador, sin
compartirse con otros usuarios ni con otros dispositivos.

### Buscar por el nombre de casada u otro nombre <a id="searching-by-a-married-name-or-other-name"></a>

Los documentos enumeran a las personas con el nombre que tenían entonces, así que los de una mujer después de
casarse suelen estar con su nombre de casada. Cuando una persona tiene más de un nombre registrado (el de
nacimiento y el de casada, por ejemplo, o un alias), la ventana Búsqueda externa muestra cada uno como una ficha
encima de lo que se va a buscar, con el tipo de nombre. Haga clic en una ficha para buscar por ese nombre; todos
los enlaces pasan a usarlo, y los años y el lugar no cambian.

Solo se ofrecen los nombres registrados en la persona. Para buscar por un nombre de casada, agréguelo a la persona
como otro nombre con el tipo correspondiente. Sin eso, **Editar** le permite igualmente escribir cualquier apellido
para una búsqueda.

### La ventana Búsqueda externa <a id="the-external-search-window"></a>

Búsqueda externa se abre en una ventana flotante, como Conversaciones y los grampletes, y no en un diálogo que
bloquea la página. Sigue abierta mientras se mueve por la aplicación, así que puede tener a la vista los eventos y
las fuentes de la persona, o consultar a otra, mientras recorre los sitios. Arrástrela por su barra de título, cambie
su tamaño desde cualquier borde o esquina, y haga doble clic en el título para maximizarla. Se recuerdan su posición
y su tamaño.

Hay una sola ventana Búsqueda externa. Hacer clic en **Búsqueda externa** en la página de otra persona la cambia a esa
persona, y empieza de nuevo con sus propios datos. El botón **▾** la minimiza a una ficha en la parte inferior de la
pantalla, junto a los grampletes y conversaciones minimizados. Haga clic en la ficha para recuperarla.

### Sitios regionales sugeridos <a id="suggested-regional-sites"></a>

La lista principal solo tiene sitios que cubren todo el mundo.
**Personalizar…** también ofrece algunos regionales en **Sitios
sugeridos**: CompGen (Alemania), Open Archives (Países Bajos y Bélgica) y
los avisos familiares de Trove (Australia). **Agregar** coloca uno en la
lista junto a sus buscadores personalizados, y quitarlo de ahí hace que
vuelva a estar disponible para agregar.

## Edición <a id="editing"></a>

![Editar a Jorge VI en su formulario completo: abrir «Details», agregar un enlace web a Wikipedia y guardar; luego abrir «History», donde la entrada más reciente muestra el enlace agregado](images/editing.gif)

### Formularios de edición completos <a id="full-editing-forms"></a>

Al hacer clic en el botón de edición de cualquier registro se abre su
formulario de edición completo, para los datos propios del registro (un
nombre, una fecha, una descripción) o sus conexiones con otros registros:
por ejemplo, la relación exacta de un hijo con sus padres.

### Vínculos rápidos con «+» y «−» <a id="quick-links-with--and-"></a>

Para los cambios pequeños de cada día, los botones «+» y «−» son un atajo: adjunte una cita, una foto o una persona sin
abrir un formulario completo, o quite una que ya está vinculada. Solo cambian con qué está conectado un registro, no los
datos propios del registro.

El «+» de cada sección está justo al lado de su encabezado (pase el ratón
por encima para ver qué agrega, por ejemplo «Agregar un hijo»), así que un
registro con secciones casi vacías sigue siendo compacto. Las etiquetas
también se muestran en la línea de su encabezado, junto a su propio «+».

### Crear un registro nuevo desde «+» <a id="creating-a-new-record-from-"></a>

Cuando lo que quiere agregar aún no está en el árbol, el botón **Crear** del diálogo de «+» lo crea. En las Notas de una
persona, haga clic en «+» y luego en **Crear nota**: se abre un diálogo de nota nueva y, cuando la guarda, se agrega a
las notas de esa persona, todo en un paso. Lo mismo sirve para citas, eventos, personas (asociaciones, hijos, padres y
participantes de un evento), familias, lugares (incluidos los contenedores), fuentes, repositorios y etiquetas. En
Etiquetas, lo que haya escrito en el cuadro de búsqueda pasa a ser el nombre de la etiqueta nueva.

En Objetos, el botón es **Subir archivos**. Los archivos que elija se suben y se agregan juntos al registro.

Crear necesita permiso para agregar registros, además del de editar el registro en el que está. Sin él, «+» solo ofrece
los que ya existen.

El registro nuevo se guarda primero y luego se vincula, en dos cambios aparte, así que cada uno figura por separado en el
Historial y se puede deshacer por separado. Si falla el vínculo, el registro nuevo queda guardado igualmente y un mensaje
lo dice; búsquelo en su lista y agréguelo con «+».

### Duplicar una fuente o una cita <a id="duplicating-a-source-or-citation"></a>

Cuando varias fuentes solo se diferencian en uno o dos detalles, como los libros de registro de un mismo archivo que abarcan
años distintos, abra una y haga clic en **Duplicar**, junto a **Editar**. Se abre un formulario de fuente nueva con todo ya
relleno: el título, el autor, los repositorios con sus números de catálogo, las notas, los objetos y las etiquetas. Cambie lo
que sea distinto (por ejemplo, las fechas del título y el número de catálogo) y guarde. Después va directamente a la fuente
nueva.

Con las citas funciona igual: una cita duplicada conserva su fuente, su página, su fecha, su confianza, sus atributos y sus
etiquetas. Sus notas y objetos empiezan vacíos, porque la nota de una cita suele ser la transcripción de esa página y sus
objetos la imagen de ella, que no corresponden a la página nueva. Agregue la transcripción y la imagen de la página nueva, o
elija una nota existente en **Reciente** si de verdad quiere compartirla.

La copia recibe su propio ID de Gramps cuando la guarda. Las notas y los objetos de una fuente se vinculan a la copia, no se
copian, así que los dos registros comparten la misma nota. No se guarda nada hasta que hace clic en **Guardar**, y el registro
nuevo se puede deshacer desde el Historial como cualquier otro cambio. Duplicar necesita permiso para agregar registros.

### Elegir un tipo <a id="choosing-a-type"></a>

El campo **Tipo** de un lugar, un evento, una nota, un repositorio o un atributo es un cuadro en el que se elige o se escribe,
marcado con la misma flecha arriba y abajo que los demás desplegables. Al hacer clic se enumeran los tipos incorporados de Gramps
(País, Estado, Condado, Ciudad, … en un lugar) y luego los personalizados que ya se usan en este árbol, en **Se usan en este
árbol**. Escribir reduce la lista, y lo que no está en ella se guarda como un tipo personalizado nuevo.

Al salir del campo, una grafía que solo se diferencia en las mayúsculas o los espacios se ajusta a la existente, así que «condado»
pasa a ser «Condado» y no un segundo tipo casi duplicado. Los cuadros Tipo de la pantalla de confirmación de la búsqueda en
Wikidata funcionan igual.

El tipo de un atributo funciona también así. Personas, familias, eventos y objetos comparten los tipos de atributo incorporados de
Gramps (Edad, Causa, Apodo, Ocupación, …), y **Se usan en este árbol** enumera solo los personalizados que ya se usan en esa clase de
registro. Las fuentes y las citas tienen sus propios tipos de atributo.

### Agregar eventos a una persona o familia <a id="adding-events-to-a-person-or-family"></a>

En el diálogo **Editar** de una persona o una familia, abra **Detalles** y baje hasta **Eventos**. Haga clic en **+ Nuevo evento** para
crear uno, como una graduación o una ocupación, o busque en el cuadro para vincular uno que ya está en el árbol, como un censo
compartido con otras personas.

Cada evento de la lista tiene un desplegable **Papel** que muestra cómo participó esta persona o familia. Un evento nuevo empieza como
**Primario** en una persona (es su propio evento) y como **Familia** en una familia, que es lo que querrá casi siempre. Cámbielo en esa
fila, por ejemplo a **Testigo** o **Informador**, cuando vincule a alguien al evento de otra persona. El papel se puede cambiar igual en
los eventos agregados antes.

### Escribir una fecha <a id="typing-a-date"></a>

Cada cuadro de fecha tiene un campo de texto donde puede escribir la fecha como la escribiría a mano. Haga clic en la **(i)** de al lado
para ver un breve recordatorio de lo que entiende.

- **Un día, un mes o un año:** `1850`, `ene 1850`, `12 ene 1850`, `12 de enero de 1850`. La forma `1850-01-12` siempre funciona.
- **Solo con números,** como `12/1/1850`: se leen en el formato de fecha de su árbol (establecido en Preferencias), así que compruebe que el
  día y el mes salieron como quería.
- **Sin seguridad:** hacia 1850, estimado 1850, calculado 1850.
- **Solo por un lado:** antes de 1850, después de 1850.
- **Un intervalo:** `entre 1840 y 1850` significa en algún momento de ese período; `de 1840 a 1850`, todo el tiempo, como una residencia.
- **Una fecha doble:** `1745/6` es para una fecha que entonces se contaba como 1745 y hoy como 1746.
- **Otro calendario:** agréguelo entre paréntesis, como en `12 ene 1850 (juliano)`. Las fechas hebreas, republicanas francesas, islámicas y
  persas funcionan igual.
- **Antes del año 1:** 44 a. C.

Las palabras son las del idioma en que usa la aplicación, así que con ella en alemán escribiría `um 1850` para «hacia 1850». Un texto que no se
puede leer como fecha, como `primavera de 1850` o `1850 o 1851`, no se rechaza: se conserva exactamente como lo escribió, como una fecha de solo
texto.
El botón **»** junto al cuadro abre todos los detalles de la fecha, incluidos el calendario, la calidad y un texto aparte.

### Los eventos por orden de fecha <a id="events-listed-by-date"></a>

En **Eventos**, en el panel junto a una persona o una familia, los eventos se enumeran por fecha, primero el más antiguo, sea cual sea el orden en
que se agregaron. Un bautismo agregado después de una defunción aparece igualmente antes que ella.

Un evento sin fecha se queda donde está en la lista, entre los fechados que lo rodean. Las fechas iguales conservan el orden en que se agregaron.
Esto solo cambia cómo se muestra la lista: el orden guardado en el árbol, que Gramps muestra en su propia pestaña Eventos, no cambia.

Debajo de cada evento están su descripción y su lugar, si los tiene, para que distinga varios censos u ocupaciones sin abrir cada uno. El lugar se
escribe en el [formato de lugar](Administration-and-Settings.es) que usa el árbol, con el nombre que tenía en la época del evento.

Haga clic en el encabezado **Eventos** para cerrar la lista, y otra vez para abrirla. El número junto al encabezado es cuántos eventos hay. La
aplicación recuerda si la dejó abierta o cerrada, para todas las personas y familias.

### Agregar asociaciones <a id="adding-associations"></a>

Las **Asociaciones** vinculan a una persona con alguien que no es de la familia pero fue importante para ella, como un padrino, un maestro o un socio.
Están en la misma sección **Detalles** del diálogo **Editar** de una persona, debajo de los enlaces web. Busque a la otra persona, o haga clic en
**+ Nueva persona** si aún no está en el árbol.

Cada asociación tiene entonces en su fila su propio cuadro **Parentesco**. Escriba cómo están conectadas las dos personas, por ejemplo «Padrino». Es
texto libre, y puede cambiarlo después de la misma manera.

### Agregar padres, parejas e hijos desde una persona <a id="adding-parents-partners-and-children-from-a-person"></a>

La página de una persona le permite agregar a su familia directamente, sin crear antes un registro de familia.

En **Padres**, alguien que aún no los tiene muestra **Agregar un padre** y **Agregar una madre**. Cada opción le permite elegir a alguien que ya está
en el árbol o crear una persona nueva (un padre nuevo empieza como hombre, una madre nueva como mujer). La familia que los une se crea por usted, con
esta persona como hijo o hija. Cuando ya está uno de los padres, el hueco del otro aparece a su lado, y completa esa misma familia. El **−** junto a un
padre o una madre saca a esta persona de los hijos de esa familia; la familia y los padres siguen en el árbol. Una persona que es hijo o hija en más de
una familia (adoptiva, de un padrastro, de acogida) muestra a los padres de cada una, con las mismas opciones.

El **+** junto a **Familias** ofrece:

- **Agregar una pareja…**: alguien del árbol o una persona nueva. Forman juntos una familia nueva, como padre y madre según sus géneros; el diálogo
  **Editar** de la familia puede intercambiarlos.
- **Agregar un hijo o hija…**: alguien del árbol o una persona nueva. **Con** elige a la familia de qué pareja se une, o **Nadie más todavía** para una
  familia nueva con esta persona como único progenitor por ahora.
- **Agregar a una familia existente…**: elige un registro de familia que ya está en el árbol, o crea uno en el editor de familias completo, como hace
  Gramps.

Los hijos de cada familia se enumeran debajo de ella.

Cada una de estas acciones es un solo cambio que puede deshacer desde el **Historial** del registro. Al crear antes una persona nueva se guarda esa
persona y luego se agrega, así que son dos cambios.

### Agregar hijos a una familia <a id="adding-children-to-a-family"></a>

En el diálogo **Editar** de una familia, la lista **Hijos** está debajo del padre y la madre. Busque a un hijo que ya está en el árbol, o haga clic en
**+ Nueva persona** para agregar uno nuevo.

Un hijo se agrega como de **Nacimiento** de ambos padres. Bajo el nombre de cada uno hay desplegables **Padre** y **Madre**. Cambie cualquiera de ellos
en un hijo adoptado, un hijastro, un hijo en acogida o apadrinado, por ejemplo **Nacimiento** para la madre e **Hijastro** para el padre.

### Citar el vínculo entre padres e hijos <a id="citing-a-parent-and-child-relationship"></a>

Una cita puede decir cómo sabe que una persona es hijo o hija de una familia, y si es por nacimiento, por adopción o de otra manera. En Gramps esta
prueba pertenece a la relación, no al hijo ni a la familia.

Haga clic en un hijo en **Hijos**, en la página de una familia, o en una familia en **Padres**, en la página de una persona. El panel inferior empieza
entonces con la relación misma, por ejemplo **Mary Smith** como hija de **John Smith y Anne Jones**, su tipo (Nacimiento, Adoptado, ...) y **Editar la
relación**. Las citas y notas que ya tenga la relación se enumeran debajo; una sin ninguna ocupa una sola línea.

**Editar la relación**, o el botón 🔗 de la fila, abre el diálogo descrito en [Editar una relación](#editing-a-relationship), donde establece el tipo y
agrega o quita sus citas y notas. Al guardar cambia la familia, así que se puede deshacer desde el Historial de la familia.

### Editar una relación <a id="editing-a-relationship"></a>

Una relación (un hijo en una familia, el papel de una persona en un evento, una asociación, una persona en una foto) se edita en un solo diálogo: ábralo
con **Editar la relación** en el panel inferior o con el botón 🔗 de la fila.

Arriba están los campos propios de la relación: Nacimiento o Adoptado para cada uno de los padres, el papel en un evento, la descripción de una
asociación o la región de una foto. Debajo están **Citas de esta relación** y **Notas de esta relación** y, en eventos y fotos, los **Atributos** de la
relación. Use **+** para agregar una cita o una nota existente, crear una nueva o pegar una cita, y **−** para quitar una.

No se guarda nada hasta que hace clic en **Guardar**, y entonces todo lo que cambió se guarda junto, como un solo cambio que se puede deshacer desde el
Historial del registro. Una cita o una nota que crea desde el diálogo se guarda como registro propio cuando la guarda; solo agregarla a la relación espera
a **Guardar**. **Cancelar** pregunta antes de descartar los cambios.

### Citar una asociación <a id="citing-an-association"></a>

Las asociaciones funcionan igual. Haga clic en una persona en **Asociaciones** o, en la página de la otra persona, en quien figura en **Referenciado
por**. El panel inferior empieza con la asociación de **Jane Doe** con **John Doe**, su descripción y las citas y notas que tenga. **Editar la relación**
cambia la descripción y sus citas y notas (véase [Editar una relación](#editing-a-relationship)). Los cambios se guardan en la persona que tiene la
asociación, y se pueden deshacer desde su Historial.

### El papel de una persona en un evento <a id="a-persons-part-in-an-event"></a>

Cada persona o familia de un evento tiene un papel, como **Testigo** o **Padrino**, y puede tener citas, notas y atributos propios. Por ejemplo, una
partida de bautismo se puede citar como prueba de que alguien fue padrino en él. Un atributo común es la **Edad** de la persona en el evento, que suelen
traer las importaciones GEDCOM. Pertenecen al papel de esa persona en el evento, no a la persona ni al evento.

Haga clic en un evento en **Eventos**, en la página de una persona o una familia, o en una persona o una familia en **Participantes**, en la página de un
evento. El panel inferior empieza con el papel de **Mary Smith** en **Bautismo: 1890**. Las citas, notas y atributos de esa participación se enumeran
debajo; la mayoría no tiene, así que sigue directamente el propio evento.

**Editar la relación**, o el botón 🔗 de la fila, abre el papel junto con sus citas, notas y atributos (véase
[Editar una relación](#editing-a-relationship)).

Los cambios se guardan en la persona o la familia, y se pueden deshacer desde su Historial.

### Ordenar a los hijos <a id="putting-children-in-order"></a>

Los hijos de una familia se conservan en el orden en que figuran, normalmente del mayor al menor. Los nuevos se agregan al final, así que puede que haya
que mover a uno agregado después. En la página de una familia, en **Hijos** en el panel de al lado, arrastre a un hijo por el tirador (⋮⋮) de la izquierda
de su fila y suéltelo en su sitio. Cada movimiento se guarda enseguida y se puede deshacer desde el Historial de la familia.

El diálogo **Editar** de la familia tiene los mismos tiradores en su lista **Hijos**; ahí el nuevo orden se conserva al **Guardar**. Un hijo conserva sus
relaciones con el **Padre** y la **Madre** al moverlo.

### Arrastrar para reordenar <a id="dragging-to-reorder"></a>

Las listas en las que importa el orden (las fotos y notas de un registro, los hijos de una familia, los lugares contenedores de un lugar, los repositorios
de una fuente, esas mismas listas en los diálogos de edición, las notas y citas de un registro en su diálogo de edición, y las diapositivas de un relato y
las fotos de cada una) muestran un tirador (⋮⋮) a la izquierda de cada fila cuando puede editar y hay más de una. Arrastre el tirador arriba o abajo y
suelte la fila donde corresponda; el resto de la fila sigue funcionando como antes, así que hacer clic en un nombre lo abre igualmente.

También funciona con el dedo en un teléfono o una tableta. Con el teclado, llegue a un tirador con Tab, pulse Espacio para tomar la fila, muévala con las
flechas y pulse Espacio otra vez para soltarla (Escape la devuelve a su sitio).

En el panel junto a un registro, el nuevo orden se guarda en cuanto suelta, como un solo cambio que puede deshacer desde el Historial del registro. Si
mientras tanto otra persona cambió la lista, la fila vuelve a su sitio y se le pide que recargue.

### Ordenar notas y citas <a id="ordering-notes-and-citations"></a>

Las **Notas** y las **Citas** de un registro se conservan en el orden en que figuran, que es en el que las imprimen los informes y las exportaciones de
Gramps. En cualquier diálogo de edición (de una persona, una familia, un evento, un lugar, etcétera), arrastre una nota o una cita por su tirador (⋮⋮) para
moverla. El nuevo orden se conserva al **Guardar**.

Las notas también se pueden reordenar en el panel junto a un registro, en **Notas**, **Conversaciones** y **Relatos**. Cada lista se reordena por su cuenta, y
cada movimiento se guarda en cuanto suelta, como en Hijos y Objetos. Las citas no se pueden reordenar en el panel, porque ahí se agrupan por fuente y se
muestran también las de los eventos y nombres del registro, así que esa lista no está en el orden guardado.

Un campo **Etiquetas** no tiene tiradores: las etiquetas de un registro se enumeran siempre en el orden de etiquetas (véase más abajo).

### Ordenar las etiquetas <a id="ordering-tags"></a>

Cuando un registro tiene varias etiquetas, gana la que está más alta en la lista de etiquetas, por ejemplo para el color del registro en los diagramas. En el
diálogo **Editar** de una etiqueta, en **Detalles**, **Prioridad de orden** enumera todas las etiquetas en ese orden, con la que está editando resaltada.
Arrástrela arriba o abajo por su tirador (⋮⋮) hasta donde corresponda y luego elija **Guardar**.

Cada fila muestra el número de la etiqueta (la «prioridad» de Gramps; 0 es la más alta). Varias pueden compartir un número, y entonces se enumeran por nombre.
En cuanto mueve una, todas se vuelven a numerar 0, 1, 2, … en el nuevo orden, y una fila cuyo número cambia muestra el anterior y el nuevo, por ejemplo
«5 → 1». Así las numera también el diálogo de Gramps para organizar etiquetas.

La etiqueta y todas las que cambian de número se guardan juntas como un solo cambio, que se puede deshacer en un paso desde el Historial. Si mientras tanto otra
persona cambió una de esas etiquetas, no se guarda nada y se le pide que lo intente de nuevo. Editar solo el nombre o el color de una, sin moverla, no toca las
demás. Una etiqueta nueva va al final de la lista salvo que la mueva. Solo los editores pueden cambiar el orden.

## Lo que hoy es totalmente editable <a id="whats-fully-editable-today"></a>

Los registros de **Persona** y **Familia** son los más completos, con una
excepción notable: las ordenanzas SUD son totalmente de solo lectura, sin
editar, agregar ni desvincular.

### Lugar <a id="place"></a>

Se pueden editar todos los campos de un lugar, tanto en el editor de lugares completo como en el más pequeño que se abre desde el campo Lugar de un evento.

#### Lugares contenedores desde Wikidata <a id="enclosing-places-from-wikidata"></a>

La jerarquía de lugares contenedores de un lugar puede rellenarse con una búsqueda en Wikidata: busque por nombre, confirme una coincidencia, y se crea o vincula
la cadena ciudad/condado/estado/país, cada nivel con sus propias coordenadas. Para la historia con fechas (un lugar que pasó de un distrito a otro), véase la
sección siguiente. También puede editar la jerarquía a mano.

#### Historia con fechas de GOV <a id="dated-history-from-gov"></a>

Para los lugares de Europa central, **Consultar en GOV…** (junto a **Consultar en Wikidata…** en el editor de un lugar guardado) trae la historia del lugar desde GOV,
el Geschichtliches Orts-Verzeichnis del Verein für Computergenealogie: cómo se llamaba en cada época y en qué distritos, provincias y países estaba, con las fechas.
Ohlau, por ejemplo, estuvo en Kreis Ohlau hasta el 30 de septiembre de 1932, un año en Kreis Brieg y luego otra vez en Kreis Ohlau.

Busque por nombre, o pegue un enlace o un identificador de GOV. Si el lugar ya enlaza con GOV o Wikidata, su registro de GOV figura el primero. Las poblaciones y los
distritos van antes que los registros eclesiásticos y judiciales, y los lugares cercanos al que está editando van primero, con la distancia de cada uno. Al elegir uno se
lee su historia de GOV (unos segundos en un lugar normal).

Entonces ve todos los lugares que GOV tiene por encima de este, primero los más altos, con los otros nombres de cada uno y los años en que formó parte de cada uno de los
demás. Los que ya están en su árbol aparecen marcados; uno que solo coincide por el nombre es una **Posible coincidencia**, que puede rechazar. **Omitir** descarta un lugar
que no quiere conservar, y vincula directamente los que lo rodean en los años en que existían los dos vínculos. Las ciudades, los pueblos y los distritos, provincias y países
en que estaban se incluyen siempre; los lugares eclesiásticos, los distritos judiciales y los registros civiles se pueden agregar con las casillas. Las traducciones de los
nombres de lugares grandes (Alemania en danés o en ruso) se omiten, pero se conservan los nombres en los idiomas de sus formatos de lugar, en los propios de la zona y
cualquiera que tenga fechas.

**Agregar al árbol** agrega los lugares nuevos, con sus vínculos fechados, otros nombres, coordenadas y un enlace a su página de GOV, como un solo cambio. Los que ya están en
su árbol solo reciben lo que les falta: no se cambia ni se quita nada de lo que tienen, y un vínculo sin fecha al mismo lugar recibe las fechas de GOV. El lugar que está
editando recibe lo suyo en el editor, para guardarlo o cancelarlo como siempre. Un aviso con **Deshacer** retira el cambio entero, y también su entrada en el **Historial**.

GOV comparte sus datos con la [licencia CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Cada lugar al que agrega algo recibe una cita de una fuente
«GOV – Geschichtliches Orts-Verzeichnis», cuya nota da la licencia. Si transmite estos datos, reconozca a GOV y conserve en ellos esa licencia.

#### Editar a mano los lugares contenedores <a id="editing-enclosing-places-by-hand"></a>

La lista **Lugares contenedores** de un lugar, en el panel lateral, se puede editar directamente. Haga clic en **+** y elija un lugar. Si ya tiene uno, elija dónde va el
nuevo: **entre** este lugar y uno existente, lo que agrega un nivel (una ciudad dentro de un estado pasa a ser una ciudad dentro de un condado dentro de ese estado, y el
condado se pone dentro del estado por usted), o **como otro lugar contenedor** junto a los actuales.

Cada fila tiene su propio **−** para quitarlo, lo que no elimina el lugar contenedor. Uno al que no le queda ninguno pasa a ser de nivel superior. El botón **📅** establece
cuándo estuvo este lugar dentro de aquel («de 1820 a 1850»), para lugares cuyos límites cambiaron con el tiempo. Cuando hay más de uno, arrástrelos por sus tiradores (⋮⋮) para
reordenarlos. Los títulos usan el primero cuya fecha encaja, y uno sin fecha encaja siempre.

Un lugar no se puede poner dentro de sí mismo ni dentro de uno que ya está en él. Si el título de un lugar aún seguía su nombre y su jerarquía, se vuelve a construir para la nueva.
Uno que escribió usted se conserva. También se actualizan los de más abajo cuyos títulos se construyeron a partir de la jerarquía (véase
[Títulos dentro de un lugar renombrado](#titles-inside-a-renamed-place)).

#### Jerarquía de lugares <a id="place-hierarchy"></a>

Cuando un lugar está a más de un nivel de profundidad, el panel lateral muestra un árbol **Jerarquía de lugares** encima de la lista **Lugares contenedores**. Va del lugar superior
hasta este, con una sangría por nivel y el tipo de cada uno junto a su nombre, para que compruebe de un vistazo toda una cadena como país, estado, condado, ciudad.

Haga clic en cualquier nivel para abrir ese lugar, y así subir por la jerarquía clic a clic. El árbol sigue el primer lugar contenedor de cada nivel. Uno con más de uno muestra aquí solo
esa primera rama, y la lista completa sigue en **Lugares contenedores**, debajo.

#### Los lugares como jerarquía <a id="places-as-a-hierarchy"></a>

La lista de lugares también se puede mostrar como jerarquía, como las carpetas de un administrador de archivos. Cambie con los botones de arriba a la derecha de la lista: **Mostrar como
jerarquía** o **Mostrar como lista**. La lista sigue siendo lo predeterminado, y su elección se recuerda en este navegador.

Un lugar que contiene otros se muestra como carpeta. El árbol de la izquierda empieza por los de nivel superior (países, por ejemplo, y luego estados y condados) y enumera todos: primero
los lugares sueltos, cada uno con un marcador, y luego las carpetas. Los mosaicos siguen el mismo orden. Haga clic en una carpeta para abrirla, o en un lugar suelto para verlo entre los que
tiene al lado. Un nivel con muchísimos lugares sueltos enumera los 200 primeros y una fila de más lugares que abre la carpeta.
Arrastre la línea entre el árbol y los mosaicos para hacer el árbol más ancho o más estrecho, y haga doble clic en ella para devolverla a su sitio. El propio lugar va el primero dentro,
marcado como «Este lugar», seguido de los que contiene. Los que tienen lugares propios son otra vez carpetas, y los demás son mosaicos con un pequeño mapa de dónde está cada uno (cuando tiene
coordenadas). La ruta de navegación de arriba lleva de vuelta hacia arriba.

Al hacer clic en el mosaico de un lugar se muestra en el panel lateral, igual que al hacer clic en una fila de la lista. Abrir una carpeta también muestra ahí ese lugar.

Para elegir varios lugares, por ejemplo dos para fusionarlos, mantenga pulsada Ctrl (Cmd en un Mac) y haga clic en cada uno. También funciona con las carpetas, en los mosaicos y en el árbol: con
Ctrl pulsada, una carpeta se agrega a la selección en lugar de abrirse. Mayús+clic elige una serie de mosaicos, como en la lista.

Un lugar que está dentro de más de uno (un pueblo en un condado hasta 1850 y en otro después) figura bajo cada uno, con las fechas de ese vínculo debajo de su nombre.

Una búsqueda conserva la jerarquía: los lugares que coinciden se muestran dentro de los que los contienen, y el árbol se abre hasta ellos. Los contenedores que no coinciden aparecen atenuados, porque
solo están ahí para mostrar dónde están las coincidencias. Borre la búsqueda para volver a ver todos.

Si un lugar está guardado dentro de otro que está dentro de él (un bucle), figura en el nivel superior, señalado como tal, para que lo encuentre y corrija sus lugares contenedores. Si la mayoría de sus
lugares aún no están dentro de ningún otro, el árbol lo dice. Agregar lugares contenedores a mano, o con la búsqueda en Wikidata, va formando el árbol.

Cuando el lugar abierto contiene lugares con coordenadas, un mapa encima de los mosaicos muestra un marcador para cada uno (véase [Mapas](Maps.es#a-map-of-the-places-inside-a-place)).

#### Los lugares tal como eran en un año <a id="places-as-they-were-in-a-year"></a>

Los lugares cambian de nombre y pasan a otros condados y países. El control deslizante de encima de los mosaicos muestra la jerarquía tal como era: arrástrelo, o active a su lado **Seleccionar intervalo**.
Con los dos extremos juntos muestra un año («1900»); sepárelos para un intervalo de años («1900–1950»). La jerarquía cambia cuando suelta el control, o a medida que lo mueve con las flechas del teclado.
Desactive **Seleccionar intervalo** para volver a ver todos los lugares en cualquier fecha.

Cada lugar figura entonces solo dentro de los lugares en los que estaba en esos años, y con el nombre que tenía. La ciudad de Ohlau, en Prusia hasta 1945, y Oława, en Polonia desde 1945, figura bajo Prusia en
1900, bajo Polonia en 1960 y bajo las dos en 1900–1950. En un intervalo, un lugar muestra el nombre que tenía al final, con los otros que tuvo en esos años detrás, en gris: «Oława (Ohlau)». Donde un lugar
tenía nombres en varios idiomas, usa el del formato de lugar elegido en los ajustes, como los títulos de lugar. Para que funcione, establezca el idioma de cada nombre en el editor de lugares.

Los nombres y los lugares contenedores sin fecha cuentan siempre. «Antes de 1945» y «desde 1945» llegan hacia atrás o hacia delante sin límite; un año solo («1945») abarca todo ese año. Un nombre fechado «hacia
1850» (o estimado) cuenta en los años a cada lado que indica **Alcance de las fechas «hacia»** en los ajustes: 50 de forma predeterminada, como en Gramps, es decir, de 1800 a 1900. Redúzcalo ahí si sus fechas
«hacia» son más precisas.

Los lugares con un hueco en esos años se reúnen además en una carpeta arriba del todo, que indica que en 1900, por ejemplo, les falta un nombre o un lugar contenedor: uno sin nombre en esos años (Gramps escribiría
«?» en su título), o uno que está dentro de otros, pero entonces en ninguno. Cada mosaico dice cuál de las dos cosas. Es una forma rápida de encontrar una fecha que falta o está mal escrita.

Hay quien fecha a propósito un lugar contenedor el «1 de enero de 1», para que nunca encaje con una fecha real y quede fuera del título del lugar, como en Gramps: Harvard bajo Cambridge pero titulado solo «Harvard»,
o los océanos reunidos bajo un lugar «Oceans». Cualquier fecha así, del año 1 o anterior, cuenta aquí como siempre vigente: el lugar sigue dentro de aquel todos los años, no cuenta como hueco y no estira el control
deslizante hasta el año 1. Su título lo sigue omitiendo. Para agrupar lugares (y no ocultar uno de un título), una [carpeta de etiqueta](#tag-folders) hace lo mismo sin un lugar ni una fecha inventados.

Mientras **Seleccionar intervalo** está activado, mover un lugar registra un cambio de límites a partir de una fecha (véase [Registrar un cambio de límites](#recording-a-boundary-change)). **Nuevo lugar aquí** está
desactivado entonces. Los años del control se recuerdan, igual que la carpeta abierta.

#### Mover lugares en la jerarquía <a id="moving-places-in-the-hierarchy"></a>

Arrastre lugares para moverlos: seleccione uno o varios mosaicos (Ctrl/Cmd+clic) y arrástrelos al mosaico de otro lugar (una carpeta, o un lugar suelto, que entonces pasa a ser carpeta), a un lugar del árbol de la
izquierda o a uno de la ruta de navegación de encima de los mosaicos. Suéltelos en **Lugares** para que sean de nivel superior. Deténgase un momento sobre un lugar cerrado del árbol y se abre, para que pueda soltar
más abajo.

Mover cambia el lugar contenedor de cada uno: aquel en el que se mostraba se reemplaza por aquel en el que lo soltó, y se conservan las fechas de ese vínculo. Los demás en los que también está no cambian. Mantenga
pulsada Ctrl (Cmd en un Mac) al soltar para dejarlo donde está y agregar el nuevo como otro lugar contenedor.

**Mover a un lugar…**, encima de los mosaicos, hace lo mismo sin arrastrar: elija el lugar en una búsqueda, o el nivel superior. **Nuevo lugar aquí** abre el editor de un lugar nuevo ya dentro del abierto.

Un movimiento es un solo cambio, por muchos lugares que mueva, con un **Deshacer** justo después. Un lugar no se puede mover dentro de sí mismo, ni dentro de uno que está en él.

Los títulos siguen el movimiento. Un lugar movido cuyo título se construyó a partir de la jerarquía, está en blanco o es solo su nombre recibe uno construido con su nuevo sitio, salvo que su nombre ya enumere sus
lugares, como suelen hacer los nombres importados («17 Bruton St., London, England»); ese se deja como está para no repetirlo. Por debajo de los lugares movidos también se reconstruyen los títulos hechos a partir de la
jerarquía (mueva un condado, y los de sus pueblos nombran el nuevo estado); ahí no se tocan los que escribió usted, los que están en blanco ni los que son solo el nombre. El aviso dice cuántos títulos de más abajo se
actualizaron, y Deshacer los devuelve también.
Mover necesita derechos de editor o superiores. También puede cambiar a qué pertenece un lugar en la lista **Lugares contenedores** de su panel lateral.

#### Carpetas de etiqueta <a id="tag-folders"></a>

Algunos grupos de lugares no son geográficos: los océanos, los lugares que ya no existen, los de un estudio de un apellido, los que quedan por comprobar. Para tenerlos juntos sin un lugar «Oceans» inventado donde
ponerlos, use una etiqueta cuyo nombre empiece por **Places:** («Places: Oceans»). Cada una es una carpeta en lo alto de la jerarquía, con el nombre del resto de la etiqueta («Oceans»), que contiene todos los lugares
con ella. Cree la etiqueta en el panel lateral de un lugar (**Etiquetas**, y luego **+**) o en la lista de etiquetas.

Arrastre lugares a una carpeta de etiqueta para ponerles su etiqueta. Eso no los saca de los lugares en que están: uno dentro de un condado, y en la carpeta de los pendientes de comprobar, figura en los dos. Arrastre un
lugar fuera de una carpeta de etiqueta (a otro lugar, o a **Lugares**) para quitársela, y **Nuevo lugar aquí** dentro de una crea un lugar con esa etiqueta. Cada acción es un solo cambio con un **Deshacer**.

Una carpeta de etiqueta vale en cualquier fecha, así que se queda cuando **Seleccionar intervalo** está activado, pero estar en una no cuenta como estar dentro de un lugar: uno que está en una carpeta de etiqueta y en
ningún lugar en esos años sigue figurando entre los que les falta uno. Las etiquetas nunca cambian el título de un lugar. En Gramps de escritorio están esas mismas etiquetas para filtrar la vista Lugares.

#### Registrar un cambio de límites <a id="recording-a-boundary-change"></a>

Las fronteras se mueven: Holanda se dividió en Holanda Septentrional y Holanda Meridional en 1840, un condado se parte en varios, el Gran Londres absorbió partes de Middlesex, Kent, Surrey y Essex en 1965. El lugar
contenedor de cada pueblo cambia en una fecha, y antes la única forma de registrarlo era editar los pueblos uno por uno.

Un movimiento con fecha lo hace para muchos lugares a la vez. Active **Seleccionar intervalo**, abra el lugar antiguo, seleccione los pueblos que cambiaron (Ctrl/Cmd+clic, o Ctrl/Cmd+A para todos) y arrástrelos a su nuevo
lugar. **¿Desde cuándo?** pide la fecha, y empieza con el primer año del control deslizante; escriba un mes o un día si lo sabe («1 de abril de 1840»). Desde esa fecha los pueblos están dentro del lugar nuevo, y su vínculo
con el antiguo termina el día anterior. **Mover a un lugar…** tiene el mismo campo de fecha, que con el intervalo desactivado es opcional.

Cómo termina el vínculo antiguo depende de su fecha. Uno sin fecha pasa a ser «hasta el 31 de marzo de 1840», y «desde 1600» pasa a ser «del 1600 al 31 de marzo de 1840». Uno con una fecha «hacia», «antes de», única o de
intervalo no se puede cortar limpiamente, así que ese lugar no se cambia en absoluto: el aviso dice cuántos quedaron así, y siguen seleccionados para que abra cada uno. Un vínculo fechado el «1 de enero de 1» nunca se
termina.

Cuando los lugares vienen de una [carpeta de etiqueta](#tag-folders) o de la carpeta de los que les falta algo, y no de su lugar antiguo, el vínculo que termina es el que tienen con uno del mismo tipo que el nuevo: condado
por condado, provincia por provincia. No se tocan las jerarquías de otro tipo, como las eclesiásticas o judiciales. Un pueblo que entonces no estaba en ninguno de ese tipo simplemente se agrega, y el aviso cuenta también esos.

Eso hace de las carpetas de etiqueta la forma de reunir los lugares de un cambio que cruza fronteras. Ponga a los pueblos la etiqueta «Places: To Greater London» a medida que los encuentra; cuando esté listo, abra esa
carpeta, selecciónelos todos y arrástrelos al Gran Londres con la fecha. Salen de la carpeta, porque mover algo fuera de una carpeta de etiqueta le quita la etiqueta.

Mantener pulsada Ctrl (Cmd en un Mac) al soltar agrega el lugar nuevo desde esa fecha y no termina nada. Soltar en **Lugares** termina el vínculo con el antiguo sin agregar otro. Cada cambio de límites es un solo cambio, con
un **Deshacer**, y los títulos que siguen la jerarquía se actualizan como en cualquier movimiento.

#### Tipos de lugar <a id="place-types"></a>

El campo Tipo de cada nivel también se deduce de Wikidata, a partir de una tabla de unas 2700 clases de divisiones administrativas y asentamientos de la mayoría de los países (no solo la estructura estadounidense de
ciudad/condado/estado/país). Una clase no reconocida deja Tipo vacío en la pantalla de confirmación para que lo elija o lo escriba usted.

#### Títulos de los lugares buscados <a id="titles-for-looked-up-places"></a>

Cada nivel que crea la búsqueda recibe su propio nombre y un título
escrito en el formato de lugar activo del árbol. Vea
[Mapas](Maps.es#names-and-titles-from-wikidata) para saber cómo se eligen los
nombres, los títulos y sus idiomas.

#### Títulos de lugar en los que se puede buscar <a id="place-titles-you-can-search"></a>

Un lugar tiene un **Nombre** («Indianapolis») y un **Título** guardado
(«Indianapolis, Marion County, Indiana, United States»). El editor de
lugares muestra ambos. La tabla de Lugares muestra el título guardado, y
su cuadro de búsqueda busca en él, así que una búsqueda de «Marion»
encuentra todos los lugares cuyo título dice Marion County, y la lista
muestra por qué coincidió cada uno.

Cuando el título es distinto del que construiría el formato de lugar activo (véase **Preferencias**) con el nombre y los lugares contenedores, aparecen dos opciones bajo el campo Título: **Su título** y **Del nombre y los lugares
contenedores**, cada una con su texto completo. Elija cualquiera, y vuelva a la otra si cambia de idea antes de guardar. Esto ocurre después de que una búsqueda en Wikidata agregue lugares contenedores a uno que ya tenía título,
después de mover un lugar a otro contenedor, con un título anterior a la jerarquía del lugar, o en un lugar guardado sin título (**Su título** lo indica entonces, y la lista de lugares muestra solo su nombre). La elección aparece
cuando se han cargado los lugares contenedores, y no aparece si los dos títulos ya coinciden.

Escribir un nombre nuevo reconstruye el título por usted, siempre que el
título siguiera al nombre: vacío, el nombre sin más o un título
reconstruido. Un título que haya escrito usted se deja como está. El
nombre en sí sigue siendo solo el nombre propio del lugar, para que los
títulos automáticos de otros sitios no repitan los lugares contenedores.

Para dar de una vez a muchos lugares sus títulos construidos, selecciónelos en la lista de lugares y use **Títulos** (véase [Reconstruir muchos títulos de lugar](#rebuilding-many-place-titles)).

#### Títulos dentro de un lugar renombrado <a id="titles-inside-a-renamed-place"></a>

Renombrar un lugar cambia los títulos de los que contiene: renombre «Illinois Territory» como «Illinois», y «Springfield, Sangamon County, Illinois Territory» queda anticuado. Cuando guarda el cambio, los lugares de dentro cuyo
título guardado se construyó a partir del nombre y la jerarquía reciben el nuevo. Cambiar el tipo de un lugar, sus nombres alternativos o sus lugares contenedores hace lo mismo.

Los títulos que escribió usted, los que están en blanco y los que son solo el nombre del lugar no se tocan. Un aviso dice cuántos se actualizaron, con un **Deshacer** que devuelve solo esos títulos; el cambio de nombre se queda, y
se puede deshacer desde el **Historial** del lugar. Necesita derechos de editor o superiores. Si los lugares aún se están cargando cuando guarda, los títulos de dentro se quedan como estaban.

#### Nombres alternativos <a id="alternate-names"></a>

Los **Detalles** de un lugar enumeran sus **Nombres alternativos**, que puede agregar, editar y quitar. Cada uno tiene un nombre, un idioma (como `en`, `fr` o `la`, o en blanco) y una fecha opcional de cuándo se usaba, por ejemplo un
nombre antiguo y su época. Cada nombre está en su propio recuadro con su idioma y su fecha, para que quede claro qué fecha va con cuál. El panel de detalles los enumera en **También Conocido Como**, y se conservan para la búsqueda.

Fusionar lugares y la opción de Wikidata de reemplazar el nombre agregan nombres alternativos por usted: una fusión conserva los del lugar que desaparece, y un nombre reemplazado se queda como alternativo. Eso puede dejar casi duplicados,
como «Indianapolis» en dos idiomas o nombres antiguos con el título completo como «Indianapolis, Marion Co., IN», que ahora puede quitar aquí.

Un título usa primero el nombre principal y luego estos por orden: el primero que sea válido en la fecha y esté en el idioma del formato de lugar. Véase más abajo cuándo acaba en los títulos un nombre alternativo en vez del principal.

#### Corregir los idiomas de los nombres de lugar <a id="fixing-place-name-languages"></a>

Un título usa el primer nombre de cada lugar que esté en el idioma del formato de lugar, como hace Gramps de escritorio, empezando por el principal. Un lugar cuyo nombre principal tiene otro idioma que uno de los alternativos muestra este en los
títulos. Las versiones anteriores del reemplazo de nombre de Wikidata dejaban lugares así: el nombre nuevo recibía el idioma de Wikidata («en»), y el antiguo, conservado sin idioma, seguía ganando.

**Herramientas > Corregir los idiomas de los nombres de lugar…** encuentra esos lugares y enumera lo que cambiaría antes de cambiar nada. Da a cada nombre principal el idioma del formato de lugar. También reconstruye los títulos guardados que
seguían los nombres antiguos, incluidos los de lugares de más abajo que contienen el nombre de uno corregido. Un título que escribió usted no se toca.

Cada lugar se guarda por separado, así que cualquiera se puede deshacer desde su **Historial**. Los que otra persona cambió después de mostrarse la lista conservan esos cambios.

#### Agregar un lugar nuevo <a id="adding-a-new-place"></a>

El editor de un lugar totalmente nuevo pregunta primero si agregarlo
manualmente o desde Wikidata, en lugar de mostrar la búsqueda como un
campo más entre los manuales. Un lugar ya guardado que se vuelve a editar
conserva la búsqueda como un simple botón para completar datos.

#### Contornos de Wikidata <a id="outlines-from-wikidata"></a>

La misma búsqueda también puede obtener un contorno de Wikidata (una
casilla en la pantalla de confirmación, activada de forma predeterminada), para cada
nivel recién creado *y* para el lugar que se agrega. El mapa muestra
entonces el límite real del lugar en lugar de solo un alfiler en sus
coordenadas.

El contorno se adjunta igual que una forma dibujada a mano en el mapa, así
que después puede editarse o quitarse desde la vista Objetos como
cualquier otro adjunto. Se colorea según el tipo de lugar y su ID de
Wikidata, para que no todos los lugares tengan el mismo relleno. Los
niveles de la jerarquía que ya existían, o que se reutilizaron, no reciben
uno.

Volver a buscar el mismo lugar no agrega una segunda copia de su
contorno: si el lugar ya tiene el contorno de ese elemento de Wikidata, se
conserva tal cual (incluidos los cambios que le haya hecho) y no se
descarga uno nuevo.

#### Nombres de lugar con fecha <a id="dated-place-names"></a>

El nombre propio (principal) de un lugar puede llevar una fecha y un
idioma, con el mismo editor de fechas que los eventos y las citas. Es lo
que lee la visibilidad por fechas de las capas de mapa (véase
[Mapas](Maps.es#when-an-overlay-appears)).

#### Pegar coordenadas desde un sitio de mapas <a id="pasting-coordinates-from-a-map-site"></a>

Pegar un par «latitud, longitud», tal como lo copian Google Maps u
OpenStreetMap (`42.69861, 2.89556`), en cualquiera de los dos cuadros
rellena ambos. Lo que no sea un par se pega con normalidad. Un único
valor con coma decimal como `42,5` se deja tal cual en lugar de dividirse
en latitud 42 y longitud 5.

#### Código de lugar <a id="place-code"></a>

El cuadro Código contiene un código breve del lugar, como el de un país (`GB`) o un código postal, el mismo campo que Código en el editor de lugares de Gramps de escritorio.

#### Lugares alternativos <a id="alternate-locations"></a>

Lugares alternativos enumera direcciones de estilo antiguo de un lugar: calle, localidad, ciudad, parroquia, condado, estado, código postal, país y teléfono. Gramps las usaba antes de que los lugares fueran una jerarquía, y las conserva para
registrar a qué pertenecía un lugar en otras épocas, como una parroquia o un condado anteriores. Suelen tenerlas los árboles importados de GEDCOM o de versiones antiguas de Gramps.

Agregue una con el botón de agregar de esa sección, rellene cualquiera de sus campos y quítela con «−». Es la misma lista que la pestaña equivalente de Gramps de escritorio, así que los cambios aparecen ahí también.

### Nota <a id="note"></a>

Se pueden editar todos los campos de una nota: su texto y su formato, el tipo, la privacidad, las etiquetas y si está preformateada.

### Notas preformateadas <a id="preformatted-notes"></a>

El interruptor Preformateado del editor de notas es el mismo ajuste que la casilla Preformateado de Gramps de escritorio. Actívelo en una nota dispuesta con espacios y tabuladores, como la transcripción de un censo en forma de tabla. Gramps
conserva entonces esos espacios en los informes en lugar de recomponer el texto.

Mientras está activado, el editor usa un tipo de letra de ancho fijo y no parte las líneas largas, así que las columnas se alinean mientras escribe, igual que se muestra la nota en su registro. La tecla Tab escribe un tabulador en lugar de pasar
al campo siguiente; Mayús+Tab sigue saliendo del editor hacia atrás.

### Dar formato a una nota <a id="formatting-a-note"></a>

El texto de una nota se edita con un editor de texto con formato. La barra de herramientas tiene negrita, cursiva, subrayado, tachado, superíndice, subíndice, resaltado y color de texto, más un botón que borra el formato, y deshacer y rehacer.
Ctrl/Cmd+B, I y U funcionan como siempre, Ctrl/Cmd+Mayús+H resalta, y unos pocos atajos se aplican mientras escribe: `**bold**`, `_italic_`, `~~struck~~` y `==highlighted==`. Un solo `*` no se toca, así que las marcas de nacimiento como `*1850`
se quedan como se escribieron.

El formato se guarda como lo guarda Gramps (el texto con estilo propio de la nota), no como HTML ni Markdown. Una nota con formato hecho aquí se ve igual en Gramps de escritorio y en Gramps Web, y al revés. El formato que admiten esas aplicaciones
pero esta barra no ofrece, como el tipo y el tamaño de letra, se muestra y se conserva cuando edita el texto que lo rodea.

Las notas se componen línea a línea, como en Gramps: Intro empieza una línea nueva, y una línea en blanco es solo una vacía. No hay títulos ni listas, porque una nota de Gramps no tiene forma de guardarlos.

### Enlaces en una nota <a id="links-in-a-note"></a>

El botón de enlace convierte el texto seleccionado en un enlace a una página web. El de al lado, con una persona y una flecha, enlaza en cambio con un registro del árbol: elija el tipo (Miembro, Familia, Evento, Lugar, Fuente, Cita, Repositorio,
Objeto o Nota) y búsquelo. Con texto seleccionado, ese texto pasa a ser el enlace; sin nada seleccionado, se inserta el nombre del registro como enlace. Son los mismos enlaces a registros que hace el editor de notas de Gramps de escritorio.

Al hacer clic en un enlace a un registro en una nota se abre ese registro. Los enlaces web se abren en una pestaña nueva.

### Imágenes en una nota <a id="pictures-in-a-note"></a>

El botón de imagen coloca una imagen dentro del texto: elija un objeto existente o suba una imagen nueva. La imagen queda en la línea donde estaba el cursor, se puede arrastrar a otro sitio y se quita como cualquier carácter.

La imagen se guarda como la guarda Gramps Web: como un enlace al objeto, así que Gramps de escritorio la muestra como un enlace. Al hacer clic en una imagen de una nota se abre su registro de objeto.

## Lo que se puede editar en parte, por tipo <a id="whats-partially-editable-by-type"></a>

### Objetos <a id="media"></a>

#### Lo que se puede editar <a id="what-you-can-edit"></a>

El botón **Editar** abre el diálogo Editar objeto, con la ruta, la descripción, la fecha, la privacidad y los atributos del elemento. El tipo del archivo y su suma de comprobación se quedan como los calculó el servidor al subirlo. Las citas, notas y
etiquetas se editan en las mismas secciones de registros relacionados que usan todos los demás tipos.

#### Ruta del objeto <a id="media-path"></a>

La ruta dice dónde está guardado el archivo, relativa a la carpeta de objetos del árbol, como en Gramps de escritorio. Cambiarla hace que el objeto apunte a otro archivo; no mueve ni renombra el archivo. Úsela para corregir un objeto cuyo archivo se
movió o se renombró en el servidor. Si no hay nada guardado en la ruta nueva, el objeto no muestra ninguna imagen.

#### Atributos del objeto <a id="media-attributes"></a>

Los atributos son datos adicionales sobre el archivo, en pares de tipo y valor, como un fotógrafo, un copyright o una referencia de archivo. Agréguelos, cámbielos o quítelos en el diálogo Editar objeto. Los guardados se muestran en la sección Atributos
del panel lateral del objeto.

#### Reducir imágenes grandes <a id="shrinking-large-images"></a>

Cuando agrega una imagen grande, de más de 5 MB o más de 5000 píxeles en su lado más largo, gramps-connect pregunta antes de subirla. Puede conservar la original o subir una copia más pequeña, de 4000, 2500 o 1600 píxeles en el lado más largo. El diálogo
muestra el tamaño que da cada opción. Vale para cualquier forma de agregarla: soltarla en la aplicación, el selector de archivos, la lista de objetos de un registro, **Insertar imagen** en una nota o las fotos de un relato.

Una copia más pequeña basta de sobra para lo que se ve en pantalla, como una capa de mapa, una foto en la diapositiva de un relato o una imagen en una nota, y se carga mucho más deprisa en todas partes. Conserve la original cuando importe el detalle fino,
como la letra pequeña de un documento escaneado.

El cambio de tamaño ocurre en su navegador antes de enviar nada. La copia conserva el formato de la imagen (un PNG conserva su transparencia), y un JPEG sus datos de foto, como la fecha en que se tomó, la cámara y la ubicación. Si agrega varias imágenes grandes
a la vez, una sola pregunta las abarca todas. El diálogo recuerda su última elección, y **Cancelar** no sube nada. Las fotos corrientes de un teléfono son lo bastante pequeñas para que no se le pregunte.

#### La fecha del objeto <a id="the-media-date"></a>

La fecha de un objeto es cuándo se tomó la foto (o se escribió el documento), como en Gramps de escritorio. El diálogo Editar objeto lo indica bajo el campo Fecha.

En un escaneado, use la fecha del original, no el día en que se escaneó. Cuando una foto muestra algo que ocurrió en otro momento, como una imagen posterior de una boda anterior, deje aquí la fecha propia de la foto y vincúlela a ese evento. El evento tiene su
propia fecha.

#### Ver archivos en el navegador <a id="viewing-files-in-the-browser"></a>

Las fotos se abren a tamaño completo al hacer clic. Un elemento de
Objetos (o de Salida) cuyo archivo es un PDF, vídeo, audio, SVG o un
formato de texto (HTML, JSON, texto plano, CSV, GEDCOM, KML/XML, ...)
tiene en su lugar un botón Ver, que abre el archivo en el navegador en
lugar de obligar a descargarlo.

Las vistas previas HTML se muestran aisladas (sin scripts), de modo que el
formato de un informe generado se ve sin ejecutar nunca nada de su
contenido. Eso sí, los recursos enlazados por ruta relativa no se cargan,
ya que solo está disponible ese archivo, no una carpeta con sus vecinos.

#### Acercar una foto <a id="zooming-a-photo"></a>

El visor de fotos a pantalla completa tiene botones para alejar (−) y acercar (+) en la esquina superior derecha, junto a Descarga. Cada clic acerca la mitad más, hacia el centro de la pantalla, hasta 8 veces el tamaño ajustado.

También puede usar la rueda del ratón o dos dedos, que acercan hacia el punto que señala, o hacer doble clic para acercar y otra vez para volver. Las teclas + y − también acercan y alejan, y 0 ajusta de nuevo la foto a la pantalla.

Con la foto acercada, arrástrela (o use las flechas del teclado) para moverse por ella. Se detiene en sus bordes, así que no puede perderla fuera de la pantalla.

Haga clic en la zona oscura alrededor de la foto, en el botón de cerrar, o pulse Escape para cerrar el visor. Hacer clic en la propia foto no lo cierra.

#### Recorrer las fotos de un registro <a id="going-through-a-records-photos"></a>

Cuando abre una foto desde una persona, una cita o cualquier otro registro que tiene varias, el visor a pantalla completa tiene a izquierda y derecha botones de flecha para la anterior y la siguiente. Las flechas izquierda y derecha del teclado hacen lo mismo.
Después de la última vuelve la primera, y la esquina superior izquierda muestra por dónde va, como «2 / 5».

Solo se incluyen las fotos. Los PDF, los vídeos y otros archivos se siguen abriendo con su propio botón Ver. Las imágenes de un artículo del blog funcionan igual.

Mientras la foto está acercada, las flechas del teclado se mueven por ella; pulse 0 para ajustarla de nuevo a la pantalla, o use los botones. Los botones se ocultan mientras identifica a alguien en una foto.

#### Descargar un archivo <a id="downloading-a-file"></a>

Todos los objetos tienen un botón Descarga, en la misma fila que Ver (y que Mapa, en una capa de mapa). Los archivos que el navegador no puede mostrar, como un zip, también lo tienen, como única forma de obtener el archivo. Los elementos de Salida tienen Descarga
en el mismo sitio, junto a Ver; después de descargar pregunta si se conserva el archivo generado. Los relatos y los artículos del blog ponen su Descarga en esa misma fila, así que siempre está bajo el título del registro, junto al botón que lo muestra.

El visor de fotos a pantalla completa y el visor de archivos también
tienen un botón Descargar en la esquina superior derecha, junto al botón
de cerrar. Guarda el archivo que ya está en pantalla, así que nada se
descarga dos veces.

El archivo se guarda con su nombre original: el nombre que se le dio a un
informe o exportación generados, si no el nombre propio del archivo según
su ruta guardada (sin carpetas), y si no el handle del registro.

## Trabajar con muchos registros <a id="working-with-many-records"></a>

### Seleccionar varios registros <a id="selecting-several-records"></a>

Haga clic en una fila para seleccionarla. Ctrl/Cmd+clic agrega o quita
una fila más, y Mayús+clic selecciona todas las filas entre la última en
la que hizo clic y esta, por muy separadas que estén. Si se detiene un
momento sobre la lista, aparece un recordatorio de esto.

Con dos filas seleccionadas, el panel derecho muestra ambas una al lado de la otra, con Fusionar, Eliminar, Etiqueta y Privacidad encima. Con tres o más, enumera lo seleccionado (los 100 primeros y luego cuántos más) con Eliminar, Etiqueta y Privacidad. Cada uno se
nombra como en su propio encabezado: una persona por su nombre, un evento por su tipo y fecha (por ejemplo, «Nacimiento: 1990»).

### Qué parentesco tienen dos personas seleccionadas <a id="how-two-selected-people-are-related"></a>

En Miembros, justo debajo de los botones de lo alto del panel derecho, una frase de una línea dice qué parentesco tienen las personas, con las mismas palabras que usa Gramps. Con una persona seleccionada, la relaciona con su
[persona inicial](Search-and-Filters.es#relationship-to-your-home-person). Elija a una segunda (Ctrl/Cmd+clic) y la misma línea, debajo de Fusionar, Eliminar y Etiqueta, dice qué parentesco tiene la segunda que eligió con la primera, por ejemplo que Xena Cousin es
hija de un primo hermano de Hal Home. **Gráfico** abre la ventana de parentesco con las dos (véase más abajo).

La línea tiene siempre la misma altura, así que los botones de encima y los detalles de debajo no se mueven al recorrer la lista. Una frase demasiado larga para el panel se corta; pase el ratón por ella para leerla entera.

La búsqueda se ejecuta en gramps-web-api y sigue a padres, hijos, hermanos y matrimonios hasta 15 enlaces, así que también cuentan los parientes políticos y las conexiones por matrimonio. Cuando no hay nada en ese alcance, la línea dice que no son parientes.

### La ventana de parentesco <a id="the-relationship-window"></a>

El diagrama de cómo están emparentadas dos personas se abre en una ventana flotante, como Búsqueda externa: la frase y, debajo, las personas que hay en medio, el mismo diagrama que el [diagrama de Parentesco](Charts.es#relationship-chart), con botones de página cuando
están conectadas de más de una forma.
Haga clic en cualquiera del diagrama para abrirlo, o para verlo en el Mapa, el Cronograma o el Árbol.

La ventana se queda en las dos personas para las que se abrió mientras se mueve por la aplicación, para que tenga la conexión a la vista mientras investiga a los que hay en ella. Hay una sola ventana de parentesco: abrirla para otra pareja la cambia a esa. Arrástrela
por su barra de título, cambie su tamaño desde cualquier borde o esquina, haga doble clic en el título para maximizarla o minimícela a una ficha en la parte inferior de la pantalla. Se recuerdan su posición y su tamaño.

### Seleccionar todo lo que muestra una lista <a id="selecting-everything-a-list-shows"></a>

Ctrl/Cmd+A (cuando no está escribiendo en un cuadro) selecciona todas
las filas de la lista: todo lo que muestra su búsqueda o filtro actual, o
la lista entera si no hay ninguno. En una lista grande que todavía se
está cargando, el panel muestra «Seleccionando… 12.000 de 48.000» y la
selección se completa cuando han llegado todas las filas.

Así se elimina, se etiqueta o se hace privado todo lo que encuentra un filtro: filtre, pulse Ctrl/Cmd+A y luego Eliminar, Etiqueta o Privacidad.

### Deshacer una eliminación <a id="undoing-a-delete"></a>

Después de eliminar un registro con su botón **Eliminar**, un aviso en la parte inferior de la pantalla dice qué se eliminó, con un enlace **Deshacer**. Dura unos 12 segundos. Deshacer devuelve el registro con todos los enlaces a él que la eliminación limpió, y
cualquier otro eliminado con él (como las citas de una fuente eliminada), todo en un paso.

Deshacer la eliminación de un lugar también devuelve a su sitio los que contenía, que la eliminación había subido a su contenedor. Si mientras tanto alguien cambió uno de esos registros, no se deshace y el aviso lo dice.

Las conversaciones y las salidas no ofrecen Deshacer: sus mensajes y las notas de sus informes se eliminan por separado. Su diálogo de eliminación lo indica.

### Eliminar muchos registros <a id="deleting-many-records"></a>

El diálogo indica cuántos registros va a eliminar. Para más de 500,
primero le pide su contraseña (salvo que haya iniciado sesión en los
últimos 15 minutos aproximadamente) como protección contra borrar el
conjunto equivocado por error, p. ej. un Ctrl/Cmd+A con el filtro
equivocado.

Una eliminación grande muestra su progreso y no se puede cerrar hasta que
termina. En Gramps Web API 3.25.0 o posterior se ejecuta en el servidor
como un único cambio. En servidores más antiguos va en lotes de 500, así
que si algo falla a medio camino, el diálogo dice cuántos se han
eliminado ya y la lista muestra lo que queda.

Al eliminar lugares, cualquier lugar que contuvieran se vuelve a enlazar
al lugar más cercano que siga existiendo, por muchos que se eliminen a la
vez.

A diferencia de eliminar un solo registro, una eliminación masiva todavía [no se puede deshacer desde Gramps Connect](#what-cant-be-undone-yet).

### Etiquetar muchos registros <a id="tagging-many-records"></a>

**Etiqueta** pone una etiqueta a todos los registros seleccionados o, con **Quitar etiqueta**, se la quita. Al agregar también se puede escribir un nombre nuevo, que crea la etiqueta. Toda la selección cambia como un solo cambio en el servidor: ocurre entero o no
ocurre, y figura como una única entrada en el historial del árbol. Al terminar, un mensaje dice cuántos registros cambiaron y cuántos ya tenían (o no tenían) la etiqueta.

Con más de 500 registros se ejecuta en el servidor en segundo plano, y el diálogo muestra por dónde va. No se puede cancelar a medias, porque es un solo cambio.

### Hacer privados o públicos muchos registros <a id="making-many-records-private-or-public"></a>

**Privacidad**, junto a Etiqueta, hace privados, o públicos, todos los registros seleccionados, con ese mismo cambio único. Los registros privados quedan ocultos a los usuarios con el papel de invitado. Solo cambia cada registro, no las referencias ni otros detalles
que contiene, igual que el interruptor Privado del editor de un registro.

Etiqueta y Privacidad necesitan Gramps Web API 3.26 o posterior, y no se ofrecen en la lista de etiquetas, porque una etiqueta no puede llevar etiquetas ni ser privada.

### Reconstruir muchos títulos de lugar <a id="rebuilding-many-place-titles"></a>

**Títulos**, junto a Privacidad en la lista de lugares, da a cada lugar seleccionado el título construido con su nombre y los lugares en que está, en el formato de lugar elegido en **Preferencias**. Es la opción **Del nombre y los lugares contenedores** del editor,
para cientos de lugares a la vez: útil cuando los títulos se escribieron a mano a lo largo de los años, se importaron con estilos mezclados o son anteriores a que los lugares tuvieran jerarquía.

Para corregir un grupo, filtre la lista de lugares (por ejemplo, un país, o una búsqueda), pulse Ctrl/Cmd+A para seleccionarlos todos y luego **Títulos**. Una lista muestra el título actual de cada lugar y el nuevo antes de guardar nada. Los que ya tienen el título
construido, y los que no tienen nombre, quedan fuera. También se reemplazan los títulos que escribió usted, así que revise antes la lista.

Todos los títulos se guardan como un solo cambio, con un **Deshacer** justo después, y Deshacer desde el **Historial** de cualquiera de esos lugares los devuelve todos. Si otra persona cambia uno de los lugares mientras mira la lista, no se guarda nada y puede
intentarlo de nuevo. Títulos necesita derechos de editor o superiores.

### Elegir una plantilla para muchas fuentes <a id="choosing-a-template-for-many-sources"></a>

**Plantilla**, junto a Privacidad en la lista de fuentes, elige la plantilla de cita para todas las fuentes seleccionadas, para que sus citas se escriban todas igual. Es la **Plantilla** de la cita con formato de una fuente, para muchas a la vez: filtre o busque en la
lista de fuentes (por ejemplo, «Gazette»), pulse Ctrl/Cmd+A para seleccionarlas todas y luego **Plantilla**.

Elija una plantilla y pulse **Aplicar**. Reemplaza la que esas fuentes hubieran elegido antes; una cita que eligió la suya la conserva. **Sin plantilla propia** les quita su elección, así que usan la plantilla de su clase de fuente o, si no, la predeterminada del árbol
(véase [Una plantilla para cada clase de fuente](Citations.es#a-template-for-each-kind-of-source)).

Todas las fuentes cambian como un solo cambio, con un **Deshacer** justo después, y Deshacer desde el **Historial** de cualquiera de ellas devuelve todas las plantillas. Las que ya tienen esa plantilla no se tocan. Si mientras tanto otra persona cambia una, no se
guarda nada y puede intentarlo de nuevo. Plantilla necesita derechos de editor o superiores.

## Fusionar registros duplicados <a id="merging-duplicate-records"></a>

Todos los tipos de registro salvo Etiqueta pueden fusionarse: seleccione
dos registros del mismo tipo (ctrl/cmd+clic en una lista) y después
Fusionar.

### Qué registro se conserva <a id="which-record-survives"></a>

Elija cuál se conserva. Se mantienen sus campos definitorios (nombre,
título, fecha, etc., según el tipo) y se descartan los del otro, mientras
que lo que tiene forma de lista, como notas, citas, objetos y
atributos, se combina de ambos.

Después de la fusión queda seleccionado el registro que sobrevivió, así que su panel lateral muestra el resultado.

### Deshacer una fusión <a id="undoing-a-merge"></a>

Un aviso después de la fusión dice qué se fusionó con qué, con un enlace **Deshacer**. Deshacer devuelve los dos registros a como estaban, y todo lo que apuntaba al eliminado vuelve a apuntar a él, en un solo paso. Cuando la fusión quitó además el nombre del otro lugar de
los alternativos, eso se deshace con ella.

Si uno de los registros cambió después de la fusión (por usted o por otra persona), Deshacer se detiene y lo dice en lugar de sobrescribir ese cambio.

### Distinguir dos lugares <a id="telling-two-places-apart"></a>

Al fusionar lugares, cada opción muestra el Título guardado del lugar exactamente como es, no el construido con sus lugares contenedores. Dos duplicados suelen construir el mismo título a partir de su jerarquía, así que lo que los distingue es el Título guardado (con el
ID).

### El nombre del otro lugar <a id="the-other-places-name"></a>

Gramps conserva el nombre del lugar que desaparece como nombre alternativo del que se queda. Está bien cuando es de verdad otro nombre del lugar, pero no cuando es una errata («Kentuky») o el mismo nombre escrito de otra forma («indiana», «, , Indiana»), que se quedaría
entonces para siempre.

Por eso, cuando los nombres son distintos, el diálogo de fusión pregunta si se conserva ese nombre como alternativo. La casilla empieza desmarcada cuando los dos nombres solo se diferencian en las mayúsculas, los espacios y la puntuación, y marcada en los demás casos.
Desmárquela y el nombre se quita de los alternativos justo después de la fusión. Es un segundo cambio, así que el Historial lo enumera aparte de la fusión.

### Referencias al registro fusionado <a id="references-to-the-merged-record"></a>

Todas las demás referencias al registro que no se conserva se redirigen al
que sí se conserva, antes de eliminarlo.

### Familias con padres distintos <a id="families-with-different-parents"></a>

Familia es el único tipo cuyos dos registros pueden discrepar en un
progenitor. Cuando ocurre, se le pregunta, por función (padre/madre), qué
lado conservar.

### Fusionar etiquetas <a id="merging-tags"></a>

Gramps no tiene forma de fusionar etiquetas, así que la aplicación lo hace por su cuenta: todo lo que lleva la etiqueta descartada pasa a llevar la que se conserva, y la descartada se elimina después. Sigue siendo un solo cambio, que se hace entero o no se hace, con el mismo
**Deshacer** que las demás fusiones.

## Ver el historial de ediciones <a id="viewing-edit-history"></a>

Cada registro tiene un botón Historial junto a sus enlaces de
Mapa/Cronograma/Gráficos. Abre un registro de los cambios de ese registro
(quién hizo cada uno, cuándo, y si fue un alta, una modificación o un
borrado), del más reciente al más antiguo, página a página.

Haga clic en cualquier entrada para ver exactamente qué cambió: una
comparación antes/después campo por campo, no solo el hecho de que algo
cambió.

Es el complemento a posteriori de la sincronización en vivo (véase
[Arquitectura](Architecture.es#live-sync)), que solo muestra las ediciones a
medida que llegan. Ambos leen del mismo registro de transacciones de
`gramps-web-api`.

### Deshacer un cambio desde el Historial <a id="undoing-a-change-from-history"></a>

Los editores y papeles superiores ven un botón **Deshacer** en cada entrada del Historial de un registro. Retira el cambio completo del que formaba parte esa entrada, no solo lo que afectó a este registro: si movió 15 lugares a Londres, deshacerlo desde uno de ellos
devuelve los 15 a su sitio. Antes de que ocurra nada, un breve diálogo dice cuál fue el cambio, quién lo hizo y cuándo, y cuántos registros abarcó.

Un cambio solo se puede deshacer mientras sus registros sigan conteniendo lo que dejó. En el Historial de un registro suele ser la entrada más reciente: todas las de debajo cambiaron el mismo registro, y después vino un cambio más nuevo. Deshaga primero las más recientes, y
cada una de las de debajo se podrá deshacer a su vez. Cuando un cambio aún no se puede deshacer, el diálogo nombra los registros que cambiaron desde entonces y el botón Deshacer queda desactivado.

Deshacer un cambio que agregó un registro lo elimina de nuevo, así que se rechaza cuando otros registros ya apuntan a él, por ejemplo una familia que agregó a la persona nueva como hijo. El diálogo los nombra.

Deshacer es a su vez un cambio en el Historial, y el aviso que sigue tiene su propio Deshacer, que vuelve a aplicar el cambio.

### Cambios anteriores a Gramps Connect <a id="changes-from-before-gramps-connect"></a>

Los registros que llegaron con una importación, como una copia de seguridad de Gramps o un archivo GEDCOM, no tienen en el Historial entradas de la propia importación. En su lugar, la última fila del Historial muestra, con su fecha, cuándo se cambió el registro por última
vez antes de que Gramps Connect empezara a llevar la cuenta.

En una copia de seguridad de Gramps es la fecha de último cambio que el propio registro tenía en el archivo. Si el archivo no la tenía, es la hora de la importación. La fila no cambia con las ediciones posteriores, así que sigue viendo la fecha que tenía el registro al
llegar, y no hace falta mostrar la columna Último cambio para encontrarla.

La fila no aparece en los registros agregados en Gramps Connect, porque su historial ya empieza con «Agregado».

### Elementos agregados y eliminados <a id="added-and-removed-items"></a>

Cuando una edición agrega un elemento completo a una lista o elimina uno (un
enlace web, un atributo, una dirección, una referencia a un evento), la
comparación muestra ese elemento en una sola línea con sus campos rellenados,
por ejemplo `path: https://en.wikipedia.org/wiki/George_VI, desc: Wikipedia`.

Los campos vacíos se omiten, los tipos y las fechas se muestran por su
nombre, y un elemento privado aparece marcado como privado.

### Lo que aún no se puede deshacer <a id="what-cant-be-undone-yet"></a>

La mayoría de los cambios se pueden deshacer justo después de hacerlos, desde el aviso que los sigue, o más tarde desde el Historial de un registro (véase [Deshacer un cambio desde el Historial](#undoing-a-change-from-history)). Un registro eliminado no tiene un botón
Historial del que partir, así que una eliminación masiva todavía no se puede recuperar desde Gramps Connect, ni tampoco una sola cuando su aviso ha desaparecido. El servidor conserva igualmente todos los cambios, incluidas las eliminaciones, en el historial del árbol. Véase
[Hoja de ruta y limitaciones conocidas](Roadmap.es) para saber cómo está eso.

## Carencias generales <a id="cross-cutting-gaps"></a>

### Algunos desplegables de tipo no aceptan valores personalizados <a id="some-type-dropdowns-dont-take-custom-values"></a>

Los tipos de lugar, evento, nota, repositorio y atributo sugieren los incorporados y los que ya se usan, y aceptan los suyos (véase [Elegir un tipo](#choosing-a-type)), y también el tipo de un enlace web.
El tipo de relación de una familia, el tipo y el origen de un nombre, la relación de un hijo con cada uno de sus padres, el papel de una referencia a un evento y el tipo de medio de una referencia a un repositorio son desplegables con solo los valores incorporados de Gramps, así
que ahí todavía no se puede introducir uno personalizado.

### Las ediciones simultáneas se detectan, no se fusionan <a id="concurrent-edits-are-caught-not-merged"></a>

Si un registro cambió en el servidor después de que abriera su formulario
de edición (otra persona, u otra pestaña suya), el guardado se rechaza con
un error en lugar de sobrescribir sin avisar el cambio ajeno. Todavía no
hay forma de ver qué cambió ni de fusionar las dos ediciones; tiene que
volver a abrir el formulario y rehacer la suya.

Vea [Hoja de ruta y limitaciones conocidas](Roadmap.es) para saber en qué
punto está el trabajo sobre esto.
