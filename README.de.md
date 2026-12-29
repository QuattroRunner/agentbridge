# Agent Bridge

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [Français](README.fr.md) · [Русский](README.ru.md) · **Deutsch**

Nutze in Cursor oder ChatGPT (Codex) weiterhin das Cloud-Modell deiner Wahl und beziehe im selben Chat ein lokales Sprachmodell (LLM) in die Entwicklung ein. Agent Bridge verbindet beide Modelle über einen MCP-Dienst auf deinem Rechner. So kannst du mit beiden arbeiten, ohne das Modell zu wechseln oder ein zweites Chatfenster zu öffnen.

[Desktop-App und Scheduler v1.5.0 herunterladen](https://github.com/QuattroRunner/agentbridge/releases/tag/v1.5.0) · [SHA-256](SHA256SUMS) · [Lizenz](LICENSE) · [Problem melden](https://github.com/QuattroRunner/agentbridge/issues)

![Desktop-Übersicht mit Cursor und Codex, die über den lokalen MCP-Server mit dem Scheduler und Ollama verbunden sind](docs/images/overview-de.png)

*Die Screenshots zeigen Beispieldaten für Projekte, Geräte und Aufgaben.*

<details>
<summary>Agentenzugriff und Projektberechtigungen anzeigen</summary>

![Projekte für ChatGPT (Codex) freigeben und die MCP-Anleitung erstellen](docs/images/access-de.png)

</details>

## Das Cloud-Modell koordiniert, das lokale Modell entwickelt mit

Das Cloud-Modell analysiert die Anforderungen, teilt die Arbeit auf und legt die Abnahmekriterien fest. Es kann Teile des Entwurfs, Berechnungen oder Code-Reviews an das lokale Modell delegieren und parallel an anderen Aufgaben weiterarbeiten. Das lokale Modell erhält nur den Kontext, den es für seine Aufgabe braucht. Seine Schlussfolgerungen und Testnachweise kommen in den ursprünglichen Chat zurück. So vermeidest du wiederholte Eingaben und kannst Cloud-Tokens sparen. Das Cloud-Modell prüft die Ergebnisse anhand der ursprünglichen Projektziele, korrigiert Missverständnisse und führt die Beiträge zusammen.

![Architektur von Agent Bridge. Das Cloud-Modell in Cursor oder Codex verteilt Aufgaben über den lokalen MCP-Server. Die Desktop-App liest freigegebene Dateien und führt Tests aus. Der Scheduler stellt Anfragen mehrerer Projekte an das lokale Modell in eine Warteschlange und regelt den Suchzugriff. Berichte und Nachweise gelangen zur Prüfung zurück in den ursprünglichen Chat.](docs/images/architecture-de.png)

Angenommen, ein Download-Manager soll **unterbrochene Downloads fortsetzen** können.

1. **Parallel entwickeln.** Das Cloud-Modell legt die Schnittstelle fest und bindet die Fortschrittsanzeige ein. Anhand des ausgewählten Codes entwirft das lokale Modell die Logik für die Wiederaufnahme des Downloads und schlägt die wichtigsten Codeabschnitte und Testfälle vor.
2. **Unabhängig prüfen.** Das lokale Modell kann den Entwurf des Cloud-Modells mit einem Gegenbeispiel überprüfen. Ignoriert der Server den `Range`-Header und liefert die gesamte Datei, entstehen beim Anhängen an den bereits geladenen Teil doppelte Daten. Das lokale Modell kann vorschlagen, einen freigegebenen, vorkonfigurierten Test auszuführen. Die Desktop-App führt ihn auf deinem Rechner aus und übermittelt das Ergebnis.
3. **Ergebnisse im selben Chat prüfen.** Das lokale Modell übermittelt seine Vorschläge und Testnachweise über eine Schnittstelle mit reinem Lesezugriff. Das Cloud-Modell überprüft Dateigröße und Inhalt, entscheidet über Codeänderungen und weitere Tests und integriert die geprüften Änderungen ins Projekt.

**Mehrere Projekte können denselben Inferenzdienst nutzen.** Der Scheduler reiht lokale Inferenzanfragen aus unterschiedlichen Projekten und von verschiedenen Rechnern in eine Warteschlange ein und verarbeitet sie nacheinander. Während auf einem Mac lokale Tests laufen, kann das lokale Modell den Code eines anderen Projekts auf einem Windows-PC prüfen. Die beiden Cloud-Assistenten können in ihren jeweiligen Sitzungen weiterarbeiten.

## Scheduler v1.5.0

Um die GPU deines Rechners zu nutzen, starte den Scheduler direkt unter Windows oder macOS und verbinde ihn mit Ollama oder llama.cpp auf demselben Rechner. Die Inferenz-Engine lädt das Modell und steuert die GPU-Beschleunigung. Im Dashboard siehst du die verbundenen Geräte, die Zahl der wartenden Anfragen und die eingestellte Kontextlänge.

![Der Scheduler verarbeitet eine Anfrage mit Ollama. Zwei Geräte sind online, zwei weitere Anfragen warten](docs/images/scheduler-de.png)

<details>
<summary>Dienst und Websuche konfigurieren</summary>

Der native Scheduler lauscht standardmäßig auf `127.0.0.1:18420` und kann bei der Anmeldung starten. Starte ihn nach einer Änderung der Adresse oder des Ports neu und aktualisiere die URL in der Desktop-App. Bei Docker legst du Ports und Neustartverhalten in Compose fest.

![Einstellungen für die Bindeadresse, den Port und den Start bei der Anmeldung](docs/images/service-de.png)

Du kannst die Suche für das leitende Modell und das direkt angebundene lokale Modell getrennt freigeben. Bei einer Neuinstallation sind beide Optionen deaktiviert. Wähle DuckDuckGo, Wikipedia oder einen eingerichteten MCP-Suchdienst und begrenze die Zahl der Suchanfragen pro Aufgabe für das lokale Modell. Lade MCP neu, wenn du den Zugriff des leitenden Modells änderst.

![Beispiel mit beiden Suchberechtigungen und höchstens zwei Anfragen an DuckDuckGo pro Aufgabe für das lokale Modell](docs/images/search-de.png)

</details>

## Download und Installation

Du kannst diese Version selbst hosten und privat sowie unternehmensintern kostenlos nutzen. Die Desktop-App und die Verwaltungsoberfläche des Schedulers unterstützen vereinfachtes und traditionelles Chinesisch, Englisch, Japanisch, Französisch, Russisch und Deutsch. Wähle das helle oder dunkle Design oder übernimm die Systemeinstellung.

Installiere die Desktop-App v1.5.0 auf jedem Entwicklungsrechner. Wähle ein Paket des Schedulers v1.5.0 für den Rechner, auf dem das Modell läuft. Mehrere Rechner können diesen Scheduler gemeinsam nutzen. Prüfe die Downloads mit [SHA256SUMS](SHA256SUMS).

| Komponente | Plattform | Download |
|---|---|---|
| Desktop-App | macOS · Apple Silicon | [Agent-Bridge-1.5.0-mac-arm64.dmg](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-1.5.0-mac-arm64.dmg) |
| Desktop-App | Windows · x64 | [Agent-Bridge-1.5.0-win-x64.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-1.5.0-win-x64.zip) |
| Scheduler | macOS · Apple Silicon / Intel | [Agent-Bridge-Scheduler-1.5.0-mac-universal.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-mac-universal.zip) |
| Scheduler | Windows · x64 | [Agent-Bridge-Scheduler-1.5.0-win-x64.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-win-x64.zip) |
| Scheduler | Linux Docker · x86-64 | [Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz) |
| Scheduler | Linux Docker · ARM64 | [Agent-Bridge-Scheduler-1.5.0-linux-arm64.tar.gz](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-linux-arm64.tar.gz) |

### Scheduler starten

#### Windows · macOS

1. Bereite ein lokales Modell vor und starte Ollama (Standardport `11434`) oder `llama-server` von llama.cpp (Standardport `8080`).
2. Entpacke das gesamte ZIP-Archiv des Schedulers. Öffne unter Windows `Agent-Bridge-Scheduler.exe` oder unter macOS `Start.command` per Doppelklick. Lass das Terminal geöffnet.
3. Melde dich mit dem im Terminal angezeigten `Admin token` am [Dashboard](http://127.0.0.1:18420/) an. Wähle die Engine, aktualisiere die Modellliste, wähle ein Modell und speichere es. Erstelle unter „Gerät hinzufügen“ für jeden Entwicklungsrechner ein eigenes Geräte-Token.

#### Linux · Docker

Lade dieses Repository herunter oder klone es. Lege das Image-Archiv in dasselbe Verzeichnis wie [docker-compose.yml](docker-compose.yml) und [.env.example](.env.example). Die folgenden Befehle gelten für Linux x86-64 mit einer Version von Docker Compose v2, die `--wait` unterstützt. Ersetze bei ARM64 im Dateinamen des Images `amd64` durch `arm64`. Setze vor dem Start in `.env` die Variable `SCHEDULER_ARCH` auf `arm64`.

```sh
docker load -i Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz
test -e .env || cp .env.example .env
chmod 600 .env
docker compose up -d --wait
docker compose exec scheduler scheduler admin-token
```

Öffne auf dem Docker-Host die [Verwaltungsoberfläche des Schedulers](http://127.0.0.1:18420/). Melde dich mit dem im Terminal angezeigten Admin-Token an und erstelle für jeden Rechner ein eigenes Gerätetoken. Standardmäßig ist der Zugriff nur vom Docker-Host aus möglich. Um weitere Rechner zu verbinden, lege in `.env` die Werte für `LISTEN_IP` und `PUBLIC_URL` fest, führe `docker compose up -d --wait` erneut aus und aktualisiere die Zugriffsadresse für die Clients in der Verwaltungsoberfläche.

Mit `BACKEND=mock` kannst du den Ablauf testen. Um ein Modell anzubinden, pausiere die Annahme neuer Aufgaben und warte, bis die laufende Inferenz abgeschlossen ist. Setze in `.env` den Wert von `BACKEND` auf `ollama`, `llama_direct` oder `qwen4_mcp`. Trage eine aus dem Container erreichbare `BACKEND_URL` und den Modellnamen unter `MODEL` ein. Führe erneut `docker compose up -d --wait` aus, prüfe die Verbindung und aktiviere die Aufgabenannahme wieder. [Anleitung zur Bereitstellung des Schedulers (auf Chinesisch)](docs/DEPLOY.md)

### Programmierassistenten verbinden

1. **Installiere die Desktop-App.** Öffne unter macOS die DMG-Datei und ziehe die App in den Ordner „Programme“. Entpacke unter Windows das ZIP-Archiv vollständig und starte `Install.cmd`. Gib unter „Einstellungen“ den Gerätenamen, die Adresse des Schedulers und das Gerätetoken ein. Klicke auf „Verbindung testen“ und anschließend auf „Speichern und anwenden“. [Installation und Updates (auf Chinesisch)](docs/INSTALL.md)
2. **Richte MCP ein.** Wähle unter „Agent-Zugriff“ Cursor, ChatGPT (Codex), QoderCN, Qoder, Cline oder einen generischen MCP-Client aus. Erstelle die Verbindungsanleitung, ergänze damit die vorhandene Client-Konfiguration und lade MCP neu. [Verbindung und Aufgabenvergabe (auf Chinesisch)](docs/MCP.md)
3. **Prüfe die Einrichtung.** Führe `tools/list` aus. Gib mit `bridge_identify` den Anbieter und die genaue Bezeichnung des federführenden Modells an. Prüfe anschließend mit `bridge_info` das Zugriffsprofil, die freigegebenen Projekte und das Inferenz-Backend.
4. **Teste eine reine Textaufgabe.** Bitte den Cloud-Assistenten, über `bridge_submit` eine Frage an das lokale Modell weiterzugeben. Wenn du Dateizugriff oder Tests benötigst, importiere das Projekt und gib gezielt die gewünschten Dateien und Testvorgaben frei. [Projektkonfiguration (auf Chinesisch)](docs/PROJECTS.md)

## Aufgaben und Daten

- **Warteschlange.** Der Scheduler hält den Zustand der Warteschlange im Arbeitsspeicher. Nach einem Neustart des Schedulers prüft der federführende Assistent die vorhandenen Ergebnisse und entscheidet, ob er die Aufgabe erneut einreicht.
- **Dateien und Tests.** Die Desktop-App liest nur ausdrücklich ausgewählte Inhalte aus freigegebenen Projekten und führt Tests nach den lokal hinterlegten Vorgaben aus. Die ausgewählten Inhalte und Zusammenfassungen der Testergebnisse gehen an den Scheduler und den konfigurierten Inferenzdienst.
- **Websuche.** Bei aktivierter Suche sendet der Scheduler Anfragen an die gewählte Suchmaschine oder den externen MCP-Server. Verwende nur Suchbegriffe und URLs, die öffentlich abgefragt werden dürfen.
- **Protokolle.** Für die Testprotokolle der Desktop-App und die Diagnoseprotokolle des Schedulers gelten jeweils Obergrenzen von 7 Tagen und 512 MiB. Für den Aufgabenverlauf, Testnachweise und die Konfiguration gelten eigene Aufbewahrungsregeln.

## Modellzugang und Lizenz

Das Projekt unterstützt die [MITNC-Initiative](https://github.com/the-shop/mitnc/blob/v1.1/versions/MITNC-1.0/LICENSE) und verwendet eine eigene proprietäre Lizenz, die [Agent Bridge Freeware License 1.0](LICENSE). Sie erlaubt die private und unternehmensinterne Nutzung, den Betrieb auf eigener Infrastruktur und die kostenlose Weitergabe der vollständigen, unveränderten Originalpakete. Sie regelt die Einschränkungen für Weiterverkauf, Änderungen, kommerzielles Hosting und die Anbindung von Modellen.

Modelle von Anthropic und verbundenen Unternehmen, einschließlich der Claude-Familie, dürfen nicht angebunden werden. Der federführende Assistent muss den Anbieter und die genaue Modellbezeichnung wahrheitsgemäß angeben. Agent Bridge und der Scheduler prüfen die Angaben jeweils selbst und speichern sie für 168 Stunden ausschließlich im Arbeitsspeicher. Bei einem Modellwechsel müssen die Angaben erneut übermittelt werden. Das Verfahren setzt wahrheitsgemäße Angaben des aufrufenden Clients voraus.

## Rückmeldungen

Für allgemeine Fragen und Vorschläge kannst du ein [Issue](https://github.com/QuattroRunner/agentbridge/issues) eröffnen. Bei Problemen mit Zugangsdaten oder Sicherheitsfragen lies zuerst die [Hinweise zu Sicherheitsmeldungen (auf Chinesisch)](SECURITY.md).

[Versionsverlauf (auf Chinesisch)](CHANGELOG.md) · [Hinweise zu Drittanbietern](THIRD-PARTY-NOTICES.txt)
