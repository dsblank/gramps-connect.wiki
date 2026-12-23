<!-- translated-from-sha: 347f38c6235e -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](FAQ) · [Deutsch](FAQ.de) · [Français](FAQ.fr) · [Nederlands](FAQ.nl) · [简体中文](FAQ.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Preguntas frecuentes

## ¿En qué se diferencia gramps-connect-desktop del despliegue en servidor? <a id="how-does-gramps-connect-desktop-differ-from-the-server-based-deployment"></a>

gramps-connect-desktop es la versión independiente (véase
[Instalación](Installing.es)). Un solo archivo empaqueta el frontend de
[`app/`](Architecture.es) y el backend de `gramps-web-api` junto con SQLite,
se ejecuta por completo en su propio equipo y solo escucha en
`127.0.0.1` de forma predeterminada: no es accesible a través de una red
salvo que lo inicie con `--host` (consulte
[Instalación](Installing.es#choosing-the-port-or-reaching-it-from-another-computer)), y en el
primer arranque usted mismo crea su cuenta de administrador. Sirve para probar
Gramps Connect en su propio equipo, no para compartir un árbol con nadie
más.

[`deploy/`](Deploying.es) es la forma multiusuario real: `app/` +
`gramps-web-api` en contenedores, con un Postgres real, detrás de Caddy
para TLS, pensado para alojarse de verdad en algún sitio: secretos reales,
un dominio/certificado real y varios usuarios, cada uno con su propio
inicio de sesión. También es la única forma de ver la colaboración en vivo
en acción: la versión independiente es de un solo usuario por diseño, así
que no hay ediciones de nadie más que ver aparecer.

## ¿Cómo se compara gramps-connect-desktop con Gramps Desktop? <a id="how-does-gramps-connect-desktop-compare-to-gramps-desktop"></a>

Están más cerca de lo que podría sugerir el «despliegue en servidor» de
arriba: ambas son aplicaciones de un solo usuario, solo locales, sobre la
misma base de datos de Gramps. Hoy Desktop va muy por delante en
funcionalidad: décadas de herramientas, grampletes e informes nativos que
la capa REST de `gramps-web-api` (todavía) no cubre, así que no es un
sustituto directo. Pero una interfaz más rápida, basada en el navegador,
sobre los mismos datos es una candidata real a rivalizar algún día con
Desktop en el uso diario.

## ¿Se enviarán a algún sitio mis datos o lo que haga en gramps-connect-desktop? <a id="will-my-data-or-anything-i-do-in-gramps-connect-desktop-get-sent-anywhere"></a>

No. De forma predeterminada solo escucha en `127.0.0.1`, la telemetría está desactivada y todo lo
que guarda está en `~/.gramps-connect-desktop` en su propio equipo. La
única excepción opcional es el correo electrónico saliente
(restablecimiento de contraseña, etc.), véase
[Installing#configuration](Installing.es#configuration), que está desactivado
a menos que lo configure deliberadamente.

## ¿Puedo importar mi árbol genealógico real en gramps-connect-desktop? <a id="can-i-import-my-real-family-tree-into-gramps-connect-desktop"></a>

Si está en Gramps 6.0, no hace falta importarlo: Gramps Connect Desktop
puede usar los propios archivos del árbol tal cual, de modo que Gramps y
Gramps Connect lo comparten. Consulte
[Usar un árbol genealógico de Gramps de escritorio](Installing.es#using-a-family-tree-from-desktop-gramps).

Si no, Árboles genealógicos → Importar... acepta un archivo Gramps XML
(`.gramps`) o GEDCOM (`.ged`), igual que el despliegue real. Su paso de
vista previa enumera lo que contiene el archivo y, si el importador tuvo
problemas con algo (lo más habitual, líneas GEDCOM que no entiende),
muestra ese informe, con los números de línea del archivo afectados y un
botón Copiar, antes de que se comprometa a importar. Si la importación
real también informa de problemas, el diálogo los muestra antes de
recargar en lugar de recargar directamente. (El informe necesita un
servidor gramps-web-api v3.23.0 o posterior; los servidores más antiguos
simplemente lo omiten.) En un servidor con cola de tareas, Gramps Web
API 3.24 o posterior termina la importación antes de actualizar el índice
de búsqueda, así que tras recargar un aviso indica que el índice aún se
está actualizando: puede que la búsqueda no encuentre los registros nuevos
hasta que diga que ha terminado. Solo puede ejecutarse a la vez una
importación, restauración o Comprobación y reparación por árbol: si inicia
otra mientras una está en curso, se le indica qué se está ejecutando ya y
quién lo inició, para que pueda volver a intentarlo cuando termine. Eso
sí, no lo trate como su única copia: mantenga
una copia de seguridad de todos modos, como debería hacer con cualquier
herramienta que siga en desarrollo activo.

## ¿Actualizar gramps-connect-desktop borra mis datos? <a id="does-upgrading-gramps-connect-desktop-wipe-my-data"></a>

No: `~/.gramps-connect-desktop` está separado del ejecutable de la
aplicación, así que instalar una versión más nueva reutiliza lo que ya
haya allí. Borre usted mismo esa carpeta si quiere empezar de cero. Volver
después a una versión *anterior* puede requerir un paso más; véase
[Volver a una versión anterior](Installing.es#going-back-to-an-older-version).

## ¿Qué debo copiar como respaldo con gramps-connect-desktop? <a id="what-should-i-back-up-with-gramps-connect-desktop"></a>

Dos cosas, igual que los usuarios de Gramps de escritorio respaldan su
base de datos más `custom_filters.xml` y los archivos `.ini`:

1. **La carpeta `~/.gramps-connect-desktop`**, copiada con la aplicación
   cerrada. Contiene sus árboles, objetos, cuentas de usuario y las
   preferencias propias de cada árbol (formatos de fecha y de lugar,
   plantillas de citas). Sus filtros guardados y reglas personalizadas se
   guardan con los objetos, así que también están en ella.
2. **Sus ajustes**, desde Preferencias → General → Importar y exportar →
   **Exportar los ajustes**. El esquema de colores, el idioma, la disposición
   de las columnas, la posición de las ventanas, los sitios de búsqueda y
   similares los guarda su navegador, que en Linux no forma parte de esa
   carpeta, así que la copia de la carpeta sola puede no incluirlos.
   **Importar ajustes…** en el mismo lugar los restaura.

Aparte, **Árboles genealógicos → Hacer copia de seguridad…** crea un
archivo `.gramps` del árbol para **Restaurar desde una copia de seguridad** o
para Gramps de escritorio. Consulte
[Copias de seguridad](Administration-and-Settings.es#backups) para saber
qué cubre cada una.

## ¿Puede gramps-web (el otro frontend web de Gramps) usar el mismo backend? <a id="can-gramps-web-the-other-gramps-web-frontend-run-against-the-same-backend"></a>

Sí, en el despliegue en servidor. El backend de [Despliegue](Deploying.es) es
una instancia normal y sin modificar de `gramps-web-api`, así que
`gramps-project/gramps-web` también puede apuntar a él: los mismos datos,
los mismos árboles/usuarios, solo una interfaz distinta en otro puerto.
Consulte [Deploying#running-gramps-web-alongside-gramps-connect](Deploying.es#running-gramps-web-alongside-gramps-connect)
para ver cómo conectarlo.

## ¿Qué formatos de archivo genealógico admite Gramps Connect? <a id="what-genealogy-file-formats-does-gramps-connect-support"></a>

Gramps XML (`.gramps`) y GEDCOM (`.ged`), los mismos formatos que usan
Gramps Desktop y gramps-web, así que un árbol puede pasar libremente entre
los tres.

## ¿Puedo tener Gramps Connect abierto en más de una pestaña del navegador a la vez? <a id="can-i-have-gramps-connect-open-in-more-than-one-browser-tab-at-once"></a>

Sí: cada pestaña es un cliente independiente del mismo backend
`gramps-web-api` (véase [Arquitectura](Architecture.es)); las pestañas nunca
se comunican entre sí ni guardan por sí mismas los datos de su árbol.
Trabajar en distintas personas, lugares o eventos en distintas pestañas es
totalmente seguro y agrega una carga insignificante: la única actividad en
segundo plano de cada pestaña es el pequeño sondeo de la sincronización en
vivo cada pocos segundos (véase
[Architecture#live-sync](Architecture.es#live-sync)).

Dos cosas hacen que esto sea seguro y no solo «normalmente bien»:

- **El almacenamiento está delimitado para que las pestañas no
  interfieran.** Su inicio de sesión vive en el `sessionStorage` de cada
  pestaña, así que cada pestaña inicia su propia sesión (véase
  [Bajo el capó](Under-the-Hood.es#browser-storage-sessionstorage-vs-localstorage)).
  Lo único que las pestañas *sí* comparten son pequeñas preferencias de
  interfaz en `localStorage` (anchos de columna, último nodo del árbol
  expandido, ...), nunca datos genealógicos.
- **El único riesgo real, editar el mismo registro en dos pestañas, se
  detecta antes de que pueda causar daños.** Guardar una
  Persona/Evento/Lugar/etc. es una escritura del objeto completo; antes de
  enviarla, la aplicación vuelve a obtener ese registro y lo compara con
  lo que había cuando lo abrió para editarlo (`saveAll()` de
  `app/src/store/draftStack.ts`). Si cambió en otro sitio mientras tanto
  (otra pestaña u otro usuario en un servidor compartido), el guardado se
  bloquea con un error que le indica que vuelva a abrirlo, en lugar de
  sobrescribir sin avisar a quien guardó primero.

## ¿Es seguro usar la base de datos SQLite de la versión de escritorio desde varias pestañas? <a id="is-the-desktop-builds-sqlite-database-safe-to-use-from-multiple-tabs"></a>

Sí. Aunque gramps-connect-desktop guarda su árbol en un único archivo
SQLite, todas las pestañas del navegador hablan con la misma copia local
de `gramps-web-api`, y ese servidor está configurado deliberadamente para
atender una petición cada vez (`threaded=False` en
`standalone/launcher.py`) en lugar de varias a la vez. No es un cuello de
botella accidental: está ahí porque el backend SQLite de Gramps puede
bloquear la base de datos de forma permanente si dos peticiones llegan a
`close()` simultáneamente (confirmado en vivo: una importación real de
unos 10 000 objetos seguida inmediatamente de una recarga de la página lo
reprodujo, y el árbol no se recuperó sin matar el proceso). Serializar
todas las peticiones a través de un solo hilo evita por completo esa
condición de carrera, así que el archivo nunca es tocado por dos
peticiones a la vez, por muchas pestañas que tenga abiertas.

## ¿Dónde hago preguntas o informo de un problema? <a id="where-do-i-ask-questions-or-report-a-problem"></a>

Las conversaciones tienen lugar en el
[foro Discourse de Gramps](https://gramps.discourse.group/c/gramps-connect/35); las
incidencias y pull requests en el
[repositorio de gramps-connect](https://github.com/dsblank/gramps-connect)
son bienvenidas. Véase [Desarrollo](Development.es#contributing).

## ¿Cómo puedo apoyar a Gramps Connect? <a id="how-can-i-support-gramps-connect"></a>

Gramps Connect es gratuito y de código abierto, y lo seguirá siendo. Si le
resulta útil a usted o a su familia, puede ayudar a pagar su desarrollo de
cualquiera de estas dos maneras:

- **[Ko-fi](https://ko-fi.com/dsblank)**: una aportación única o mensual con
  tarjeta o PayPal. No hace falta ninguna cuenta, así que es la opción fácil
  para los familiares.
- **[GitHub Sponsors](https://github.com/sponsors/dsblank)**: una cantidad
  mensual o una aportación única, para quienes ya tienen una cuenta de
  GitHub.

También ayuda hablar de él a otras personas, informar de los problemas y
colaborar en la traducción.
