---
theme: seriph
title: ZzH Digitale Organisation
info: Welche Plattform/Software wollen wir verwenden, um uns digital auszutauschen.
class: text-center
transition: slide-left
mdc: true
---

# Digitale Organisation

## ZzH Stadteil Neustadt

Wie wir Dokumente gegenseitig verfügbar machen, an diesen gemeinsam arbeiten und das
möglichst mit digitaler Souveränität.

---

# Annahmen und Voraussetzungen

<v-clicks depth="2">

- Google Docs, Google Drive, Google Kalender wurde als pragmatische Lösung bezeichnet
- **Datenschutz und digitale Souveränität** sind uns jedoch wichtig
- Sinniger **Administrationsaufwand** hinsichtlich Bereitstellung und Datensicherheit
- **Preis**lich sehr günstig, wenn nicht sogar kostenlos
- **Benutzerfreundlich** und einfach zu bedienen für alle Beteiligten
- Die Lösung bietet die **Funktionalität**, die wir benötigen
  - ★ ★ ★ ★ ★ Dateien, Ordner, gemeinsame Dokumente
  - ★ ★ ★ ★ ☆ Kalender und Termine
  - ★ ★ ★ ☆ ☆ Aufgabenverwaltung
  - ★ ★ ☆ ☆ ☆ Gleichzeitige Bearbeitung von Dokumenten
  - ★ ☆ ☆ ☆ ☆ Kommunikation (Chat, Video, Audio)

</v-clicks>

---
layout: two-cols
---

# Google Suite

::left::

<v-clicks depth="2">

- Kostenlos in der Basisversion
- Kaum Administrationsaufwand, Datensicherheit wird von Google übernommen
- Keine Zentralisierung der Daten, da man Daten über Freigaben der einzelnen Nutzer:innen teilt
- Keine Aufgabenverwaltung, abgesehen von (persönlichen) Google Tasks
- Der Rest der gewünschten Funktionalität ist in hohem Maß vorhanden

</v-clicks>

::right::

<div v-after class="h-full flex items-center justify-center">

```mermaid {scale: 0.75}
---
config:
  radar:
    width: 350
    height: 350
---
radar-beta
  axis p["Preis"], f["Funktionalität"], b["Benutzerfreundlichkeit"]
  axis a["Aufwand"], d["Datenschutz"]

  curve a["Google Suite"]{5, 3.5, 3, 4, 1}

  graticule polygon
  max 5
```

</div>

---
layout: two-cols
---

# Nextcloud

::left::

<v-clicks depth="2">

- Ab ca. 5€ pro Monat
- Zentrale Datenablage mit Benutzer- und Rechteverwaltung
- Kalender, Kontakte und Aufgabenverwaltung integriert
- Gemeinsame Dokumentbearbeitung nur über zusätzliche Office-Integration (Collabora)
- Absolute Datensouveränität und Datenschutz
- Je nach Hosting-Abbieter mittlerer bis hoher Administrationsaufwand
- Wird von vielen Initiativen und politischen Organisationen genutzt

</v-clicks>

::right::

<div v-after class="h-full flex items-center justify-center">

```mermaid {scale: 0.75}
---
config:
  radar:
    width: 350
    height: 350
---
radar-beta
  axis p["Preis"], f["Funktionalität"], b["Benutzerfreundlichkeit"]
  axis a["Aufwand"], d["Datenschutz"]

  curve a["Nextcloud"]{3.5, 4, 3, 3, 5}

  graticule polygon
  max 5
```

</div>

---
layout: two-cols
---

# Spezialisierte Organisationswerkzeuge

::left::

<v-clicks depth="2">

- Beispiele: MeisterTask (AT), Stackfield (DE), QlearView (NL)
- Unterschiedliche, spezialisierte Funktionalitäten
- Kostenlose Einstiegsangebote unzureichend, Kosten oft im dreistelligen Bereich
- Datenschutz gewähleistet durch Standort in Deutschland oder Österreich
- Adminstrationsaufwand nicht vorhanden
- Schwer zu bewerten und zu vergleichen, da die Tools sich deutlich unterscheiden

</v-clicks>

::right::

<div v-after class="h-full flex items-center justify-center">

```mermaid {scale: 0.75}
---
config:
  radar:
    width: 350
    height: 350
---
radar-beta
  axis p["Preis"], f["Funktionalität"], b["Benutzerfreundlichkeit"]
  axis a["Aufwand"], d["Datenschutz"]

  curve a["Organisationswerkzeuge"]{1, 3, 3.5, 5, 4}

  graticule polygon
  max 5
```

</div>

---

# Vergleich

<div class="h-full flex items-center justify-center">

```mermaid {scale: 1}
---
config:
  radar:
    width: 350
    height: 350
---
radar-beta
  axis p["Preis"], f["Funktionalität"], b["Benutzerfreundlichkeit"]
  axis a["Aufwand"], d["Datenschutz"]

  curve a["Organisationswerkzeuge"]{1, 3, 3.5, 5, 4}
  curve a["Google Suite"]{5, 3.5, 3, 4, 1}
  curve a["Nextcloud"]{3.5, 4, 3, 3, 5}

  graticule polygon
  max 5
```

</div>

---

# Good to Know

<v-clicks depth="2">

- ZzH Admin Team scheint sich auch in Richtung OS/NextCloud zu bewegen
  - [Rote Tools](https://rote.tools) von [Rotes Team](https://rotes.team)
- Die [Seebrücke](https://www.seebruecke.org/) verwendet ebenfalls NextCloud
- NextCloud wird mehr und mehr von Orgas und Ländern in der EU verwendet (Frankreich, Österreich, Schleswig-Holstein, ...)
- **openDesk (Deutschland):** Umfassender digitaler Arbeitsplatz
  - Vereint Nextcloud, Collabora, OpenProject, Element, Kalender und weitere Dienste
  - Open Source, aber hoher technischer Betriebsaufwand
  - Vor allem für Verwaltungen und größere Organisationen interessant
- **CryptPad (Frankreich):** Datenschutzorientierte Zusammenarbeit
  - Gemeinsame Dokumente, Tabellen, Präsentationen und Kanban-Boards
  - Ende-zu-Ende-Verschlüsselung
  - Öffentliche Instanz kostenlos; eigene Organisationsinstanz ab 1.500 €/Jahr

</v-clicks>

---

# Vorschlag

<v-clicks depth="2">

- Wir warten auf eine **zentrale Lösung für ZzH**.
  - und bringen uns dort ein
- Je nach Bedarf verwenden wir zeitweilig Google Drive/[Syncthing](https://syncthing.net/)
- Weiterhin Signal für Kommunikation

</v-clicks>

---

# Vielen Dank

Fragen und Diskussion
