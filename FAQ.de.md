<!-- translated-from-sha: 3e62b2d5e314 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](FAQ) · [Español](FAQ.es) · [Français](FAQ.fr) · [Nederlands](FAQ.nl) · [简体中文](FAQ.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# FAQ

## Wie unterscheidet sich gramps-connect-desktop von der serverbasierten Bereitstellung? <a id="how-does-gramps-connect-desktop-differ-from-the-server-based-deployment"></a>

gramps-connect-desktop ist die eigenständige Version (siehe
[Installation](Installing.de)). Eine Datei bündelt das Frontend von
[`app/`](Architecture.de) und das Backend von `gramps-web-api` zusammen mit
SQLite, läuft komplett auf dem eigenen Rechner und lauscht nur auf
`127.0.0.1`, wenn nichts anderes eingestellt ist — nichts davon ist über
ein Netzwerk erreichbar, es sei denn, man startet es mit `--host` (siehe
[Installation](Installing.de#choosing-the-port-or-reaching-it-from-another-computer)), und es hat
immer genau einen fest eingebauten Benutzer (`admin`/`admin`). Es ist
dafür da, Gramps Connect auf dem eigenen Rechner auszuprobieren, nicht
um einen Stammbaum mit jemand anderem zu teilen.

[`deploy/`](Deploying.de) ist die echte Mehrbenutzer-Form: ein
containerisiertes `app/` + `gramps-web-api`-Backend, unterlegt mit
echtem Postgres, vorgeschaltet mit Caddy für TLS, gedacht dafür,
wirklich irgendwo gehostet zu werden — echte Geheimnisse, eine echte
Domain/ein echtes Zertifikat und mehrere Benutzer mit jeweils eigenem
Login. Es ist außerdem der einzige Weg, Live-Zusammenarbeit in Aktion zu
sehen — die eigenständige Version ist absichtlich für einen einzelnen
Benutzer ausgelegt, es gibt dort also niemand sonst, dessen Änderungen
man beim Erscheinen zusehen könnte.

## Wie vergleicht sich gramps-connect-desktop mit Gramps Desktop? <a id="how-does-gramps-connect-desktop-compare-to-gramps-desktop"></a>

Näher dran, als „serverbasierte Bereitstellung“ oben vermuten lässt —
beide sind Einzelbenutzer-, rein lokale Apps, gebaut auf derselben
zugrunde liegenden Gramps-Datenbank. Heute ist Desktop bei der
Funktionalität weit voraus: Jahrzehnte an nativen Werkzeugen, Gramplets
und Berichten, die die REST-Schicht von `gramps-web-api` (noch) nicht
abdeckt, das ist also kein direkter Ersatz. Aber eine schnellere,
browserbasierte Oberfläche über denselben Daten ist ein echter Kandidat,
um Desktop für die tägliche Nutzung irgendwann Konkurrenz zu machen.

## Werden meine Daten oder irgendetwas, das ich in gramps-connect-desktop mache, irgendwohin gesendet? <a id="will-my-data-or-anything-i-do-in-gramps-connect-desktop-get-sent-anywhere"></a>

Nein. Standardmäßig lauscht es nur auf `127.0.0.1`, Telemetrie ist deaktiviert, und
alles, was es speichert, liegt in `~/.gramps-connect-desktop` auf dem
eigenen Rechner. Die eine Opt-in-Ausnahme ist ausgehende E-Mail
(Passwort zurücksetzen usw.) — siehe
[Installation#configuration](Installing.de#configuration) — die aus ist,
sofern sie nicht bewusst eingerichtet wird.

## Kann ich meinen echten Familienstammbaum in gramps-connect-desktop importieren? <a id="can-i-import-my-real-family-tree-into-gramps-connect-desktop"></a>

Wenn er in Gramps 6.0 vorliegt, müssen Sie ihn nicht importieren: Gramps
Connect Desktop kann die eigenen Dateien des Stammbaums direkt verwenden,
sodass Gramps und Gramps Connect ihn sich teilen. Siehe
[Einen Stammbaum aus Gramps Desktop verwenden](Installing.de#using-a-family-tree-from-desktop-gramps).

Andernfalls nimmt Stammbäume → Importieren … eine Gramps-XML-Datei
(`.gramps`) oder GEDCOM-Datei (`.ged`), genau wie die echte
Bereitstellung. Der Vorschauschritt listet auf, was die Datei enthält,
und zeigt — falls der Importer mit etwas davon Probleme hatte (meist
GEDCOM-Zeilen, die er nicht versteht) — diesen Bericht an, mit den
betroffenen Zeilennummern der Datei und einer Kopieren-Schaltfläche,
bevor man sich auf den Import festlegt. Meldet auch der eigentliche
Import Probleme, zeigt der Dialog sie an, bevor neu geladen wird, statt
sofort neu zu laden. (Der Bericht braucht einen gramps-web-api-Server ab
v3.23.0; ältere Server lassen ihn einfach weg.) Auf einem Server mit
Aufgabenwarteschlange schließt Gramps Web API ab 3.24 den Import ab, bevor
es den Suchindex aktualisiert; nach dem Neuladen weist daher ein Hinweis
darauf hin, dass der Index noch aktualisiert wird — die Suche findet die
neuen Datensätze womöglich erst, wenn er meldet, dass er fertig ist. Pro
Stammbaum kann immer nur ein Import, eine Wiederherstellung oder eine
Prüfung und Reparatur gleichzeitig laufen: Wer einen weiteren startet,
während einer läuft, erfährt, was bereits läuft und wer es gestartet hat,
und kann es erneut versuchen, sobald es fertig ist. Nur nicht als einzige
Kopie behandeln — trotzdem ein Backup aufbewahren, wie man es bei jedem
Werkzeug tun sollte, das noch aktiv weiterentwickelt wird.

## Löscht ein Upgrade von gramps-connect-desktop meine Daten? <a id="does-upgrading-gramps-connect-desktop-wipe-my-data"></a>

Nein — `~/.gramps-connect-desktop` ist getrennt von der App-Binärdatei,
eine neuere Version zu installieren verwendet also weiter, was bereits
da ist. Diesen Ordner selbst löschen, für einen wirklich sauberen Neustart.

## Was sollte ich bei gramps-connect-desktop sichern? <a id="what-should-i-back-up-with-gramps-connect-desktop"></a>

Zwei Dinge, ähnlich wie Nutzer von Gramps Desktop ihre Datenbank plus
`custom_filters.xml` und `.ini`-Dateien sichern:

1. **Den Ordner `~/.gramps-connect-desktop`**, kopiert, während die App
   geschlossen ist. Er enthält Ihre Stammbäume, Medien, Benutzerkonten und
   die eigenen Einstellungen jedes Stammbaums (Datums- und Ortsformate,
   Zitiervorlagen). Ihre gespeicherten Filter und eigenen Regeln werden
   bei den Medien abgelegt, sind also auch darin.
2. **Ihre Einstellungen**, über Einstellungen → Allgemein →
   **Einstellungen herunterladen**. Farbschema, Sprache, Spaltenlayouts,
   Fensterpositionen, Suchseiten und Ähnliches speichert Ihr Browser, und
   der gehört unter Linux nicht zu diesem Ordner, sodass die Kopie des
   Ordners allein sie verpassen kann. **Einstellungen laden…** an
   derselben Stelle stellt sie wieder her.

Unabhängig davon erstellt **Stammbäume → Sicherung erstellen…** eine
`.gramps`-Datei des Stammbaums für **Aus Sicherung wiederherstellen** oder
Gramps Desktop. Siehe [Sicherungen](Administration-and-Settings.de#backups)
dafür, was jede davon abdeckt.

## Kann gramps-web (das andere Gramps-Web-Frontend) gegen dasselbe Backend laufen? <a id="can-gramps-web-the-other-gramps-web-frontend-run-against-the-same-backend"></a>

Ja, für die Server-Bereitstellung. Das Backend in
[Bereitstellung](Deploying.de) ist eine schlichte, unveränderte
`gramps-web-api`-Instanz, `gramps-project/gramps-web` kann also
ebenfalls darauf zeigen — dieselben Daten, dieselben Stammbäume/
Benutzer, nur eine andere Oberfläche auf einem anderen Port. Siehe
[Bereitstellung#running-gramps-web-alongside-gramps-connect](Deploying.de#running-gramps-web-alongside-gramps-connect)
dafür, wie man das einrichtet.

## Welche genealogischen Dateiformate unterstützt Gramps Connect? <a id="what-genealogy-file-formats-does-gramps-connect-support"></a>

Gramps XML (`.gramps`) und GEDCOM (`.ged`) — dieselben Formate, die
Gramps Desktop und gramps-web verwenden, ein Stammbaum kann also frei
zwischen allen dreien wechseln.

## Kann ich Gramps Connect in mehr als einem Browser-Tab gleichzeitig geöffnet haben? <a id="can-i-have-gramps-connect-open-in-more-than-one-browser-tab-at-once"></a>

Ja — jeder Tab ist ein unabhängiger Client desselben
`gramps-web-api`-Backends (siehe [Architektur](Architecture.de)); Tabs
sprechen nie miteinander und speichern die Stammbaumdaten auch nicht
selbst. An unterschiedlichen Personen, Orten oder Ereignissen in
unterschiedlichen Tabs zu arbeiten, ist völlig sicher und verursacht
vernachlässigbare Last — die einzige Hintergrundaktivität jedes Tabs
ist die kleine Abfrage der Live-Synchronisierung alle paar Sekunden
(siehe [Architektur#live-sync](Architecture.de#live-sync)).

Zwei Dinge machen das wirklich sicher, nicht nur „meistens in Ordnung“:

- **Speicherung ist so abgegrenzt, dass Tabs sich nicht in die Quere
  kommen können.** Der Login lebt in tab-eigenem `sessionStorage`,
  jeder Tab startet also seine eigene Sitzung (siehe
  [Unter der Haube](Under-the-Hood.de#browser-storage-sessionstorage-vs-localstorage)).
  Das Einzige, was Tabs sich *teilen*, sind kleine
  `localStorage`-Oberflächen-Einstellungen (Spaltenbreiten, zuletzt
  aufgeklappter Stammbaum-Knoten, …) — nie genealogische Daten.
- **Das eine echte Risiko — denselben Datensatz in zwei Tabs zu
  bearbeiten — wird abgefangen, bevor es Schaden anrichten kann.** Eine
  Person/ein Ereignis/ein Ort/usw. zu speichern ist ein Schreibvorgang
  des ganzen Objekts; bevor er hinausgeht, ruft die App diesen
  Datensatz erneut ab und vergleicht ihn mit dem Stand beim Öffnen zum
  Bearbeiten (`saveAll()` in `app/src/store/draftStack.ts`). Hat er
  sich in der Zwischenzeit anderswo geändert — ein anderer Tab, oder
  eine andere Person auf einem geteilten Server —, wird das Speichern
  mit einem Fehler blockiert, der zum erneuten Öffnen auffordert, statt
  stillschweigend zu überschreiben, wer zuerst gespeichert hat.

## Ist die SQLite-Datenbank der Desktop-Version sicher aus mehreren Tabs nutzbar? <a id="is-the-desktop-builds-sqlite-database-safe-to-use-from-multiple-tabs"></a>

Ja. Auch wenn gramps-connect-desktop den Stammbaum in einer einzigen
SQLite-Datei speichert, spricht jeder Browser-Tab mit ein und derselben
lokalen Kopie von `gramps-web-api`, und dieser Server ist bewusst so
konfiguriert, dass er jeweils nur eine Anfrage gleichzeitig bearbeitet
(`threaded=False` in `standalone/launcher.py`), statt mehrere auf
einmal. Das ist kein zufälliger Flaschenhals — er ist da, weil Gramps'
SQLite-Backend die Datenbank dauerhaft sperren kann, wenn zwei
Anfragen gleichzeitig `close()` treffen (live bestätigt: ein echter
Import von ~10.000 Objekten, direkt gefolgt von einem Neuladen der
Seite, reproduzierte es, und der Stammbaum erholte sich nie, ohne den
Prozess zu beenden). Jede Anfrage durch einen einzigen Thread zu
serialisieren, umgeht dieses Wettrennen vollständig, die Datei wird
also nie von zwei Anfragen gleichzeitig angefasst, egal wie viele Tabs
offen sind.

## Wo stelle ich Fragen oder melde ein Problem? <a id="where-do-i-ask-questions-or-report-a-problem"></a>

Diskussionen finden im
[Gramps-Discourse-Forum](https://gramps.discourse.group/c/gramps-connect/35) statt; Issues
und Pull Requests gegen das
[gramps-connect-Repository](https://github.com/dsblank/gramps-connect)
sind willkommen. Siehe [Entwicklung](Development.de#contributing).
