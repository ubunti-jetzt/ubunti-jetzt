# Ubunti.jetzt

**Builder and creator of digital art of the spiritual worlds and the human psyche to unlock more consciousness in every human being.**

🌐 [ubunti.jetzt](https://ubunti.jetzt) · 𝕏 [@\_Ubunti\_](https://x.com/_Ubunti_) · [Deutsche Fassung ↓](#deutsch)

## What Ubunti.jetzt is

Ubunti.jetzt is the self-built universe of Ubunti (Matthias): a website, interactive visual works, a booking system, a network application and automation scripts. Everything is written, designed and run by him, together with AI agents, on one self-hosted web space. The entry page shows the word "Ubunti" with the "I" inside a circle; a click on the I leads to a second page with the silhouettes Astrale Hülle, Astralleib, Physischer Leib, Inneres Kind and the page "Ich bin".

## Work samples

- **[Astralleib](https://ubunti.jetzt/astral-leib.html#a)**: a 3D model of the Astralleib (astral body), entangled with the physical body. Both influence each other; the influence from the Astralleib into the physical body is greater than the reverse ("Geist vor Materie", spirit before matter). Rotatable in all directions with mouse, touch and arrow keys, fixed camera, all outer boundaries visible, eyes, mouth, nose, ears, eyebrows, hands and feet hinted. Two implementations of the same model, switchable: **A** with Three.js r187, **B** with anime.js 3.2.2 (pseudo-3D point cloud). Two cases per variant: *Fall 1*, the Bewusst-seinsseelenglied appears as an adult, holds the wounded child part as an infant in its arms and is present with it, until the infant flows completely into the Bewusst-seinsseelenglied; *Fall 2*, black spherical worms drain energy in the lower back of the orange Astralleib. A card "Letzter Stand" keeps the last insight of a session, stored only in the browser.
- **[Signatur](https://ubunti.jetzt/signatur.html)**: the core of an individual I, drawn as an SVG mark of circle, U and I. Touching a part shows its meaning: the circle is *Mater · Mutter-Vater* (the one parental ground, womb of everything, the All-one, androgynous); the U is *Ubunti* (the vase that holds, not the I of the other but the space in which it can stand); the I is the individual I that permeates the human being being accompanied ("Nicht ich – DU").
- **[Innere Diamanten](https://ubunti.jetzt/innere-diamanten.html)**: a hand-drawn-looking SVG visualisation for landscape phones, in three variants (3A drawing as a map, 3B real strokes, 3C living star map).
- **[Trauma Transformation](https://ubunti.jetzt/trauma-transformation.html)** (DE and EN): an interactive diagram of the nine members of the human being after Rudolf Steiner, with a four-step animation of how a frozen child part in the astral body transforms.
- **[Ich](https://ubunti.jetzt/ich.html)**: the healthy adult I after Franz Ruppert (identity-oriented psychotrauma theory), and the Bewusstseinsseele after Rudolf Steiner.
- **[Telepathie](https://ubunti.jetzt/telepathie.html)**, **[Projektor](https://ubunti.jetzt/projektor.html)** (a Human Design chart page), **[Hellsehen](https://ubunti.jetzt/hellsehen.html)** and **[Riesen](https://ubunti.jetzt/riesen.html)** (in progress).
- **[Seinsfelder (Alpha)](https://ubunti.jetzt/Alpha%20Seinsfelder/seinsfelder-v2.html)**: prototypes "Vom Sein ins Bewusstsein" with source lists.
- **Musterkartierung**: universal patterns in every person are made visible digitally, in the Seinsfelder, so that people can choose other actions. The *Urmuster* is the universal frame of a survival strategy; the *kreative Anpassung* is its individual content.
- Personal tools for working with one's own psyche are in development.

## Services built on the site

- **[Dein Weg mit Ubunti](https://ubunti.jetzt/start.html)**: accompaniment in steps (get-to-know call of 30 minutes, exploration phase, intensive accompaniment, long-term accompaniment).
- **Schwangerschaft · Verbindung** (DE) / **Pregnancy · Connection** (EN): connection with the child in the womb or with the being who wants to come, package of 3 sessions after a 15-minute get-to-know call.
- **Booking system** (`/buchung/`): free slots from the Posteo calendar (CalDAV), booking with confirmation mail and iCal file, cancellation link, reminder mail, rate limits, anonymised IP addresses, deletion of past bookings after 30 days.
- **Qualitätennetzwerk** (`netzwerk.ubunti.jetzt`): a self-written world map of people and their abilities, filter by first name, place and ability, secret personal links, avatar upload, admin page, DE and EN.
- **Telegram automation**: scripts that schedule recurring posts as scheduled messages, verify after each date that album and text are in the group, and report errors by mail.

## Technology

- Static HTML, CSS and JavaScript, no framework, no build step.
- Booking system and Qualitätennetzwerk: Python 3 as CGI, SQLite, smtplib, own CalDAV and iCal code.
- Self-hosted fonts (Playfair Display, DM Sans, Font Awesome regular) and self-hosted scripts (Three.js, anime.js); no third-party CDNs. The only external requests are the OpenStreetMap tiles of the network map (with a self-drawn fallback map) and geocoding of places via Nominatim.
- Tests in Python for booking, texts, calendar priority, network and Telegram scheduling.
- Deployment with own SFTP scripts: pinned host key, fresh IP check, backup before every upload, comparison of SHA checksums after upload. Every state is a Git commit with a tag.

## Contact

[ubunti.jetzt](https://ubunti.jetzt) · [@\_Ubunti\_ on X](https://x.com/_Ubunti_) · booking: [ubunti.jetzt/buchung](https://ubunti.jetzt/buchung/)

---

<a name="deutsch"></a>
# Ubunti.jetzt (Deutsch)

**Builder und Creator digitaler Art der geistigen Welten und der Psyche des Menschen, um in jedem Menschen mehr Bewusstsein freizusetzen.**

🌐 [ubunti.jetzt](https://ubunti.jetzt) · 𝕏 [@\_Ubunti\_](https://x.com/_Ubunti_) · [English version ↑](#ubuntijetzt)

## Was Ubunti.jetzt ist

Ubunti.jetzt ist das selbst gebaute Universum von Ubunti (Matthias): eine Website, interaktive Bildwerke, ein Buchungssystem, eine Netzwerk-Anwendung und Automatisierungsskripte. Alles schreibt, gestaltet und betreibt er selbst, gemeinsam mit KI-Agenten, auf einem eigenen Webspace. Die Startseite zeigt das Wort „Ubunti" mit dem „I" in einem Kreis; ein Klick auf das I führt zur zweiten Seite mit den Silhouetten Astrale Hülle, Astralleib, Physischer Leib, Inneres Kind und der Seite „Ich bin".

## Arbeitsproben

- **[Astralleib](https://ubunti.jetzt/astral-leib.html#a)**: ein 3D-Modell des Astralleibes, verschränkt mit dem physischen Leib. Beide beeinflussen sich gegenseitig; der Einfluss aus dem Astralleib in den physischen Leib ist größer als umgekehrt („Geist vor Materie"). Drehbar in alle Richtungen mit Maus, Touch und Pfeiltasten, feste Kamera, alle äußeren Grenzen sichtbar, Augen, Mund, Nase, Ohren, Augenbrauen, Hände und Füße angedeutet. Zwei Umsetzungen desselben Modells, umschaltbar: **A** mit Three.js r187, **B** mit anime.js 3.2.2 (Pseudo-3D-Punktwolke). Je Variante zwei Fälle: *Fall 1*, das Bewusst-seinsseelenglied erscheint als Erwachsener, nimmt den verletzten kindlichen Teil als Säugling in den Arm und ist präsent mit ihm, bis der Säugling gänzlich in das Bewusst-seinsseelenglied einfließt; *Fall 2*, schwarze kugelförmige Würmer saugen im unteren Rücken des orangen Astralleibes Energie ab. Eine Karte „Letzter Stand" hält die letzte Einsicht einer Sitzung fest, gespeichert nur im Browser.
- **[Signatur](https://ubunti.jetzt/signatur.html)**: der Wesenskern eines individuellen Ich, gezeichnet als SVG-Zeichen aus Kreis, U und I. Die Berührung eines Teils zeigt seine Bedeutung: der Kreis ist *Mater · Mutter-Vater* (der eine Eltern-Grund, Schoß von allem, das All-eine, androgyn); das U ist *Ubunti* (die Vase, die hält, nicht das Ich des anderen, sondern der Raum, in dem es stehen kann); das I ist das individuelle Ich, das den begleiteten Menschen durchdringt („Nicht ich – DU").
- **[Innere Diamanten](https://ubunti.jetzt/innere-diamanten.html)**: eine handgezeichnet wirkende SVG-Darstellung für Handys im Querformat, in drei Varianten (3A Zeichnung als Karte, 3B echte Striche, 3C lebendige Sternenkarte).
- **[Trauma-Verwandlung](https://ubunti.jetzt/trauma-verwandlung.html)** (DE) und **[Trauma Transformation](https://ubunti.jetzt/trauma-transformation.html)** (EN): ein interaktives Schaubild der neun Wesensglieder des Menschen nach Rudolf Steiner, mit einer Animation in vier Schritten, wie sich ein erstarrter kindlicher Teil im Astralleib verwandelt.
- **[Ich](https://ubunti.jetzt/ich.html)**: das gesunde erwachsene Ich nach Franz Ruppert (Identitätsorientierte Psychotraumatheorie) und die Bewusstseinsseele nach Rudolf Steiner.
- **[Telepathie](https://ubunti.jetzt/telepathie.html)**, **[Projektor](https://ubunti.jetzt/projektor.html)** (eine Human-Design-Chart-Seite), **[Hellsehen](https://ubunti.jetzt/hellsehen.html)** und **[Riesen](https://ubunti.jetzt/riesen.html)** (im Aufbau).
- **[Seinsfelder (Alpha)](https://ubunti.jetzt/Alpha%20Seinsfelder/seinsfelder-v2.html)**: Prototypen „Vom Sein ins Bewusstsein" mit Quellenlisten.
- **Musterkartierung**: universelle Muster in jedem Menschen werden digital sichtbar gemacht, in den Seinsfeldern, damit Menschen andere Handlungen wählen können. Das *Urmuster* ist der universelle Rahmen einer Überlebensstrategie; die *kreative Anpassung* ist ihr individueller Inhalt.
- Persönliche Werkzeuge für die Arbeit mit der eigenen Psyche sind im Aufbau.

## Angebote auf der Website

- **[Dein Weg mit Ubunti](https://ubunti.jetzt/start.html)**: Begleitung in Schritten (Kennenlernen von 30 Minuten, Erkundungsphase, intensive Begleitung, langfristige Begleitung).
- **Schwangerschaft · Verbindung** (DE) / **Pregnancy · Connection** (EN): Verbindung mit dem Kind in der Gebärmutter oder mit dem Wesen, das kommen will, Paket aus 3 Sitzungen nach einem Kennenlerngespräch von 15 Minuten.
- **Buchungssystem** (`/buchung/`): freie Zeiten aus dem Posteo-Kalender (CalDAV), Buchung mit Bestätigungsmail und iCal-Datei, Absage-Link, Erinnerungsmail, Ratenbegrenzung, anonymisierte IP-Adressen, Löschung vergangener Buchungen nach 30 Tagen.
- **Qualitätennetzwerk** (`netzwerk.ubunti.jetzt`): eine selbst geschriebene Weltkarte von Menschen und ihren Fähigkeiten, Filter nach Vorname, Ort und Fähigkeit, geheime persönliche Links, Avatar-Upload, Verwaltungsseite, DE und EN.
- **Telegram-Automatisierung**: Skripte, die wiederkehrende Beiträge als geplante Nachrichten einplanen, nach jedem Termin prüfen, ob Album und Text in der Gruppe stehen, und Fehler per Mail melden.

## Technik

- Statisches HTML, CSS und JavaScript, ohne Framework und ohne Build-Schritt.
- Buchungssystem und Qualitätennetzwerk: Python 3 als CGI, SQLite, smtplib, eigener CalDAV- und iCal-Code.
- Selbst gehostete Schriften (Playfair Display, DM Sans, Font Awesome regular) und selbst gehostete Skripte (Three.js, anime.js); keine Fremd-CDNs. Fremde Anfragen gibt es nur für die OpenStreetMap-Kacheln der Netzwerkkarte (mit selbst gezeichneter Ersatzkarte) und für die Ortssuche über Nominatim.
- Tests in Python für Buchung, Texte, Kalender-Vorrang, Netzwerk und Telegram-Einplanung.
- Auslieferung mit eigenen SFTP-Skripten: gepinnter Host-Schlüssel, frische IP-Prüfung, Sicherung vor jedem Upload, SHA-Vergleich nach dem Upload. Jeder Stand ist ein Git-Commit mit Tag.

## Kontakt

[ubunti.jetzt](https://ubunti.jetzt) · [@\_Ubunti\_ auf X](https://x.com/_Ubunti_) · Buchung: [ubunti.jetzt/buchung](https://ubunti.jetzt/buchung/)
