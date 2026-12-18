[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-green.svg)](https://www.gnu.org/licenses/gpl-3.0)
![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/cpvalente/ontime/total)
![Docker Pulls](https://img.shields.io/docker/pulls/getontime/ontime)
![NPM Downloads](https://img.shields.io/npm/dy/%40getontime%2Fcli)
![Homebrew Cask Version](https://img.shields.io/homebrew/cask/v/ontime)
[![](https://img.shields.io/static/v1?label=Sponsor&message=%E2%9D%A4&logo=GitHub&color=%23fe8e86)](https://github.com/sponsors/cpvalente)
[![](https://img.shields.io/static/v1?label=Buy%20me%20a%20coffee&message=%E2%9D%A4&logo=buymeacoffee&color=%23fe8e86)](https://www.buymeacoffee.com/cpvalente)

> Dies ist die deutsche Übersetzung der README. Die englische Originalversion findest du in [README.md](./README.md). Dieses Repository ist ein **Fork** von [cpvalente/ontime](https://github.com/cpvalente/ontime) mit eigenen Erweiterungen, siehe [Änderungen in diesem Fork](#änderungen-in-diesem-fork) weiter unten.

## Die neueste Version herunterladen

<a href="https://www.buymeacoffee.com/cpvalente" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="32"></a>

- Download für <a href="https://github.com/cpvalente/ontime/releases/latest/download/ontime-win64.exe">Windows</a>
- Download für <a href="https://github.com/cpvalente/ontime/releases/latest/download/ontime-macOS-arm64.dmg">macOS (Apple Silicon)</a>
- Download für <a href="https://github.com/cpvalente/ontime/releases/latest/download/ontime-macOS-x64.dmg">macOS (Intel)</a>
- AppImage-Download für <a href="https://github.com/cpvalente/ontime/releases/latest/download/ontime-linux-x86_64.AppImage">Linux (Intel / AMD 64-Bit)</a>
- AppImage-Download für <a href="https://github.com/cpvalente/ontime/releases/latest/download/ontime-linux-arm64.AppImage">Linux (ARM 64-Bit, Raspberry Pi 4+)</a>

... oder

- Beziehen über das <a href="https://hub.docker.com/r/getontime/ontime">Docker Hub</a>
- Installieren über <a href="https://www.npmjs.com/package/@getontime/cli">NPM</a>
- Installieren über <a href="https://formulae.brew.sh/cask/ontime">Homebrew</a>

## Brauchst du Hilfe?

Wir versuchen, die meisten Themen in der Dokumentation abzudecken. Falls deine Frage dort nicht beantwortet wird, kannst du gerne [einen Bug-Report als Issue einreichen](https://github.com/cpvalente/ontime/issues), [eine Frage in den GitHub Discussions stellen](https://github.com/cpvalente/ontime/discussions) oder im [Discord-Server](https://discord.com/invite/eje3CSUEXm) vorbeischauen.

## Nutzt du Ontime?

Lass es uns wissen!
Ontime wird durch die Zusammenarbeit mit seinen Nutzern besser. Wir möchten verstehen, wie du Ontime einsetzt, und freuen uns über dein Feedback.

# Ontime

Ontime ist eine browserbasierte Anwendung zur Verwaltung von Event-Rundowns, Zeitplänen und Einsätzen (Cueing).

Mit Ontime kannst du planen, deinen Zeitplan verfolgen, Automatisierungen steuern und abteilungsübergreifende Show-Informationen an einem Ort verwalten.

Ontime wird von Entertainment- und Broadcast-Ingenieuren entwickelt und genutzt von

- Konferenzveranstaltern
- Tourneeshows und empfangenden Venues
- Sendeanstalten und Streaming-Anbietern
- Theatern und Opernhäusern
- Gotteshäusern

## Hauptfunktionen

- **Multiplattform**: Verfügbar als Cloud-Dienst sowie für Windows, macOS, Linux oder selbst gehostet über Docker.
- **Auf jedem Gerät**: Ontime ist auf jedem Gerät mit Browser nutzbar, z. B. Tablets, Smartphones, Laptops, Signage-Displays, Medienserver ...
- **Team-Zusammenarbeit**: Eigene Ansichten für Regie, Operator, Backstage und Signage.
- **Echtzeit-Updates**: Verwalte und kommuniziere Laufzeitverzögerungen mühelos.
- **Automatisierbar**: Ontime kann vollständig oder teilweise von einem Operator gesteuert werden oder eigenständig mit der Systemuhr laufen.
- **Flexible Integrationen**: Nutze eine der bereitgestellten APIs (OSC, HTTP, Websocket) oder das verfügbare [Companion-Modul](https://bitfocus.io/connections/getontime-ontime), um Ontime in deinen Workflow zu integrieren (vMix, disguise, Qlab, OBS).

... und noch viel mehr ...

### Für Live-Umgebungen

Ontime ist für den Einsatz in Live-Umgebungen konzipiert. \
Das macht die Anwendung flexibel und sorgt für eine effiziente Integration in unterschiedliche Arbeitsabläufe.

### Für Teams

Alle in Ontime hinterlegten Informationen werden mit dem Produktionsteam sowie weiterer Software/Hardware in deinem Workflow geteilt. \
Ontime verbessert außerdem die Teamzusammenarbeit durch eigene Ansichten für Laufzettel (Cuesheets) und Operator sowie für öffentliche und produktionsinterne Signage.

### Einfache Infrastruktur

Alle Daten werden über das Netzwerk verteilt, wodurch Verteilung und Infrastruktur flexibel und kostengünstig bleiben. \
Mit dem verfügbaren Docker-Image kannst du außerdem bestehende IT-Infrastruktur nutzen, um Ontime online für dein Team und deine Kunden bereitzustellen.

Ontime wird von Video-Ingenieuren und Entertainment-Technikern entwickelt.

![App Window](https://github.com/cpvalente/ontime/blob/master/.github/aux-images/editor.png)

![Views](https://github.com/cpvalente/ontime/blob/master/.github/aux-images/ontime-overview.webp)

[Lies die Dokumentation, um mehr zu erfahren](https://docs.getontime.no)

## Ontime nutzen

### Erste Schritte

Der einfachste Einstieg in Ontime ist unser [Cloud-Dienst](https://getontime.no). \
Damit erhältst du sofort Zugriff auf laufende Ontime-Instanzen, die du mit jedem teilen kannst, der über eine Internetverbindung verfügt.

Alternativ kannst du Ontime kostenlos lokal betreiben, indem du die neueste Version für deine Plattform herunterlädst oder das Docker-Image verwendest, verfügbar auf [Docker Hub](https://hub.docker.com/r/getontime/ontime).

Sobald Ontime installiert ist und läuft, haben alle Geräte im selben Netzwerk Zugriff darauf.

Weitere Informationen findest du [in unserer Dokumentation](https://docs.getontime.no).

## Laufende Weiterentwicklung

Ontime wird aktiv weiterentwickelt. Wir fügen in Zusammenarbeit mit den Nutzern kontinuierlich neue Funktionen hinzu und verbessern bestehende.

Hast du eine Idee? Melde dich per [E-Mail](mail@getontime.no)
oder [eröffne ein Issue](https://github.com/cpvalente/ontime/issues/new).

## Issues

Wir nutzen GitHubs Issue-Tracking für Bug-Reports und Feature-Wünsche. \
Einen Bug gefunden? [Eröffne ein Issue](https://github.com/cpvalente/ontime/issues/new).

## Mitwirken

Möchtest du mitwirken? Jede Art von Hilfe wird geschätzt, von Programmierung über Tests bis hin zu Feature-Spezifikationen.

Wenn du Entwickler bist und mit Code beitragen möchtest, eröffne bitte zunächst ein Issue zur Diskussion, bevor du einen Pull Request öffnest.

Informationen zum Projekt-Setup findest du in der [Entwicklerdokumentation](./DEVELOPMENT.md).

## Links

- [Ontime-Website](https://getontime.no)
- [Dokumentation](https://docs.getontime.no)
- [Video-Tutorials](https://www.youtube.com/@ontimeapp)
- [Ontime Discord-Server](https://discord.com/invite/eje3CSUEXm)

## Lizenz

Dieses Projekt steht unter den Bedingungen der GNU GPL v3.

## Sponsoring

Du kannst die Entwicklung dieses Projekts unterstützen oder dich mit einer einmaligen Spende bedanken. \
Siehe [die Spendenbedingungen](https://github.com/cpvalente/ontime/blob/master/.github/FUNDING.md).

<p align="center">
<br>
<a href="https://www.buymeacoffee.com/cpvalente" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" width="200"></a>
</p>

---

## Änderungen in diesem Fork

Dieser Fork ([ThommiTechnik2/ontime](https://github.com/ThommiTechnik2/ontime)) baut auf dem Original von [cpvalente](https://github.com/cpvalente/ontime) auf und wird regelmäßig damit synchronisiert. Zusätzlich enthält er folgende eigene Erweiterungen:

### OBS-Integration als Automatisierungs-Output

- **OBS-Output über obs-websocket**: Ontime kann als Automatisierungs-Output direkt mit OBS Studio über `obs-websocket` kommunizieren.
- **Studio-Mode-Take mit Vorlaufzeit**: Vor einem Studio-Mode-Take wartet OBS kurz, damit sich die Szene setzen kann, bevor umgeschaltet wird.
- **Restzeit-Trigger**: OBS-Outputs können so konfiguriert werden, dass sie erst auslösen, wenn eine bestimmte Restzeit des laufenden Events erreicht ist.
- **Advanced-Scene-Switcher-Makros**: OBS-Outputs können Makros des *Advanced Scene Switcher*-Plugins in OBS auslösen.
- **Verbindungs- und Batch-Logging**: Der Status der OBS-Verbindung sowie der Fortschritt von Batch-Automatisierungen werden geloggt, um die Fehlersuche zu erleichtern.

### Neue Spezialansichten

- **„Kameras"-Ansicht**: Eine eigene Ansicht für Kameraoperator:innen, inklusive sanfter Balkenbewegung im Roll-Modus.
- **„Aufnahme"-Ansicht**: Eine eigene Ansicht, um Kameraschnitte passend zu einem Musikstück aufzuzeichnen, inklusive Aufnahme von Überblendungen per Umschalt- und Zifferntaste.

### Build, Entwicklung und Verteilung

- **Eigener macOS-Build**: Ein unsignierter macOS-Build wird bei Pushes auf `master` automatisch für diesen Fork erstellt.
- **Alma-Linux- und CachyOS-Pakete**: Ein eigener CI-Workflow für AlmaLinux sowie ein `PKGBUILD` für CachyOS/Arch-basierte Systeme.
- **Dev-Server-Port**: Der UI-Entwicklungsserver läuft standardmäßig auf Port 3100 statt auf dem Standardport, um Kollisionen mit anderen lokalen Diensten zu vermeiden.

Eine vollständige, chronologische Liste aller eigenen Commits findest du über den [Commit-Verlauf auf GitHub](https://github.com/ThommiTechnik2/ontime/commits/master).
