<!-- translated-from-sha: 99d3ca9d5df7 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](GOQL) · [Deutsch](GOQL.de) · [Français](GOQL.fr) · [Nederlands](GOQL.nl) · [简体中文](GOQL.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# GOQL

Cada vista de lista de Gramps Connect (Personas, Familias, Eventos,
etc.) tiene un cuadro de búsqueda. Por defecto, escribir en él hace una
coincidencia rápida de texto simple sobre unos pocos campos comunes de
esa vista (para Personas: ID de Gramps y nombre; para Lugar: ID, título
y nombre del lugar; etc.), suficiente para la mayoría de las búsquedas
cotidianas, y es el comportamiento de forma predeterminada porque es más sencillo que
un lenguaje de consulta.

Junto al cuadro hay una casilla: **«Usar Gramps Object Query
Language».** Actívela y ese mismo cuadro acepta en cambio una condición
GOQL completa (gramps-object-query-language): un pequeño lenguaje creado
específicamente para consultar registros de Gramps, capaz de cosas que la
coincidencia de texto simple no puede ni rozar: recorrer relaciones (una
unión o join, en términos de bases de datos: «todas las familias en las
que la madre y el padre comparten apellido») e incluso recorrerlas hacia
atrás («todas las notas a las que ya nada apunta»). Esta página es para
cualquiera que quiera escribir una de esas condiciones; no hace falta
experiencia en programación.

![Activar GOQL en el cuadro de búsqueda de la lista de personas y escribir 'London' in birth.place.title, que llega desde cada persona al lugar de su evento de nacimiento: la lista se reduce a las 18 personas nacidas en Londres](images/goql.gif)

GOQL es también lo que hay detrás de las llamadas `filter()`/`db.
get_number_of()` de los [Gramplets](Gramplets.es) y del argumento `where=` de
`people()`/`families()`/etc.: la misma sintaxis que escribiría en el
cuadro de búsqueda con la casilla activada también funciona desde el
código Python de un complemento. (`db.get_number_of()` y el antiguo
`count()` a secas son funciones de la API de grampletes para contar
registros coincidentes, no el `any`/`len` propio de GOQL que se explica
más abajo: cosas distintas con el mismo nombre.)

¿No quiere escribirlo a mano en absoluto? El **botón «Filtros»** junto
al título de cada lista ofrece decenas de reglas comunes como simples
casillas (combinables con Y/O, anidables y negables) y construye
exactamente el mismo GOQL por debajo, mostrado en solo lectura para que
vea lo que ha escrito. Consulte la lista de funciones de la página
Descripción general para más detalles. Su «+ Nueva regla
personalizada…» es el único lugar dentro de ese diálogo que todavía
acepta una condición GOQL escrita a mano, con la misma sintaxis que toda
esta página; una vez guardada y con nombre, se reutiliza como una casilla
normal a partir de entonces, sin volver a escribirla nunca.

## La idea básica <a id="the-basic-idea"></a>

Una consulta siempre se escribe en el contexto de una vista (Persona,
Familia, Evento, etc.) y es solo una condición:

```python
surname == 'Smith'
```

Se lee así: *en la vista Personas, buscar los registros cuyo apellido sea
igual a 'Smith'*. La vista en la que busca determina a qué tipo de
registro se aplica la condición.

Unos pocos símbolos aparecen una y otra vez:

| Símbolo | Significa |
|--------|-------|
| `==`, `!=` | es igual a / no es igual a |
| `<`, `<=`, `>`, `>=` | es menor que, como máximo, mayor que, como mínimo (anterior/posterior, más pequeño/más grande) |
| `and`, `or`, `not` | combinan condiciones, o invierten una |
| `in [ ... ]` | coincide con cualquiera de una lista de valores |
| `'text' in field` | coincide si `field` contiene `'text'` en cualquier parte |
| `like(field, 'pattern')` | coincide con un patrón de texto, donde `%` significa «cualquier cosa» |
| `regex(field, 'pattern')` | coincide con una expresión regular, para quienes ya las conocen |

Los valores de texto van entre comillas simples (`'Smith'`); los números
no (`1968`).

## Combinar condiciones <a id="combining-conditions"></a>

`and` exige que ambos lados sean verdaderos; `or` solo necesita uno.
Ambos se leen con naturalidad: `gender == Person.MALE and surname ==
'Smith'` encuentra a todos los hombres apellidados Smith, mientras que
`given_name == 'John' or surname == 'Doyle'` encuentra a todos los
llamados John *o* a cualquiera apellidado Doyle. Mezclar ambos funciona
igual que en la aritmética corriente, donde la multiplicación se hace
antes que la suma (`and` se evalúa antes que `or`), pero los paréntesis
dejan clara la intención en cualquier caso: `(gender == Person.MALE and
surname == 'Smith') or given_name == 'Mary'` encuentra a todos los
varones Smith, más a cualquiera llamada Mary, sea del sexo que sea.

`not` invierte una condición y coincide siempre que lo que contiene *no*
sea verdadero: `not (surname == 'Smith')` son todas las personas cuyo
apellido no es Smith. Las comparaciones también se pueden encadenar, como
permite el Python real: `Date('Jan 1, 1900') < birth.date.sortval <
Date('Jan 1, 1950')` encuentra a todas las personas nacidas estrictamente
entre esas dos fechas, en una línea en lugar de dos unidas con `and`.

## Coincidencias de texto <a id="matching-text"></a>

Además del `==` simple, unas cuantas formas más flexibles de comparar
texto cubren la mayoría de las búsquedas cotidianas. `given_name in
['John', 'Jane']` coincide con cualquier nombre de la lista; agregue tantos
como quiera. `'an' in given_name` coincide en cualquier parte del nombre
(Jane, Alexander, Susan, ...) sin necesidad de comodines. `like(field,
'J%')` coincide con un patrón en el que `%` significa «cualquier cosa»,
así que `like(given_name, 'J%')` coincide con John, Jane, James, etc.
Para quien ya se maneje con expresiones regulares, `regex(field,
'pattern')` es aún más potente: `regex(surname, '^[SD]')` encuentra de
una vez a todos los Smith y Doyle, algo que `like(...)` no puede expresar
sin escribir una condición aparte para cada letra inicial.

## Llegar a registros relacionados <a id="reaching-related-records"></a>

Un campo no tiene por qué estar directamente en el registro que está
buscando. `birth` y `death` van de una persona a su evento de nacimiento o
de defunción, así que `birth.date.sortval` es la fecha de ese evento, y
`birth.place.title` da un paso más, hasta el lugar de ese evento. La misma
idea funciona con otros tipos de registro: `father` y `mother` van de una
familia al registro Persona de cada progenitor (`father.surname ==
'Smith'`), `source` va de una cita a lo que cita, y `enclosed_by` va de un
lugar al lugar que lo contiene (el condado de una ciudad, por ejemplo; y
se encadena consigo mismo, así que `enclosed_by.enclosed_by.title` sube
dos niveles).

Los dos lados de una comparación pueden ser una de estas rutas, no solo un
valor fijo, que es lo que hace posible una consulta como «familias en las
que la madre y el padre comparten apellido»: `father.surname ==
mother.surname`. Encadenar y comparar se pueden combinar libremente:
`father.birth.date.sortval < Date('Jan 1, 1850')` avanza dos pasos desde
una familia (hasta el padre y luego hasta *su* evento de nacimiento) para
encontrar generaciones anteriores sin saber de antemano quiénes son.

No hay límite al número de saltos que puede dar una ruta, y cada salto
puede llegar a un tipo de registro totalmente distinto. Partiendo de la
vista Familias, `father.birth.place.title == 'Chicago, Cook, Illinois,
USA'` va de la familia al registro Persona del padre, de ahí a su Evento
de nacimiento y de ahí al Lugar de ese evento: tres saltos por tres tipos
de registro distintos, terminando en el nombre del lugar, todo en una
línea. El mismo encadenamiento funciona desde cualquier vista, en
cualquier combinación que permitan las relaciones anteriores.

## Colecciones: `any` y `len` <a id="collections-any-and-len"></a>

Una persona tiene exactamente un evento de nacimiento, pero cualquier
número de hijos, notas, citas u objetos asociados: eso
necesita otro tipo de comprobación. `any(c.given_name == 'Steve' for c in
children)` coincide con una familia si *alguno* de los hijos cumple la
condición; omitir la condición (`any(n for n in notes)`) solo pregunta si
hay algo asociado, que es como `not any(n for n in notes)` encuentra a
las personas sin ninguna nota registrada. `len(...)` pregunta «cuántos»
en lugar de «al menos uno»: `len([c for c in children]) > 2` encuentra
familias con más de dos hijos, y `len([c for c in children if c.gender ==
Person.MALE]) > 1` lo restringe a contar solo los hijos varones.
Dos recuentos se pueden comparar entre sí: `len([c for c in
child_ref_list if c.frel == "Birth" and c.mrel ==
"Birth"]) == len(children)` encuentra las familias en las que
cada hijo es hijo biológico de ambos padres.

La lista también puede recoger un campo de cada entrada, y
`distinct(...)` a su alrededor cuenta cada valor distinto una sola vez:
`len(distinct([f.father for f in parent_families])) > 1` encuentra a las
personas con más de un padre entre sus familias de origen (un hombre que
es padre en dos de ellas cuenta una vez), y `len(distinct([e.place for e
in events])) > 1` a las personas cuyos eventos ocurrieron en más de un
lugar. Las entradas en las que el campo está vacío se omiten, así que
`len([f.father for f in parent_families])` cuenta las familias que
tienen padre. Por ahora `distinct` solo se puede contar, y necesita GOQL
0.5.19 o posterior en el servidor.

Para seguir una sola entrada de una colección, indique su posición:
`parent_families[0]` es la primera familia de origen de una persona, que
Gramps trata como sus padres principales, y la ruta continúa desde ahí
igual que después de `father` o `birth`.
`parent_families[0].father.primary_name` es el padre de una persona, y
desde la vista de Familias,
`father.parent_families[0].father.birth.place.title ==
father.birth.place.title` encuentra las familias cuyo padre nació donde
nació su propio padre. Lo mismo funciona con `families[0]`,
`children[0]`, `citations[0]` y las demás colecciones del registro. Una
persona sin familia de origen simplemente no tiene valor ahí.

Una vez que ha seguido un enlace así, una colección del otro lado solo se
puede indexar también: `parent_families[0].children[0].gender` funciona, pero
`len(parent_families[0].children)` no, así que el autocompletado con Tab la
ofrece como `children[`. Para contar, use en su lugar la lista de hijos
propia de la familia: `len(parent_families[0].child_ref_list) - 1` es el
número de hermanos de una persona en su familia de origen principal. La
aritmética con un recuento así, después de un enlace, necesita GOQL 0.5.21 o
posterior en el servidor.

Para elegir por una condición en lugar de por posición, tome una entrada
de una comprensión de lista: `[a.value for a in attribute_list if
a.type == 'Occupation'][0] == 'Farmer'` encuentra a
las personas cuyo primer atributo de Ocupación es Farmer, y `[f for f in
parent_families if f.father.surname == 'Smith'][0].mother.primary_name`
continúa del mismo modo dentro de la familia elegida.

Para los atributos hay una forma abreviada:
`attribute_list['Occupation'].value == 'Farmer'` significa lo mismo que
la comprensión anterior. Funciona con los tipos de atributo propios de
Gramps y con los que usted haya creado («Film», «Color de pelo»), en el
propio registro o a un enlace de distancia
(`source.attribute_list['Film'].value` desde una cita).

## Referencias inversas: `backlinks` <a id="reverse-references-backlinks"></a>

Todas las colecciones anteriores van *hacia fuera*: los propios hijos de
una familia, las propias notas de una persona. `backlinks` es la única
colección que va en sentido contrario: ¿hay algo más en el árbol que
apunte *a* este registro? Está disponible en los diez tipos de registro,
incluso en los que no tienen colecciones propias hacia fuera (una
Etiqueta no tiene hijos ni notas propias, pero muchos registros pueden
estar etiquetados, así que la condición `backlinks` de `Tag` encuentra
etiquetas que nada usa):

```python
not any(bl for bl in backlinks)                                    # nada hace referencia a este registro
any(bl._class == 'Person' for bl in backlinks)                     # al menos una Persona hace referencia a él
any(bl for bl in backlinks) and len([bl for bl in backlinks]) > 1  # referenciado por más de una cosa
```

Esto es lo que hace posible una consulta como «todas las fuentes que ya
nadie cita» o «todos los lugares sin ningún evento registrado en ellos»:
`not any(bl for bl in backlinks)`, ejecutado en la vista Fuentes o
Lugares.

`_class` es el único campo que puede comprobar una condición
`backlinks`: el tipo de registro del que hace la referencia
(`'Person'`, `'Family'`, ...). Como quien hace la referencia en un
retroenlace puede ser cualquiera de los diez tipos de registro a la vez,
`_class` no se puede seguir más a fondo como una relación normal (no
existe `_class.primary_name`), pero sí acepta `in`/`not in` con una
lista:

```python
any(bl._class in ['Person', 'Family'] for bl in backlinks)
any(bl._class != 'Media' for bl in backlinks)
```

`len([bl for bl in backlinks])` funciona exactamente igual que el
`len(...)` anterior.

## Aritmética <a id="arithmetic"></a>

Los números se pueden sumar, restar, multiplicar y dividir: `+`, `-`,
`*`, `/`, y `//` para redondear hacia abajo. `death.date.dateval[2] -
birth.date.dateval[2] > 90` encuentra a las personas que murieron más de
90 años después del año en que nacieron; `(death.date.sortval -
birth.date.sortval) // 365` cuenta en cambio los años completos entre
las fechas exactas (`sortval` cuenta días). Desde la vista de Familias,
`mother.birth.date.dateval[2] > father.birth.date.dateval[2] + 10`
encuentra a las madres más de diez años menores que el padre.

Una fecha en sí no es un número, así que use su `.sortval` o
`.dateval[2]` (el año). Cuando falta un valor, como una defunción no
registrada o un evento de nacimiento introducido sin fecha, el resultado
queda vacío en lugar de ser erróneo.

### Unir texto <a id="joining-text"></a>

`+` también une texto: `primary_name.first_name + ' ' +
primary_name.surname_list[0].surname` da «John Smith», que es una columna
útil (véase más abajo). No se puede unir un texto con un número, y si falta
alguna parte el resultado queda vacío.

### Elegir el primer valor que no esté vacío <a id="picking-the-first-value-that-isnt-empty"></a>

`or` entre dos valores da el primero que no está vacío, así que
`primary_name.call or primary_name.first_name` es el nombre corto de una
persona, o su nombre de pila si no tiene nombre corto. También funciona con
números: `birth.date.dateval[2] or death.date.dateval[2]` es el año de
nacimiento, o el de defunción cuando el nacimiento no tiene fecha. Póngalo
entre paréntesis para combinarlo con otra cosa: `(primary_name.call or
primary_name.first_name) + ' ' + primary_name.surname_list[0].surname`.
En un filtro, compárelo con algo, como `(primary_name.call or
primary_name.first_name) == 'Will'`; `or` entre condiciones funciona como
antes.

Unir texto y elegir un valor con `or` necesitan GOQL 0.5.28 o posterior en
el servidor.

## Fechas <a id="dates"></a>

`Date('...')` entiende texto de fecha corriente, así que
`birth.date.sortval >= Date('Jan 1, 1968')` encuentra a todas las
personas nacidas ese día o después. Algo que conviene saber: `sortval`
es siempre un único punto en el tiempo, sin ningún calificativo de
«hacia», «antes de» o «estimado»: una fecha de nacimiento introducida
como «antes de 1968» tiene el *mismo* `sortval` que un simple «Jan 1,
1968», así que una comparación `>=` contaría a esa persona como nacida en
la fecha límite o después, aunque «antes de» signifique lo contrario.
Cuando esa distinción importe, compare `birth.date.modifier` con una
constante con nombre, como `Date.MOD_ABOUT`.

## Constantes con nombre <a id="named-constants"></a>

Algunos campos, como el sexo de una persona o la confianza de una cita,
se comparan con una constante con nombre en lugar de con un número en
bruto (`gender == Person.MALE` o `confidence >= Citation.CONF_HIGH`),
tomada directamente del propio Gramps para que nunca se desincronice de
lo que Gramps realmente guarda.

### Comparar un tipo con su nombre <a id="comparing-a-type-with-its-name"></a>

Un tipo, como el tipo de un evento, el tipo de relación de una familia o el
parentesco de un hijo con uno de sus padres, se puede comparar con su nombre:
`type == 'Census'` en Eventos, `type in ['Birth', 'Baptism']`, `birth.type ==
'Baptism'` en Miembros, o `any(c.frel == 'Adopted' for c in
child_ref_list)` en Familias. Las mayúsculas no importan. El nombre puede
ser el inglés de Gramps o el del idioma en que Gramps se ejecuta en el
servidor.

Un nombre que Gramps no trae incorporado se toma como un tipo personalizado
creado por usted, así que `type == 'Tax list'` encuentra los eventos cuyo
tipo se escribió como «Tax list». Es la única forma de pedir un tipo
personalizado concreto; las constantes con nombre de arriba solo abarcan los
propios de Gramps.

Comparar un tipo con su nombre necesita GOQL 0.5.20 o posterior en el
servidor.

## Mostrar un valor como columna <a id="showing-a-value-as-a-column"></a>

Las mismas rutas que filtran también se pueden mostrar: el diálogo de
Columnas de una lista (el engranaje junto a su título) agrega una columna
para cualquier expresión, como `birth.place.title` o `len(citations)`.
Vea [Las columnas de una lista](Search-and-Filters.es#a-lists-columns).

## Lo que GOQL no puede hacer <a id="things-goql-cant-do"></a>

GOQL es un conjunto pequeño y fijo de piezas, no un lenguaje de
programación completo: todo lo que quede fuera de los patrones anteriores
se rechaza con un error en lugar de intentar adivinarlo.

## Más información <a id="learning-more"></a>

Esta página cubre los patrones cotidianos; el botón «i» del propio cuadro
de búsqueda, junto al campo de búsqueda de cada vista, enumera los campos
y relaciones exactos disponibles en *esa* vista. Para la referencia
completa de la sintaxis (cada operador, relación, colección y caso
límite, además del razonamiento detrás de cada uno), consulte
[`where_expr.md`](https://github.com/dsblank/gramps-object-query-language/blob/main/docs/where_expr.md)
en el repositorio
[gramps-object-query-language](https://github.com/dsblank/gramps-object-query-language),
el proyecto sobre el que se construye GOQL.
