# Sudoku Studio 1.0.3

5. Dezember 2026

- Klassische Extrem-Rätsel werden nur noch übernommen, wenn die Technikspur vollständig abgeschlossen ist, eine fortgeschrittene Technik bestätigt wurde und genau eine Lösung existiert. Offene Technikspuren werden bei der Generierung übersprungen und bei der abschliessenden Rätselprüfung abgelehnt.
- Die bisherige Begrenzung auf 160 Versuche je Rätsel bleibt verbindlich. Die Meldung beim Erreichen des Limits zeigt den Fortschritt der betroffenen Gruppe und die Buchposition. Eine vorhandene geprüfte Sammlung bleibt exportierbar.
- Für klassische Extrem-Rätsel kennzeichnet das bestehende JSON-Feld `strictTechniqueTier` die jetzt verbindliche Einstufung. Das JSON-Schema bleibt Version 2.
- Der Service Worker verwendet für diese Version den Cache `sudoku-studio-v103`.

## Sudoku Studio 1.0.2

5. Dezember 2026

- Für das gemischte Buch sind 50 leichte, 60 mittlere, 60 schwere und 40 klassische Extrem-Rätsel voreingestellt. Triple und Samurai haben getrennt einstellbare Quoten für alle vier Stufen.
- Fünf Triple und fünf Samurai je Stufe sind voreingestellt. Für Schwer und Extrem wird ein anspruchsvolles Teilraster eingebettet. Die Stufe wird anschliessend am Gesamtraster geprüft. Die Vorgabendichte bleibt als alternative Auswahl verfügbar.
- Ergänzt wurden Naked Triples, Hidden Triples, Naked Quads, Hidden Quads, XYZ-Wing, W-Wing, Skyscraper, Two-String Kite und Simple Coloring. Offene klassische Technikspuren werden weiterhin ausdrücklich gekennzeichnet.
- Rätselüberschriften verwenden 12 pt Arial. Der KDP-Modus hält mindestens 7 pt für Rasterziffern und Lösungstitel ein. Druckrasterlinien werden nominal mit mindestens 1 pt gesetzt, um die 300-dpi-Rasterung zu berücksichtigen.
- Die zweite Buchseite enthält ein illustriertes klassisches Sudoku mit drei markierten Bereichen und einer kurzen Erklärung je Bereich. Die voreingestellte KDP-Einleitung umfasst zwei Seiten.
- Vorgabezellen in Lösungen verwenden standardmässig `#D9D9D9`. `#E8E8E8`, `#E5E5E5` und die weiteren bisherigen Auswahlmöglichkeiten bleiben verfügbar.
- Das JSON-Schema bleibt bei Version 2. Bei neuen Datensätzen kommen die gewünschte Technikstufe und das Kennzeichen für eine verbindliche Technikquote hinzu. SHA-256 und die PDF-Seitenzuordnung bleiben erhalten.
- Der Service Worker verwendet einen neuen Cache. Alte Studio-Caches werden beim Aktivieren der neuen Version entfernt.
