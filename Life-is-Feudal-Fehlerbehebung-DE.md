
# Life is Feudal: Your Own – Fehlerbehebung

Diese Anleitung hilft bei häufigen Problemen mit dem **Life is Feudal: Your Own Dedicated Server**, der über CubeCoders AMP und das AMPTemplate von Fabius-Haselnuss verwaltet wird.

[← Zur deutschen Dokumentation](Deutsch)

---

## 1. Server startet nicht

Wenn der Dedicated Server nicht startet oder sich unmittelbar nach dem Start wieder beendet, überprüfe zunächst:

1. Wurde die Installation über AMP vollständig abgeschlossen?
2. Sind die benötigten Serverdateien vorhanden?
3. Läuft der MariaDB-Datenbankserver?
4. Sind die Datenbankzugangsdaten korrekt?
5. Ist die Serverkonfiguration vollständig?
6. Werden die benötigten Ports bereits von anderen Anwendungen verwendet?

Öffne anschließend die Konsole beziehungsweise die Protokolle der Serverinstanz in AMP.

Achte besonders auf Fehlermeldungen zu:

- Fehlenden Dateien
- Datenbankverbindungen
- Ungültigen Konfigurationswerten
- Bereits belegten Netzwerkports
- Fehlenden Zugriffsberechtigungen

**Hinweis:** Die genaue Fehlermeldung ist häufig entscheidend, um die Ursache einzugrenzen.

---

## 2. SteamCMD-Installation schlägt fehl

Das Template verwendet SteamCMD zur Installation der Dedicated-Server-Dateien.

**Steam-App-ID:** `320850`

SteamCMD wird von AMP bereitgestellt und verwaltet. Eine separate Installation ist nicht erforderlich.

### Mögliche Ursachen

- Die Steam-Server sind vorübergehend nicht erreichbar.
- Die Netzwerkverbindung wurde unterbrochen.
- Auf dem Datenträger ist nicht genügend Speicherplatz vorhanden.
- AMP besitzt keine ausreichenden Schreibberechtigungen.
- Die Installation wurde vorzeitig abgebrochen.

### Lösung

1. Öffne die betroffene Serverinstanz in AMP.
2. Prüfe das Installationsprotokoll.
3. Kontrolliere die Netzwerkverbindung.
4. Stelle ausreichend freien Speicherplatz sicher.
5. Starte die Installation beziehungsweise Aktualisierung erneut.

Falls Dateien beschädigt oder unvollständig sind, kann eine erneute Überprüfung der Serverdateien über AMP helfen.

**Wichtig:** Lösche nicht vorschnell die gesamte Serverinstanz. Sichere vorhandene Konfigurationsdateien und Spielstände, bevor du eine Neuinstallation durchführst.

---

## 3. Verbindung zur Datenbank fehlgeschlagen

Life is Feudal: Your Own benötigt einen erreichbaren MariaDB-Datenbankserver.

Für unsere Installation wird **MariaDB 10.2.44** verwendet.

### Prüfen, ob MariaDB läuft

Kontrolliere auf dem Datenbankserver, ob der MariaDB-Dienst gestartet ist.

Unter Windows kannst du dazu die Diensteverwaltung öffnen:

    services.msc

Suche nach dem entsprechenden MariaDB-Dienst.

### Datenbankverbindung kontrollieren

Prüfe in AMP folgende Einstellungen:

| Einstellung | Beispiel |
|---|---|
| Datenbankserver | `127.0.0.1:3306` |
| Datenbankbenutzer | `lif_user` |
| Datenbankpasswort | Dein Datenbankpasswort |

**Wichtig:** `127.0.0.1` bezeichnet immer den lokalen Rechner. Wenn MariaDB auf einem anderen Server läuft, muss dessen IP-Adresse oder Hostname eingetragen werden.

Die Daten werden vom Template in folgende Datei übertragen:

`config_local.cs`

Beispiel:

    $cm_config::DB::Connect::server = "127.0.0.1:3306";
    $cm_config::DB::Connect::user = "lif_user";
    $cm_config::DB::Connect::password = "DEIN_PASSWORT";

Überprüfe, ob die dort gespeicherten Werte mit den Einstellungen in AMP übereinstimmen.

---

## 4. Fehler: Access denied for user

Wenn MariaDB eine Meldung wie diese ausgibt:

    Access denied for user 'lif_user'@'...'

wird die Anmeldung von MariaDB abgelehnt.

### Mögliche Ursachen

- Falscher Benutzername
- Falsches Passwort
- Der Benutzer darf sich nicht von der verwendeten IP-Adresse anmelden.
- Fehlende Berechtigungen auf der Datenbank

### Berechtigungen überprüfen

Melde dich als Datenbankadministrator an.

Prüfe die vorhandenen Benutzer:

    SELECT User, Host FROM mysql.user;

Prüfe anschließend die Berechtigungen des entsprechenden Benutzers, beispielsweise:

    SHOW GRANTS FOR 'lif_user'@'127.0.0.1';

Der Host muss dabei mit dem tatsächlich angelegten MariaDB-Benutzer übereinstimmen.

Falls der Benutzer noch keine Berechtigungen auf `lif_1` besitzt, können diese durch einen Administrator vergeben werden:

    GRANT ALL PRIVILEGES ON `lif_1`.*
    TO 'lif_user'@'127.0.0.1';

    FLUSH PRIVILEGES;

**Hinweis:** Bei einer externen Datenbank muss anstelle von `127.0.0.1` die beim Benutzer hinterlegte Quell-IP verwendet werden.

---

## 5. Fehler: Unknown database

Erscheint eine Fehlermeldung wie:

    Unknown database 'lif_1'

existiert die angeforderte Datenbank möglicherweise nicht.

### Datenbank überprüfen

Verbinde dich mit MariaDB und führe aus:

    SHOW DATABASES;

Prüfe, ob `lif_1` vorhanden ist.

Falls die Datenbank fehlt, kann sie angelegt werden:

    CREATE DATABASE `lif_1`;

Anschließend muss die benötigte Datenbankstruktur importiert werden.

Weitere Informationen:

[→ Datenbank einrichten](Life-is-Feudal-Datenbank-DE)

---

## 6. Datenbanktabellen fehlen

Wenn die Datenbank existiert, aber benötigte Tabellen fehlen, wurde die Datenbankstruktur möglicherweise nicht vollständig importiert.

### Tabellen überprüfen

    USE `lif_1`;

    SHOW TABLES;

Wenn keine oder nicht alle benötigten Tabellen vorhanden sind, kontrolliere den SQL-Import.

Für die Initialisierung verwenden wir die SQL-Datei:

`sql/new.sql`

### SQL-Datei importieren

Wenn die Datei noch nicht importiert wurde:

    mariadb -u root -p lif_1 < sql/new.sql

Alternativ, falls der Datenbankclient `mysql` heißt:

    mysql -u root -p lif_1 < sql/new.sql

**Achtung:** Importiere die Initialisierungsdatei nicht unüberlegt erneut in eine bereits genutzte Datenbank. Sichere zuerst die vorhandenen Daten, da ein erneuter Import zu Konflikten oder Datenverlust führen kann.

---

## 7. MariaDB auf einem anderen Server

Wenn MariaDB und der Gameserver auf unterschiedlichen Rechnern laufen, muss eine Netzwerkverbindung zwischen beiden Systemen möglich sein.

### Verbindung überprüfen

Führe auf dem Windows-Gameserver in PowerShell folgenden Befehl aus:

    Test-NetConnection DATENBANK_IP -Port 3306

Ersetze `DATENBANK_IP` durch die tatsächliche Adresse deines MariaDB-Servers.

Achte auf die Ausgabe:

    TcpTestSucceeded : True

Wenn `False` angezeigt wird, ist der Datenbankport nicht erreichbar.

### Mögliche Ursachen

- MariaDB lauscht nur auf `127.0.0.1`.
- Die Firewall blockiert Port `3306`.
- Eine Netzwerkregel verhindert die Verbindung.
- Die falsche Datenbankadresse wurde eingetragen.
- Der MariaDB-Dienst läuft nicht.

Prüfe gegebenenfalls die Einstellung:

    bind-address

in der MariaDB-Konfiguration.

**Sicherheit:** MariaDB 10.2.44 ist veraltet. Erlaube Verbindungen möglichst nur über ein privates Netzwerk und beschränke den Zugriff auf die benötigten Systeme.

---

## 8. Server ist nicht erreichbar

Wenn der Dedicated Server läuft, Spieler aber keine Verbindung herstellen können, überprüfe die Netzwerkeinstellungen.

### Standardports des Templates

| Port | Protokoll |
|---|---|
| 28000 | TCP und UDP |
| 28001 | TCP und UDP |
| 28002 | TCP und UDP |

### Überprüfen

1. Läuft der Dedicated Server tatsächlich?
2. Verwendet der Server die konfigurierten Ports?
3. Sind die benötigten Ports in der Windows-Firewall freigegeben?
4. Sind gegebenenfalls zusätzliche Firewall-Regeln beim Hosting-Anbieter erforderlich?
5. Wird die korrekte öffentliche IP-Adresse verwendet?

Wenn der Gameserver hinter einem Router betrieben wird, können zusätzlich Portweiterleitungen erforderlich sein.

**Hinweis:** Ein erfolgreicher TCP-Porttest beweist nicht, dass auch die UDP-Kommunikation funktioniert.

---

## 9. Fehler durch belegte Ports

Wenn ein benötigter Port bereits von einer anderen Anwendung verwendet wird, kann der Gameserver möglicherweise nicht korrekt starten.

### Portbelegung unter Windows prüfen

Öffne eine Eingabeaufforderung oder PowerShell.

Beispiel für Port `28000`:

    netstat -ano | findstr :28000

Wenn eine Verbindung oder ein lauschender Prozess angezeigt wird, kannst du die zugehörige Prozess-ID (PID) überprüfen.

Beispiel:

    tasklist /FI "PID eq 1234"

Ersetze `1234` durch die angezeigte PID.

**Wichtig:** Beende keine Prozesse, bevor du festgestellt hast, zu welcher Anwendung sie gehören.

---

## 10. Änderungen in AMP werden nicht übernommen

Wenn geänderte Einstellungen nicht im Dedicated Server ankommen, überprüfe zunächst, ob die Werte korrekt gespeichert wurden.

### Datenbankeinstellungen

Die Datenbankverbindung wird in folgender Datei gespeichert:

`config_local.cs`

Relevante Einträge:

    $cm_config::DB::Connect::server
    $cm_config::DB::Connect::user
    $cm_config::DB::Connect::password

### Spielwelteinstellungen

Die Konfiguration der Spielwelt befindet sich in:

`config/world_1.xml`

### Vorgehensweise

1. Stoppe den Dedicated Server.
2. Speichere die gewünschten Einstellungen in AMP.
3. Überprüfe die entsprechende Konfigurationsdatei.
4. Starte den Dedicated Server erneut.
5. Kontrolliere, ob die Änderungen übernommen wurden.

Falls AMP die Werte nicht korrekt schreibt, überprüfe die Konfigurationszuordnung des Templates und die Schreibberechtigungen der Dateien.

**Hinweis:** Manuelle Dateiänderungen können bei späteren Konfigurationsänderungen über AMP überschrieben werden.

---

## 11. config_local.cs fehlt

Das Template enthält einen Installationsschritt, der die Datei `config_local.cs` aus dem GitHub-Repository bereitstellt.

Die Datei wird im Hauptverzeichnis der Serverinstallation benötigt.

### Prüfen

1. Öffne das Installationsverzeichnis des Dedicated Servers.
2. Suche nach `config_local.cs`.
3. Überprüfe, ob die Datei die Datenbankeinstellungen enthält.
4. Kontrolliere bei fehlender Datei das Installationsprotokoll in AMP.

Die Vorlagendatei befindet sich im Repository:

https://github.com/Fabius-Haselnuss/AMPTemplate/blob/main/life-is-feudal-your-ownconfig_local.cs

**Wichtig:** Die Datei enthält nach der Konfiguration möglicherweise ein Datenbankpasswort. Veröffentliche keine vollständigen Konfigurationsdateien mit echten Zugangsdaten.

---

## 12. Server startet nach einem Update nicht mehr

Falls der Dedicated Server nach einem Update nicht mehr startet:

1. Überprüfe das AMP-Installations- und Updateprotokoll.
2. Kontrolliere, ob alle Serverdateien vorhanden sind.
3. Prüfe, ob Konfigurationsdateien verändert wurden.
4. Überprüfe die Datenbankverbindung.
5. Kontrolliere die Konsolenausgabe auf neue Fehlermeldungen.

Vor größeren Updates empfiehlt es sich, Sicherungen anzulegen.

### Wichtige Sicherungen

- MariaDB-Datenbank `lif_1`
- `config_local.cs`
- `config/world_1.xml`
- Weitere individuell angepasste Serverdateien und Spielstände

**Achtung:** Ein Backup sollte vor einer Wiederherstellung auf Vollständigkeit und Verwendbarkeit geprüft werden.

---

## 13. Wo finde ich Hilfe?

Wenn sich ein Problem mit dieser Anleitung nicht lösen lässt, kannst du im GitHub-Repository ein Issue erstellen:

[→ GitHub Issues](https://github.com/Fabius-Haselnuss/AMPTemplate/issues)

### Bitte gib folgende Informationen an:

- Verwendete AMP-Version
- Windows-Version des Gameservers
- Beschreibung des Problems
- Zeitpunkt des Fehlers (Installation, Start, Update oder Betrieb)
- Relevante Fehlermeldungen aus der AMP-Konsole
- Bereits durchgeführte Lösungsschritte

**Wichtig:** Entferne vor dem Veröffentlichen von Protokollen oder Konfigurationsdateien alle Passwörter, Zugangsdaten und sonstigen vertraulichen Informationen.

---

## Weitere Dokumentation

- [Installation und Einrichtung](Life-is-Feudal-Your-Own-DE)
- [Datenbank einrichten](Life-is-Feudal-Datenbank-DE)

[← Zur deutschen Dokumentation](Deutsch)
