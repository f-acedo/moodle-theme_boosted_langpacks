# Boosted auf Deutsch

**Boosted: ein Moodle-Design, das jeder Website in wenigen Minuten ein eigenes Aussehen gibt**

[English](https://github.com/f-acedo/moodle-theme_boosted/blob/main/readme.md) · [Español](../es/README.md) · [Català](../ca/README.md) · [Français](../fr/README.md) · [Italiano](../it/README.md) · [Português (Brasil)](../pt_br/README.md) · **Deutsch**

Boosted ist ein Design für Moodle 4.4 und 4.5 auf der Basis von Boost.

## Mitwirkende

2022-2025 koditik dev team<br>
2026-2027 Fernando Acedo

## Beschreibung

Farben, Schriften, Kopfzeile, Fußzeile, Anmeldeseite und Startseite der Moodle-Website lassen sich einfach in den Einstellungen des Designs ändern, ohne zusätzliche Plugins.

## Funktionen

### Allgemein

Zwei Stile stehen zur Auswahl. Die Seitenbreite ist einstellbar (50 % bis 100 %). Ein eigenes Favicon und ein Hintergrundbild für die gesamte Website können hinzugefügt werden. Ausgenommen ist die Anmeldeseite, die ein eigenes Bild haben kann. Auf Bildschirmen mit weniger als 768 px Breite werden keine Hintergrundbilder angezeigt.

### Kopfzeile und Fußzeile

Die Farben von Kopfzeile und Fußzeile können geändert werden. Die Fußzeile kann bis zu vier Blöcke, Social-Media-Icons und eine Fußnote enthalten.

### Farben

Markenfarbe, Hintergrundfarbe der Seite und die Farben für die Barrierefreiheit (Fokusrahmen und ausgewählter Text) können geändert werden.

### Schriften

Schriften und Farben für Inhalt und Überschriften sowie die Grundgröße des Textes sind einstellbar. Enthaltene Schriften: Lato, Lexend Deca, Montserrat, Noto Sans, Open Sans, Oswald, PT Sans, Poppins, Raleway, Roboto und Source Sans Pro.

### Anmeldeseite

Ein Hintergrundbild kann hinzugefügt und das Anmeldefeld links, zentriert oder rechts platziert werden.

### Startseite

Möglich sind ein Bannerbild mit Text und Button sowie bis zu vier Informationsblöcke mit beliebigen HTML-Inhalten: Icons, Bilder, Videos... Kurslisten werden als Karten angezeigt.

### Eigener Code

In den Einstellungen des Designs kann eigener SCSS-/CSS-Code hinzugefügt werden. Der Tab „Stile“ zeigt Beispiele für Überschriften, Buttons und Farben mit den aktuellen Stilen des Designs.

## Versionsverlauf

- 1.0.0 Erste Version für Moodle 4.0 und höher.
- 1.1.0 Kleinere Probleme behoben. Beschreibungen der Einstellungen verbessert. Kompatibel mit Moodle 4.2.
- 1.2.0 Problem auf der Seite des Berichtgenerators und weitere kleinere Probleme behoben. Beschreibungen der Einstellungen verbessert. Spanisches Sprachpaket hinzugefügt.
- 1.3.0 Kompatibel mit Moodle 4.3.
- 1.5.0 Kompatibel mit Moodle 4.4 und 4.5.

## Voraussetzungen

- Moodle 4.4 oder 4.5
- Boost
- PHP 8.1 bis 8.3

## Installation des Designs

1. *Website-Administration > Plugins > Plugin installieren* öffnen und die ZIP-Datei hochladen.
2. *Website-Administration > Darstellung > Designs* öffnen und Boosted auswählen.
3. Die Einstellungen von Boosted öffnen und das Design anpassen.

Für die manuelle Installation die Datei im Ordner `theme` von Moodle entpacken, sodass das Design in `theme/boosted` liegt, und *Website-Administration > Systemnachrichten* öffnen.

## Installation der deutschen Sprache

Boosted enthält nur Englisch. Seit Version 1.5.0 gibt es die anderen Sprachen als separate Sprachpakete in [diesem Repository](https://github.com/f-acedo/moodle-theme_boosted_langpacks).

1. Die Sprache in Moodle installieren, falls sie noch fehlt: *Website-Administration > Sprache > Sprachpakete*.
2. Den Ordner `de` nach `theme/boosted/lang/` in Moodle kopieren, sodass die Datei unter `theme/boosted/lang/de/theme_boosted.php` liegt.
3. Alle Caches löschen: *Website-Administration > Entwicklung > Alle Caches löschen*.

Wenn eine Aktualisierung des Designs dessen Ordner ersetzt, muss der Sprachordner erneut kopiert werden.

## Aktualisierung

Die Einstellungen bleiben erhalten. Nach der Aktualisierung auf Version 1.5.0:

- Informationsblöcke über der eingestellten Anzahl werden nicht mehr angezeigt, auch wenn sie Inhalt haben.
- Navigationspfad, Kopfbereiche der Aktivitäten und der Button zum Bearbeiten verhalten sich wie in Boost.

## Fehler melden

Fehler im Design und in der Übersetzung können hier gemeldet werden:<br>
https://github.com/f-acedo/moodle-theme_boosted/issues

## Neue Versionen

Die neuesten Versionen gibt es in unserem Repository:<br>
https://github.com/f-acedo/moodle-theme_boosted

## Anpassungen

Für Änderungen an den Stilen sind die SCSS-Felder im Tab „Erweitert“ vorgesehen: Sie bleiben bei einer Aktualisierung des Designs erhalten. Die Dateien des Designs sollten nicht direkt bearbeitet werden, weil Aktualisierungen sie überschreiben.

## Lizenzen

### Boosted

GPL v3 (GNU General Public License) - https://www.gnu.org/licenses/gpl-3.0.html

### Font Awesome

Boosted verwendet die in Moodle enthaltene Version von Font Awesome und bringt keine eigene Kopie mit.

### Google-Schriften

- Roboto: Apache License 2.0 - https://www.apache.org/licenses/LICENSE-2.0
- Alle anderen Schriften: SIL Open Font License 1.1 - https://openfontlicense.org/open-font-license-official-text/
