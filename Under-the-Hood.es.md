<!-- translated-from-sha: 6861c1849d85 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Under-the-Hood) · [Deutsch](Under-the-Hood.de) · [Français](Under-the-Hood.fr) · [Nederlands](Under-the-Hood.nl) · [简体中文](Under-the-Hood.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Bajo el capó

Notas de implementación que no encajan en el hilo narrativo de
[Arquitectura](Architecture.es): detalles que conviene conocer si está
depurando algo, revisando qué guarda la aplicación y dónde, o preguntándose
por qué se comporta de cierta manera.

## Almacenamiento del navegador: `sessionStorage` frente a `localStorage` <a id="browser-storage-sessionstorage-vs-localstorage"></a>

Ambos están delimitados por el **perfil del navegador + origen**, no por
quien haya iniciado sesión. Si el usuario A cierra sesión y el usuario B
la inicia en el mismo navegador (mismo equipo, mismo perfil del
navegador), la pestaña del usuario B parte de lo que ya contenía el
almacenamiento de ese origen, a menos que la aplicación lo borre o le
asigne un espacio de nombres explícitamente. Gramps Connect reparte su
almacenamiento del lado del cliente entre las dos API exactamente según
esa línea:

**`sessionStorage`** (`app/src/auth/auth.ts`) guarda el token de acceso,
el token de actualización, el nombre de usuario y la diferencia entre el
reloj del servidor y el del navegador. `logout()` borra explícitamente los
cuatro, y `sessionStorage` no sobrevive al cierre de la pestaña, así que
un nuevo inicio de sesión siempre empieza limpio y aquí no se filtra nada
entre usuarios.

Los tokens de acceso duran 15 minutos. La aplicación renueva uno poco
antes de que caduque, juzgando la caducidad según el reloj del servidor
(medido a partir de cada token nuevo), para que un navegador con el reloj
desajustado no envíe tokens caducados. Una petición que aun así sale con
un token caducado —normalmente una iniciada justo antes de que el
equipo entrara en suspensión— se vuelve a enviar una vez con un token
renovado (`apiFetch()`), y una imagen que no carga lo reintenta con el
token actual, de modo que al despertar el equipo no quedan partes de la
página con error.

**`localStorage`** guarda las preferencias de la interfaz y, a diferencia
de los tokens de autenticación, **nada de ello se borra al cerrar
sesión**.

Todas las claves, en ambos almacenes, se definen en un solo archivo,
`app/src/store/storageKeys.ts`, y siguen un mismo patrón:
`gramps-connect:<camelCaseName>`, con partes separadas por `:` para las
claves construidas en tiempo de ejecución
(`gramps-connect:blogDraft:<treeId>:<username>`). Una prueba falla si
cualquier otro archivo escribe una clave, así que una nueva tiene que
agregarse allí y marcarse como ajuste (incluido en Exportar / Importar /
Restablecer los ajustes de Preferencias) o como excluida (inicio de sesión,
estado de cada pestaña, historial de Visitados y Actividad).
También se traslada allí la elección claro/oscuro de Mantine, como
`gramps-connect:colorScheme`.

Algunos ejemplos:

| Clave | Alcance | Archivo |
|---|---|---|
| `gramps-connect:homePerson` | por árbol (con clave `getTreeId()`) | `app/src/store/homePersonPreference.ts` |
| `gramps-connect:columnWidths` | global | `app/src/store/columnWidths.ts` |
| `gramps-connect:treeManualExpand` | global | `app/src/store/treeExpandPreference.ts` |
| `gramps-connect:asideWidths` | global | `app/src/App.tsx` |
| `gramps-connect:mapViewport` | global | `app/src/components/visuals/MapCanvas.tsx` |
| `gramps-connect:browserNotifications` | global | `app/src/store/browserNotifications.ts` |

Las versiones anteriores usaban nombres mezclados
(`gramps-connect_column_widths`, `gramps-connect.lang`,
`mantine-color-scheme-value`, ...). `app/src/store/storageMigration.ts` los
traslada una vez a los nombres nuevos, al iniciar, antes de que nada los lea,
incluidas las claves de inicio de sesión, de modo que la actualización no
cierra la sesión de nadie.

Ninguna de estas claves tiene espacio de nombres por usuario, y solo
`homePerson` lo tiene por árbol. Efecto práctico: en un equipo
compartido, la siguiente persona que inicie sesión (incluso en otro árbol,
en el caso de las claves globales) hereda los anchos de columna, los
tamaños de los paneles, la vista del mapa y la opción de notificaciones
del usuario anterior y, si es el mismo árbol, también su elección de
persona inicial. No se expone nada sensible (aquí no hay datos del árbol
ni credenciales, solo preferencias de visualización), pero es un
comportamiento real que un usuario podría notar y preguntar.

Si alguna vez se quiere aislamiento por usuario, la solución es el mismo
patrón que ya usa `homePersonPreference.ts` para delimitar por árbol:
indexar el objeto guardado por id de usuario (o nombre de usuario) en
lugar del id del árbol, o además de él.

## Panel de relacionados/detalles: repintado instantáneo al volver <a id="relateddetail-pane-instant-repaint-on-revisit"></a>

La obtención por registro del panel superior derecho (y del panel inferior
«Reference detail») (`fetchObjectExtended`,
`app/src/store/objectDetail.ts`) se apoya en una pequeña caché en memoria
de tipo stale-while-revalidate, con clave vista + handle y limitada a 50
entradas (expulsión LRU). Al salir de un registro y volver a él, se
repinta inmediatamente el último detalle conocido en lugar de mostrar un
indicador de carga; las vistas de lista subyacentes (`DataTable`) ya lo
hacían mediante su `ViewStore`/caché SQLite persistente (véase
[Arquitectura](Architecture.es)); esto cierra la misma brecha para el panel
de detalles, que antes volvía a obtenerlo todo desde cero en cada montaje.

No es una caché real en el sentido de «omitir la petición»: cada montaje
sigue llamando a `fetchObjectExtended` exactamente igual que antes y
sobrescribe la entrada de la caché con el resultado nuevo. Igual que las
claves de `localStorage` anteriores, es una caché a nivel de módulo: no se
borra al cerrar sesión ni al cambiar de árbol.

El panel también vuelve a obtener los datos cada vez que la
[sincronización en vivo](Architecture.es#live-sync) informa de *cualquier*
cambio en el árbol, no solo de un cambio en su propio par (vista, handle).
La ruta normal de la sincronización en vivo solo incrementa la revisión de
un `ViewStore` ante un cambio que coincida con la tabla/handle de ese
almacén, lo cual es preciso para las vistas de lista pero no basta aquí:
una edición hecha en *otro* registro incrustado en las referencias
resueltas de este (el texto de una nota, la fecha de un evento traída
mediante `extend=all`/retroenlaces) no provocaría de otro modo una nueva
petición, así que seguiría obsoleta hasta que el panel se volviera a
montar. Volver a pedir los datos ante cualquier cambio del árbol
intercambia un poco más de tráfico de sondeo por corrección, en lugar de
volver a deducir qué handles están incrustados: esa forma varía según el
tipo de objeto (véase [Modelo de datos y edición](Data-Model-and-Editing.es)).
