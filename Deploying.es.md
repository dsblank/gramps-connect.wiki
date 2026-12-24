<!-- translated-from-sha: 5ab630338fb6 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Deploying) · [Deutsch](Deploying.de) · [Français](Deploying.fr) · [Nederlands](Deploying.nl) · [简体中文](Deploying.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Despliegue

`deploy/` es la forma multiusuario real de Gramps Connect: un frontend
[`app/`](Architecture.es) + backend `gramps-web-api` en contenedores, con un
Postgres real (mediante el complemento `SharedPostgreSQL`), detrás de
Caddy para TLS, pensado para alojarse de verdad en algún sitio: secretos
reales, un dominio/certificado real y varios usuarios, cada uno con su
propio inicio de sesión. También es la única forma de ver en acción la
colaboración en vivo; la [versión de escritorio independiente](Installing.es)
es de un solo usuario por diseño, así que no hay ediciones de nadie más
que ver aparecer.

El backend es la imagen oficial y sin modificar `dmstraub/gramps-webapi`
(la misma que publica la CI de `gramps-project/gramps-web-api` en cada
versión, y sobre la que se construye el propio `gramps-project/gramps-web`),
no una compilación desde el código fuente mantenida por este repositorio.
Así este despliegue sigue siendo una instancia estándar y normal de
`gramps-web-api` con la que puede hablar cualquier cliente compatible, no
solo el frontend de Gramps Connect. Los complementos
`SharedPostgreSQL`/PostgreSQL/FilterRules/JSON, el soporte de varios
árboles y las traducciones compiladas ya vienen en esa imagen; lo único
que agrega `deploy/Dockerfile` es el frontend de `app/`, colocado encima
como archivos estáticos. La contrapartida: esa imagen original ocupa unos 1,9 GB (opencv,
clientes de chat con IA, reconocimiento de texto (OCR) con sus paquetes
de idioma, ffmpeg), con esos extras instalados incondicionalmente, ya que
no hay ninguna variante ligera oficial que usar en su lugar. Para algo
mucho más pequeño, véase
[Un solo contenedor para un servidor pequeño](#one-container-for-a-small-server-tiny-host).

El frontend y el backend comparten de forma predeterminada un contenedor/origen
(`gramps_webapi` sirve la SPA compilada mediante `STATIC_PATH` y atiende
`/api/*` en el mismo proceso), así que Gramps Connect no necesita ninguna
configuración de CORS; eso solo importa para un frontend *distinto*,
alojado aparte, que haga llamadas desde fuera (defina
`GRAMPSWEB_CORS_ORIGINS` en `deploy/.env` en ese caso).

**Servicios**: `caddy` (terminación TLS, el único punto de entrada
publicado), `app` (gunicorn, sirve el frontend + `/api/*`), `worker`
(Celery, ejecuta las tareas de importación/multimedia/reindexado de
búsqueda), `postgres` (datos del árbol mediante SharedPostgreSQL), `redis`
(intermediario de Celery).

## Ejecutarlo localmente <a id="running-it-locally"></a>

```sh
cp deploy/.env.example deploy/.env    # luego edítelo -- véanse los comentarios del archivo
docker compose -f deploy/docker-compose.yml --env-file deploy/.env up -d --build
```

Después visite `https://localhost` (Caddy se emite automáticamente un
certificado local autofirmado; acepte la advertencia del navegador).

## Ejecutarlo en un servidor real <a id="running-it-on-a-real-host"></a>

Compile una vez en los runners de GitHub en lugar de en el servidor
(`gh workflow run build-docker.yml`, o lánzelo desde la pestaña Actions),
lo que sube `ghcr.io/<owner>/gramps-connect:latest`; luego, en el
servidor:

```sh
cp deploy/.env.example deploy/.env    # esta vez con secretos/dominio reales
docker compose -f deploy/docker-compose.yml --env-file deploy/.env pull
docker compose -f deploy/docker-compose.yml --env-file deploy/.env up -d
```

Apunte un dominio al servidor y edite `deploy/Caddyfile` (véase [TLS](#tls)
más abajo) para obtener un certificado real en lugar del autofirmado.

## Un solo contenedor para un servidor pequeño (tiny-host) <a id="one-container-for-a-small-server-tiny-host"></a>

`deploy/Dockerfile.tiny-host` reúne todo Gramps Connect en un único
contenedor con un único volumen: sin Postgres, Redis ni Caddy. Está
pensado para un servidor pequeño, un NAS o la tienda de aplicaciones de
un servidor doméstico, para los árboles de una familia. Los árboles se
guardan como archivos SQLite, igual que en la aplicación de escritorio.
Las importaciones, exportaciones e informes siguen ejecutándose en
segundo plano con barra de progreso, en un proceso dentro del mismo
contenedor.

Para árboles muy grandes o muchos usuarios a la vez, la pila completa de
cinco servicios descrita arriba es mejor opción.

### Qué necesita <a id="what-it-needs"></a>

- **Memoria:** 768 MB como mínimo, 1 GB recomendado. Con dos árboles de
  7.000 personas usa unos 400 MB en reposo y hasta unos 700 MB durante
  una importación. Con 512 MB, importar un archivo GEDCOM de 7.000
  personas falla.
- **Procesador:** basta un núcleo. Las tareas fueron solo un 5–10 % más
  lentas con un núcleo que con dos.
- **Disco:** unos 650 MB para la imagen, más sus datos. Dos árboles de
  7.000 personas con su índice de búsqueda ocuparon 320 MB, sin fotos.

### Ponerlo en marcha <a id="starting-it"></a>

```sh
cd deploy
docker compose -f docker-compose.tiny-host.yml up -d
```

Eso descarga la imagen ya preparada, `ghcr.io/dsblank/gramps-connect:tiny-host`,
que funciona en equipos y servidores corrientes (x86_64) y en ARM de 64 bits,
como una Raspberry Pi 4 o 5 con un sistema de 64 bits. Sin Compose, lo mismo
se hace así:

```sh
docker run -d --name gramps-connect --restart unless-stopped \
  -p 5000:5000 -v gramps-connect-data:/data \
  ghcr.io/dsblank/gramps-connect:tiny-host
```

Después abra `http://<servidor>:5000` enseguida: la primera visita le
pide crear la cuenta de administrador (véase
[La primera cuenta](#the-first-account)), y luego la página de inicio le
ofrece crear su primer árbol. El contenedor sirve HTTP sin cifrar: antes
de abrirlo a internet, ponga delante un proxy HTTPS (las tiendas de
aplicaciones y los NAS suelen traer uno). `PUBLIC_URL`, `PUID`/`PGID` y
la configuración de correo están en `deploy/docker-compose.tiny-host.yml`.

### Dónde están sus datos <a id="where-your-data-lives"></a>

Todo (árboles, cuentas de usuario, archivos multimedia, el índice de
búsqueda, la cola de tareas en segundo plano) está en el volumen montado
en `/data`. Para hacer una copia de seguridad, detenga el contenedor y
copie el volumen.

Mantenga `/data` en un disco de la misma máquina. En una carpeta de red
(NFS o SMB), SQLite no puede bloquear sus archivos de forma fiable, y eso
puede dañar un árbol.

### Sacar un árbol <a id="moving-a-tree-out"></a>

Cada árbol es una carpeta dentro de `/data/trees`. Los árboles usan el
modo WAL de SQLite, para que las páginas sigan cargando mientras una
importación escribe. Mientras el contenedor está en marcha, los cambios
recientes pueden estar en un archivo aparte, `sqlite.db-wal`, junto al
árbol; por eso, detenga el contenedor antes de copiar la carpeta de un
árbol, por ejemplo para abrirlo en Gramps en su propio equipo. Gramps
abre los árboles WAL con normalidad. No guarde un árbol así en una
carpeta sincronizada con la nube; antes, devuélvalo al modo normal con
`PRAGMA journal_mode=DELETE`, o expórtelo a un archivo `.gramps`.

### Actualizar <a id="updating"></a>

Descargue la imagen nueva y vuelva a iniciar el contenedor:

```sh
docker compose -f docker-compose.tiny-host.yml pull
docker compose -f docker-compose.tiny-host.yml up -d
```

`tiny-host` es siempre la compilación más reciente. Para quedarse en una
versión, use su propia etiqueta, como `tiny-host-1.17.0`. La base de datos de
usuarios se actualiza automáticamente al iniciar. Los trabajos que esperaban
en la cola se conservan y se ejecutan cuando vuelve a estar en marcha.

#### Actualizar sin Compose <a id="updating-without-compose"></a>

Si lo inició con `docker run`, elimine el contenedor antiguo y cree uno
nuevo a partir de la imagen nueva:

```sh
docker pull ghcr.io/dsblank/gramps-connect:tiny-host
docker stop gramps-connect
docker rm gramps-connect
docker run -d --name gramps-connect --restart unless-stopped \
  -p 5000:5000 -v gramps-connect-data:/data \
  ghcr.io/dsblank/gramps-connect:tiny-host
```

Si añadió opciones propias, como otro puerto, vuelva a usar las mismas.
Eliminar el contenedor no afecta a sus árboles, cuentas ni fotos: están en
el volumen `gramps-connect-data`, que se conserva.

`docker run` siempre crea un contenedor nuevo. Si indica que el nombre
`/gramps-connect` ya está en uso («is already in use»), ya tiene uno, quizá
de un intento anterior. Inícielo con `docker start gramps-connect`, o
sustitúyalo con las órdenes de arriba.

### Límites <a id="limits"></a>

Las tareas en segundo plano se ejecutan de una en una, así que un
informe largo hace esperar a la siguiente importación.
`CELERY_CONCURRENCY=2` permite ejecutar dos a la vez, a cambio de unos
250 MB más de memoria.

Si una tarea se queda sin memoria, aparece como en curso durante unos
cinco minutos y después como fallida. El árbol queda como estaba antes
de la tarea.

Esta imagen usa Gramps 6.0.8 con un pequeño cambio: los ajustes de
SQLite propuestos para Gramps 6.1 en
[gramps-project/gramps#2613](https://github.com/gramps-project/gramps/pull/2613),
que le permiten activar WAL en todos los árboles. Sin esos ajustes se
comporta como Gramps sin modificar.

### En Umbrel <a id="on-umbrel"></a>

[Umbrel](https://umbrel.com) es un sistema de servidor doméstico con una
tienda de aplicaciones, que se ejecuta en un equipo que tenga libre, una
Raspberry Pi 4 o 5 o el propio hardware de Umbrel. Gramps Connect todavía no
está en la App Store de Umbrel, pero puede instalarlo desde su propia tienda
pequeña, que usa la imagen tiny-host de arriba:

1. En umbrelOS, abra la **App Store**, abra su menú **⋯** y elija
   **Community App Stores**.
2. Pegue `https://github.com/dsblank/gramps-connect-umbrel` y haga clic en
   **Add**.
3. Abra **Gramps Connect** en la tienda nueva y haga clic en **Install**.

La primera vez que lo abra, cree la cuenta de administrador y luego su
primer árbol, como se describe en [La primera cuenta](#the-first-account).
Cuando sale una versión nueva, Umbrel ofrece un botón **Update**.

De forma predeterminada, Umbrel pide su propia contraseña antes de mostrar
cualquier aplicación, así que solo quienes pueden iniciar sesión en su Umbrel
llegan a Gramps Connect. Para que los familiares entren solo con su cuenta
de Gramps Connect, desactive **Require Umbrel login** en los ajustes de la
aplicación en umbrelOS. También tienen que poder llegar a su Umbrel: está en
su red doméstica, salvo que configure el acceso remoto, por ejemplo con
Tailscale.

Umbrel abre las aplicaciones con `http://` a secas, y algunas funciones del
navegador normalmente exigen HTTPS. Gramps Connect lo resuelve por su cuenta,
así que allí funciona todo, incluido copiar texto e instalar grampletes desde
la Tienda de Grampletes.

### En YunoHost <a id="on-yunohost"></a>

[YunoHost](https://yunohost.org) es un sistema basado en Debian para tener su
propio servidor, con página web de administración, cuentas de usuario,
certificados HTTPS y copias de seguridad incorporados. Gramps Connect todavía
no está en el catálogo de aplicaciones de YunoHost, pero puede instalarlo
desde su paquete en GitHub, que ejecuta en Docker la imagen tiny-host de
arriba:

1. Dele un dominio o subdominio propio, como `family.example.com`. Gramps
   Connect no se puede instalar bajo una ruta como `example.com/gramps`. En
   la página de administración, abra **Dominios** y agréguelo si todavía no
   está.
2. Abra **Aplicaciones → Instalar**, desplácese hasta el final, pegue
   `https://github.com/dsblank/gramps_connect_ynh` en el cuadro para instalar
   una aplicación personalizada y confirme la advertencia de que no procede
   del catálogo.
3. Elija el dominio y deje la aplicación abierta a **Visitantes** para que
   los familiares puedan llegar a ella. Ellos inician sesión con sus propias
   cuentas de Gramps Connect, no con cuentas de YunoHost.

Desde una terminal, la misma instalación es
`sudo yunohost app install https://github.com/dsblank/gramps_connect_ynh`.

Abra enseguida la dirección de la aplicación y cree la cuenta de
administrador, y luego su primer árbol, como se describe en
[La primera cuenta](#the-first-account). Hasta que lo haga, quien abra antes
la página puede quedarse con ese papel.

El servidor necesita alrededor de 1 GB de memoria libre. Si Docker no está
instalado, el paquete lo instala, y al quitar la aplicación lo quita también;
un Docker que ya tuviera se usa y se deja como estaba.

Las copias de seguridad del propio YunoHost incluyen todos los árboles,
cuentas y fotos de Gramps Connect, y restaurar una los devuelve tal como
estaban. Para actualizar a un paquete más nuevo, ejecute
`sudo yunohost app upgrade gramps_connect -u https://github.com/dsblank/gramps_connect_ynh`.

Los restablecimientos de contraseña y las invitaciones por correo salen por
el propio servidor de correo de YunoHost, desde una dirección como
`gramps_connect@family.example.com`, sin configurar nada.

## Ejemplo: alojamiento en un droplet de DigitalOcean <a id="example-hosting-on-a-digitalocean-droplet"></a>

Un recorrido desde una cuenta vacía hasta un sitio en funcionamiento en un
pequeño servidor en la nube (DigitalOcean los llama «droplets»). Cualquier
proveedor de VPS funciona igual una vez que tiene un servidor Linux con
Docker.

### 1. Crear el droplet <a id="1-create-the-droplet"></a>

En la consola de DigitalOcean, **Create → Droplets**:

- **Image**: *Marketplace* → **Docker on Ubuntu** (con Docker preinstalado).
- **Size**: Basic, **1 vCPU / 2 GB de RAM** (`s-1vcpu-2gb`) es el más
  pequeño que funciona bien. La imagen del backend es grande (~4 GB, véase
  más arriba), así que no elija uno más pequeño.
- **Region**: la más cercana a sus usuarios.
- **Authentication**: una clave SSH (más segura que una contraseña).

Después, **Networking → Firewalls → Create Firewall**: permita solo el
tráfico entrante por los puertos **22, 80 y 443**, y aplíquelo al droplet.

### 2. Agregar swap <a id="2-add-swap"></a>

2 GB de RAM se quedan cortos durante las importaciones y el arranque, así
que agregue un archivo de swap de 2 GB (conéctese por SSH como `root`):

```sh
fallocate -l 2G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

### 3. Apuntar un dominio hacia él <a id="3-point-a-domain-at-it"></a>

Es opcional pero recomendable, ya que es lo que le permite obtener un
certificado HTTPS real. Sirve un nombre gratuito de
[DuckDNS](https://www.duckdns.org/), igual que un registro `A` en un
dominio propio. En cualquier caso, apúntelo a la IP pública del droplet.

### 4. Instalar e iniciar Gramps Connect <a id="4-install-and-start-gramps-connect"></a>

```sh
git clone https://github.com/dsblank/gramps-connect /opt/gramps-connect
cd /opt/gramps-connect/deploy
cp .env.example .env
# edite .env: PUBLIC_URL=https://su.dominio y la configuración de
# correo (véase abajo)
docker compose pull
docker compose up -d
```

Esto descarga la imagen pública ya compilada
`ghcr.io/dsblank/gramps-connect:latest`, así que no se compila nada en el
propio droplet.

### 5. Activar HTTPS <a id="5-turn-on-https"></a>

Edite `deploy/Caddyfile` como se describe en [TLS](#tls): sustituya el
bloque `:443 { tls internal ... }` por un bloque `su.dominio { ... }` que
contenga `import ratelimit.caddy` y `reverse_proxy app:5000` (uno por
línea) y elimine el bloque `:80`; después ejecute de nuevo `docker compose up -d`.
Caddy solicita y renueva por sí mismo un certificado de Let's Encrypt.

### 6. Crear su cuenta y el primer árbol <a id="6-create-your-account-and-the-first-tree"></a>

Abra `https://su.dominio` y cree la cuenta de administrador (véase
[La primera cuenta](#the-first-account)); después cree un árbol desde la
página de inicio (véase [Configuración inicial](#first-time-setup)).
Hágalo enseguida: mientras la cuenta no exista, puede crearla quien abra
primero el sitio.

### Correo electrónico (restablecer contraseñas, invitaciones) <a id="email-password-resets-invitations"></a>

- Las cuentas nuevas de DigitalOcean **bloquean el SMTP saliente**. Use un
  relé en el puerto 587 (p. ej. [Brevo](https://www.brevo.com/), SendGrid,
  Mailgun) y, si el correo sigue sin salir, abra una incidencia con el
  soporte de DigitalOcean (categoría *Networking*) para que levanten el
  bloqueo.
- `GRAMPSWEB_EMAIL_USE_STARTTLS` debe ser `true` en minúsculas. `True` se
  lee silenciosamente como una cadena y la conexión falla.
- El usuario SMTP de Brevo es una dirección generada (como
  `xxxx@smtp-brevo.com`), no la dirección de correo con la que se
  registró.

### Actualizar más adelante <a id="updating-later"></a>

Véase [Actualizar un servidor alojado](#updating-a-hosted-server) más
abajo.

## Actualizar un servidor alojado <a id="updating-a-hosted-server"></a>

Estos pasos se aplican a cualquier servidor que ejecute la pila de
`deploy/`, sea un droplet o no. Los comandos suponen que el repositorio
está clonado en `/opt/gramps-connect` y que usted está en su directorio
`deploy/`.

### 1. Hacer una copia de seguridad <a id="1-back-up"></a>

```sh
cd /opt/gramps-connect/deploy
# Datos del árbol (Postgres)
docker compose exec -T postgres sh -c 'pg_dumpall -U "$POSTGRES_USER"' > backup-$(date +%F).sql
# Cuentas de usuario (sqlite) y archivos multimedia
docker compose cp app:/app/users  ./backup-users-$(date +%F)
docker compose cp app:/app/media  ./backup-media-$(date +%F)
```

Las actualizaciones pueden ejecutar al arrancar migraciones de la base de
datos que no se pueden revertir, así que una copia de seguridad es la
única forma de deshacer una por completo.

### 2. Comprobar que la nueva imagen está compilada <a id="2-make-sure-the-new-image-is-built"></a>

El servidor descarga `ghcr.io/dsblank/gramps-connect:latest`, que solo
cambia cuando se ejecuta el flujo de trabajo `build-docker.yml`. Justo
después de etiquetar una versión, compruebe que la compilación de Docker
ha terminado (pestaña **Actions** del repositorio) antes de actualizar, o
descargará la versión anterior.

### 3. Actualizar <a id="3-update"></a>

```sh
cd /opt/gramps-connect && git pull       # configuración de deploy/ actualizada
cd deploy
docker compose pull app caddy            # las nuevas imágenes
docker compose up -d                     # recrea lo que haya cambiado
docker compose restart caddy             # solo si cambió deploy/ratelimit.caddy
```

Normalmente solo se recrean `app` y `worker` (también `caddy` cuando ha
cambiado su imagen). `postgres` y `redis` siguen funcionando, y todos los
datos permanecen en volúmenes de Docker.

`app` migra la base de datos de usuarios al arrancar, y `worker` espera a
que `app` esté en marcha y respondiendo («healthy») antes de arrancar. Así
ninguna tarea en segundo plano se ejecuta contra la estructura antigua de
la base de datos mientras una actualización la migra. `up -d` puede
quedarse en «Waiting» un minuto o así mientras tanto. Caddy no detecta
por sí mismo los cambios en sus archivos de configuración, de ahí el
reinicio. No agregue nunca `-v` a `docker compose down` a menos que quiera
borrarlo todo (véase [Notas](#notes)).

**Si `git pull` se niega** por cambios locales: un servidor con dominio
real tiene un `deploy/Caddyfile` editado (véase [TLS](#tls)) que nunca se
confirma, así que una actualización que cambie la copia del repositorio
entra en conflicto con él. Conserve sus cambios con:

```sh
git stash && git pull && git stash pop    # luego resuelva cualquier conflicto en deploy/Caddyfile
```

`deploy/.env` está en gitignore, así que nunca se ve afectado.

### 4. Buscar ajustes nuevos <a id="4-check-for-new-settings"></a>

```sh
diff .env.example .env
```

Copie cualquier ajuste nuevo de `.env.example` a `.env` y, si cambió
algo, ejecute de nuevo `docker compose up -d`.

### 5. Verificar <a id="5-verify"></a>

```sh
docker compose ps                  # app "Up ... (healthy)", worker creado recientemente
docker compose logs --tail 50 app  # líneas "Booting worker" de gunicorn, sin tracebacks
```

Después cargue el sitio e inicie sesión. Una línea `Gtk-CRITICAL ...
gtk_icon_theme_get_for_screen` por cada worker de gunicorn es normal e
inofensiva: el servidor tiene GTK instalado pero no tiene pantalla.

### Volver atrás <a id="rolling-back"></a>

Cada imagen se etiqueta también con el commit a partir del cual se
compiló, `ghcr.io/dsblank/gramps-connect:<commit-sha>` (la lista está en
la página **Packages** del repositorio). Para volver atrás, cambie la
línea `image:` bajo `x-app-image`, al principio de
`deploy/docker-compose.yml`, a esa etiqueta y después ejecute:

```sh
docker compose up -d
```

Si la versión más nueva migró la base de datos, restaure también la
copia de seguridad del paso 1.

### Ejecutar su propio fork <a id="running-your-own-fork"></a>

Un fork publica su propia imagen. Ejecute `build-docker.yml` en su fork
(publica `ghcr.io/<su-usuario>/gramps-connect`) y apunte a ella la línea
`image:` anterior, o compile en el servidor con
`docker compose up -d --build`. Compilar en el servidor necesita más
disco y memoria que el droplet de 2 GB de arriba, ya que solo la imagen
base ocupa unos 4 GB.

## Comandos de Docker <a id="docker-commands"></a>

Todos los comandos siguientes suponen que está en la raíz del
repositorio. `docker compose` es la forma de plugin; si su instalación de
Docker solo tiene el binario independiente, use `docker-compose` (con las
mismas opciones en ambos casos).

```sh
# Estado de los cinco servicios
docker compose -f deploy/docker-compose.yml ps

# Registros (añada -f para seguirlos, --tail=100 para limitarlos)
docker compose -f deploy/docker-compose.yml logs app
docker compose -f deploy/docker-compose.yml logs worker

# Reiniciar un servicio (p. ej. tras un cambio de entorno en deploy/.env)
docker compose -f deploy/docker-compose.yml up -d
# ^ recrea cualquier servicio cuya configuración (imagen, entorno, volúmenes) haya cambiado;
#   añada antes --build si editó deploy/Dockerfile o el código de app/backend.

# Detenerlo todo, conservando los datos (los volúmenes sobreviven)
docker compose -f deploy/docker-compose.yml down

# Detener y borrar todos los datos (cuidado -- elimina Postgres, multimedia, usuarios, etc.)
docker compose -f deploy/docker-compose.yml down -v

# Abrir una shell en un contenedor en ejecución
docker compose -f deploy/docker-compose.yml exec app sh
```

### La primera cuenta <a id="the-first-account"></a>

No hay ningún inicio de sesión predefinido. En un servidor nuevo, la
primera persona que abre el sitio ve, en lugar del formulario de inicio
de sesión, la invitación a **crear la cuenta de administrador**: nombre
de usuario, nombre, correo y contraseña. Esa cuenta pasa a ser
administradora del sitio y queda con la sesión iniciada. En cuanto existe
alguna cuenta, la página solo ofrece iniciar sesión.

Como la cuenta es para quien abra primero el sitio, ábralo usted mismo
justo después del primer arranque, antes de dar la dirección a nadie.
Para que la cuenta se cree al arrancar (instalaciones automatizadas),
defina tanto `GRAMPSWEB_ADMIN_USER` como `GRAMPSWEB_ADMIN_PASSWORD` en
`deploy/.env` antes del primer arranque.

## Configuración inicial <a id="first-time-setup"></a>

En el primer arranque (la primera vez que los volúmenes
`app-users`/`app-db` están vacíos), el entrypoint:

- genera y guarda una clave secreta de Flask si `GRAMPSWEB_SECRET_KEY`
  se dejó vacía
- ejecuta las migraciones de la base de datos de usuarios (en cada
  arranque, no solo en el primero: así se aplican las de una
  actualización)
- crea un **administrador del sitio** (rol 5, sin árbol) solo si
  `GRAMPSWEB_ADMIN_USER` y `GRAMPSWEB_ADMIN_PASSWORD` están definidos;
  si no, lo crea el primer visitante, como se explica arriba

Un administrador del sitio empieza sin árbol. Su página de inicio lo
indica y tiene un botón **Crear un árbol genealógico…** que abre
**Árboles genealógicos → Administrar árboles genealógicos…**: pulse
**Nuevo…**, ponga nombre al árbol, **Crear** y luego **Seleccionar árbol
genealógico** para abrirlo. Desde ahí, **Árboles genealógicos →
Importar...** carga un archivo GEDCOM o de Gramps, y en **Administración**
se invita a otras personas.

Valores de `role`, para quien use la API desde scripts (`gramps_webapi.auth.const`):

| Rol         | Valor | Notas                                         |
|-------------|-------|------------------------------------------------|
| ADMIN       | 5     | Administrador del sitio; único rol que puede no tener árbol |
| OWNER       | 4     | Control total de su árbol                      |
| EDITOR      | 3     | Puede editar los datos del árbol               |
| CONTRIBUTOR | 2     | Puede agregar datos                             |
| MEMBER      | 1     | Acceso de lectura                              |
| GUEST       | 0     | Acceso de lectura mínimo                       |

## Importar datos (p. ej. `example.gramps`, con multimedia) <a id="importing-data-eg-examplegramps-with-media"></a>

```sh
TOKEN=$(curl -sk -X POST https://localhost/api/token/ \
  -H 'Content-Type: application/json' \
  -d '{"username":"<owner>","password":"<password>"}' \
  | python3 -c "import sys,json;print(json.load(sys.stdin)['access_token'])")

# 1. Importar el archivo XML .gramps. IMPORTANTE: este endpoint lee el cuerpo
#    bruto de la petición y lo escribe directamente en disco -- NO analiza
#    multipart/form-data, así que use --data-binary, no -F/--form de curl (una
#    subida multipart corrompe el archivo sin avisar con bytes de
#    separadores/cabeceras, y el importador de Gramps falla entonces con un
#    genérico e inútil "Import failed" sin más detalle).
curl -sk -X POST https://localhost/api/importers/gramps/file \
  -H "Authorization: Bearer $TOKEN" --data-binary @example.gramps

# La respuesta es un identificador de tarea (la importación se ejecuta en el
# servicio `worker` mediante Celery) -- consúltelo hasta "state":"SUCCESS" (o "FAILURE"):
curl -sk https://localhost/api/tasks/<task_id> -H "Authorization: Bearer $TOKEN"

# 2. Multimedia: comprima en zip los archivos multimedia referenciados (sirve
#    cualquier subconjunto/superconjunto -- los archivos se emparejan por suma
#    de comprobación y los no referenciados se ignoran) y suba el archivo,
#    de nuevo como cuerpo bruto:
curl -sk -X POST https://localhost/api/media/archive/upload/zip \
  -H "Authorization: Bearer $TOKEN" --data-binary @media.zip

# 3. Verificar: recuentos de objetos del árbol del usuario conectado.
curl -sk https://localhost/api/metadata/ -H "Authorization: Bearer $TOKEN" \
  | python3 -m json.tool
```

**Trampa conocida**: con `GRAMPSWEB_MEDIA_PREFIX_TREE=True` (definido por
defecto en este archivo compose), los objetos se guardan en
`MEDIA_BASE_DIR/<tree_id>/`, pero nada crea automáticamente ese
subdirectorio por árbol: ni `POST /api/trees/` ni la tarea de subida del
archivo multimedia. Subir multimedia para un árbol falla con
`Directory /app/media/<tree_id> does not exist` hasta que se crea una vez:

```sh
docker compose -f deploy/docker-compose.yml exec app mkdir -p /app/media/<tree_id>
```

**Subidas grandes de multimedia que agotan el tiempo**: tanto el endpoint
de subida de un solo archivo (`POST /api/media/`) como el de archivo ZIP
(`POST /api/media/archive/upload/zip`) leen el cuerpo de la petición de
forma síncrona dentro del worker de gunicorn de `app` antes de pasarlo a
Celery, así que un archivo grande o una conexión lenta pueden superar el
tiempo de espera por petición de gunicorn; el navegador ve entonces un
simple `Internal Server Error` sin cuerpo JSON (de gunicorn/Caddy, no de
Gramps). `deploy/docker-compose.yml` fija `GUNICORN_TIMEOUT` en 600 s por
defecto; auméntelo más mediante `GUNICORN_TIMEOUT` en `deploy/.env` (véanse
los comentarios de ese archivo) si las subidas siguen fallando.

## TLS

`caddy` es el único servicio con puertos publicados (80/443) y termina TLS
delante de `app`. Sin ningún dominio configurado, genera y guarda su
propia CA local y emite automáticamente a partir de ella un certificado
autofirmado (`tls internal` en `deploy/Caddyfile`); los navegadores
mostrarán una advertencia de confianza la primera vez; acéptela para
continuar (o agregue la CA generada al almacén de confianza de su
sistema/navegador si quiere quitar la advertencia sin un dominio real). El
puerto 80 redirige al 443.

**En cuanto un dominio real apunte a este servidor**, edite
`deploy/Caddyfile`: sustituya el bloque `:443 { tls internal ... }` por
un bloque `example.com { ... }` con dos líneas, `import ratelimit.caddy` y
`reverse_proxy app:5000`, y elimine el bloque `:80`; Caddy
gestiona automáticamente la emisión ACME, la renovación y la redirección
del puerto 80 para un dominio real, sin necesidad de directiva `tls`.
Actualice también `PUBLIC_URL` en `deploy/.env` con el dominio `https://`
real, y luego ejecute `docker compose -f deploy/docker-compose.yml up -d`
para aplicar ambos cambios.

## Limitación de peticiones <a id="rate-limiting"></a>

`caddy` limita cuántas peticiones `/api/*` puede hacer una misma IP de
cliente (`deploy/ratelimit.caddy`), para que una sola pestaña, script o
usuario que se comporte mal no pueda saturar el servidor y frenar a todos
los demás. Las peticiones que superan el límite reciben
`429 Too Many Requests` con una cabecera `Retry-After`; los archivos
estáticos del frontend nunca se limitan. Gramps Connect espera y
reintenta automáticamente ante un 429 (y mantiene como mucho 6 peticiones
a la API en curso a la vez), así que un usuario que alcanza un límite ve
que todo va más lento en lugar de errores.

| Zona | Se aplica a | Límite por IP |
|---|---|---|
| `api_burst` / `api_sustained` | `/api/*` salvo imágenes | 100 por 10 s / 600 por 2 min |
| `images_burst` / `images_sustained` | miniaturas, recortes y teselas de zoom de multimedia | 400 por 10 s / 2000 por 2 min |

El uso normal queda muy por debajo. Para cambiarlos, edite
`deploy/ratelimit.caddy` y después ejecute `docker compose restart caddy`.

**Detrás de otro proxy o CDN** (Cloudflare, un balanceador de carga en la
nube, Traefik delante de Caddy, ...), todas las peticiones llegan a Caddy
desde las direcciones del propio proxy, así que todos los usuarios
compartirían un mismo límite y el sitio se limitaría casi de inmediato.
Indique a Caddy que confíe en ese proxy agregando
`servers { trusted_proxies static <sus rangos de direcciones> }` al
bloque de opciones globales al principio de `deploy/Caddyfile` (hay un
ejemplo comentado); los límites se aplican entonces por cliente real,
leído de `X-Forwarded-For`. No lo configure cuando Caddy está expuesto
directamente a Internet: los clientes podrían falsificar esa cabecera
para saltarse los límites.

La imagen estándar de Caddy no incluye limitación de peticiones, así que
`caddy` ejecuta `ghcr.io/<owner>/gramps-connect-caddy`, construida a
partir de `deploy/Dockerfile.caddy` por el mismo flujo `build-docker.yml`
que la imagen de la aplicación. Si sustituye `deploy/Caddyfile` por uno
propio (un dominio real, véase [TLS](#tls)), mantenga la línea
`import ratelimit.caddy` dentro de cada bloque de sitio, o los límites
dejarán de aplicarse sin aviso.

## Ejecutar gramps-web junto a Gramps Connect <a id="running-gramps-web-alongside-gramps-connect"></a>

No viene configurado de forma predeterminada (no hay un servicio `grampsweb` en
`docker-compose.yml`), pero conviene saberlo: como el backend es una
instancia normal y sin modificar de `gramps-web-api`,
`gramps-project/gramps-web` (el otro frontend oficial de Gramps) también
puede ejecutarse contra este mismo backend: los mismos datos, los mismos
árboles/usuarios, solo una interfaz distinta en otro puerto.

`gramps-web` publica `ghcr.io/gramps-project/grampsjs:latest`
precisamente para esto: nginx sirviendo solo su compilación estática, sin
backend incluido. Su configuración de nginx hace de proxy inverso de
`/api` hacia una variable de entorno `API_HOST` al arrancar el
contenedor, así que desde el punto de vista del navegador es del mismo
origen: no hace falta `GRAMPSWEB_CORS_ORIGINS` específicamente para esta
ruta (ese ajuste es para una instancia de gramps-web alojada en otro sitio
completamente distinto, que llama desde otro origen en lugar de a través
de este proxy).

Para agregarlo, un servicio de `docker-compose.yml` parecido a este:

```yaml
grampsweb:
  image: ghcr.io/gramps-project/grampsjs:latest
  environment:
    API_HOST: http://app:5000
    # El resolvedor DNS integrado de Docker -- la directiva `resolver` de
    # default.conf.template exige que se defina explícitamente.
    NAME_SERVER: 127.0.0.11
  depends_on:
    - app
  restart: unless-stopped
```

publicado en su propio puerto (directamente, p. ej. `ports: ["8081:80"]`,
o detrás de Caddy con un segundo bloque del estilo
`:8443 { reverse_proxy grampsweb:80 }` en `deploy/Caddyfile` para tener
TLS igual que el servicio `app`).

## Notas <a id="notes"></a>

- Los datos persisten en volúmenes con nombre de Docker (`app-db`,
  `app-media`, `app-indexdir`, `app-users`, `app-secret`, `app-cache`,
  `app-tmp`, `postgres-data`, `caddy-data`, `caddy-config`).
  `docker compose down` (sin `-v`) los conserva; `docker compose down -v`
  lo borra todo (incluida la CA generada: eso supone una nueva advertencia
  de confianza del navegador en el siguiente arranque, no solo pérdida de
  datos).
- `redis` (intermediario/almacén de resultados de Celery) es necesario
  para las tareas en segundo plano (indexado de búsqueda, trabajos grandes
  de importación/exportación); no es opcional. Tampoco lo es el servicio
  `worker`: la importación, la subida de archivos multimedia y el
  reindexado de búsqueda se despachan a través de Celery en cuanto se
  define `GRAMPSWEB_CELERY_CONFIG__*`, y se quedan para siempre como una
  tarea sin atender si nada consume la cola. `app-cache` (`/app/cache`)
  debe ser un volumen compartido entre `app` y `worker` por el mismo
  motivo: el gestor de peticiones del contenedor app escribe allí el
  archivo subido, y luego la tarea de Celery del contenedor worker lo lee.
- El servicio `worker` se ejecuta con `--pool=solo` (sin fork), por
  precaución ante el pool prefork de forma predeterminada de Celery, que haría fork de
  un proceso que ya ha tocado estado real de PyGObject/GTK (la importación
  de `gi.repository.GLib` de Gramps). Una sola instancia de worker no
  necesita la concurrencia a la que renuncia `--pool=solo`, pero conviene
  revisarlo si el rendimiento del worker llega a ser un cuello de botella.
- La caché local del navegador de `app/` (sql.js, OPFS) se identifica por
  un nombre de archivo fijo por vista, no por la URL del backend ni por el
  ID del árbol; consulte [Arquitectura](Architecture.es#local-first-cache)
  para ver la trampa que esto provoca y cómo borrarla.
- `.github/workflows/build-docker.yml` (activación manual:
  `gh workflow run build-docker.yml`, o la pestaña Actions) compila
  `deploy/Dockerfile` y sube `ghcr.io/<owner>/gramps-connect:latest`.
  `docker compose -f deploy/docker-compose.yml --env-file deploy/.env pull`
  descarga esa imagen en lugar de compilarla localmente; `up -d --build`
  sigue ahí para iterar localmente sobre el propio Dockerfile.
