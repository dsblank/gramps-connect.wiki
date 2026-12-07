<!-- translated-from-sha: 3a0e7ec83033 -->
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

Todas las descargas actuales están en la
**[última versión publicada](https://github.com/dsblank/gramps-connect/releases/latest)**.
Todas empiezan con un árbol vacío: importe su propio archivo Gramps XML
(`.gramps`) o GEDCOM (`.ged`) desde la pantalla Árboles genealógicos →
Importar... de la propia aplicación una vez que esté en marcha.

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

1. Descargue el archivo `.deb` (`gramps-connect-desktop_*_amd64.deb`) de
   la [última versión publicada](https://github.com/dsblank/gramps-connect/releases/latest).
2. Instálelo: `sudo apt install ./gramps-connect-desktop_*_amd64.deb`
   (como se instala desde un archivo local y no desde un repositorio, es
   probable que apt avise de que el paquete no está firmado; es lo
   esperado, véase Solución de problemas).
3. Ejecute `gramps-connect-desktop` desde una terminal, o busque «Gramps
   Connect Desktop» en el menú de aplicaciones.
4. Se abre en su propia **ventana nativa**, usando GTK3 + WebKit2 ya
   presentes en su sistema (habituales en los escritorios Linux: muchas
   aplicaciones ya dependen de ellos; este paquete no incluye ninguno de
   los dos). Si su sistema no los tiene, se abre en cambio en una
   **pestaña del navegador** (véase Solución de problemas). La primera vez,
   cree su cuenta; después, inicie sesión con ella.
5. Para desinstalar: `sudo apt remove gramps-connect-desktop`.

## Linux (.rpm: Fedora, RHEL, AlmaLinux y derivadas) <a id="linux-rpm--fedora-rhel-almalinux-and-derivatives"></a>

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
4. Se abre en su propia **ventana nativa** (o recurre a una pestaña del
   navegador), igual que el `.deb` anterior. La primera vez, cree
   su cuenta; después, inicie sesión con ella.
5. Para desinstalar: `sudo dnf remove gramps-connect-desktop`.

## Su cuenta <a id="your-account"></a>

No hay ningún inicio de sesión predefinido. La primera vez que se inicia
la aplicación, le invita a **crear la cuenta de administrador**: elija un
nombre de usuario y una contraseña, e indique su nombre y su correo (el
correo sirve para restablecer una contraseña olvidada). Esa cuenta es la
de administrador del sitio para el árbol de la aplicación de escritorio,
y queda con la sesión iniciada al momento. Después, la aplicación muestra
el formulario normal de inicio de sesión.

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
demás medios en su propia carpeta (`media/<ID del árbol>/` dentro de
`.gramps-connect-desktop`), así que los árboles nunca ven los archivos
de los demás.

### Actualizar desde una versión anterior <a id="upgrading-from-an-earlier-version"></a>

Las versiones anteriores funcionaban con exactamente un árbol,
configurado de otra manera. La primera vez que se inicia una versión más
reciente, convierte su carpeta de datos automáticamente, sin que usted
tenga que hacer nada. El inicio de sesión `admin` de esas versiones pasa a ser
administrador del sitio de su árbol existente, las demás cuentas que haya
creado se quedan en ese árbol con los mismos roles, y sus archivos de
medios se mueven a la carpeta propia del árbol. La terminal muestra una
línea que dice qué se convirtió. Solo lo hace una vez. Si se interrumpe,
termina la próxima vez que inicie la aplicación.

### Usar un árbol genealógico de Gramps de escritorio <a id="using-a-family-tree-from-desktop-gramps"></a>

Si ya lleva su árbol genealógico en Gramps 6.0, Gramps Connect Desktop
puede usarlo tal cual: la misma base de datos y la misma carpeta de
medios, sin exportar, importar ni copiar nada. Los cambios que haga en
cualquiera de los dos programas aparecen también en el otro.

Inicie sesión como administrador del sitio, abra **Árboles genealógicos → Administrar
árboles genealógicos…** y pulse **Desde Gramps…**. La lista muestra los
árboles que Gramps guarda en su lugar habitual. Para un árbol guardado en
otro sitio, pulse **Elegir…** junto a **Carpeta del árbol genealógico** y
escoja la carpeta donde Gramps lo guarda (la que contiene `sqlite.db`), o
escriba su ruta. La carpeta de medios empieza siendo la propia «ruta base
para rutas de medios relativas» del árbol en Gramps, y su propio botón
**Elegir…** la cambia. **Elegir…** abre el diálogo de carpetas de su
equipo, así que solo aparece en el equipo donde se ejecuta Gramps Connect
Desktop. En Linux necesita `zenity` o `kdialog`, que la mayoría de los
escritorios ya traen; sin ellos, escriba la ruta. Antes de hacer nada, el
diálogo indica cuántos archivos de medios del árbol se pueden mostrar. Si
la carpeta de medios no se encuentra, o el árbol no tiene ninguna, puede
usar el árbol igualmente; sus fotos y documentos simplemente aparecen
como que faltan. Pulse **Usar este árbol** y luego selecciónelo como
cualquier otro árbol. En la lista, una etiqueta **Gramps** marca los
árboles usados de esta forma.

Solo un programa puede cambiar el árbol a la vez. Mientras Gramps tiene
el árbol abierto, lo bloquea, y Gramps Connect muestra **Solo lectura:
bloqueado por Gramps** arriba; ahí no se puede cambiar nada. Cierre el
árbol en Gramps (o salga de Gramps) para volver a hacer cambios en Gramps
Connect.

A veces queda un bloqueo olvidado: cuando Gramps, o un script, se detuvo
sin cerrar el árbol. Gramps Connect no puede distinguirlo de que Gramps
lo tenga abierto de verdad, así que ese árbol sigue **Bloqueado** en la
lista **Desde Gramps…** y en solo lectura al usarlo. Abrir y cerrar el
árbol en Gramps quita el bloqueo. El administrador del sitio también
puede pulsar **Desbloquear…** (en la lista, o en la etiqueta de solo
lectura de arriba), que indica quién bloqueó el árbol y cuándo, y
pregunta antes, como el propio «Saltar el bloqueo» de Gramps. Desbloquee
solo un árbol que Gramps no esté usando: si no, los dos programas podrían
cambiarlo a la vez.

Cuando cambia el árbol en Gramps, Gramps Connect lo nota en cuanto Gramps
lo cierra, pone al día su búsqueda y ofrece recargar para que vea los
cambios. Los cambios hechos en Gramps no aparecen en la **Historia** de
Gramps Connect y no se pueden deshacer allí; para eso use el propio
Deshacer de Gramps.

El árbol tiene que estar guardado en SQLite, el formato predeterminado de
Gramps 6, y creado por la misma versión de Gramps que usa Gramps Connect
(6.0). Gramps Connect nunca actualiza su árbol. Si Gramps lo actualiza
más adelante, por ejemplo después de instalar un Gramps más reciente,
Gramps Connect muestra **No se puede abrir este árbol** y explica por
qué, y usted puede seguir usándolo en Gramps.

Las fotos y otros archivos aparecen cuando su ruta en Gramps es relativa
a la carpeta de medios, como `photos\grandma.jpg`. Los archivos guardados
con una ruta completa (`D:\media\grandma.jpg`) y los archivos fuera de la
carpeta de medios aparecen como que faltan. Gramps Connect no cambia sus
rutas. Si quiere que esos archivos aparezcan, **Herramientas →
Utilidades → Gestor de objetos audiovisuales → Convertir rutas de
absolutas a relativas** de Gramps reescribe las rutas completas dentro de
la carpeta de medios; solo cambia las rutas guardadas en el árbol y no
mueve ningún archivo.

Gramps Connect añade algunos archivos propios: `undo.db` en la carpeta
del árbol (su Historia) y las fotos que añada en Gramps Connect, en la
carpeta de medios. Gramps ignora ambos. **Dejar de usar…** en el mismo
diálogo quita el árbol de Gramps Connect y deja todos los archivos
exactamente como están. Si la carpeta del árbol está en una unidad que no
está conectada, la aplicación arranca igualmente y el árbol aparece como
no disponible hasta que la unidad vuelva.

### Guardar los medios de un árbol en otro lugar <a id="keeping-a-trees-media-somewhere-else"></a>

Como la «Ruta base para las rutas relativas a objetos» de Gramps de
escritorio, cada árbol puede usar su propia carpeta de medios en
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
del árbol. Las rutas de los medios del árbol deben ser relativas a la
carpeta enlazada, como lo son cuando la ruta base de Gramps de escritorio
apunta allí. Si las suyas son rutas absolutas, cámbielas primero en
Gramps de escritorio con **Herramientas → Utilidades → Gestor de objetos
audiovisuales → Convertir rutas de absolutas a relativas**.

Todo lo que añada en Gramps Connect (fotos, filtros guardados,
gramplets, informes) también se guarda en la carpeta enlazada, como
archivos con nombres largos de suma de comprobación. Si la carpeta está
en una unidad que no está conectada, la aplicación arranca igualmente.
Muestra un aviso, y los medios del árbol aparecen como ausentes hasta que
la unidad vuelva a estar disponible.

## Configuración <a id="configuration"></a>

gramps-connect-desktop funciona sin ninguna configuración. El único ajuste
opcional es el correo electrónico saliente: por defecto, todo lo que
enviaría correo (restablecimiento de contraseña, confirmación de correo,
notificación de nuevo usuario, aunque en una versión de un solo usuario
no hay a quién notificar) simplemente falla con «Connection was refused»,
ya que no hay ningún servidor de correo en su equipo con el que hablar.
Para enviar realmente esos correos, defina estas variables de entorno
antes de iniciar la aplicación:

| Variable | Función |
| --- | --- |
| `GRAMPSWEB_EMAIL_HOST` | Nombre del servidor SMTP |
| `GRAMPSWEB_EMAIL_PORT` | Puerto del servidor SMTP (por defecto `465`) |
| `GRAMPSWEB_EMAIL_HOST_USER` | Usuario de inicio de sesión SMTP |
| `GRAMPSWEB_EMAIL_HOST_PASSWORD` | Contraseña de inicio de sesión SMTP |
| `GRAMPSWEB_DEFAULT_FROM_EMAIL` | Dirección «De» de los correos enviados |
| `GRAMPSWEB_EMAIL_USE_SSL` | `true`/`false`: conexión TLS/SSL implícita |
| `GRAMPSWEB_EMAIL_USE_STARTTLS` | `true`/`false`: conexión simple mejorada mediante STARTTLS |
| `GRAMPSWEB_EMAIL_USE_TLS` | `true`/`false`: alias antiguo; mejor use los dos anteriores (por defecto `true`, es decir, TLS implícito) |

Solo tienen efecto las variables que defina; cualquiera que quede sin
definir recurre al valor por defecto de gramps-web-api para esa opción.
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

Al ejecutarlo desde una terminal, `--browser` omite la ventana nativa en
macOS/Windows y abre siempre la aplicación en su navegador
predeterminado: la misma alternativa que Linux usa siempre (véase
[Arquitectura](Architecture.es#repo-layout)), solo que elegida en lugar de
automática. Es útil si prefiere usar las herramientas de desarrollo o las
extensiones de su propio navegador, o si quiere descartar la vista web
nativa cuando algo parece ir mal:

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

`--host 0.0.0.0` acepta también conexiones de otros equipos de su red,
por ejemplo para ejecutarla en su PC principal y usarla desde un portátil
en otra habitación. La terminal muestra entonces la dirección que hay que
abrir en el otro equipo, como `http://192.168.1.20:5050`. Puede que su
cortafuegos tenga que permitir ese puerto.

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
- **La aplicación no arranca / el puerto ya está en uso**: solo puede
  haber una instancia en ejecución por puerto (`5050` salvo que haya
  indicado `--port`). Cierre cualquier otra copia en ejecución, o
  cualquier otra cosa que use ese puerto, y vuelva a intentarlo, o inicie
  esta en otro puerto con `--port`.
- **Se abre una pestaña del navegador en lugar de una ventana nativa**:
  la aplicación siempre intenta primero una ventana nativa y, si no
  puede, recurre automáticamente al navegador: no se pudo acceder a
  WebView2 en Windows (presente por defecto en Windows 10/11) o a
  WKWebView en macOS (siempre presente), o, en Linux, GTK3 + WebKit2 no
  están instalados en el sistema (instale `python3-gi`, `gir1.2-gtk-3.0`
  y `gir1.2-webkit2-4.1`, o los equivalentes de su distribución, y vuelva
  a iniciarla para obtener una ventana nativa). La aplicación funciona
  igualmente por completo en la pestaña del navegador: esto solo afecta a
  cómo se presenta, no a lo que puede hacer.
- **Empezar de nuevo con un árbol vacío**: borre la carpeta
  `.gramps-connect-desktop` de su directorio personal y vuelva a iniciar
  la aplicación.
- **¿Busca un despliegue multiusuario real en lugar de esta versión
  local de un solo usuario?** Consulte [Despliegue](Deploying.es).

Consulte también las [Preguntas frecuentes](FAQ.es) para dudas sobre la
seguridad de los datos y cómo se compara gramps-connect-desktop con Gramps
Desktop y con el despliegue en servidor.
