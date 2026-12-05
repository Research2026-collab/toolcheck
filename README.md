# ToolCheck Inklusion · Projektwebsite

Statische Website des Projekts ToolCheck Inklusion der Katholischen Erwachsenenbildung Rheinland-Pfalz. Die Seite informiert über das Projekt und bietet die Infoblätter in Einfacher Sprache als PDF und Word-Datei zum Download an.

## Inhalt des Ordners

| Datei oder Ordner | Zweck |
|---|---|
| `index.html` | die komplette Website in einer Datei |
| `barrierefreiheit.html` | Erklärung zur Barrierefreiheit |
| `downloads/` | alle Infoblätter als PDF und als Word-Datei |
| `assets/` | Bilder, Logos und Schrift |
| `favicon.svg` | Symbol im Browser-Tab |

Die Seite braucht keinen Server, keine Datenbank und kein Build-Programm. Die Schrift „Atkinson Hyperlegible“ liegt in `assets/fonts/` und wird vom eigenen Webspace geladen (SIL Open Font License, siehe `assets/fonts/OFL.txt`).

## Auf GitHub Pages veröffentlichen

1. Im Repository `Research2026-collab/toolcheck` alle Dateien dieses Ordners hochladen („Add file“ → „Upload files“), den Ordner `downloads` eingeschlossen. Die bisherige `index.html` (Anmeldeformular) wird dabei ersetzt; sie bleibt in der Versionsgeschichte erhalten.
2. Unter „Settings“ → „Pages“ als Quelle „Deploy from a branch“, Branch `main`, Ordner `/ (root)` wählen.
3. Nach etwa einer Minute ist die Seite erreichbar unter `https://research2026-collab.github.io/toolcheck/`.

## Ein neues Infoblatt ergänzen

1. PDF und Word-Datei mit gleichem Namen in `downloads/` legen, zum Beispiel `Infoblatt_Rechnen_Einfache_Sprache.pdf` und `.docx`.
2. In `index.html` im Bereich `id="ready"` einen vorhandenen Block `<article class="sheet">` kopieren und Titel, Text, Seitenzahl, Symbol, Dateinamen und Dateigrößen anpassen.
3. Die Anzahl der Infoblätter im Einleitungssatz des Bereichs ändern.

Jeder neue Beschreibungstext braucht eine Fassung in Einfacher Sprache im Attribut `data-leicht` des Absatzes. Das gilt auch für den geänderten Einleitungssatz.

Verfügbare Symbole: `share`, `shield`, `chat`, `heart`, `mic`, `wallet`, `speaker`, `text`, `calc`, `globe`, `puzzle`.

## Später auf einen anderen Server umziehen

Den ganzen Ordner unverändert auf den neuen Webspace kopieren, zum Beispiel per FTP in ein Unterverzeichnis der KEB-Website. Alle Links in der Seite sind relativ, es muss nichts angepasst werden. Auf GitHub kann danach unter „Settings“ → „Pages“ eine Weiterleitung eingerichtet oder das Repository archiviert werden.

## Barrierefreiheit

Die Seiten wurden automatisch nach WCAG 2.1 AA geprüft (axe-core, hell und dunkel, Desktop und Smartphone). Die Erklärung steht in `barrierefreiheit.html`. Meldungen gehen an Elisabeth Vanderheiden (ev@keb-rheinland-pfalz.de). Die Adresse steht dort in beiden Sprachfassungen. Eine Stichprobe der PDF-Dateien hat die maschinelle Prüfung mit axesCheck bestanden (5. Dezember 2026). Offen sind die Prüfung der übrigen Dateien und die Prüfung von Hand nach PDF/UA.

Beim Ändern eines Infoblatts die Überschriftenformate beibehalten und das PDF mit Dokumentstrukturtags exportieren. Die nachträgliche Bereinigung der Gestaltungstabellen und die ergänzten Metadaten (Titel, Sprache, PDF/UA-Kennung) gehen bei einem neuen Export verloren.

## Lizenz

Die Infoblätter stehen unter CC BY-NC-SA 4.0. Gefördert vom Ministerium für Wissenschaft, Weiterbildung und Gesundheit Rheinland-Pfalz.
