<!-- translated-from-sha: 4c5154d9ffa5 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Citations) · [Deutsch](Citations.de) · [Français](Citations.fr) · [Nederlands](Citations.nl)*
<!-- wiki-i18n:available-in:end -->

# Citas

Cómo escribe Gramps Connect una cita como texto, cómo una cita copiada de un sitio web pasa a ser una fuente y una cita, y cómo hacer sus propias plantillas. La (i) en un círculo junto a **Cita con formato**, en una cita o una fuente, abre esta página.

Una **plantilla de cita** hace dos trabajos. *Escribe* una cita a partir de los campos de la fuente y de la cita, y *lee* una cita pegada de un sitio web para repartirla en esos campos. Una plantilla por sitio web hace las dos cosas, así que agregar una enseña a Gramps Connect a mostrar y a reconocer las citas de ese sitio.

## Lo que ve <a id="what-you-see"></a>

### Cita con formato <a id="formatted-citation"></a>

Una cita seleccionada empieza con **Cita con formato**: su fuente escrita como referencia, con la página, la fecha y la confianza en la línea de abajo, tal como imprime Gramps las notas finales de un informe:

```
Smith, John, "Parish Registers", London, 1890, (PR)
    p. 12 - 1 May 1890 [High]
```

Una fuente muestra esa misma primera línea como **Fuente con formato**. **Copiar** pone el texto en el portapapeles, listo para pegarlo en un relato, una nota o un correo. Copia a la vez el texto con formato y el texto plano: un procesador de textos o un correo conserva las cursivas y negritas, y en cualquier otro sitio llegan solo las palabras. Las fechas siguen el formato de fecha del árbol (Preferencias > **Fechas**).

### Escrita con una plantilla, o tal como se pegó <a id="written-with-a-template-or-as-pasted"></a>

El texto de una cita se obtiene de una de dos maneras:

- **Con una plantilla**: se escribe a partir de los campos de la fuente y de la cita. Sigue cualquier cambio posterior de esos campos.
- **Tal como se pegó**: el texto del que se pegó la cita, mostrado exactamente como era (véase [Tal como se pegó](#as-pasted)).

Decide la primera de estas que se cumpla:

1. Una elección hecha para **solo esta cita** (una plantilla, o tal como se pegó).
2. Una plantilla elegida para **esta fuente**, y por tanto para todas sus citas.
3. Una cita que tiene texto pegado y nada elegido se muestra **tal como se pegó**.
4. La plantilla establecida en Preferencias para la **clase** de la fuente, que es el tipo de medio de su repositorio (véase [Una plantilla para cada clase de fuente](#a-template-for-each-kind-of-source)).
5. La **plantilla de visualización predeterminada** del árbol, en Preferencias.

Una breve línea gris bajo el texto dice siempre cuál es:

| La línea dice | Significado |
|---|---|
| Tal como se pegó: se muestra exactamente como se introdujo, solo para esta cita. | la cita se muestra con su texto pegado |
| Escrita con la plantilla del árbol (Heredado). | no se eligió nada para ella ni para su fuente |
| Escrita con la plantilla Find a Grave, establecida para esta fuente. | su fuente eligió una plantilla |
| Escrita con la plantilla Periódico, establecida para las fuentes de tipo Periódico. | no se eligió nada, y el árbol establece una plantilla para la clase de su fuente |
| Escrita con la plantilla Find a Grave, establecida solo para esta cita. | esta cita eligió la suya |
| Una línea que nombra una plantilla que este árbol no tiene | la plantilla nombrada ahí se renombró o se eliminó, así que se usa la de su clase o, si no, la del árbol |

### Las fechas de las citas en las listas <a id="citation-dates-in-lists"></a>

La lista de citas tiene una columna **Fecha**, la registrada en cada cita (por ejemplo, la fecha de la entrada en un registro), mostrada en el formato de fecha del árbol. Haga clic en su encabezado para ordenar por ella.

**Referenciado por**, en una fuente, enumera sus citas con su página y su fecha, así que es fácil distinguir varias de la misma. En esas filas se omite el título de la fuente, porque es el registro que está viendo. Las citas que figuran en **Referenciado por** en otros sitios (en una nota o un objeto) muestran su fecha después del título de la fuente y la página.

### Confianza <a id="confidence"></a>

Al editar una cita, **Confianza** es una lista de los cinco niveles de Gramps: Muy Bajo, Bajo, Normal, Alto y Muy Alto. Una cita nueva empieza en Normal, como en Gramps de escritorio. Normal se omite en el texto con formato, y cualquier otro nivel se muestra entre corchetes después de la página y la fecha.

### Quién puede cambiarlo <a id="who-can-change-it"></a>

Todos los que pueden ver una cita ven su texto con formato, **Copiar** y esta (i). **Plantilla**, **Pegar su texto** y pegar una cita nueva cambian registros, así que solo aparecen para quienes pueden editarlos (editores, propietarios y administradores). La plantilla de visualización predeterminada, las plantillas propias del árbol, los elementos de cita, cómo se reconocen las citas pegadas y las plantillas por clase de fuente son ajustes del árbol, en la pestaña **Citas** de Preferencias: todos pueden verlos, y un propietario o administrador del árbol puede cambiarlos.

## Pegar una cita de un sitio web <a id="pasting-a-citation-from-a-website"></a>

### Pegar una cita <a id="paste-a-citation"></a>

Sitios como FamilySearch y Find a Grave le dan una cita ya hecha («Copy Citation»). Para convertir una en una fuente y una cita:

- En el editor de una cita nueva, haga clic arriba en **Pegar una cita…**. El editor se abre desde la opción de agregar una cita en la lista de citas, desde el menú Agregar, o desde el **+** de las Citas de un registro > **Crear cita**.
- O, en el **+** de las Citas de un registro, elija **Pegar una cita…** junto a **Crear cita**.

Pegue la cita en el cuadro. Todavía no se marca nada; la línea de debajo del cuadro dice a qué se parece (véase más abajo).

### Marcar sus elementos <a id="marking-its-elements"></a>

El texto pegado funciona como con un rotulador fluorescente: marca cada parte con el [elemento de cita](#citation-elements) que es, como **Título**, **Dirección web** o **Qué es el registro**. Las marcas de la fuente son azules y las de la cita, naranjas, cada una con el nombre de su elemento encima.

- **Marcar una parte**: selecciónela y haga clic en su elemento en la barra de herramientas. Los espacios y las comas de los extremos de la selección se omiten.
- **Cambiar una marca**: haga clic dentro de ella y elija otro elemento o **Quitar marca**. Cada elemento contiene una sola parte, así que marcarlo otra vez lo mueve.
- **Editar el texto** en el propio cuadro. Las marcas lo siguen: escribir dentro de una la agranda, escribir antes de una la desplaza, y un cambio que cruza el borde de una la quita.
- **Borrar las marcas** empieza de nuevo.

### Se parece a, y Dividir en elementos <a id="looks-like-and-split-into-elements"></a>

Mientras pega o escribe, la línea de debajo del cuadro dice a qué plantilla se parece el texto, por ejemplo a Find a Grave con un 23 %. El porcentaje es la parte del texto que coincide con las palabras propias de esa plantilla. No se marca nada hasta que hace clic en **Dividir en elementos**, que marca el texto como lo lee esa plantilla. Hacer clic otra vez después de editar lo marca de nuevo.

La lista tiene hasta tres grupos:

- **De sus citas anteriores**: **Como** una cita anterior suya, cuando hay una que encaja (véase más abajo). Se elige la primera, antes que cualquier plantilla.
- **Reconocida**: la plantilla con la que se reconoció (como mucho una), y **Texto plano**. Texto plano se elige cuando no se reconoce ninguna plantilla: marca usted las partes a mano. Elegirlo y hacer clic en Dividir en elementos quita las marcas de una plantilla.
- **También encaja**: todas las demás plantillas en las que encaja el texto, para elegirlas a mano cuando la propuesta es errónea o falta. Aquí va primero la plantilla de visualización predeterminada del árbol; para un texto copiado de un informe de Gramps, suele ser Heredado.

Cuando el texto tiene un salto de línea, como suele tener el copiado de un informe, se entiende que ahí termina la fuente y empieza la cita.

### Marcada como una cita anterior <a id="marked-like-an-earlier-citation"></a>

El texto copiado del sitio web de un archivo tiene siempre la misma disposición, pero sus partes suelen tener comas propias («Drents Archief, Assen, access number 1100.18, inventory number 1862, ...»), así que ninguna plantilla puede saber dónde termina una y empieza la siguiente. Cuando ha marcado a mano una de esas citas y la ha guardado, la siguiente ya no lo necesita.

Cuando el texto pegado empieza igual que una cita pegada anterior (hasta su primera coma), y los dos se dividen en el mismo número de partes por sus comas y puntos y coma, **Se parece a** ofrece **Como Drents Archief, Assen** (con el nombre del archivo de la cita anterior, o de su fuente). **Dividir en elementos** marca entonces cada elemento sobre tantas partes como abarcó la última vez. Se usa la más reciente de esas citas; si sus marcas empezaban o terminaban en medio de una parte, no se puede seguir, y se ofrecen las plantillas habituales.

### Cómo se reconoce una plantilla <a id="how-a-template-is-recognised"></a>

Casi cualquier texto encaja más o menos en alguna plantilla, porque las comas, las comillas y los paréntesis cuentan como palabras propias de ella. Una plantilla se reconoce, y se elige sin preguntar, solo cuando se cumplen las tres condiciones:

1. sus palabras propias son al menos el **5 %** del texto (**Palabras fijas necesarias**);
2. eso es al menos **3 veces** la proporción de la siguiente plantilla que divide el texto de otra manera (**Ventaja sobre la siguiente plantilla**): una escrita para una cita queda muy por encima de las demás, mientras que una que solo encaja más o menos tiene rivales cercanas;
3. divide el texto de una sola manera.

Los dos números están en la pestaña Citas de Preferencias. Las plantillas que encajan pero no se reconocen se siguen ofreciendo en **También encaja**.

### Guardarla <a id="saving-it"></a>

Debajo del texto, dos cuadros muestran adónde va cada cosa: la **fuente** y la **cita**. Si el árbol ya tiene una fuente con el título marcado (sin tener en cuenta las mayúsculas), el cuadro dice que ya está en su árbol, con su ID, y la cita nueva se agrega a ella; en esa fuente no cambia nada. **Crear mejor una fuente nueva** las mantiene aparte. Pegue diez citas de Find a Grave y tendrá una sola fuente «Find a Grave» con diez citas.

Lo mismo vale para el **Sitio web o archivo** marcado: cuando el árbol tiene un repositorio con ese nombre, el cuadro de la fuente dice que ya está en su árbol, con su ID, y una fuente nueva se vincula a él y no a un segundo repositorio con el mismo nombre.

**Continuar** rellena el editor de citas: la fuente (una existente, o una nueva mostrada como tal), la página, la fecha y los atributos. El texto pegado se conserva en la cita como su **Citation text**. Guardar el editor crea la cita, y la fuente y el repositorio nuevos si los hay, en un solo cambio que se puede deshacer desde el Historial. Una cita empezada desde el **+** de un registro se vincula también a ese registro.

### Corregir después una cita pegada <a id="fixing-a-pasted-citation-later"></a>

En una cita con texto pegado, **Editar el texto pegado** abre el mismo diálogo con sus elementos guardados marcados de nuevo (solo se conserva el texto; las marcas se vuelven a encontrar a partir de los campos guardados). Un campo editado desde entonces, que por eso ya no está en el texto, simplemente no aparece marcado. **Pegar su texto** hace lo mismo en una cita que no tiene ninguno.

**Guardar** escribe los cambios en un solo paso, con un aviso que permite deshacerlo:

- Un elemento al que le quita la marca se borra; un campo que nunca estuvo en el texto (editado después, o agregado a mano) no se toca.
- Marcar otro título de fuente mueve la cita a esa fuente, o a una nueva. La fuente antigua nunca cambia, porque otras citas pueden usarla.
- Vaciar el texto lo quita, y la cita vuelve a la plantilla de su fuente.

### Cuando una plantilla la escribe exactamente igual <a id="when-a-template-writes-it-exactly"></a>

Bajo una cita mostrada tal como se pegó, cuando una plantilla escribe ese mismo texto a partir de los campos de la cita, una línea lo dice: «**Find a Grave** escribe esta cita exactamente como se pegó». La opción de usarla para todas las citas de la fuente establece esa plantilla en la fuente y hace que esta cita la siga, como un solo cambio con su Deshacer; **solo esta cita** la establece para esta. En los dos casos el texto pegado se queda en la cita.

## Elegir una plantilla <a id="choosing-a-template"></a>

### La plantilla de visualización predeterminada <a id="the-default-display-template"></a>

Preferencias > **Citas** > **Plantilla de visualización predeterminada** establece la plantilla que usan todas las citas salvo que ellas o su fuente hayan elegido otra. Solo decide cómo se muestran las citas: para leer una pegada se prueban todas las plantillas. Equivale a la preferencia de Gramps de escritorio sobre el formato de las citas, que Gramps usa para las notas finales de los informes, e **Importar de Gramps de escritorio…** la lee de su `gramps.ini`.

Las opciones están agrupadas: las **propias de Gramps** (Heredado, Mejorado), las de **este árbol**, las de **sitios web** y las **generales**. La descripción de debajo dice qué es la elegida, y unas cuantas citas del propio árbol aparecen escritas con ella, para que vea la diferencia antes de pulsar **Guardar**.

### Heredado y Mejorado <a id="legacy-and-enhanced"></a>

**Heredado**, la predeterminada, es la plantilla que trae Gramps:

```
Author, "Title", Publication info, (Abbreviation)
    Page - Date [Confidence]
```

Los campos vacíos se omiten con sus comas, y la confianza solo aparece cuando no es Normal.

**Mejorado**, del complemento CiteEnhanced de Gramps, es igual pero empieza con el primer repositorio de la fuente y su número de catálogo:

```
Repository [Call number], Author, "Title", Publication info, (Abbreviation)
```

Las dos se escriben a partir del registro que ya está en pantalla, así que aparecen al momento, y usan las traducciones de Gramps para su puntuación (comillas francesas en francés, por ejemplo).

### Plantillas que vienen con Gramps Connect <a id="templates-that-come-with-gramps-connect"></a>

Además de Heredado y Mejorado, Gramps Connect trae plantillas para sitios web y para las clases de registro más comunes. Están siempre disponibles, en la plantilla de visualización predeterminada, en el diálogo **Plantilla** y al leer citas pegadas, sin tener que agregar nada antes al árbol:

- **Sitios web**: **Find a Grave** y **FamilySearch**, escritas a partir de citas reales copiadas de cada sitio, así que escriben las citas como el sitio y las reconocen al pegarlas.
- **Generales**: las [plantillas de partida](#starter-templates), para registros vistos en línea, en un archivo, en un libro, en un periódico o en una lápida.

Pueden mejorar con las versiones nuevas de Gramps Connect, y las citas que las usan cambian con ellas. Para cambiar una en este árbol, haga una **Nueva plantilla** que parta de ella, con el mismo nombre: la propia del árbol ocupa su lugar, y al eliminarla vuelve la incorporada.

### Una plantilla para las citas de una fuente <a id="a-template-for-one-sources-citations"></a>

Un censo, un registro parroquial y un libro suelen citarse de forma distinta. **Plantilla**, en la cita con formato de una cita o una fuente, abre una lista de todas las plantillas: la predeterminada del árbol, **Tal como se pegó**, las propias del árbol, Heredado, Mejorado, y las de sitios web y generales. Cada una se muestra con el registro en el que está ya escrito con ella. Haga clic en una para seleccionarla y luego en **Aplicar**; **Cancelar** no cambia nada.

En una cita, lo alto de la lista permite elegir entre **Todas las citas de esta fuente** y **Solo esta cita**, para la rara cita que necesita una propia; **Igual que su fuente** lo retira. **Tal como se pegó** solo se ofrece para una cita, porque el texto le pertenece a ella.

Aquí no se hacen plantillas nuevas: son del árbol, así que las hace en Preferencias un propietario o administrador (véase [Hacer una plantilla](#making-a-template)). A ellos, la parte inferior de la lista les ofrece hacer una en Preferencias, que se abre en Citas; los demás ven una nota de que un propietario del árbol puede agregar más.

La elección se guarda como un atributo **Citation template** de la fuente (o de la cita) que contiene el nombre de la plantilla, así que Gramps de escritorio lo conserva y puede verlo entre los atributos del registro. Los nombres coinciden sean cuales sean sus mayúsculas. Si el árbol ya no tiene una plantilla con ese nombre, se usa la predeterminada del árbol, y la línea gris dice qué nombre no encontró.

Para elegir una plantilla para muchas fuentes a la vez, selecciónelas en la lista de fuentes y use **Plantilla** en el panel de al lado (véase [Elegir una plantilla para muchas fuentes](Data-Model-and-Editing.es#choosing-a-template-for-many-sources)).

### Una plantilla para cada clase de fuente <a id="a-template-for-each-kind-of-source"></a>

La mayoría de los periódicos de un árbol se citan igual, y también sus libros y sus lápidas. En lugar de elegir una plantilla para cada fuente, Preferencias > **Citas** > **Plantillas para clases de fuente** establece una para cada clase, y todas las fuentes de esa clase la usan salvo que ellas, o una de sus citas, hayan elegido otra.

La clase de una fuente es su **tipo de medio**: Libro, Periódico, Lápida, Electrónico, Película, Manuscrito, etcétera, la lista que ofrece Gramps de escritorio, o un nombre propio, como «Expediente testamentario». Se establece en el repositorio de la fuente: en su lista **Repositorios**, abra la referencia al repositorio y elija o escriba un **Tipo de medio**. Gramps de escritorio muestra el mismo campo, así que un árbol que ya lo registra no necesita ningún otro cambio. Cuando una fuente tiene más de un repositorio cuenta el primero, el mismo que nombra una cita con formato. Una fuente sin repositorio no tiene tipo de medio, y usa la plantilla predeterminada del árbol.

En **Agregar un tipo de medio**, elija una clase o escriba su nombre, pulse **Agregar** y elija su plantilla. La lista ofrece los tipos de medio propios de Gramps y los que ya usa su árbol, y un nombre escrito con otras mayúsculas toma la grafía existente. Una clase para la que hay una [plantilla de partida](#starter-templates) empieza con ella (un periódico con Periódico, una lápida con Lápida, un libro con Libro, lo electrónico con Registro en línea, y las películas y los manuscritos con Registro de archivo), y puede cambiarla enseguida. **✕** saca una clase de la lista, y eliminar una plantilla saca las clases que la usaban, así que sus fuentes vuelven a la predeterminada del árbol.

En la lista **Plantilla** de una fuente, la primera opción nombra entonces la plantilla de su clase, por ejemplo **La plantilla para las fuentes de tipo Periódico**, en lugar de la del árbol.

### Tal como se pegó <a id="as-pasted"></a>

El texto pegado de una cita se conserva como su atributo **Citation text**, así que Gramps de escritorio también lo conserva. Elegir **Tal como se pegó** lo muestra exactamente como se introdujo, en lugar de escribirlo a partir de los campos: no cambia cuando se edita la fuente o la cita. Una cita que tiene texto pegado y nada elegido se muestra tal como se pegó, como antes las citas con texto manual.

Elegir **Igual que su fuente** u otra plantilla conserva el texto en la cita, así que se puede volver a dividir o mostrar tal como se pegó más adelante.

### Deshacer un cambio <a id="undoing-a-change"></a>

Pegar una cita, editar su texto pegado y elegir una plantilla cambian los registros en un solo paso cada uno, así que cada acción aparece en el **Historial** y se puede deshacer ahí como cualquier otra edición, y lo mismo vale para elegir una plantilla para muchas fuentes a la vez. Las plantillas, los elementos de cita, las plantillas por clase de fuente y la plantilla de visualización predeterminada son preferencias: cambian cuando pulsa **Guardar**, y **Revertir** antes de eso descarta sus cambios, pero las preferencias guardadas no tienen historial propio.

## Sus propias plantillas <a id="your-own-templates"></a>

### Hacer una plantilla <a id="making-a-template"></a>

Preferencias > **Citas** > **Nueva plantilla** abre el editor de plantillas. Una plantilla tiene un **nombre** y dos líneas, en un recuadro con borde:

- la **línea de la fuente**, escrita para la fuente, y
- la **línea de la cita**, escrita para la cita.

**Partir de** rellena las dos líneas con Heredado, Mejorado, una plantilla de partida o una de un sitio web; estas dos últimas dan también su nombre si la plantilla aún no tiene uno. En lo alto del recuadro, «<Tab> completa dentro de los acentos graves.» tiene una (i) que abre una breve lista de cómo se escribe una plantilla. Mientras escribe, muestra unas cuantas citas del propio árbol escritas con la plantilla, y nombra cualquier parte que el servidor no pueda leer. **Aceptar** espera a que las dos líneas se lean sin problemas. Una plantilla nueva pasa a ser la de visualización predeterminada del árbol; **Editar** y **Eliminar** están junto a cada una de las plantillas del árbol. Eliminar la predeterminada vuelve a Heredado. Las plantillas se conservan cuando pulsa **Guardar**.

### Probarla con una cita pegada <a id="trying-it-on-a-pasted-citation"></a>

Debajo de los ejemplos, **Probarla con una cita pegada** toma una cita copiada de un sitio web y muestra cómo la lee la plantilla: el texto con sus elementos marcados, y si la plantilla vuelve a escribir el texto exactamente igual. Si no encaja, dice por qué: no todas sus palabras propias están en el texto, o encaja solo poniendo casi todo el texto en un elemento. Una plantilla con un hueco que calcula algo (una función, por ejemplo) sigue escribiendo citas, pero no puede leer las pegadas, y dice cuál es el hueco. Lo más fácil para escribir la plantilla de un sitio web es partir de tres o cuatro citas reales de ese sitio, e ir ajustándola hasta que cada una se divida como quiere.

### Cómo se escribe una plantilla <a id="how-a-template-is-written"></a>

Una plantilla es texto corriente, con los elementos de cita que hay que rellenar entre acentos graves. La línea de la cita de la plantilla de partida Registro en línea, por ejemplo, es así:

```
[`Qué es el registro`][ (`Dirección web`[ : accessed `Fecha de consulta`])][; citing `Dónde está el original`][, `Página o número`]
```

- **`` `Nombre del elemento` ``** se reemplaza por el valor de ese elemento: cualquier nombre de los [Elementos de la cita](#citation-elements). Tab completa los nombres, y cada uno se muestra con el sitio donde se guarda.
- **Cualquier otra cosa** entre acentos graves es una expresión de [GOQL](GOQL.es), igual que en una [columna de lista](Search-and-Filters.es#adding-a-column-of-your-own), así que puede seguir enlaces a otros registros: un atributo sin nombre de elemento, como `` `attribute_list['Film'].value` ``, o una función como `` `len(notes)` `` (véase [Campos que puede usar](#fields-you-can-use)).
- **Las plantillas se guardan con las rutas de los campos**, no con los nombres de los elementos, así que las versiones anteriores de Gramps Connect y el servidor las leen sin cambios, y renombrar un elemento nunca estropea una plantilla.
- **`[ ... ]`** es una parte opcional: se omite cuando está vacío algún campo de dentro, así que un autor o una página que faltan nunca dejan una coma o un guion sueltos. Las partes opcionales pueden ir unas dentro de otras; que una interior esté vacía no quita la exterior.
- **Los separadores al principio de una parte** (espacios, `,` `;` `:` `.` y guiones) se omiten también cuando no hay nada antes de la parte en su línea. Así, `` `author`[, "`title`"] `` da `"Title"`, y no `, "Title"`, cuando no hay autor. Un `(` o unas comillas se conservan.
- **La puntuación sobrante se limpia** una vez escrita la línea, así que un campo vacío fuera de `[ ]` tampoco deja signos sueltos: se omite una coma, un punto y coma o unos dos puntos justo después de otro de esos signos, al final mismo de la línea (aunque sea justo antes de unas comillas de cierre) o junto a un paréntesis o corchete; desaparecen `()`, `[]` y `""` si están vacíos; y los espacios dobles pasan a ser uno. Así, `"Title,"` sin nada detrás pasa a ser `"Title"`, y `"Local News," , p. 3` pasa a ser `"Local News," p. 3`. Solo se limpia la puntuación que escribió la plantilla, nunca nada del valor de un campo.
- **`*italic*` y `**bold**`** funcionan como en Markdown: `` *`title`* `` escribe el título en cursiva. Estas marcas solo se leen en el texto propio de la plantilla, nunca en el valor de un campo, y una marca abierta dentro de una parte `[ ]` tiene que cerrarse en esa misma parte.
- **Una barra invertida** convierte el carácter siguiente en texto corriente: `\[` y `\]` para los corchetes, `` \` `` para un acento grave, `\*` para un asterisco, `\\` para una barra invertida.

### Elementos de la cita <a id="citation-elements"></a>

Las partes de las que se compone una cita, según la terminología de *Evidence Explained*: las plantillas se escriben con sus nombres, y las citas pegadas se dividen en ellas. Preferencias > **Citas** > **Elementos de la cita** enumera cada uno con el sitio donde se guarda. Los azules están en la fuente, compartidos por todas sus citas; los naranjas, en la cita.

| Elemento | Se guarda en |
|---|---|
| Título | el título de la fuente |
| Autor | el autor de la fuente |
| Editorial, año | la información de publicación de la fuente |
| Título corto | la abreviatura de la fuente |
| Clase de registro | el atributo **Medium** de la fuente |
| Sitio web o archivo | el nombre del primer repositorio de la fuente |
| Número de catálogo | su número de catálogo en él |
| Dónde está el original | el atributo **Original** de la fuente |
| Qué es el registro | el atributo **Item** de la cita |
| Página o número | el volumen/página de la cita |
| Dirección web | el atributo **URL** de la cita |
| Fecha de consulta | el atributo **Accessed** de la cita |
| Fecha del registro | la fecha de la cita |
| Registro original | el atributo **Original** de la cita |
| Contribuidor | el atributo **Contributor** de la cita |
| Confianza | la confianza de la cita |

Puede renombrarlos, cambiar su orden (la barra de herramientas para marcar lo sigue), quitarlos, o usar **Agregar un elemento** para otro atributo, como «Cementerio». **Restablecer los valores predeterminados** devuelve la lista a como estaba. Un atributo que no tiene nombre aquí se muestra con el suyo propio.

### Campos que puede usar <a id="fields-you-can-use"></a>

Además de los nombres de los elementos, una plantilla puede usar cualquier campo por su ruta. En la **línea de la fuente**, los campos son los de la fuente:

| Campo | Qué es |
|---|---|
| `` `title` ``, `` `author` `` | el título y el autor de la fuente |
| `` `pubinfo` `` | su información de publicación |
| `` `abbrev` `` | su abreviatura |
| `` `gramps_id` `` | su ID de Gramps, p. ej. S0012 |
| `` `repositories[0].name` `` | el nombre del primer repositorio que la conserva |
| `` `reporef_list[0].call_number` `` | su número de catálogo en él |
| `` `reporef_list[0].media_type` `` | su tipo de medio en él (libro, película, electrónico, ...) |
| `` `attribute_list['Film'].value` `` | el valor de su atributo «Film» |

En la **línea de la cita**, los campos son los de la cita:

| Campo | Qué es |
|---|---|
| `` `page` `` | el volumen/página de la cita |
| `` `date` `` | su fecha, en el formato de fecha del árbol |
| `` `confidence` `` | su confianza, por su nombre (de Muy Bajo a Muy Alto); Normal no muestra nada |
| `` `gramps_id` `` | su ID de Gramps |
| `` `attribute_list['URL'].value` `` | el valor de uno de sus atributos |
| `` `source.title` `` | un campo de su fuente: `source.` y luego cualquier campo de la fuente |

`[1]` en lugar de `[0]` llega al segundo repositorio, y así sucesivamente. El tipo de un atributo se escribe como lo muestra Gramps, sea uno propio («Film») o uno de los incorporados de Gramps; véase [Un atributo por su tipo](Search-and-Filters.es#an-attribute-by-its-type).

### Plantillas de partida <a id="starter-templates"></a>

Gramps Connect trae cinco plantillas para las clases de registro más comunes, escritas en el estilo por capas que usan los genealogistas para citar fuentes (el descrito en los libros de Elizabeth Shown Mills). Elija una con **Plantilla** para las fuentes a las que convenga, o empiece una plantilla propia con ella mediante **Partir de**.

| Plantilla | Para | Ejemplo |
|---|---|---|
| **Registro en línea** | un registro visto en un sitio web: FamilySearch, Ancestry, FindMyPast, FreeBMD, Find a Grave, un índice en línea | "England and Wales Census, 1881," database with images, *FamilySearch*<br>John Smith household, Leeds, Yorkshire (https://… : accessed 22 November 2026); citing The National Archives, Kew, RG11/4321, folio 56, page 7 |
| **Registro de archivo** | un censo, un registro parroquial o un registro civil visto en un archivo o en microfilm | St Peter's Parish, Baptisms 1810-1840, Leeds, Yorkshire; West Yorkshire Archive Service, RDP68/3/1<br>John Smith baptism, p. 12, no. 96 (3 May 1820); microfilm 1,234,567 |
| **Libro** | un libro impreso | Jane Doe, *A History of Leeds* (London: Smith & Co., 1890)<br>p. 45 |
| **Periódico** | un artículo, impreso o en un archivo en línea | *Leeds Mercury* (Leeds, Yorkshire)<br>"Local News," 4 May 1890, p. 3, col. 2 |
| **Lápida** | una lápida o un monumento conmemorativo | Beckett Street Cemetery, Leeds, Yorkshire<br>John Smith gravestone, section B, grave 412, photographed 12 June 2019 |

Cualquier parte sin nada registrado se omite, así que una fuente sin repositorio o una cita sin URL se siguen leyendo bien.

### Dónde va cada parte <a id="where-each-part-goes"></a>

Las plantillas de partida usan los campos propios de Gramps siempre que hay uno:

| Parte de la cita | Dónde se guarda |
|---|---|
| Título de la base de datos, el registro, el libro o el periódico | el **Título** de la fuente |
| Autor | el **Autor** de la fuente |
| Editorial, lugar y año («London: Smith & Co., 1890») | la **información de publicación** de la fuente |
| Sitio web o archivo | un **Repositorio** (su nombre) |
| Referencia de archivo o película de toda la fuente | el **Número de catálogo** de la referencia al repositorio |
| Volumen, página, folio, entrada, distrito de empadronamiento | el **volumen/página** de la cita |
| Fecha del registro (en una lápida, cuándo se fotografió) | la **Fecha** de la cita |
| Una transcripción | una **Nota** en la cita |

Para lo que Gramps no tiene campo leen estos atributos, que se agregan en los Atributos propios de la fuente o de la cita:

| Atributo | En | Qué contiene | Ejemplo |
|---|---|---|---|
| **Place** | Fuente | el lugar que abarca la colección, o dónde está un periódico o un cementerio | Leeds, Yorkshire |
| **Medium** | Fuente | la forma que tiene | database with images |
| **Original** | Fuente | los registros originales de los que se hizo una base de datos en línea | The National Archives, Kew |
| **Item** | Cita | qué registro es | John Smith household |
| **URL** | Cita | la dirección web del propio registro | https://www.familysearch.org/ark:/… |
| **Accessed** | Cita | cuándo lo vio en línea, como lo escribiría usted | 22 November 2026 |
| **Film** | Cita | un número de película, cuando cambia de un registro a otro | 1,234,567 |

Los atributos se conservan tal como se escriben, y Gramps de escritorio también los conserva. Sus propias plantillas pueden usar los nombres de atributo que quiera; estos son simplemente los que leen las de partida.

### Datos privados <a id="private-data"></a>

Una plantilla no puede mostrar a nadie más de lo que puede ver. Para quien no puede ver registros privados (un invitado), un atributo, un repositorio o una fuente privados están simplemente vacíos, así que su parte de la plantilla se omite.

### Velocidad <a id="speed"></a>

Las plantillas las rellena el servidor, así que el texto con formato de una cita aparece un momento después que el resto de su página; Heredado y Mejorado aparecen al momento.

Algunos sitios rellenan ellos mismos las plantillas, en el navegador, así que se ven al momento:

- El diálogo **Plantilla** escribe este registro con todas las plantillas en cuanto se abre.
- Los **Ejemplos de este árbol** del editor de plantillas cambian mientras escribe. El servidor sigue comprobando la plantilla cuando deja de escribir, y nombra cualquier parte que no pueda leer.
- El tablero de pruebas y **¿Tiene una pista?** rellenan las plantillas a partir de los registros del tablero, así que las citas aún sin guardar se ven también con la plantilla propia del árbol.

Leen los mismos campos, posiciones `[0]`, atributos `['Name']`, `source.` y `repositories[0].` que el servidor. Una plantilla que usa algo más (una función de GOQL como `len()`) la sigue rellenando el servidor. Para un invitado en un árbol muy grande, esto puede tardar alrededor de un segundo. Volver a una cita que acaba de ver muestra su texto enseguida mientras se comprueba de nuevo.

## Una bibliografía de las fuentes de un registro <a id="a-bibliography-of-a-records-sources"></a>

El gramplete de vista **Bibliografía** (de la Tienda de Grampletes, para personas, familias, eventos, lugares, objetos, fuentes y citas) enumera todas las fuentes que hay detrás del registro seleccionado como una bibliografía numerada: cada fuente una vez, con sus citas debajo señaladas con letras, cada una escrita en su propio formato, y un **Copiar** para la lista entera. Haga clic en un número para abrir su fuente, o en una letra para abrir esa cita. En una persona reúne sus propias citas y las de sus nombres, eventos y familias. Los autores de grampletes pueden mostrar la misma lista con `bibliography()`; véase [Grampletes](Gramplets.es#bibliographies-in-your-own-gramplets).

## Gramps de escritorio <a id="gramps-desktop"></a>

Todo lo descrito aquí se guarda de formas que Gramps de escritorio conserva:

- El texto pegado es el atributo **Citation text** de la cita.
- Una plantilla elegida, o Tal como se pegó, es un atributo **Citation template** de la fuente o de la cita.
- La plantilla de visualización predeterminada, las plantillas y los elementos de cita del árbol forman parte de sus Preferencias.

Sin embargo, Gramps de escritorio no los usa para escribir sus informes: estos siguen su propia preferencia sobre el formato de las citas. Los atributos simplemente se quedan en los registros, visibles en los editores de Gramps de escritorio, y vuelven a Gramps Connect sin cambios.
