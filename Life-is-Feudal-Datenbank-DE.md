
# Life is Feudal: Your Own – Datenbank einrichten

Diese Anleitung beschreibt die Einrichtung einer MariaDB-Datenbank für einen **Life is Feudal: Your Own Dedicated Server**, der über CubeCoders AMP verwaltet wird.

[← Zur deutschen Dokumentation](Deutsch)

---

## 1. Voraussetzungen

Für die Einrichtung benötigst du:

- Einen MariaDB-Datenbankserver in Version **10.2.44**
- Administratorzugriff auf MariaDB
- Einen Windows-Gameserver mit CubeCoders AMP
- Die Datenbankdateien des Dedicated Servers

**Wichtig:** Für dieses Template wird MariaDB 10.2.44 verwendet. Andere MariaDB-Versionen sind nicht Bestandteil dieser Anleitung.

MariaDB 10.2.44 ist veraltet und erhält keine regulären Sicherheitsupdates mehr. Betreibe den Datenbankserver deshalb möglichst in einem abgeschotteten Netzwerk.

## 2. MariaDB installieren

Installiere MariaDB 10.2.44 auf einem geeigneten Server.

Die benötigte Version findest du im offiziellen MariaDB-Archiv:

https://archive.mariadb.org/mariadb-10.2.44/

Wähle das Installationspaket passend zu deinem Betriebssystem.

Während der Installation:

1. Richte ein sicheres Administratorpasswort ein.
2. Stelle sicher, dass der MariaDB-Dienst installiert wird.
3. Verwende den Standardport `3306`, sofern kein anderer Port benötigt wird.
4. Starte den MariaDB-Dienst.

**Hinweis:** MariaDB kann auf demselben Windows-Server wie der Gameserver oder auf einem separaten Datenbankserver betrieben werden.

## 3. Datenbank erstellen

Verbinde dich mit MariaDB über einen SQL-Client oder die Kommandozeile.

Erstelle anschließend die Datenbank:

    CREATE DATABASE `lif_1`;

Prüfe, ob die Datenbank angelegt wurde:

    SHOW DATABASES;

In der Ausgabe sollte `lif_1` erscheinen.

## 4. Datenbankbenutzer erstellen

Es wird empfohlen, einen eigenen Datenbankbenutzer für den Gameserver anzulegen.

### Datenbank auf demselben Server

Wenn MariaDB und der Gameserver auf demselben System laufen:

    CREATE USER 'lif_user'@'127.0.0.1'
    IDENTIFIED BY 'DEIN_SICHERES_PASSWORT';

    GRANT ALL PRIVILEGES ON `lif_1`.*
    TO 'lif_user'@'127.0.0.1';

    FLUSH PRIVILEGES;

### Datenbank auf einem separaten Server

Wenn MariaDB auf einem anderen Server läuft, ersetze `GAMESERVER_IP` durch die IP-Adresse des Gameservers, von der aus die Datenbankverbindung tatsächlich aufgebaut wird.

    CREATE USER 'lif_user'@'GAMESERVER_IP'
    IDENTIFIED BY 'DEIN_SICHERES_PASSWORT';

    GRANT ALL PRIVILEGES ON `lif_1`.*
    TO 'lif_user'@'GAMESERVER_IP';

    FLUSH PRIVILEGES;

**Wichtig:**
- Ersetze `DEIN_SICHERES_PASSWORT` durch ein sicheres Passwort.
- Verwende bei einer externen Datenbank die tatsächliche Quell-IP des Gameservers.
- Vermeide nach Möglichkeit einen Benutzer mit Zugriff von allen IP-Adressen (`%`).

## 5. Datenbankstruktur importieren

Der Dedicated Server benötigt die zugehörige Datenbankstruktur.

Je nach vorhandenen Serverdateien befindet sich diese beispielsweise in:

`sql/new.sql`

Prüfe zunächst, welche SQL-Dateien mit deiner Serverinstallation geliefert wurden und welche für die Initialisierung vorgesehen sind.

Wenn `sql/new.sql` die passende Initialisierungsdatei ist, kannst du sie in die Datenbank `lif_1` importieren.

### Import über die Kommandozeile

Öffne eine Eingabeaufforderung im Verzeichnis mit der SQL-Datei und führe aus:

    mariadb -u root -p lif_1 < sql/new.sql

Falls dein MariaDB-Paket statt `mariadb` den Client `mysql` bereitstellt:

    mysql -u root -p lif_1 < sql/new.sql

Gib anschließend das Administratorpasswort ein.

**Hinweis:** Die genannten Befehle sind Beispiele. Der genaue Speicherort und die erforderlichen SQL-Dateien hängen von den installierten Gameserver-Dateien ab.

## 6. Datenbankstruktur überprüfen

Verbinde dich erneut mit MariaDB.

Wähle die Datenbank aus:

    USE `lif_1`;

Lass dir die vorhandenen Tabellen anzeigen:

    SHOW TABLES;

Wenn der Import erfolgreich war, sollten die Tabellen der Spielserver-Datenbank angezeigt werden.

Falls keine Tabellen vorhanden sind, überprüfe den SQL-Import und die verwendete Datei.

## 7. Externe Datenbankverbindungen

Dieser Abschnitt ist nur erforderlich, wenn MariaDB auf einem anderen Server als der Gameserver läuft.

Prüfe in der MariaDB-Konfiguration, ob der Datenbankserver Verbindungen über die gewünschte Netzwerkschnittstelle akzeptiert.

Die relevante Einstellung lautet:

    bind-address

Konfiguriere hier nach Möglichkeit die private IP-Adresse des Datenbankservers.

Stelle außerdem sicher, dass:

- MariaDB auf Port `3306` erreichbar ist.
- Die Firewall Verbindungen vom Gameserver zulässt.
- Der angelegte Datenbankbenutzer Verbindungen von der Gameserver-IP erlaubt.
- Die Datenbank nicht unnötig über das öffentliche Internet erreichbar ist.

**Sicherheitshinweis:** Öffne Port `3306` ausschließlich für die benötigten Systeme.

## 8. Datenbankverbindung in AMP einrichten

Öffne die Life-is-Feudal-Serverinstanz in AMP.

Trage in den Datenbankeinstellungen die Verbindungsdaten ein.

| Einstellung | Beispiel |
|---|---|
| Datenbankserver | `127.0.0.1:3306` |
| Datenbankbenutzer | `lif_user` |
| Datenbankpasswort | `DEIN_SICHERES_PASSWORT` |

Bei einer externen Datenbank ersetzt du `127.0.0.1` durch die IP-Adresse oder den Hostnamen des Datenbankservers.

Das Template schreibt die Verbindungsdaten in die Datei `config_local.cs`.

Beispiel:

    $cm_config::DB::Connect::server = "127.0.0.1:3306";
    $cm_config::DB::Connect::user = "lif_user";
    $cm_config::DB::Connect::password = "DEIN_SICHERES_PASSWORT";

Die Datei wird vom Dedicated Server für die Datenbankverbindung verwendet.

## 9. Verbindung testen

Nachdem die Datenbank eingerichtet wurde:

1. Stelle sicher, dass MariaDB läuft.
2. Prüfe, ob die Datenbank `lif_1` vorhanden ist.
3. Kontrolliere, ob die benötigten Tabellen importiert wurden.
4. Überprüfe die Datenbankeinstellungen in AMP.
5. Starte den Dedicated Server.
6. Kontrolliere die Serverkonsole auf Datenbankfehler.

Wenn die Verbindung erfolgreich hergestellt wird, kann der Gameserver auf seine Datenbank zugreifen.

## 10. Häufige Probleme

### Verbindung zur Datenbank fehlgeschlagen

Überprüfe:

- IP-Adresse und Port
- Datenbankbenutzer und Passwort
- Firewall-Einstellungen
- MariaDB-Dienststatus
- Zugriffsberechtigungen des Datenbankbenutzers

### Access denied for user

Diese Meldung deutet häufig auf falsche Zugangsdaten oder fehlende Berechtigungen hin.

Kontrolliere den Benutzernamen, das Passwort und die erlaubte Quell-IP.

### Tabellen fehlen

Überprüfe, ob die korrekten SQL-Dateien in `lif_1` importiert wurden.

### Datenbankserver nicht erreichbar

Prüfe bei externen Datenbankservern die Netzwerkkonfiguration, die Firewall und die MariaDB-Einstellung `bind-address`.

Weitere Hinweise findest du unter:

[→ Fehlerbehebung](Life-is-Feudal-Fehlerbehebung-DE)

---

[← Zur deutschen Dokumentation](Deutsch)
