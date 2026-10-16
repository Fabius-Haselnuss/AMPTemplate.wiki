
# Life is Feudal: Your Own – Installation und Einrichtung

Diese Anleitung beschreibt die Installation und Einrichtung eines **Life is Feudal: Your Own Dedicated Servers** mit CubeCoders AMP und dem AMPTemplate von Fabius-Haselnuss.

[← Zur deutschen Dokumentation](Deutsch)

---

## 1. Voraussetzungen

Für die Einrichtung benötigst du:

- Eine funktionierende CubeCoders-AMP-Installation
- Einen Windows-Server für den Dedicated Server
- Einen erreichbaren MariaDB-Datenbankserver in Version **10.2.44**
- Ausreichende Berechtigungen für die Installation und Konfiguration

**Hinweise:**
- Das Template ist für den Windows-Dedicated-Server ausgelegt.
- SteamCMD wird von AMP bereitgestellt und verwaltet. Eine separate Installation ist nicht erforderlich.
- Für die Datenbank wird MariaDB 10.2.44 vorausgesetzt.

## 2. AMP-Template hinzufügen

Das Template wird über folgendes GitHub-Repository bereitgestellt:

https://github.com/Fabius-Haselnuss/AMPTemplate

Die Template-Dateien befinden sich direkt im Hauptverzeichnis des Repositorys.

1. Öffne die Template-Verwaltung deiner AMP-Installation.
2. Füge das Repository als benutzerdefinierte Template-Quelle hinzu.
3. Aktualisiere die verfügbaren Templates.
4. Wähle **Life is Feudal: Your Own** aus.
5. Erstelle eine neue Serverinstanz auf deinem Windows-ADS-Server.

Die genaue Bezeichnung der Menüpunkte kann je nach AMP-Version abweichen.

## 3. Serverdateien installieren

Das Template verwendet das von AMP bereitgestellte SteamCMD zur Installation des Dedicated Servers.

**Steam-App-ID:** `320850`

Eine manuelle Installation von SteamCMD ist nicht erforderlich.

1. Öffne die neu erstellte Serverinstanz in AMP.
2. Starte die Installation der Serverdateien.
3. Warte, bis AMP die Installation abgeschlossen hat.
4. Prüfe gegebenenfalls das Installationsprotokoll auf Fehler.

AMP lädt die benötigten Spieldateien herunter und führt die im Template definierten Installationsschritte aus.

## 4. Datenbank vorbereiten

Life is Feudal: Your Own benötigt einen MariaDB-Datenbankserver in Version **10.2.44**.

Die Datenbank muss vor dem ersten Serverstart eingerichtet und vom Gameserver aus erreichbar sein.

Die ausführliche Anleitung findest du hier:

[→ Datenbank einrichten](Life-is-Feudal-Datenbank-DE)

**Sicherheitshinweis:** MariaDB 10.2.44 ist veraltet und erhält keine regulären Sicherheitsupdates mehr. Der Datenbankserver sollte deshalb nicht öffentlich erreichbar sein. Beschränke den Zugriff möglichst auf den Gameserver.

## 5. Datenbankverbindung konfigurieren

Die Datenbankverbindung wird über die entsprechenden Einstellungsfelder in AMP konfiguriert.

Folgende Angaben werden benötigt:

| Einstellung | Beschreibung | Beispiel |
|---|---|---|
| Datenbankserver | Hostname oder IP-Adresse mit Port | `127.0.0.1:3306` |
| Datenbankbenutzer | Benutzername für die Datenbankverbindung | `lif_user` |
| Datenbankpasswort | Passwort des Datenbankbenutzers | Dein Datenbankpasswort |

**Wichtig:** Die Adresse `127.0.0.1` funktioniert nur, wenn MariaDB auf demselben Server wie der Gameserver läuft. Bei einer externen Datenbank muss die entsprechende IP-Adresse oder der Hostname eingetragen werden.

Das Template überträgt die Angaben automatisch in die Datei `config_local.cs`.

Beispiel:

    $cm_config::DB::Connect::server = "127.0.0.1:3306";
    $cm_config::DB::Connect::user = "lif_user";
    $cm_config::DB::Connect::password = "DEIN_PASSWORT";

Verwende nach Möglichkeit einen eigenen Datenbankbenutzer mit den erforderlichen Berechtigungen anstelle des MariaDB-Root-Benutzers.

## 6. Spielwelt konfigurieren

Die Einstellungen der Spielwelt werden über folgende Datei verwaltet:

`config/world_1.xml`

Das Template stellt die unterstützten Einstellungen über die AMP-Oberfläche bereit.

Prüfe vor dem ersten Serverstart die gewünschten Einstellungen deiner Spielwelt.

## 7. Netzwerk und Ports

Das Template definiert standardmäßig folgende Ports:

| Port | Protokoll |
|---|---|
| 28000 | TCP und UDP |
| 28001 | TCP und UDP |
| 28002 | TCP und UDP |

Stelle sicher, dass die benötigten Ports in der Windows-Firewall und gegebenenfalls in deiner Netzwerk-Firewall freigegeben sind.

Falls du andere Ports konfigurierst, müssen die Firewall-Regeln entsprechend angepasst werden.

**Hinweis:** Der MariaDB-Port `3306` ist kein öffentlicher Spielserver-Port und sollte nicht für das gesamte Internet freigegeben werden.

## 8. Server starten

Nachdem die Installation und Konfiguration abgeschlossen sind:

1. Prüfe, ob der MariaDB-Datenbankserver erreichbar ist.
2. Kontrolliere die Datenbankverbindung in AMP.
3. Überprüfe die Server- und Welteinstellungen.
4. Starte den Dedicated Server über AMP.
5. Kontrolliere die Konsolenausgabe auf Fehlermeldungen.
6. Teste die Verbindung zum Spielserver.

Beim ersten Start kann die Initialisierung zusätzliche Zeit benötigen.

## 9. Fehlerbehebung

Falls der Server nicht startet oder Verbindungsprobleme auftreten, überprüfe zunächst:

- Ob MariaDB 10.2.44 läuft und erreichbar ist
- Ob Datenbankbenutzer und Passwort korrekt eingetragen sind
- Ob die Datenbank ordnungsgemäß eingerichtet wurde
- Ob die Installation der Serverdateien erfolgreich abgeschlossen wurde
- Ob die benötigten Netzwerkports freigegeben sind
- Ob die Serverkonfiguration gültige Werte enthält

Weitere Informationen findest du in der separaten Anleitung:

[→ Fehlerbehebung](Life-is-Feudal-Fehlerbehebung-DE)

---

[← Zur deutschen Dokumentation](Deutsch)
