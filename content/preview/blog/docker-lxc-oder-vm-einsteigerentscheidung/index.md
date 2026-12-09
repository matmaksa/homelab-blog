+++
title = "Docker, LXC oder VM? So wählst du für dein erstes Homelab-Projekt"
description = "Eine verständliche Entscheidungshilfe für Docker, LXC und virtuelle Maschinen – mit echten App-Beispielen und einem sicheren nächsten Schritt."
slug = "docker-lxc-oder-vm-einsteigerentscheidung"
draft = true
robotsNoIndex = true
noindex = true
preview = true
draft_banner = true
hideMeta = true
ShowShareButtons = false
ShowPostNavLinks = false
comments = false
stage = "REVIEWER_PASS_PREVIEW_VALIDATION"
preview_content_type = "article_draft"
publish_eligible = false
approved_for_publish = false
content_state = "reviewer_pass_preview_validation"
source_task = "t_eca197fc"
affiliate = "NONE"

[sitemap]
  exclude = true

[workflow]
  content_state = "reviewer_pass"
  editorial_status = "pass"
  technical_status = "pass"
  visual_status = "pass"
  seo_status = "pass"
+++

# Docker, LXC oder VM? So wählst du für dein erstes Homelab-Projekt

Du möchtest Pi-hole, Home Assistant oder Jellyfin im Heimnetz betreiben. Noch bevor du anfängst, begegnen dir drei Möglichkeiten: Docker, LXC und VM. Welche davon brauchst du?

Dieser Artikel hilft dir bei genau dieser Entscheidung. Er ist keine Installationsanleitung und setzt Proxmox nicht voraus.

Die Kurzfassung:

- **Docker**, wenn eine Anwendung im Mittelpunkt steht und du bereits ein passendes Betriebssystem hast.
- **LXC**, wenn du ein kleines Linux-System mit eigenen Paketen und Diensten verwalten möchtest.
- **VM**, wenn du ein vollständiges Betriebssystem mit eigener Systembasis brauchst oder bewusst stärker vom Host trennen willst.

Du musst dich damit nicht für dein ganzes Homelab festlegen. Entscheide für das erste Projekt, nicht für alle denkbaren Projekte.

![Vergleich: Docker verpackt vor allem eine Anwendung, LXC ein Linux-System und eine VM einen vollständigen virtuellen Rechner.](assets/01-docker-lxc-vm-entscheidung.svg)

*Eigene schematische Grafik.*

## Erst die Ebenen verstehen

Der **Host** ist der Rechner oder das Betriebssystem, auf dem deine Umgebung läuft. Eine **App** ist der eigentliche Dienst, zum Beispiel Pi-hole. Eine **VM** ist ein virtueller Rechner mit eigenem Betriebssystem.

Der **Kernel** ist der Kern eines Betriebssystems. Er vermittelt zwischen Software und Hardware. Eine VM bringt einen eigenen Kernel mit. Docker- und LXC-Container teilen den Kernel des Systems, auf dem sie laufen.[1][2]

Als begrenztes Bild aus dem Alltag kannst du dir Folgendes merken:

- Docker ist wie eine eingerichtete Werkstattbox für eine bestimmte Aufgabe.
- LXC ist wie eine Wohnung in einem gemeinsamen Haus: eigener Bereich, aber die Grundstruktur wird geteilt.
- Eine VM ist eher ein eigenes kleines Haus auf einem virtuellen Grundstück.

Die Analogie erklärt die Ebenen, aber nicht Sicherheit oder Geschwindigkeit. Dafür zählen die konkrete Konfiguration und der Dienst.

## Docker: Die App steht im Mittelpunkt

Ein Docker-Container ist ein abgeschirmter Prozess. Das **Image** liefert die Dateien und Abhängigkeiten, die die App zum Starten braucht. Der laufende Container ist die daraus gestartete Instanz.[1]

Dauerhafte Daten gehören nicht nur in die beschreibbare Schicht des Containers. Docker nutzt dafür **Volumes** oder **Bind Mounts**. Beides verbindet einen dauerhaften Speicherort mit dem Container; ein Bind Mount zeigt dabei direkt auf einen von dir gewählten Ordner des Hosts.[1]

![Mock-Illustration: Anwendung und Laufzeit liegen im Docker-Container, dauerhafte Daten in einem angebundenen Volume.](assets/docker-illustration-anwendung.svg)

*Eigene Mock-Illustration, keine Aufnahme einer echten Oberfläche.*

Docker passt gut, wenn das Projekt selbst eine gepflegte Container-Anleitung anbietet. Pi-hole dokumentiert beispielsweise einen offiziellen Weg mit Docker Compose.[5] Auch Jellyfin bietet neben Paketen für verschiedene Betriebssysteme eine offizielle Container-Installation an.[6]

Docker ist dagegen nicht automatisch die beste Wahl, nur weil ein Container existiert. Bei Home Assistant ist Home Assistant OS für die meisten Nutzer die empfohlene Installationsart. Die Container-Variante ist ebenfalls offiziell, enthält aber nicht die in Home Assistant OS verfügbaren Apps.[4]

## LXC: Ein kleines Linux-System

LXC steht für Linux Containers. Im Homelab begegnet dir LXC häufig zusammen mit **Proxmox VE**. Proxmox VE ist ein Betriebssystem mit Weboberfläche, über das du VMs und Linux-Container verwalten kannst. Es ist eine mögliche Plattform, keine Voraussetzung für Docker oder VMs.

Ein LXC-Systemcontainer hat eigene Dateien, Benutzer und Dienste, teilt aber den Kernel des Hosts. Proxmox unterstützt darin Linux-Systeme; Windows gehört in eine VM.[2]

[![Offizielles Proxmox-Logo als Hinweis auf die optionale Verwaltungsplattform.](assets/proxmox-full-lockup-color.svg)](https://www.proxmox.com)

*Offizielles, unverändertes Proxmox-Logo. Proxmox ist hier eine optionale Plattform, keine Voraussetzung und kein Sponsor dieses Artikels. Quelle: [Proxmox Media Kit](https://proxmox.com/en/about/company-details/media-kit).*

LXC passt, wenn du einen Linux-Dienst wie auf einem kleinen Server verwalten möchtest, ohne für ihn einen vollständigen virtuellen Rechner zu starten. Du installierst Pakete und verwaltest Dienste innerhalb dieses Containers.

Für den ersten Abend würde ich LXC nicht allein wegen eines zufälligen Community-Skripts wählen. Prüfe zuerst, welchen Installationsweg das jeweilige Projekt selbst dokumentiert. Pi-hole und Jellyfin zeigen gut, dass dieselbe App auf mehreren sinnvollen Wegen laufen kann.[5][6]

![Offizielle Oberfläche von Proxmox VE 9.3 mit der Datacenter-Übersicht, Gastliste sowie den Schaltflächen Create VM und Create CT.](assets/proxmox-ve-9.3-dashboard.png)

*Hersteller-Screenshot von Proxmox VE 9.3.0, nicht aus unserem Homelab. Er zeigt, wo VMs und Linux-Container in einer echten Verwaltungsoberfläche nebeneinander erscheinen. Quelle und Credit: [Proxmox Server Solutions GmbH, Media Kit](https://proxmox.com/en/about/company-details/media-kit).*

## VM: Ein vollständiger virtueller Rechner

Eine virtuelle Maschine startet ein vollständiges Gastbetriebssystem mit eigenem Kernel. Das kostet mehr Arbeitsspeicher und Speicherplatz als ein schlanker Systemcontainer, schafft aber eine klarere Grenze zwischen Host und Gast.[1]

Eine VM passt, wenn du:

- Windows oder ein anderes vollständiges Gastbetriebssystem brauchst,
- Home Assistant OS virtualisiert betreiben möchtest,[4]
- eine eigene Systembasis für Docker haben willst,
- oder das komplette Linux-System einschließlich Startvorgang kennenlernen möchtest.

Docker in einer Linux-VM ist eine verständliche Option, aber keine Pflicht. Docker kann ebenso auf einem vorhandenen unterstützten Linux-System laufen. Docker veröffentlicht dafür eigene Installationswege für unterstützte Plattformen.[7]

![Schichtenmodell: Hardware, optionale Virtualisierung wie Proxmox, Linux-VM, Docker und App.](assets/02-schichten-docker-in-vm.svg)

*Eigene schematische Grafik. Die Virtualisierungsebene ist optional.*

## Welche Wahl passt zu welchem Projekt?

| Dein Ziel | Sinnvolle Startoption | Warum | Vorher prüfen |
|---|---|---|---|
| Eine App mit offizieller Container-Anleitung betreiben | Docker | App und Abhängigkeiten sind gemeinsam verpackt. | Wo liegen Konfiguration, Daten und Backup? |
| Einen Linux-Dienst wie auf einem kleinen Server verwalten | LXC oder VM | Du arbeitest mit Paketen und Systemdiensten. | Nennt das Projekt diesen Weg als unterstützt? |
| Home Assistant möglichst vollständig nutzen | Home Assistant OS auf eigener Hardware oder in einer VM | Das Projekt empfiehlt Home Assistant OS für die meisten Nutzer; Apps sind enthalten.[4] | Passt die offizielle Anleitung zu deiner Hardware? |
| Pi-hole auf einem vorhandenen Docker-Host starten | Docker | Pi-hole stellt eine offizielle Compose-Anleitung bereit.[5] | DNS-Ports, feste Erreichbarkeit und Datenpfad |
| Jellyfin betreiben | Paketinstallation oder Container | Jellyfin dokumentiert mehrere offizielle Wege.[6] | Medienzugriff und mögliche Hardwarebeschleunigung |
| Windows oder einen eigenen Betriebssystemkern nutzen | VM | Die VM bringt das vollständige Gastbetriebssystem mit.[1] | RAM, Speicherplatz und Gerätezugriff |
| Linux-Administration lernen | LXC oder VM | LXC ist kompakter; eine VM zeigt mehr vom vollständigen System. | Was möchtest du tatsächlich lernen? |

Die App entscheidet mit. Es gibt keine allgemeine Regel wie "Pi-hole gehört immer in LXC" oder "Home Assistant gehört immer in Docker".

## Reicht ein Mini-PC mit 8 GB RAM?

Für ein kleines Lernsetup kann das reichen, aber die Zahl allein beantwortet die Frage nicht. Betriebssystem, App, Datenmenge und gleichzeitige Dienste zählen mit.

Wenn du Proxmox einsetzen möchtest, trenne zwei Angaben aus der offiziellen Systemanforderung: Für eine Evaluation nennt Proxmox mindestens 1 GB RAM plus den Speicher der Gäste. Für einen produktiven Einsatz empfiehlt Proxmox mindestens 2 GB RAM für Betriebssystem und Proxmox-Dienste, ebenfalls zusätzlich zum Speicher der Gäste. ZFS oder Ceph brauchen weitere Reserven.[3] Plane auf einem 8-GB-Rechner daher nicht mehrere großzügig ausgestattete VMs, nur weil sie sich anlegen lassen.

Ein sinnvoller Start ist ein einziger Gast oder Container mit einem überschaubaren Dienst. Beobachte danach den tatsächlichen Verbrauch. Für Jellyfin kann zum Beispiel die Video-Umwandlung wichtiger sein als eine pauschale RAM-Zahl; Jellyfin verweist dafür auf einen eigenen Hardware-Leitfaden.[6]

## Dein nächster Schritt

Wähle zuerst die App und öffne dann deren offizielle Installationsübersicht:

1. **Home Assistant:** Nutze den offiziellen Installationsfinder. Er zeigt Home Assistant OS, VM und Container samt Unterschieden.[4]
2. **Pi-hole mit vorhandenem Docker:** Lies die offizielle Docker-Compose-Anleitung und passe Ports, Passwort und Datenpfade an, bevor du etwas startest.[5]
3. **Jellyfin:** Wähle in der offiziellen Übersicht zwischen Paket- und Containerinstallation.[6]
4. **Docker erst kennenlernen:** Installiere Docker nur über den offiziellen Weg für dein Betriebssystem.[7] Danach führt Dockers Anfängeranleitung durch den ersten Container.[8]

Installiere nicht auf Verdacht direkt auf einem wichtigen Host. Notiere vor dem Start, wo Konfiguration und Nutzdaten liegen und wie du sie sichern würdest. Für den ersten Test brauchst du keine Router-Freigabe ins Internet.

## Häufige Fragen

### Ist ein Snapshot schon ein Backup?

Nein. Ein Snapshot hilft beim Zurückspringen auf einen früheren Zustand. Ein Backup ist eine getrennte Kopie der wichtigen Konfiguration und Nutzdaten mit einem geprüften Wiederherstellungsweg.

### Verliere ich Daten, wenn ich einen Docker-Container lösche?

Daten in der beschreibbaren Container-Schicht werden mit dem Container entfernt. Korrekt eingebundene Volumes und Bind Mounts liegen außerhalb dieser Schicht.[1] Prüfe den Datenpfad trotzdem vor jedem Löschen oder Ersetzen.

### Kann ich später wechseln?

Ja, meist durch eine Neuinstallation des Dienstes in der neuen Umgebung. Konfiguration und Nutzdaten überträgst du mit dem vom Projekt vorgesehenen Export-, Backup- oder Migrationsweg.

## Fazit

Docker verpackt vor allem eine App. LXC gibt dir ein kleines Linux-System. Eine VM gibt dir einen vollständigen virtuellen Rechner. Proxmox kann VMs und LXC verwalten, ist dafür aber nur eine mögliche Plattform.

Nimm für das erste Projekt den offiziell dokumentierten Weg deiner App, halte die Datenpfade fest und starte mit genau einem Dienst.

## Transparenz

Dieser unveröffentlichte Entwurf enthält keine Affiliate-Links und behauptet keine eigenen Installationen oder Benchmarks. Die technischen Aussagen und weiterführenden Wege wurden anhand der verlinkten Projektdokumentationen geprüft.

## Sources

[1] https://docs.docker.com/learn/content/what-is-a-container
[2] https://pve.proxmox.com/pve-docs/chapter-pct.html
[3] https://pve.proxmox.com/wiki/System_Requirements
[4] https://www.home-assistant.io/installation
[5] https://docs.pi-hole.net/docker
[6] https://jellyfin.org/docs/general/installation
[7] https://docs.docker.com/engine/install
[8] https://docs.docker.com/learn/content/run-your-first-container
