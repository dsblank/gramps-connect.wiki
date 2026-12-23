<!-- translated-from-sha: 56a05604b579 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Installing) · [Deutsch](Installing.de) · [Français](Installing.fr) · [Nederlands](Installing.nl) · [简体中文](Installing.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Instalación (gramps-connect-desktop)

**gramps-connect-desktop** es la versión independiente de Gramps Connect:
una aplicación descargable que empaqueta el frontend de
[`app/`](Architecture.es) y el backend de `gramps-web-api` junto con SQLite,
y se ejecuta por completo en su propio equipo. Es la forma más fácil de
probar Gramps Connect hoy, y una alternativa real a Gramps Desktop para el
trabajo diario en su propio árbol, no una vista previa limitada de otra
cosa.

Es de un solo usuario por diseño: de forma predeterminada solo escucha en
`127.0.0.1`, así que no es accesible en absoluto a través de una red
(consulte [Configuración](#choosing-the-port-or-reaching-it-from-another-computer) para cambiarlo). La primera vez que se inicia, le pide crear su propia cuenta
(véase [Su cuenta](#your-account)). Si quiere que toda una
familia trabaje en un árbol compartido, o ver en acción las funciones de
colaboración en vivo, consulte en cambio [Despliegue](Deploying.es): en la
versión independiente no hay ediciones de nadie más que ver aparecer.

Si otra persona aloja el árbol de su familia, no necesita instalar nada; aun así
puede [instalar el sitio como aplicación](#installing-a-family-tree-site-as-an-app)
desde su navegador.

Todas las descargas actuales están en la
**[última versión publicada](https://github.com/dsblank/gramps-connect/releases/latest)**.
Todas empiezan con un árbol vacío llamado «Family Tree» (véase
[Empezar](#getting-started) más abajo para las formas de llenarlo).

La primera ejecución crea un pequeño directorio de datos en su carpeta
personal (`.gramps-connect-desktop`) que contiene ese árbol; las
ejecuciones posteriores lo reutilizan. Borre esa carpeta para volver a
empezar desde cero. Son compilaciones sin firmar y solo para x86_64, de
ahí las advertencias del sistema operativo que se describen más abajo; no
son señal de que algo vaya mal.

## Windows

1. Descargue `gramps-connect-desktop-windows.zip` de la
   [última versión publicada](https://github.com/dsblank/gramps-connect/releases/latest)
   y descomprímalo (clic derecho → Extraer todo).
2. Abra la carpeta extraída y haga doble clic en
   `gramps-connect-desktop.exe`.
3. Probablemente Windows mostrará una advertencia de **SmartScreen**
   («Windows protegió su PC») porque no es un ejecutable firmado. Haga
   clic en **Más información** y luego en **Ejecutar de todas formas**.
4. Se abre automáticamente una ventana con la aplicación. La primera vez,
   cree su cuenta; después, inicie sesión con ella.

## macOS (Apple Silicon)

Para Mac con M1/M2/M3/M4.

1. Descargue `gramps-connect-desktop-macos-arm64.zip` de la
   [última versión publicada](https://github.com/dsblank/gramps-connect/releases/latest)
   y descomprímalo (doble clic, o clic derecho → Abrir, según la
   configuración de su Mac) para obtener `gramps-connect-desktop.app`.
2. Haga doble clic en `gramps-connect-desktop.app`. Esta compilación está
   firmada con un Developer ID y notarizada por Apple, así que debería
   abrirse con normalidad sin ninguna advertencia de Gatekeeper. Si aun
   así ve una, consulte Solución de problemas más abajo.
3. Se abre automáticamente una ventana con la aplicación. La primera vez,
   cree su cuenta; después, inicie sesión con ella.

## macOS (Intel)

Para Mac más antiguos con procesador Intel (anteriores a Apple Silicon).
Los mismos pasos que para Apple Silicon, pero descargue
`gramps-connect-desktop-macos-intel.zip`.

## Linux (.deb: Debian, Ubuntu y derivadas) <a id="linux-deb--debian-ubuntu-and-derivatives"></a>

Necesita una versión de Linux de hacia 2019 o posterior: Ubuntu 20.04, Debian 10,
Linux Mint 20 o más nueva (más exactamente, glibc 2.28 o posterior, lo que puede
comprobar con `ldd --version`). Las más antiguas, como Ubuntu 18.04, no pueden
ejecutarla. En ellas, apt se niega a instalarla (véase Solución de problemas).

1. Descargue el archivo `.deb` (`gramps-connect-desktop_*_amd64.deb`) de
   la [última versión publicada](https://github.com/dsblank/gramps-connect/releases/latest).
2. Instálelo: `sudo apt install ./gramps-connect-desktop_*_amd64.deb`
   (como se instala desde un archivo local y no desde un repositorio, es
   probable que apt avise de que el paquete no está firmado; es lo
   esperado, véase Solución de problemas).
3. Ejecute `gramps-connect-desktop` desde una terminal, o busque «Gramps
   Connect Desktop» en el menú de aplicaciones.
4. Se abre en una pestaña de su **navegador web predeterminado**. En Linux
   siempre es así: no hay una ventana aparte, porque la que Linux podría ofrecer
   se ha quedado atrás respecto a los navegadores actuales y estropeaba partes de
   la aplicación. La primera vez, cree su cuenta; después, inicie sesión con ella.
5. Para desinstalar: `sudo apt remove gramps-connect-desktop`.

## Linux (.rpm: Fedora, RHEL, AlmaLinux y derivadas) <a id="linux-rpm--fedora-rhel-almalinux-and-derivatives"></a>

Necesita Fedora 29, RHEL/AlmaLinux/Rocky 8 o más nuevo (glibc 2.28 o posterior;
compruébelo con `ldd --version`).

1. Descargue el archivo `.rpm` (`gramps-connect-desktop-*.x86_64.rpm`) de
   la [última versión publicada](https://github.com/dsblank/gramps-connect/releases/latest).
2. Instálelo: `sudo dnf install ./gramps-connect-desktop-*.x86_64.rpm`
   (en un sistema sin `dnf`, también funciona
   `sudo rpm -i gramps-connect-desktop-*.x86_64.rpm`, solo que sin
   resolución automática de dependencias). Igual que con el `.deb`
   anterior, instalar desde un archivo local hace que dnf/rpm
   probablemente avise de que el paquete no está firmado; es lo esperado.
3. Ejecute `gramps-connect-desktop` desde una terminal, o busque «Gramps
   Connect Desktop» en el menú de aplicaciones.
4. Se abre en una pestaña de su **navegador web predeterminado**, igual que el
   `.deb` anterior. La primera vez, cree su cuenta.
5. Para desinstalar: `sudo dnf remove gramps-connect-desktop`.

## Instalar el sitio de un árbol genealógico como aplicación <a id="installing-a-family-tree-site-as-an-app"></a>

No necesita ninguna descarga para usar un árbol que aloja otra persona: es un sitio
web. Pero en Chrome o Edge puede instalarlo como aplicación en su equipo o teléfono,
con su propio icono y su propia ventana, para que parezca un programa y no una pestaña
más del navegador.

### En Chrome o Edge <a id="in-chrome-or-edge"></a>

Abra el sitio y busque en el extremo derecho de la barra de direcciones el icono de
instalación (una pequeña pantalla con una flecha hacia abajo). Haga clic en él, revise
el nombre y la dirección en el cuadro que aparece y elija **Instalar**. Si el icono
aún no está, recorra antes el sitio medio minuto, o use el menú del navegador:
**Enviar, guardar y compartir → Instalar página como aplicación** en Chrome,
**Aplicaciones → Instalar este sitio como una aplicación** en Edge.

La aplicación se abre en la portada del sitio, con la sesión iniciada como en el
navegador. Para quitarla, abra el menú de su ventana y elija **Desinstalar**.

### En iPhone, iPad y Safari de Mac <a id="on-iphone-ipad-and-mac-safari"></a>

Use el botón Compartir y elija **Añadir a pantalla de inicio** (iPhone y iPad) o
**Añadir al Dock** (Mac).

### Cuando no aparece la opción de instalar <a id="when-theres-no-install-option"></a>

Al sitio se tiene que llegar por `https://` (o estar en su propio equipo, en
`localhost`). Un árbol servido por `http://` sin más en una red doméstica se puede usar
igualmente en una pestaña, pero los navegadores no ofrecen instalarlo. Firefox en un
equipo de escritorio no instala sitios como aplicaciones.

## Su cuenta <a id="your-account"></a>

No hay ningún inicio de sesión predefinido. La primera vez que se inicia la
aplicación, le pide que elija un nombre de usuario y una contraseña y, si quiere, su
nombre. No pide una dirección de correo: nada en su propio equipo envía correos. Esa
cuenta es la de administrador del sitio para el árbol de la aplicación de escritorio, y
queda con la sesión iniciada al momento. Después, la aplicación muestra el formulario
normal de inicio de sesión.

## Empezar <a id="getting-started"></a>

Mientras un árbol no tiene personas, la página Inicio empieza con una tarjeta
**Empezar** que ofrece las formas de comenzar:

- **Usar mi árbol genealógico de Gramps…** abre un árbol que ya lleva en Gramps en este
  equipo, tal como está (véase
  [Usar un árbol genealógico de Gramps de escritorio](#using-a-family-tree-from-desktop-gramps)).
- **Importar un archivo…** trae un archivo GEDCOM de otro programa o sitio web, o una
  copia de seguridad de Gramps (`.gramps`), igual que la importación de un árbol
  genealógico del menú **Árboles genealógicos**.
- **Agregar la primera persona…** empieza de cero, y abre a esa persona una vez guardada.
  Pasa a ser también la persona inicial, a la que van la tarjeta de la persona inicial y
  el botón de la casa de la lista de personas, salvo que ya haya elegido una.

Hasta entonces es lo único que hay en la página Inicio, porque las demás tarjetas
estarían vacías. Cada opción solo aparece para quien puede hacerla (quien no puede hacer
ninguna ve las tarjetas habituales), y la tarjeta desaparece en cuanto el árbol tiene una
persona. También aparece en los árboles vacíos de un servidor, sin la opción de Gramps,
que es solo para la aplicación de escritorio.

La [visita guiada Getting started](https://dsblank.github.io/gramps-connect/tour/?tour=getting-started)
(en inglés) recorre los dos caminos, un árbol de Gramps y uno nuevo desde cero, con el
texto leído en voz alta.

Si inició la aplicación con `--host` para que otros equipos puedan
acceder, cree su cuenta antes de que nadie más la abra: mientras no
exista ninguna cuenta, la crea quien abra primero la aplicación.

Las versiones anteriores a esta creaban una cuenta fija `admin` con la
contraseña `admin`. Las instalaciones que ya la tienen la conservan;
mientras siga con esa contraseña, la terminal lo avisa al iniciar la
aplicación. Cámbiela desde el menú de usuario → **Perfil**, sobre todo si
otros equipos pueden acceder a la aplicación.

## Más de un árbol <a id="more-than-one-tree"></a>

La aplicación de escritorio puede contener varios árboles genealógicos,
no solo aquel con el que empieza. Su cuenta es la de
administrador del sitio, así que en **Árboles genealógicos →
Administrar árboles genealógicos…** puede crear más árboles, cambiarles
el nombre y activarlos o desactivarlos. Cada árbol guarda sus fotos y
demás objetos en su propia carpeta (`media/<ID del árbol>/` dentro de
`.gramps-connect-desktop`), así que los árboles nunca ven los archivos
de los demás.

### Actualizar desde una versión anterior <a id="upgrading-from-an-earlier-version"></a>

Las versiones anteriores funcionaban con exactamente un árbol,
configurado de otra manera. La primera vez que se inicia una versión más
reciente, convierte su carpeta de datos automáticamente, sin que usted
tenga que hacer nada. El inicio de sesión `admin` de esas versiones pasa a ser
administrador del sitio de su árbol existente, las demás cuentas que haya
creado se quedan en ese árbol con los mismos papeles, y sus archivos de
objetos se mueven a la carpeta propia del árbol. La terminal muestra una
línea que dice qué se convirtió. Solo lo hace una vez. Si se interrumpe,
termina la próxima vez que inicie la aplicación.

### Usar un árbol genealógico de Gramps de escritorio <a id="using-a-family-tree-from-desktop-gramps"></a>

Si ya lleva su árbol genealógico en Gramps 6.0, Gramps Connect Desktop
puede usarlo tal cual: la misma base de datos y la misma carpeta de
objetos, sin exportar, importar ni copiar nada. Los cambios que haga en
cualquiera de los dos programas aparecen también en el otro.

Inicie sesión como administrador del sitio y haga clic en **Usar mi árbol genealógico de
Gramps…** en la tarjeta [Empezar](#getting-started) de la página Inicio, o abra **Árboles
genealógicos → Administrar árboles genealógicos…** y haga clic en **De Gramps…**. La lista
muestra los árboles que Gramps guarda en su lugar habitual. Para un árbol guardado en otro
sitio, haga clic en **Elegir…** junto a **Carpeta del árbol genealógico** y escoja la carpeta
donde Gramps lo guarda (la que contiene `sqlite.db`), o escriba su ruta. La carpeta de objetos
empieza siendo la propia ruta base del árbol en Gramps para las rutas relativas a objetos, y su
propio botón **Elegir…** la cambia. **Elegir…** abre el diálogo de carpetas de su equipo, así
que solo aparece en el equipo donde se ejecuta Gramps Connect Desktop. En Linux necesita
`zenity` o `kdialog`, que la mayoría de los escritorios ya traen; sin ellos, escriba la ruta.
Antes de hacer nada, el diálogo indica cuántos archivos de objetos del árbol se pueden mostrar.
Si la carpeta de objetos no se encuentra, o el árbol no tiene ninguna, puede usar el árbol
igualmente; sus fotos y documentos simplemente aparecen como que faltan. Haga clic en **Usar
este árbol** y Gramps Connect cambia a él. En **Administrar árboles genealógicos**, un rótulo
**Gramps** marca los árboles usados de esta forma, y una columna muestra cuántas personas tiene
cada uno.

Si estableció una persona inicial en Gramps (**Editar → Establecer la persona inicial**), es
aquí también su [persona inicial](Search-and-Filters.es#the-home-person), hasta que elija otra.

**Usar este árbol** crea además el índice de búsqueda del árbol, que la búsqueda y el botón
**Agregar…** del tablero de pruebas necesitan para encontrar algo. En un árbol grande tarda uno o
dos minutos. Funciona incluso mientras Gramps tiene el árbol abierto. Un árbol que empezó a usar en
una versión anterior no tiene índice todavía: la búsqueda y **Agregar…** lo indican, con un botón
**Crear el índice de búsqueda**.

Solo un programa puede cambiar el árbol a la vez. Mientras Gramps tiene
el árbol abierto, lo bloquea, y Gramps Connect muestra **Solo lectura:
bloqueado por Gramps** arriba; ahí no se puede cambiar nada. Cierre el
árbol en Gramps (o salga de Gramps) para volver a hacer cambios en Gramps
Connect.

A veces queda un bloqueo olvidado: cuando Gramps, o un script, se detuvo
sin cerrar el árbol. Gramps Connect no puede distinguirlo de que Gramps
lo tenga abierto de verdad, así que ese árbol sigue **Bloqueado** en la
lista **De Gramps…** y en solo lectura al usarlo. Abrir y cerrar el
árbol en Gramps quita el bloqueo. El administrador del sitio también
puede pulsar **Desbloquear…** (en la lista, o en la etiqueta de solo
lectura de arriba), que indica quién bloqueó el árbol y cuándo, y
pregunta antes, como el propio «Saltar el bloqueo» de Gramps. Desbloquee
solo un árbol que Gramps no esté usando: si no, los dos programas podrían
cambiarlo a la vez.

Cuando cambia el árbol en Gramps, Gramps Connect lo nota en cuanto Gramps
lo cierra, pone al día su búsqueda y ofrece recargar para que vea los
cambios. Los cambios hechos en Gramps no aparecen en el **Historial** de
Gramps Connect y no se pueden deshacer allí; para eso use el propio
Deshacer de Gramps.

El árbol tiene que estar guardado en SQLite, el formato predeterminado de
Gramps 6, y creado por la misma versión de Gramps que usa Gramps Connect
(6.0). Gramps Connect nunca actualiza su árbol. Si Gramps lo actualiza
más adelante, por ejemplo después de instalar un Gramps más reciente,
Gramps Connect muestra **No se puede abrir este árbol** y explica por
qué, y usted puede seguir usándolo en Gramps.

Las fotos y otros archivos aparecen cuando su ruta en Gramps es relativa
a la carpeta de objetos, como `photos\grandma.jpg`. Los archivos guardados
con una ruta completa (`D:\media\grandma.jpg`) y los archivos fuera de la
carpeta de objetos aparecen como que faltan. Gramps Connect no cambia sus
rutas. Si quiere que esos archivos aparezcan, **Herramientas →
Utilidades → Gestor de objetos audiovisuales → Convertir rutas de
absolutas a relativas** de Gramps reescribe las rutas completas dentro de
la carpeta de objetos; solo cambia las rutas guardadas en el árbol y no
mueve ningún archivo.

Gramps Connect agrega un solo archivo propio, `undo.db`, en la carpeta del árbol (su Historial),
que Gramps ignora. **Dejar de usar…** en el mismo diálogo quita el árbol de Gramps Connect y deja
todos los archivos exactamente como están. Si la carpeta del árbol está en una unidad que no está
conectada, la aplicación arranca igualmente y el árbol aparece como no disponible hasta que la unidad
vuelva.

### Agregar fotos a un árbol de Gramps <a id="adding-photos-to-a-tree-from-gramps"></a>

Una foto o un documento que agrega en Gramps Connect se copia a la carpeta de objetos del árbol con su
propio nombre, y Gramps lo encuentra ahí. Para elegir adónde va, abra antes una carpeta en la lista de
objetos (véase [Agregar archivos a una carpeta](Stories-and-Photos.es#adding-files-to-a-folder)): agregar
`cutting.jpg` mientras está abierta *newspapers / some paper* lo guarda como
`newspapers/some paper/cutting.jpg`, y crea esas carpetas en su equipo si aún no están. Los archivos
agregados en cualquier otro sitio, como la página de una persona, van a lo alto de la carpeta de
objetos.

Gramps enlaza con un archivo dondequiera que ya esté. Gramps Connect no puede, porque un navegador nunca
dice de qué parte de su equipo viene un archivo. Pero si el archivo ya está en la carpeta de objetos, abra
la misma carpeta en la lista de objetos y agréguelo desde ahí: Gramps Connect ve que es el mismo archivo y
lo usa, sin hacer una copia. (Si le ofrece reducir una foto grande, conserve el tamaño original, o ya no
será el mismo archivo.) Un archivo distinto con el mismo nombre nunca se reemplaza; el nuevo se guarda como
`cutting (2).jpg`.

Mover un archivo a otra carpeta en Gramps Connect, o renombrar una carpeta, solo cambia dónde aparece en
Gramps Connect. El archivo de su equipo se queda donde está, así que Gramps lo sigue encontrando. Para mover
el archivo mismo, muévalo en su equipo y luego cambie su ruta en Gramps.

Agregar archivos así necesita derechos de editor o superiores. Si alguien solo puede agregar, el archivo va a
lo alto de la carpeta de objetos con un nombre hecho de letras y números; Gramps también lo encuentra ahí.

### Guardar los objetos de un árbol en otro lugar <a id="keeping-a-trees-media-somewhere-else"></a>

Como la «Ruta base para las rutas relativas a objetos» de Gramps de
escritorio, cada árbol puede usar su propia carpeta de objetos en
cualquier lugar de su equipo, por ejemplo la carpeta que Gramps de
escritorio ya usa para ese árbol. Sustituya la carpeta del árbol dentro
de `.gramps-connect-desktop/media/` por un enlace a la carpeta que
quiera:

1. Cierre la aplicación.
2. En `.gramps-connect-desktop/media/`, busque la carpeta del árbol.
   Cada carpeta ahí lleva el nombre del ID de un árbol (en un navegador,
   el ID también aparece en la dirección después de `#/t/`). Mueva lo que
   contenga a su otra carpeta y luego borre la carpeta vacía.
3. Cree un enlace con el mismo nombre. En Linux o macOS:
   `ln -s /ruta/a/sus/medios ~/.gramps-connect-desktop/media/<ID del árbol>`.
   En Windows, en un Símbolo del sistema:
   `mklink /J "%USERPROFILE%\.gramps-connect-desktop\media\<ID del árbol>" "D:\Sus\Medios"`.
4. Vuelva a iniciar la aplicación.

El enlace tiene que ser la carpeta del árbol en sí. Los enlaces a otros
lugares *dentro* de la carpeta del árbol no funcionan: por seguridad, el
servidor se niega a abrir archivos que resultan estar fuera de la carpeta
del árbol. Las rutas de los objetos del árbol deben ser relativas a la
carpeta enlazada, como lo son cuando la ruta base de Gramps de escritorio
apunta allí. Si las suyas son rutas absolutas, cámbielas primero en
Gramps de escritorio con **Herramientas → Utilidades → Gestor de objetos
audiovisuales → Convertir rutas de absolutas a relativas**.

Todo lo que agregue en Gramps Connect (fotos, filtros guardados,
grampletes, informes) también se guarda en la carpeta enlazada, como
archivos con nombres largos de suma de comprobación. Si la carpeta está
en una unidad que no está conectada, la aplicación arranca igualmente.
Muestra un aviso, y los objetos del árbol aparecen como ausentes hasta que
la unidad vuelva a estar disponible.

## Configuración <a id="configuration"></a>

gramps-connect-desktop funciona sin ninguna configuración. El único ajuste
opcional es el correo electrónico saliente: de forma predeterminada, todo lo que
enviaría correo (restablecimiento de contraseña, confirmación de correo,
notificación de nuevo usuario, aunque en una versión de un solo usuario
no hay a quién notificar) simplemente falla con «Connection was refused»,
ya que no hay ningún servidor de correo en su equipo con el que hablar.
Para enviar realmente esos correos, defina estas variables de entorno
antes de iniciar la aplicación:

| Variable | Función |
| --- | --- |
| `GRAMPSWEB_EMAIL_HOST` | Nombre del servidor SMTP |
| `GRAMPSWEB_EMAIL_PORT` | Puerto del servidor SMTP (de forma predeterminada `465`) |
| `GRAMPSWEB_EMAIL_HOST_USER` | Usuario de inicio de sesión SMTP |
| `GRAMPSWEB_EMAIL_HOST_PASSWORD` | Contraseña de inicio de sesión SMTP |
| `GRAMPSWEB_DEFAULT_FROM_EMAIL` | Dirección «De» de los correos enviados |
| `GRAMPSWEB_EMAIL_USE_SSL` | `true`/`false`: conexión TLS/SSL implícita |
| `GRAMPSWEB_EMAIL_USE_STARTTLS` | `true`/`false`: conexión simple mejorada mediante STARTTLS |
| `GRAMPSWEB_EMAIL_USE_TLS` | `true`/`false`: alias antiguo; mejor use los dos anteriores (de forma predeterminada `true`, es decir, TLS implícito) |

Solo tienen efecto las variables que defina; cualquiera que quede sin
definir recurre al valor predeterminado de gramps-web-api para esa opción.
Por ejemplo, para enviar a través de Gmail con una
[contraseña de aplicación](https://support.google.com/accounts/answer/185833):

```bash
GRAMPSWEB_EMAIL_HOST=smtp.gmail.com \
GRAMPSWEB_EMAIL_PORT=587 \
GRAMPSWEB_EMAIL_HOST_USER=you@gmail.com \
GRAMPSWEB_EMAIL_HOST_PASSWORD=your-app-password \
GRAMPSWEB_EMAIL_USE_STARTTLS=true \
GRAMPSWEB_DEFAULT_FROM_EMAIL=you@gmail.com \
./gramps-connect-desktop
```

Al ejecutarla desde una terminal, `--browser` omite la ventana nativa en macOS/Windows y abre siempre la
aplicación en su navegador predeterminado, como la abre siempre Linux, solo que elegido en lugar de automático.
Es útil si prefiere usar las herramientas de desarrollo o las extensiones de su propio navegador (un gestor de
contraseñas como KeePassXC, por ejemplo), o si quiere descartar la vista web nativa cuando algo parece ir mal:

```bash
./gramps-connect-desktop --browser
```

### Guardar los datos de la aplicación en otro lugar <a id="keeping-the-apps-data-somewhere-else"></a>

Todo lo que guarda gramps-connect-desktop está en
`.gramps-connect-desktop` dentro de su carpeta personal. Para guardarlo en
otro sitio, por ejemplo para probar una versión nueva sin tocar sus
propios datos, defina `GRAMPS_CONNECT_DESKTOP_DIR` con otra carpeta antes
de iniciar la aplicación:
`GRAMPS_CONNECT_DESKTOP_DIR=~/gc-test gramps-connect-desktop`. Los
diálogos de carpetas y la búsqueda de los árboles de Gramps de escritorio
siguen usando su carpeta personal.

### Elegir el puerto o acceder desde otro equipo <a id="choosing-the-port-or-reaching-it-from-another-computer"></a>

De forma predeterminada la aplicación escucha en `127.0.0.1:5050`, así
que solo el equipo en el que se ejecuta puede abrirla. `--port` elige
otro puerto, por ejemplo cuando otra cosa ya usa el 5050:

```bash
./gramps-connect-desktop --port 8080
```

`--host 0.0.0.0` acepta también conexiones de otros equipos de su red, por ejemplo para ejecutarla en su PC
principal y usarla desde un portátil en otra habitación. La terminal muestra entonces la dirección que hay que
abrir en el otro equipo, como `http://192.168.1.20:5050`. Puede que su cortafuegos tenga que permitir ese puerto.
No hay que instalar nada en el otro equipo: solo necesita un navegador web, así que también sirve una tableta o un
teléfono.

El otro equipo puede usar esa dirección IP o el nombre propio de este equipo (como `http://mypc.local:5050`).
Cualquier otro nombre se rechaza, para que una página web no pueda engañar a un navegador y llegar a Gramps Connect
con un nombre suyo. Si su router da a este equipo otro nombre, agréguelo con `--allow-host`, por ejemplo
`./gramps-connect-desktop --host 0.0.0.0 --allow-host genealogy.home`.

Cree su cuenta antes de hacer esto: mientras no exista ninguna cuenta,
la crea quien abra primero la aplicación. Si todavía tiene la cuenta
`admin` de versiones anteriores con la contraseña `admin`, cambie primero
esa contraseña (menú de usuario → **Perfil**). Hágalo solo en una red de confianza. La conexión es HTTP sin
cifrar, y un portátil en una red Wi-Fi pública no es un lugar seguro para
ello. Para compartir un árbol como es debido, consulte
[Despliegue](Deploying.es).

## Solución de problemas <a id="troubleshooting"></a>

- **SmartScreen de Windows («Windows protegió su PC»)**: es lo esperado,
  ya que esta compilación no está firmada. Haga clic en **Más
  información** → **Ejecutar de todas formas**.
- **Gatekeeper de macOS («no se puede abrir porque Apple no puede
  comprobar si contiene software malicioso»)**: esta compilación está
  firmada con un Developer ID y notarizada por Apple, así que no debería
  ocurrir. Si ocurre, pruebe primero a quitar el indicador de cuarentena
  de todo el `.app` de una vez: `xattr -cr gramps-connect-desktop.app`
  (ejecútelo desde Terminal, en la carpeta donde lo descomprimió). Por
  favor, infórmenos también: probablemente significa que el ticket de
  notarización no sobrevivió a la descarga/descompresión como se
  esperaba, o que la compilación no se notarizó correctamente.
- **apt/dnf avisa de que el `.deb`/`.rpm` no está firmado, u omite una
  comprobación OpenPGP**: es lo esperado. Estos paquetes los compila la
  propia CI de este repositorio y no se publican en un repositorio firmado
  de una distribución, así que instalarlos desde un archivo local siempre
  se ve así; no significa que algo vaya mal.
- **apt/dnf dice que el paquete necesita un `libc6` o `glibc` más nuevo, o la
  aplicación se detiene al iniciarse con ``GLIBC_2.28' not found``**: su versión
  de Linux es más antigua de lo que admite la aplicación (glibc 2.28, de hacia
  2019: Ubuntu 20.04, Debian 10, Fedora 29, RHEL 8). La solución es actualizar a una
  versión más reciente de su distribución. Mientras tanto, Gramps Connect puede
  ejecutarse en un servidor o en Docker (véase [Despliegue](Deploying.es)) y usarse desde
  un navegador en este equipo. Los paquetes de la versión 1.17.0 y anteriores se
  instalan igualmente y solo fallan al iniciarse.
- **`dnf: command not found` / `rpm: command not found`**: su
  distribución está basada en Debian/Ubuntu (o por algún otro motivo no
  incluye `rpm`), así que el paquete `.rpm` no es la descarga adecuada.
  Descargue en su lugar el archivo `.deb` e instálelo con
  `sudo apt install ./gramps-connect-desktop_*_amd64.deb` (véase la
  sección `.deb` anterior).
- **No aparece ninguna ventana ni pestaña del navegador en ninguna
  plataforma**: la aplicación siempre intenta abrir una automáticamente
  cuando su servidor está en marcha; si por algún motivo falla, abra usted
  mismo `http://127.0.0.1:5050` (o el puerto que indicó con `--port`).
  Si allí tampoco escucha nada, algo falló
  antes de llegar a ese punto: revise la salida de la terminal (en
  Windows, ejecute `gramps-connect-desktop.exe` desde una ventana de
  `cmd`/PowerShell en lugar de hacer doble clic, para poder verla) en
  busca de un error, y considere abrir una incidencia con esa salida.
- **La aplicación no arranca / el puerto ya está en uso**: la aplicación lo dice y se
  detiene (con un cuadro de mensaje en Windows y macOS). Solo puede haber una instancia en
  ejecución por puerto (`5050` salvo que haya indicado `--port`). Cierre cualquier otra
  copia en ejecución, o cualquier otra cosa que use ese puerto, y vuelva a intentarlo, o
  inicie esta en otro puerto con `--port`.
- **Se abre una pestaña del navegador en lugar de una ventana nativa**: en Linux la
  aplicación se abre siempre así. En Windows y macOS intenta primero su propia ventana y
  recurre al navegador si no puede abrirla: no se pudo acceder a WebView2 en Windows
  (presente de forma predeterminada en Windows 10/11) o a WKWebView en macOS (siempre
  presente). En Windows, un cuadro de mensaje dice entonces por qué (véase
  [más abajo](#when-windows-cant-open-the-apps-own-window)). La aplicación funciona por
  completo en la pestaña del navegador en cualquier caso; esto solo afecta a cómo se
  presenta, no a lo que puede hacer.
- **Empezar de nuevo con un árbol vacío**: borre la carpeta
  `.gramps-connect-desktop` de su directorio personal y vuelva a iniciar
  la aplicación.
- **¿Busca un despliegue multiusuario real en lugar de esta versión
  local de un solo usuario?** Consulte [Despliegue](Deploying.es).

### Volver a una versión anterior <a id="going-back-to-an-older-version"></a>

A veces una versión nueva actualiza `users.sqlite`, el archivo de la carpeta `.gramps-connect-desktop` que contiene su
cuenta y su contraseña. Antes lo copia como `users.sqlite.bak-<date and time>`. Esto no cambia sus árboles
genealógicos.

Una versión anterior no puede leer el archivo actualizado. Si vuelve a una, se detiene al iniciarse con un mensaje que
lo dice (un cuadro de mensaje en Windows y macOS) en lugar de abrirse. No cambia nada. Para arreglarlo, instale de nuevo
la versión más nueva o, para quedarse con la anterior, reemplace `users.sqlite` por la copia `users.sqlite.bak-…` más
reciente y vuelva a iniciarla. El mensaje nombra esa copia y la carpeta donde está. Los cambios de cuenta o de contraseña
hechos después de la copia se pierden.

### Cuando Windows no puede abrir la ventana propia de la aplicación <a id="when-windows-cant-open-the-apps-own-window"></a>

En Windows, la ventana de la aplicación necesita Microsoft .NET Framework 4.7.2 o posterior y Microsoft Edge WebView2
Runtime, que la mayoría de los equipos con Windows 10 y 11 ya tienen. Si falta uno, la aplicación se abre en su navegador
web y un cuadro de mensaje dice cuál, y ofrece abrir la página de descarga de Microsoft. Instálelo e inicie la aplicación de
nuevo para tener su propia ventana. El cuadro aparece una vez por cada problema, no en cada inicio.

La ventana tampoco se puede abrir cuando la aplicación se ejecuta desde una unidad de red. El cuadro de mensaje le pide
entonces que copie la carpeta `gramps-connect-desktop` a este equipo, por ejemplo a Documentos, y la ejecute desde ahí.

Los archivos descomprimidos con **Extraer todo** quedan marcados como descargados de Internet, lo que antes impedía que se
abriera la ventana. Ahora la aplicación quita esa marca de sus propios archivos al iniciarse, así que no hay que hacer nada.

### El archivo de registro <a id="the-log-file"></a>

Todo lo que la aplicación escribe mientras se ejecuta se guarda también en `gramps-connect-desktop.log`, en la carpeta
`.gramps-connect-desktop` de su carpeta personal (en Windows, `C:\Users\<your name>\.gramps-connect-desktop`). El registro
de la vez anterior se conserva a su lado como `gramps-connect-desktop.previous.log`. Si algo va mal, incluido que no se abra la
ventana propia de la aplicación, adjunte ese archivo cuando lo comunique: contiene los detalles de lo ocurrido.

Consulte también las [Preguntas frecuentes](FAQ.es) para dudas sobre la
seguridad de los datos y cómo se compara gramps-connect-desktop con Gramps
Desktop y con el despliegue en servidor.
