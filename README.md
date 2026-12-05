# Sudoku Studio 1.0.3

ZIP entpacken und `index.html` öffnen. Die App läuft lokal im Browser. Für die Offline-Installation per Service Worker ist HTTPS oder localhost erforderlich.

## Buch mit 250 Rätseln

1. «Gemischtes Buch» aktivieren. Die klassischen Mengen sind 50 / 60 / 60 / 40.
2. Triple und Samurai nach Lösungstechniken auswählen. Pro Typ sind 5 / 5 / 5 / 5 voreingestellt und individuell änderbar. Für feste Mengen nach Vorgabendichte die Technikquoten deaktivieren.
3. Für das KDP-Innenteil «KDP-Buchmodus» sowie Titelseite und Anleitung aktivieren. Bei 5.5 × 8.5 Zoll umfasst das Standardbuch 194 Seiten. Die erste Rätselseite ist Seite 3.
4. Zuerst das PDF herunterladen. Anschliessend das JSON exportieren. Unter `pdf.sha256` steht die Prüfsumme der letzten erfolgreich exportierten PDF-Datei. Unter `pdf.pageMap` stehen deren Seiten und Rätselnummern. Falls der Browser keine sichere Kryptografie bereitstellt, bleibt der Hash leer.

## Einstufung

Leicht verwendet Naked Singles. Mittel verwendet zusätzlich Hidden Singles. Schwer umfasst die anderen bisherigen Grundtechniken wie Paare und Block-Linien-Interaktionen. Extrem ist bei abgeschlossener Technikspur die Stufe für fortgeschrittene Verfahren. Im klassischen Modus Extrem und bei Multi-Quoten für Extrem werden ausschliesslich eindeutige Rätsel mit vollständigem logischem Lösungsweg und bestätigter Technikstufe 3 übernommen. Offene Technikspuren werden verworfen, auch wenn das Rätsel eindeutig lösbar ist.

Bei Triple und Samurai im Quotenmodus müssen die Technikspur vollständig und die gemessene Stufe gleich der Wunschstufe sein. Die Dichte beeinflusst nur die Erzeugung. Pro Buchrätsel gelten maximal 160 Erzeugungsversuche. Beim Erreichen des Limits zeigt die App erreichte und gewünschte Anzahl der betroffenen Gruppe. Eine bereits erzeugte Sammlung bleibt erhalten. Verteilung anpassen oder den Dichtemodus wählen, wenn eine seltene Kombination nicht zustande kommt.

## Ausgabe

Rätselüberschriften verwenden 12 pt Arial im Druckmassstab. Lösungstitel sind separat einstellbar. Ausgangsziffern und Ergänzungen bleiben schwarz, Ergänzungszellen weiss. `#D9D9D9` ist die voreingestellte Hinterlegung der Ausgangszellen. Die bisherigen Farben sowie `#E5E5E5` stehen zur Wahl. Beim Aktualisieren einer installierten App alle Tabs der alten Version schliessen und neu öffnen, damit der neue Service Worker den Cache übernimmt.

[Amazon KDP · Paperback Submission Guidelines](https://kdp.amazon.com/en_US/help/topic/G201857950)
