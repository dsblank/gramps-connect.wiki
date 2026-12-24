<!-- translated-from-sha: 5ab630338fb6 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Deploying) · [Español](Deploying.es) · [Français](Deploying.fr) · [Nederlands](Deploying.nl) · [简体中文](Deploying.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Bereitstellung

`deploy/` ist die echte Mehrbenutzer-Form von Gramps Connect: ein
containerisiertes [`app/`](Architecture.de)-Frontend + `gramps-web-api`-
Backend, unterlegt mit echtem Postgres (über das `SharedPostgreSQL`-
Add-on), vorgeschaltet mit Caddy für TLS, gedacht dafür, wirklich
irgendwo gehostet zu werden — echte Geheimnisse, eine echte
Domain/ein echtes Zertifikat und mehrere Benutzer mit jeweils eigenem
Login. Es ist außerdem der einzige Weg, Live-Zusammenarbeit in Aktion zu
sehen; die [eigenständige Desktop-Version](Installing.de) ist absichtlich
für einen einzelnen Benutzer ausgelegt, es gibt dort also niemand
sonst, dessen Änderungen man beim Erscheinen zusehen könnte.

Das Backend ist das offizielle, unveränderte `dmstraub/gramps-webapi`-
Image — dasselbe, das die eigene CI von `gramps-project/gramps-web-api`
bei jedem Release veröffentlicht, und auf dem `gramps-project/gramps-web`
selbst aufbaut — kein von diesem Repository selbst aus dem Quellcode
gebauter Build. Das hält diese Bereitstellung eine schlichte,
standardmäßige `gramps-web-api`-Instanz, mit der jeder kompatible Client
sprechen kann, nicht nur das eigene Frontend von Gramps Connect. Die
Add-ons `SharedPostgreSQL`/PostgreSQL/FilterRules/JSON,
Mehrstammbaum-Unterstützung und kompilierte Übersetzungen stammen alle
bereits aus diesem Image; das Einzige, was `deploy/Dockerfile`
hinzufügt, ist das Frontend von `app/`, obenauf als statische Dateien
geschichtet. Der Kompromiss: dieses Upstream-Image ist etwa 1,9 GB groß (opencv,
KI-Chat-Clients, Texterkennung (OCR) mit ihren Sprachpaketen, ffmpeg),
mit bedingungslos installierten Extras, da es keine offizielle schlanke
Variante zum Ziehen gibt. Für eine viel kleinere Einrichtung siehe
[Ein Container für einen kleinen Server](#one-container-for-a-small-server-tiny-host).

Frontend und Backend teilen sich standardmäßig einen Container/Ursprung
(`gramps_webapi` liefert die gebaute SPA über `STATIC_PATH` aus und
behandelt `/api/*` im selben Prozess), Gramps Connect selbst braucht
also keine CORS-Konfiguration — das ist nur relevant für ein *anderes*,
separat gehostetes Frontend, das von außen hereinruft (in diesem Fall
`GRAMPSWEB_CORS_ORIGINS` in `deploy/.env` setzen).

**Dienste**: `caddy` (TLS-Terminierung, der einzige veröffentlichte
Einstiegspunkt), `app` (gunicorn, liefert das Frontend + `/api/*` aus),
`worker` (Celery, führt Import-/Medien-/Suchindex-Neuaufbau-Jobs aus),
`postgres` (Stammbaumdaten über SharedPostgreSQL), `redis`
(Celery-Broker).

## Lokal ausführen <a id="running-it-locally"></a>

```sh
cp deploy/.env.example deploy/.env    # dann bearbeiten -- siehe die Kommentare in der Datei
docker compose -f deploy/docker-compose.yml --env-file deploy/.env up -d --build
```

Dann `https://localhost` aufrufen (Caddy stellt sich automatisch selbst
ein lokales, selbstsigniertes Zertifikat aus — die Browser-Warnung
akzeptieren).

## Auf einem echten Host ausführen <a id="running-it-on-a-real-host"></a>

Einmalig auf GitHubs Runnern bauen statt auf dem Host
(`gh workflow run build-docker.yml`, oder im Actions-Tab auslösen), was
`ghcr.io/<owner>/gramps-connect:latest` veröffentlicht, dann auf dem
Host:

```sh
cp deploy/.env.example deploy/.env    # diesmal mit echten Geheimnissen/Domain
docker compose -f deploy/docker-compose.yml --env-file deploy/.env pull
docker compose -f deploy/docker-compose.yml --env-file deploy/.env up -d
```

Eine Domain auf den Host zeigen lassen und `deploy/Caddyfile` bearbeiten
(siehe [TLS](#tls) unten), um statt des selbstsignierten ein echtes
Zertifikat zu bekommen.

## Ein Container für einen kleinen Server (tiny-host) <a id="one-container-for-a-small-server-tiny-host"></a>

`deploy/Dockerfile.tiny-host` packt ganz Gramps Connect in einen
einzigen Container mit einem einzigen Volume: kein Postgres, Redis oder
Caddy. Er ist für einen kleinen Server, ein NAS oder den App-Store eines
Heimservers gedacht, für die Stammbäume einer Familie. Stammbäume werden
wie in der Desktop-App als SQLite-Dateien gespeichert. Importe, Exporte
und Berichte laufen trotzdem im Hintergrund mit Fortschrittsanzeige, in
einem Worker im selben Container.

Für sehr große Stammbäume oder viele gleichzeitige Benutzer ist der
vollständige Aufbau mit fünf Diensten oben die bessere Wahl.

### Was er braucht <a id="what-it-needs"></a>

- **Arbeitsspeicher:** mindestens 768 MB, empfohlen 1 GB. Mit zwei
  Stammbäumen zu je 7.000 Personen braucht er im Leerlauf etwa 400 MB
  und während eines Imports bis zu etwa 700 MB. Mit 512 MB scheitert der
  Import einer GEDCOM-Datei mit 7.000 Personen.
- **Prozessor:** ein Kern reicht. Aufträge liefen auf einem Kern nur
  5–10 % langsamer als auf zwei.
- **Speicherplatz:** etwa 650 MB für das Image, plus deine Daten. Zwei
  Stammbäume mit je 7.000 Personen samt Suchindex belegten 320 MB, noch
  ohne Fotos.

### Starten <a id="starting-it"></a>

```sh
cd deploy
docker compose -f docker-compose.tiny-host.yml up -d
```

Das lädt das fertige Image `ghcr.io/dsblank/gramps-connect:tiny-host`
herunter, das auf gewöhnlichen PCs und Servern (x86_64) und auf 64-Bit-ARM
läuft, etwa einem Raspberry Pi 4 oder 5 mit einem 64-Bit-System. Ohne
Compose geht dasselbe so:

```sh
docker run -d --name gramps-connect --restart unless-stopped \
  -p 5000:5000 -v gramps-connect-data:/data \
  ghcr.io/dsblank/gramps-connect:tiny-host
```

Öffne dann sofort `http://<server>:5000`: Beim ersten Besuch legst du das
Administratorkonto an (siehe [Das erste Konto](#the-first-account)), und
die Startseite bietet danach an, deinen ersten Stammbaum anzulegen.
Der Container liefert reines HTTP: Bevor du ihn ins Internet stellst,
schalte einen HTTPS-Proxy davor (App-Stores und NAS-Systeme bringen
meist einen mit). `PUBLIC_URL`, `PUID`/`PGID` und die
E-Mail-Einstellungen stehen in `deploy/docker-compose.tiny-host.yml`.

### Wo deine Daten liegen <a id="where-your-data-lives"></a>

Alles (Stammbäume, Benutzerkonten, Mediendateien, der Suchindex, die
Warteschlange der Hintergrundaufträge) liegt im Volume unter `/data`.
Sichere es, indem du den Container stoppst und das Volume kopierst.

Lass `/data` auf einer Festplatte im selben Rechner. Auf einer
Netzwerkfreigabe (NFS oder SMB) kann SQLite seine Dateien nicht
zuverlässig sperren, was einen Stammbaum beschädigen kann.

### Einen Stammbaum herausnehmen <a id="moving-a-tree-out"></a>

Jeder Stammbaum ist ein Ordner unter `/data/trees`. Stammbäume laufen im
WAL-Modus von SQLite, damit Seiten weiter laden, während ein Import
schreibt. Solange der Container läuft, können neuere Änderungen in einer
eigenen Datei `sqlite.db-wal` neben dem Stammbaum liegen. Stoppe
also den Container, bevor du einen Stammbaum-Ordner kopierst, etwa um
ihn in Gramps auf deinem eigenen Computer zu öffnen. Gramps öffnet
WAL-Stammbäume ganz normal. Leg einen solchen Stammbaum nicht in
einen per Cloud synchronisierten Ordner; stell ihn vorher mit
`PRAGMA journal_mode=DELETE` zurück, oder exportiere ihn
stattdessen in eine `.gramps`-Datei.

### Aktualisieren <a id="updating"></a>

Lade das neue Image herunter und starte den Container neu:

```sh
docker compose -f docker-compose.tiny-host.yml pull
docker compose -f docker-compose.tiny-host.yml up -d
```

`tiny-host` ist immer der neueste Build. Um bei einer Version zu bleiben,
verwende stattdessen ihr eigenes Tag, etwa `tiny-host-1.17.0`. Die
Benutzerdatenbank wird beim Start automatisch aktualisiert.
Aufträge, die in der Warteschlange warteten, bleiben erhalten und laufen,
sobald er wieder läuft.

#### Aktualisieren ohne Compose <a id="updating-without-compose"></a>

Wenn du ihn mit `docker run` gestartet hast, entferne den alten Container
und erstelle aus dem neuen Image einen neuen:

```sh
docker pull ghcr.io/dsblank/gramps-connect:tiny-host
docker stop gramps-connect
docker rm gramps-connect
docker run -d --name gramps-connect --restart unless-stopped \
  -p 5000:5000 -v gramps-connect-data:/data \
  ghcr.io/dsblank/gramps-connect:tiny-host
```

Wenn du eigene Optionen angegeben hast, etwa einen anderen Port, gib
dieselben wieder an. Deine Stammbäume, Konten und Fotos bleiben beim
Entfernen des Containers unberührt: Sie liegen im Volume
`gramps-connect-data`, das erhalten bleibt.

`docker run` erstellt immer einen neuen Container. Wenn gemeldet wird, dass
der Name `/gramps-connect` schon verwendet wird („is already in use“), hast
du bereits einen, vielleicht von einem früheren Versuch. Starte ihn mit
`docker start gramps-connect`, oder ersetze ihn mit den Befehlen oben.

### Grenzen <a id="limits"></a>

Hintergrundaufträge laufen einer nach dem anderen, ein langer Bericht
lässt also den nächsten Import warten. Mit `CELERY_CONCURRENCY=2` laufen
zwei gleichzeitig, für etwa 250 MB mehr Arbeitsspeicher.

Geht einem Auftrag der Arbeitsspeicher aus, wird er etwa fünf Minuten
lang als laufend und dann als fehlgeschlagen angezeigt. Der Stammbaum
bleibt so, wie er vor dem Auftrag war.

Dieses Image verwendet Gramps 6.0.8 mit einer kleinen Änderung: den für
Gramps 6.1 vorgeschlagenen SQLite-Einstellungen aus
[gramps-project/gramps#2613](https://github.com/gramps-project/gramps/pull/2613),
mit denen es WAL für jeden Stammbaum einschalten kann. Ohne diese
Einstellungen verhält es sich wie das unveränderte Gramps.

### Auf Umbrel <a id="on-umbrel"></a>

[Umbrel](https://umbrel.com) ist ein Heimserver-System mit App-Store, das
auf einem ausgedienten PC, einem Raspberry Pi 4 oder 5 oder Umbrels
eigener Hardware läuft. Gramps Connect ist noch nicht in Umbrels eigenem
App Store, aber du kannst es aus seinem eigenen kleinen Store
installieren, der das tiny-host-Image von oben ausführt (die Namen der
Menüs sind die der englischen Oberfläche von umbrelOS):

1. Öffne in umbrelOS den **App Store**, öffne sein Menü **⋯** und wähle
   **Community App Stores**.
2. Füge `https://github.com/dsblank/gramps-connect-umbrel` ein und klicke
   auf **Add**.
3. Öffne **Gramps Connect** aus dem neuen Store und klicke auf
   **Install**.

Beim ersten Öffnen legst du das Administratorkonto an, dann deinen
ersten Stammbaum, wie unter [Das erste Konto](#the-first-account)
beschrieben. Erscheint eine neue Version, bietet Umbrel eine Schaltfläche
**Update** an.

Standardmäßig fragt Umbrel nach seinem eigenen Passwort, bevor es
irgendeine App zeigt, also erreichen Gramps Connect nur Personen, die
sich bei deinem Umbrel anmelden können. Damit Verwandte nur mit ihrem
Konto bei Gramps Connect hineinkommen, schalte in den Einstellungen der
App in umbrelOS **Require Umbrel login** aus. Deine Verwandten müssen dein
Umbrel außerdem erreichen können: Es ist nur in deinem Heimnetz, außer du
richtest Fernzugriff ein, zum Beispiel mit Tailscale.

Umbrel öffnet Apps über einfaches `http://`, während manche
Browserfunktionen normalerweise HTTPS verlangen. Gramps Connect umgeht
das, sodass dort alles funktioniert, auch das Kopieren von Text und das
Installieren von Gramplets aus dem Gramplet-Store.

### Auf YunoHost <a id="on-yunohost"></a>

[YunoHost](https://yunohost.org) ist ein Debian-basiertes System für den
eigenen Server, mit einer Verwaltungsseite im Browser, Benutzerkonten,
HTTPS-Zertifikaten und Sicherungen. Gramps Connect ist noch nicht im
App-Katalog von YunoHost, aber du kannst es aus seinem Paket auf GitHub
installieren, das das tiny-host-Image von oben in Docker ausführt (die
Namen der Menüs sind die der englischen Oberfläche):

1. Gib ihm eine eigene Domain oder Subdomain, etwa `familie.example.com`.
   Gramps Connect lässt sich nicht unter einem Pfad wie
   `example.com/gramps` installieren. Öffne auf der Verwaltungsseite
   **Domains** und füge sie hinzu, falls sie noch fehlt.
2. Öffne **Applications → Install**, scrolle nach ganz unten, füge
   `https://github.com/dsblank/gramps_connect_ynh` in das Feld zum
   Installieren einer eigenen App ein und bestätige die Warnung, dass sie
   nicht aus dem Katalog stammt.
3. Wähle die Domain und lass die App für **Visitors** (Besucher) offen,
   damit Verwandte sie erreichen. Verwandte melden sich mit ihren eigenen
   Konten bei Gramps Connect an, nicht mit Konten von YunoHost.

Im Terminal geht dieselbe Installation mit
`sudo yunohost app install https://github.com/dsblank/gramps_connect_ynh`.

Öffne sofort die Adresse der App und lege das Administratorkonto an, dann
deinen ersten Stammbaum, wie unter [Das erste Konto](#the-first-account)
beschrieben. Bis dahin kann sich diese Rolle nehmen, wer die Seite zuerst
öffnet.

Der Server braucht etwa 1 GB freien Arbeitsspeicher. Ist Docker nicht
installiert, installiert das Paket es, und das Entfernen der App entfernt
es wieder; ein schon vorhandenes Docker wird verwendet und nicht
angetastet.

Die eigenen Sicherungen von YunoHost umfassen alle Stammbäume, Konten und
Fotos von Gramps Connect, und eine Wiederherstellung bringt sie so zurück,
wie sie waren. Um auf ein neueres Paket zu aktualisieren, führe
`sudo yunohost app upgrade gramps_connect -u https://github.com/dsblank/gramps_connect_ynh`
aus.

Passwort-Zurücksetzungen und Einladungen per E-Mail gehen über den
eigenen Mailserver von YunoHost hinaus, von einer Adresse wie
`gramps_connect@familie.example.com`, ohne dass etwas einzurichten ist.

## Beispiel: Hosting auf einem DigitalOcean-Droplet <a id="example-hosting-on-a-digitalocean-droplet"></a>

Eine Schritt-für-Schritt-Anleitung von einem leeren Konto bis zu einer
laufenden Website auf einem kleinen Cloud-Server (DigitalOcean nennt
diese „Droplets“). Jeder andere VPS-Anbieter funktioniert genauso,
sobald man einen Linux-Server mit Docker hat.

### 1. Das Droplet anlegen <a id="1-create-the-droplet"></a>

In der DigitalOcean-Konsole **Create → Droplets**:

- **Image**: *Marketplace* → **Docker on Ubuntu** (Docker vorinstalliert).
- **Größe**: Basic, **1 vCPU / 2 GB RAM** (`s-1vcpu-2gb`) ist die
  kleinste Größe, die gut funktioniert. Das Backend-Image ist groß
  (~4 GB, siehe oben), also nicht kleiner wählen.
- **Region**: die, die deinen Benutzern am nächsten liegt.
- **Authentifizierung**: ein SSH-Schlüssel (sicherer als ein Passwort).

Dann **Networking → Firewalls → Create Firewall**: eingehend nur **22,
80 und 443** erlauben und die Firewall dem Droplet zuweisen.

### 2. Swap hinzufügen <a id="2-add-swap"></a>

2 GB RAM sind bei Importen und beim Start knapp, also eine 2 GB große
Swap-Datei anlegen (per SSH als `root` angemeldet):

```sh
fallocate -l 2G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

### 3. Eine Domain darauf zeigen lassen <a id="3-point-a-domain-at-it"></a>

Optional, aber empfohlen, denn nur so bekommt man ein echtes
HTTPS-Zertifikat. Ein kostenloser [DuckDNS](https://www.duckdns.org/)-Name
funktioniert, ebenso ein `A`-Eintrag bei einer eigenen Domain. In beiden
Fällen auf die öffentliche IP des Droplets zeigen lassen.

### 4. Gramps Connect installieren und starten <a id="4-install-and-start-gramps-connect"></a>

```sh
git clone https://github.com/dsblank/gramps-connect /opt/gramps-connect
cd /opt/gramps-connect/deploy
cp .env.example .env
# .env bearbeiten: PUBLIC_URL=https://ihre.domain und die
# E-Mail-Einstellungen (siehe unten)
docker compose pull
docker compose up -d
```

Damit wird das vorgebaute, öffentliche Image
`ghcr.io/dsblank/gramps-connect:latest` gezogen; auf dem Droplet selbst
wird nichts gebaut.

### 5. HTTPS einschalten <a id="5-turn-on-https"></a>

`deploy/Caddyfile` wie unter [TLS](#tls) beschrieben bearbeiten: den
Block `:443 { tls internal ... }` durch einen Block `ihre.domain { ... }`
mit `import ratelimit.caddy` und `reverse_proxy app:5000` (je eine Zeile)
ersetzen und den `:80`-Block löschen, dann erneut `docker compose up -d`. Caddy beantragt und erneuert
ein Let's-Encrypt-Zertifikat selbstständig.

### 6. Dein Konto und den ersten Stammbaum anlegen <a id="6-create-your-account-and-the-first-tree"></a>

`https://ihre.domain` öffnen und das Administratorkonto anlegen (siehe
[Das erste Konto](#the-first-account)), dann auf der Startseite einen
Stammbaum anlegen (siehe [Ersteinrichtung](#first-time-setup)). Das
gleich erledigen: Solange das Konto nicht existiert, kann es anlegen,
wer die Seite zuerst öffnet.

### E-Mail (Passwort-Zurücksetzen, Einladungen) <a id="email-password-resets-invitations"></a>

- Neue DigitalOcean-Konten **blockieren ausgehendes SMTP**. Einen Relay
  auf Port 587 verwenden (z. B. [Brevo](https://www.brevo.com/),
  SendGrid, Mailgun) und, falls trotzdem keine E-Mails ankommen, ein
  Support-Ticket bei DigitalOcean (Kategorie *Networking*) eröffnen, um
  die Sperre aufheben zu lassen.
- `GRAMPSWEB_EMAIL_USE_STARTTLS` muss kleingeschrieben `true` sein.
  `True` wird stillschweigend als Zeichenkette gelesen, und die
  Verbindung schlägt fehl.
- Der SMTP-Login bei Brevo ist eine generierte Adresse (etwa
  `xxxx@smtp-brevo.com`), nicht die E-Mail-Adresse, mit der man sich
  registriert hat.

### Später aktualisieren <a id="updating-later"></a>

Siehe [Einen gehosteten Server aktualisieren](#updating-a-hosted-server)
unten.

## Einen gehosteten Server aktualisieren <a id="updating-a-hosted-server"></a>

Diese Schritte gelten für jeden Host, auf dem der `deploy/`-Stack läuft,
ob Droplet oder nicht. Die Befehle gehen davon aus, dass das Repository
nach `/opt/gramps-connect` geklont ist und man sich in dessen
`deploy/`-Verzeichnis befindet.

### 1. Sichern <a id="1-back-up"></a>

```sh
cd /opt/gramps-connect/deploy
# Stammbaumdaten (Postgres)
docker compose exec -T postgres sh -c 'pg_dumpall -U "$POSTGRES_USER"' > backup-$(date +%F).sql
# Benutzerkonten (sqlite) und Mediendateien
docker compose cp app:/app/users  ./backup-users-$(date +%F)
docker compose cp app:/app/media  ./backup-media-$(date +%F)
```

Updates können beim Start Datenbankmigrationen ausführen, die sich nicht
rückgängig machen lassen; eine Sicherung ist daher die einzige
Möglichkeit, ein Update vollständig zurückzunehmen.

### 2. Sicherstellen, dass das neue Image gebaut ist <a id="2-make-sure-the-new-image-is-built"></a>

Der Server zieht `ghcr.io/dsblank/gramps-connect:latest`, das sich nur
ändert, wenn der Workflow `build-docker.yml` läuft. Direkt nachdem ein
Release getaggt wurde, vor dem Update prüfen, ob der Docker-Build fertig
ist (im **Actions**-Tab des Repositorys), sonst zieht man die vorherige
Version.

### 3. Aktualisieren <a id="3-update"></a>

```sh
cd /opt/gramps-connect && git pull       # aktualisierte deploy/-Konfiguration
cd deploy
docker compose pull app caddy            # die neuen Images
docker compose up -d                     # Geändertes neu erzeugen
docker compose restart caddy             # nur wenn deploy/ratelimit.caddy sich geändert hat
```

Meist werden nur `app` und `worker` neu erzeugt (`caddy` auch, wenn sich
sein Image geändert hat). `postgres` und `redis` laufen weiter, und alle
Daten bleiben in Docker-Volumes.

`app` migriert beim Start die Benutzerdatenbank, und `worker` wartet, bis
`app` läuft und antwortet („healthy“), bevor er startet. So läuft keine
Hintergrundaufgabe gegen das alte Datenbanklayout, während ein Update es
migriert. `up -d` kann dabei eine Minute oder so bei „Waiting“ stehen.
Caddy bemerkt Änderungen an seinen Konfigurationsdateien nicht von selbst,
daher der Neustart. Niemals `-v` an `docker compose down` anhängen, außer
man will wirklich alles löschen (siehe [Anmerkungen](#notes)).

**Falls `git pull` sich weigert** wegen lokaler Änderungen: ein Host mit
echter Domain hat eine bearbeitete `deploy/Caddyfile` (siehe
[TLS](#tls)), die nie committet wird, sodass ein Update, das die Kopie im
Repository ändert, damit kollidiert. Die eigenen Änderungen behält man
so:

```sh
git stash && git pull && git stash pop    # dann einen eventuellen Konflikt in deploy/Caddyfile beheben
```

`deploy/.env` wird von git ignoriert und ist daher nie betroffen.

### 4. Auf neue Einstellungen prüfen <a id="4-check-for-new-settings"></a>

```sh
diff .env.example .env
```

Neu hinzugekommene Einstellungen aus `.env.example` in `.env`
übernehmen, dann erneut `docker compose up -d` ausführen, falls man
etwas geändert hat.

### 5. Überprüfen <a id="5-verify"></a>

```sh
docker compose ps                  # app "Up ... (healthy)", worker frisch erzeugt
docker compose logs --tail 50 app  # gunicorn-Zeilen "Booting worker", keine Tracebacks
```

Dann die Website laden und sich anmelden. Eine Zeile `Gtk-CRITICAL ...
gtk_icon_theme_get_for_screen` pro gunicorn-Worker ist normal und
harmlos: auf dem Server ist GTK installiert, aber es gibt kein Display.

### Zurückrollen <a id="rolling-back"></a>

Jedes Image ist zusätzlich mit dem Commit getaggt, aus dem es gebaut
wurde, `ghcr.io/dsblank/gramps-connect:<commit-sha>` (die Liste steht auf
der **Packages**-Seite des Repositorys). Um zurückzugehen, die
`image:`-Zeile unter `x-app-image` oben in `deploy/docker-compose.yml`
auf dieses Tag ändern, dann:

```sh
docker compose up -d
```

Hat die neuere Version die Datenbank migriert, zusätzlich die Sicherung
aus Schritt 1 wiederherstellen.

### Einen eigenen Fork betreiben <a id="running-your-own-fork"></a>

Ein Fork veröffentlicht sein eigenes Image. `build-docker.yml` im
eigenen Fork ausführen (veröffentlicht
`ghcr.io/<ihr-benutzer>/gramps-connect`) und die `image:`-Zeile oben
darauf setzen, oder auf dem Server mit `docker compose up -d --build`
bauen. Das Bauen auf dem Server braucht mehr Speicherplatz und
Arbeitsspeicher als das 2-GB-Droplet oben, da allein das Basis-Image
etwa 4 GB groß ist.

## Docker-Befehle <a id="docker-commands"></a>

Alle folgenden Befehle setzen voraus, im Wurzelverzeichnis des
Repositorys zu sein. `docker compose` ist die Plugin-Form; hat die
eigene Docker-Installation nur das eigenständige Binary, stattdessen
`docker-compose` verwenden (gleiche Optionen so oder so).

```sh
# Status aller fünf Dienste
docker compose -f deploy/docker-compose.yml ps

# Logs (-f zum Mitverfolgen hinzufügen, --tail=100 zum Begrenzen)
docker compose -f deploy/docker-compose.yml logs app
docker compose -f deploy/docker-compose.yml logs worker

# Einen Dienst neu starten (z. B. nach einer Änderung in deploy/.env)
docker compose -f deploy/docker-compose.yml up -d
# ^ erzeugt jeden Dienst neu, dessen Konfiguration (Image, Umgebung, Volumes)
#   sich geändert hat; zuerst --build hinzufügen, wenn deploy/Dockerfile
#   oder der Backend-Quellcode in app/ bearbeitet wurde.

# Alles stoppen, Daten behalten (Volumes bleiben erhalten)
docker compose -f deploy/docker-compose.yml down

# Stoppen und alle Daten löschen (Vorsicht -- löscht Postgres, Medien, Benutzer usw.)
docker compose -f deploy/docker-compose.yml down -v

# In einen laufenden Container hineinshellen
docker compose -f deploy/docker-compose.yml exec app sh
```

### Das erste Konto <a id="the-first-account"></a>

Es gibt keine eingebaute Anmeldung. Auf einem neuen Server sieht die
erste Person, die die Seite öffnet, statt des Anmeldeformulars die
Aufforderung, **das Administratorkonto anzulegen**: Benutzername, Name,
E-Mail und Passwort. Dieses Konto wird Site-Administrator und ist sofort
angemeldet. Sobald irgendein Konto existiert, bietet die Seite nur noch
die Anmeldung an.

Weil das Konto bekommt, wer die Seite zuerst öffnet, öffne sie
direkt nach dem ersten Start selbst, bevor du jemandem die Adresse
nennst. Soll das Konto stattdessen beim Start angelegt werden (für
gescriptete Installationen), setze vor dem ersten Start sowohl
`GRAMPSWEB_ADMIN_USER` als auch `GRAMPSWEB_ADMIN_PASSWORD` in
`deploy/.env`.

## Ersteinrichtung <a id="first-time-setup"></a>

Beim ersten Start (wenn die Volumes `app-users`/`app-db` erstmals leer
sind) macht der Entrypoint Folgendes:

- erzeugt und speichert einen Flask-Geheimschlüssel dauerhaft, falls
  `GRAMPSWEB_SECRET_KEY` leer gelassen wurde
- führt Migrationen der Benutzerdatenbank aus (bei jedem Start, nicht
  nur beim ersten: so laufen die Migrationen eines Updates)
- legt einen **Site-Admin** (Rolle 5, in keinem Stammbaum) nur an, wenn
  `GRAMPSWEB_ADMIN_USER` und `GRAMPSWEB_ADMIN_PASSWORD` beide gesetzt
  sind; sonst legt ihn der erste Besucher an, wie oben beschrieben

Ein Site-Admin beginnt ohne Stammbaum. Seine Startseite sagt das und hat
eine Schaltfläche **Einen Stammbaum anlegen…**, die **Stammbäume →
Stammbäume verwalten…** öffnet: **Neu…** klicken, den Stammbaum
benennen, **Anlegen**, dann **Stammbaum auswählen**, um ihn zu öffnen.
Von dort lädt **Stammbäume → Importieren…** eine GEDCOM- oder
Gramps-Datei, und unter **Verwaltung** lädst du weitere Personen ein.

`role`-Werte, für alle, die die API per Skript ansprechen (`gramps_webapi.auth.const`):

| Rolle       | Wert | Anmerkungen                                        |
|-------------|------|-----------------------------------------------------|
| ADMIN       | 5    | Site-Admin; einzige Rolle, die stammbaumlos sein darf |
| OWNER       | 4    | Volle Kontrolle über den eigenen Stammbaum           |
| EDITOR      | 3    | Kann Stammbaumdaten bearbeiten                       |
| CONTRIBUTOR | 2    | Kann Daten hinzufügen                                |
| MEMBER      | 1    | Lesezugriff                                          |
| GUEST       | 0    | Minimaler Lesezugriff                                |

## Daten importieren (z. B. `example.gramps`, mit Medien) <a id="importing-data-eg-examplegramps-with-media"></a>

```sh
TOKEN=$(curl -sk -X POST https://localhost/api/token/ \
  -H 'Content-Type: application/json' \
  -d '{"username":"<owner>","password":"<Passwort>"}' \
  | python3 -c "import sys,json;print(json.load(sys.stdin)['access_token'])")

# 1. Die .gramps-XML-Datei importieren. WICHTIG: dieser Endpunkt liest den
#    rohen Request-Body und schreibt ihn direkt auf die Platte -- er
#    parst KEIN multipart/form-data, also --data-binary verwenden, nicht
#    curls -F/--form (ein multipart-Upload beschädigt die Datei
#    stillschweigend mit Boundary-/Header-Bytes, und der Importer von
#    Gramps schlägt dann mit einem generischen, nicht hilfreichen
#    "Import failed" ohne weitere Details fehl).
curl -sk -X POST https://localhost/api/importers/gramps/file \
  -H "Authorization: Bearer $TOKEN" --data-binary @example.gramps

# Die Antwort ist ein Task-Handle (der Import läuft über den worker-Dienst
# via Celery) -- ihn abfragen, bis "state":"SUCCESS" (oder "FAILURE"):
curl -sk https://localhost/api/tasks/<task_id> -H "Authorization: Bearer $TOKEN"

# 2. Medien: die referenzierten Mediendateien in ein Zip packen (jede
#    Teilmenge/Übermenge ist in Ordnung -- Dateien werden per Prüfsumme
#    zugeordnet, nicht referenzierte werden ignoriert) und das Archiv
#    hochladen, wieder als roher Body:
curl -sk -X POST https://localhost/api/media/archive/upload/zip \
  -H "Authorization: Bearer $TOKEN" --data-binary @media.zip

# 3. Prüfen: Objektzahlen für den Stammbaum des angemeldeten Benutzers.
curl -sk https://localhost/api/metadata/ -H "Authorization: Bearer $TOKEN" \
  | python3 -m json.tool
```

**Bekannte Falle**: mit `GRAMPSWEB_MEDIA_PREFIX_TREE=True` (in dieser
Compose-Datei standardmäßig gesetzt) werden Medien unter
`MEDIA_BASE_DIR/<tree_id>/` gespeichert, aber nichts legt dieses
Unterverzeichnis pro Stammbaum automatisch an — weder
`POST /api/trees/` noch der Medien-Archiv-Upload-Task. Das Hochladen
von Medien für einen Stammbaum schlägt mit
`Directory /app/media/<tree_id> does not exist` fehl, bis es einmalig
angelegt wird:

```sh
docker compose -f deploy/docker-compose.yml exec app mkdir -p /app/media/<tree_id>
```

**Zeitüberschreitung bei großen Medien-Uploads**: sowohl der
Einzeldatei- (`POST /api/media/`) als auch der ZIP-Archiv-Upload-
Endpunkt (`POST /api/media/archive/upload/zip`) lesen den Request-Body
synchron innerhalb des gunicorn-Workers von `app`, bevor an Celery
übergeben wird, sodass eine große Datei oder eine langsame Verbindung
das Pro-Anfrage-Zeitlimit von gunicorn überdauern kann — der Browser
sieht dann einen nackten `Internal Server Error` ohne JSON-Body (von
gunicorn/Caddy, nicht von Gramps). `deploy/docker-compose.yml` setzt
`GUNICORN_TIMEOUT` standardmäßig auf 600s; bei weiterhin fehlschlagenden
Uploads über `GUNICORN_TIMEOUT` in `deploy/.env` weiter erhöhen (siehe
die Kommentare in dieser Datei).

## TLS

`caddy` ist der einzige Dienst mit veröffentlichten Ports (80/443) und
terminiert TLS vor `app`. Ohne konfigurierte Domain erzeugt und
speichert es automatisch eine eigene lokale CA und stellt daraus ein
selbstsigniertes Zertifikat aus (`tls internal` in
`deploy/Caddyfile`) — Browser zeigen beim ersten Mal eine
Vertrauenswarnung; zum Fortfahren akzeptieren (oder die erzeugte CA zum
System-/Browser-Vertrauensspeicher hinzufügen, wenn die Warnung ohne
echte Domain verschwinden soll). Port 80 leitet auf 443 um.

**Sobald eine echte Domain auf diesen Server zeigt**, `deploy/Caddyfile`
bearbeiten: den Block `:443 { tls internal ... }` durch einen Block
`example.com { ... }` mit den zwei Zeilen `import ratelimit.caddy` und
`reverse_proxy app:5000` ersetzen und den `:80`-Block löschen — Caddy übernimmt ACME-Ausstellung, Erneuerung und die
Port-80-Umleitung für eine echte Domain automatisch, keine
`tls`-Direktive nötig. Außerdem `PUBLIC_URL` in `deploy/.env` auf die
echte `https://`-Domain aktualisieren, dann
`docker compose -f deploy/docker-compose.yml up -d`, um beide Änderungen
zu übernehmen.

## Ratenbegrenzung <a id="rate-limiting"></a>

`caddy` begrenzt, wie viele `/api/*`-Anfragen eine einzelne Client-IP
stellen kann (`deploy/ratelimit.caddy`), sodass ein einzelner fehlerhafter
Browser-Tab, ein Skript oder ein Benutzer den Server nicht auslasten und
alle anderen ausbremsen kann. Anfragen über dem Limit erhalten
`429 Too Many Requests` mit einem `Retry-After`-Header; statische
Frontend-Dateien werden nie begrenzt. Gramps Connect selbst wartet bei
einer 429 und versucht es automatisch erneut (und hat höchstens 6
API-Anfragen gleichzeitig offen), sodass ein Benutzer, der ein Limit
erreicht, eine Verlangsamung sieht statt Fehlern.

| Zone | Gilt für | Limit pro IP |
|---|---|---|
| `api_burst` / `api_sustained` | `/api/*` außer Bildern | 100 pro 10 s / 600 pro 2 min |
| `images_burst` / `images_sustained` | Medien-Vorschaubilder, Ausschnitte, Zoom-Kacheln | 400 pro 10 s / 2000 pro 2 min |

Normale Nutzung bleibt deutlich darunter. Zum Ändern
`deploy/ratelimit.caddy` bearbeiten, dann `docker compose restart caddy`.

**Hinter einem anderen Proxy oder CDN** (Cloudflare, ein Cloud-Load-
Balancer, Traefik vor Caddy, ...) erreicht jede Anfrage Caddy von den
eigenen Adressen des Proxys, sodass sich alle Benutzer ein Limit teilen
würden und die Seite fast sofort drosseln würde. Sag Caddy, dass es
diesem Proxy vertrauen soll, indem du
`servers { trusted_proxies static <seine Adressbereiche> }` zum globalen
Optionsblock oben in `deploy/Caddyfile` hinzufügst (dort steht ein
auskommentiertes Beispiel); die Limits gelten dann pro echtem Client,
gelesen aus `X-Forwarded-For`. Setz es nicht, wenn Caddy direkt zum
Internet zeigt: Clients könnten diesen Header sonst fälschen, um die
Limits zu umgehen.

Das Standard-Caddy-Image enthält keine Ratenbegrenzung, daher läuft
`caddy` als `ghcr.io/<owner>/gramps-connect-caddy`, gebaut aus
`deploy/Dockerfile.caddy` vom selben Workflow `build-docker.yml` wie das
App-Image. Wenn du `deploy/Caddyfile` durch eine eigene ersetzt (eine
echte Domain, siehe [TLS](#tls)), behalte die Zeile
`import ratelimit.caddy` in jedem Site-Block, sonst gelten die Limits
stillschweigend nicht mehr.

## gramps-web neben Gramps Connect ausführen <a id="running-gramps-web-alongside-gramps-connect"></a>

Standardmäßig nicht eingebunden (kein `grampsweb`-Dienst in
`docker-compose.yml`), aber gut zu wissen: da das Backend eine
schlichte, unveränderte `gramps-web-api`-Instanz ist, kann
`gramps-project/gramps-web` (das andere offizielle Gramps-Frontend)
auch gegen dasselbe Backend laufen — dieselben Daten, dieselben
Stammbäume/Benutzer, nur eine andere Oberfläche auf einem anderen Port.

`gramps-web` veröffentlicht `ghcr.io/gramps-project/grampsjs:latest`
genau dafür: nginx, das nur den eigenen statischen Build ausliefert,
kein eingebackenes Backend. Dessen nginx-Konfiguration leitet `/api`
per Reverse-Proxy an eine Umgebungsvariable `API_HOST` beim
Container-Start weiter, aus Sicht des Browsers ist es also
same-origin — kein `GRAMPSWEB_CORS_ORIGINS` für diesen Weg speziell
nötig (diese Einstellung ist für eine ganz woanders gehostete
gramps-web-Instanz, die stattdessen cross-origin hereinruft, statt
über diesen Proxy).

Um es hinzuzufügen, ein `docker-compose.yml`-Dienst in dieser Art:

```yaml
grampsweb:
  image: ghcr.io/gramps-project/grampsjs:latest
  environment:
    API_HOST: http://app:5000
    # Dockers eingebetteter DNS-Resolver -- die resolver-Direktive von
    # default.conf.template erfordert, dass dies explizit gesetzt wird.
    NAME_SERVER: 127.0.0.11
  depends_on:
    - app
  restart: unless-stopped
```

auf einem eigenen Port veröffentlicht (entweder direkt, z. B.
`ports: ["8081:80"]`, oder vor Caddy mit einem zweiten Block
`:8443 { reverse_proxy grampsweb:80 }` in `deploy/Caddyfile` für TLS
passend zum `app`-Dienst).

## Anmerkungen <a id="notes"></a>

- Daten bleiben in benannten Docker-Volumes erhalten (`app-db`,
  `app-media`, `app-indexdir`, `app-users`, `app-secret`, `app-cache`,
  `app-tmp`, `postgres-data`, `caddy-data`, `caddy-config`).
  `docker compose down` (ohne `-v`) behält sie; `docker compose down -v`
  löscht alles (einschließlich der erzeugten CA — das ist beim nächsten
  Start eine neue Browser-Vertrauenswarnung, nicht nur Datenverlust).
- `redis` (Celery-Broker/Ergebnis-Backend) ist für Hintergrundaufgaben
  erforderlich (Suchindexierung, große Import-/Export-Jobs) — nicht
  optional. Ebenso der `worker`-Dienst: Import, Medien-Archiv-Upload und
  Suchindex-Neuaufbau werden alle über Celery verteilt, sobald
  `GRAMPSWEB_CELERY_CONFIG__*` gesetzt ist, und bleiben für immer als
  unerfüllte Aufgabe liegen ohne etwas, das die Warteschlange abarbeitet.
  `app-cache` (`/app/cache`) muss aus demselben Grund ein zwischen `app`
  und `worker` geteiltes Volume sein: der Request-Handler des
  app-Containers schreibt die hochgeladene Datei dorthin, dann liest sie
  der Celery-Task des worker-Containers zurück.
- Der `worker`-Dienst läuft mit `--pool=solo` (kein Forking), aus
  Vorsicht davor, dass Celerys Standard-Prefork-Pool einen Prozess forkt,
  der bereits echten PyGObject-/GTK-Zustand berührt hat (Gramps' Import
  von `gi.repository.GLib`). Eine einzelne Worker-Instanz braucht die
  Parallelität nicht, die `--pool=solo` aufgibt, aber das ist einen
  erneuten Blick wert, sollte der Worker-Durchsatz je zum Flaschenhals
  werden.
- Der browserseitige lokale Cache von `app/` (sql.js, OPFS) ist nach
  einem festen Dateinamen pro Ansicht geschlüsselt, nicht nach
  Backend-URL oder Stammbaum-ID — siehe
  [Architektur](Architecture.de#local-first-cache) für die Falle, die das
  verursacht, und wie man sie löst.
- `.github/workflows/build-docker.yml` (manuell ausgelöst —
  `gh workflow run build-docker.yml`, oder über den Actions-Tab) baut
  `deploy/Dockerfile` und veröffentlicht
  `ghcr.io/<owner>/gramps-connect:latest`.
  `docker compose -f deploy/docker-compose.yml --env-file deploy/.env pull`
  holt dieses stattdessen statt lokal zu bauen; `up -d --build` bleibt
  für lokales Iterieren am Dockerfile selbst bestehen.
