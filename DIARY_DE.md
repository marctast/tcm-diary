# Entwicklertagebuch: Track Cycling Manager (TCM)

[Zurück zur Übersicht (README)](README.md) | [English Version (DIARY_EN.md)](DIARY_EN.md)

Dieses Tagebuch zeichnet die wichtigsten Entwicklungsstufen des **Track Cycling Manager (TCM)** nach – von den ersten Entwürfen im Januar 2026 bis zur heutigen Plattform. Reine Fehlerbehebungen und technische Interna sind bewusst weggelassen; im Fokus stehen die großen Funktionssprünge und Praxiserfahrungen.

---

## Generation 1: Von der ersten Idee zur produktiven Plattform (`DM Bahn` / *Spurtlinie*)

### Januar 2026 — Projektstart & erster Prototyp (noch ohne Git)
- **Der Anfang:** Entwicklung des ersten Prototyps für eine digitale Melde- und Startlistenverwaltung im Bahnradsport – damals noch ganz ohne Versionsverwaltung.
- **Ziel:** Papierlisten und manuelle Tabellen im Meldebüro durch einen klaren, verlässlichen digitalen Ablauf ersetzen.

### 20. Mai 2026 — Neustart mit Git & modernem Fundament
- **Saubere Basis:** Umstieg auf Git zur nachvollziehbaren Versionsverwaltung aller Änderungen.
- **Neues Design (*Daylight Precision*):** Klare, kontraststarke Oberfläche für lange Wettkampftage sowie ein vereinheitlichter CSV-Import für Meldelisten.

![CSV-Import Startansicht](Screenshots/gen1/import-start.png)

<details>
<summary>📸 Weitere Screenshots anzeigen (1)</summary>

![CSV-Import Vorschau mit Datensatzprüfung](Screenshots/gen1/import-vorschau.png)

</details>

### 31. Mai – 16. Juni 2026 — Benutzerverwaltung, Audit-Protokoll & Datenschutz
- **Rollen & Komfort:** Einführung einer erweiterten Benutzerverwaltung mit klarer Rollen-Weiterleitung, Passwort-Zurücksetzen per E-Mail, einem Admin-Cockpit und einer vollständig mobilfähigen Ansicht mit Hell-/Dunkelmodus.
- **Nachvollziehbarkeit (Audit Trail):** Jede wichtige Änderung an Meldungen und Events wird protokolliert – inklusive druckfertigem PDF-Export.
- **Datenschutz & Team-Unterstützung:** Eigene DSGVO-Datenschutzseite, ein geschützter Download-Bereich sowie erste Schritt-für-Schritt-Anleitungen für Bundestrainer und Meldebüro.

![Audit-Protokoll mit Filterfunktionen und PDF-Export](Screenshots/gen1/audit.png)

<details>
<summary>📸 Weitere Screenshots anzeigen (3)</summary>

![Benutzerübersicht mit Rollen und Status](Screenshots/gen1/benutzer-uebersicht.png)

![Benutzerdetails – Stammdaten und Rolle](Screenshots/gen1/benutzer-detail-1.png)

![Benutzerdetails – Berechtigungen für Landesverbände, Vereine und Einzelsportler](Screenshots/gen1/benutzer-detail-2.png)

</details>

### 22. – 26. Juli 2026 — 🏁 Realtest #1: Deutsche Meisterschaft Bahn (Büttgen, NRW)
- **Erster Härtetest im Live-Betrieb:** Fünf Tage voller Einsatz bei den Deutschen Meisterschaften auf der Bahn in Büttgen.
- **Ergebnis:** Das System lief komplett fehlerfrei. Der Praxiseinsatz lieferte viel positives Feedback und wertvolle, konstruktive Ideen aus dem echten Wettkampf-Alltag.

### 28. – 29. August 2026 — 🏁 Realtest #2: Internationales Meeting für Sprint & Omnium (Dudenhofen, RLP)
- **Zweiter großer Realtest:** Einsatz auf internationaler Bühne beim Meeting in Dudenhofen.
- **Ergebnis:** Erneut ein reibungsloser, fehlerfreier Ablauf – verbunden mit weiterem Praxis-Feedback für den nächsten großen Entwicklungssprung.

### 8. September 2026 — Praxis-Feedback umgesetzt
- **Neue Wettkampfformen:** Unterstützung für Vorläufe/Heats (z. B. im Keirin) und erweiterte Sportlersuche nach Landesverband.
- **Bessere Kommunikation & Fristen:** Einführung von Smartphone-Push-Benachrichtigungen, Kalender-Abo für Meldefristen, einem Ankündigungs-System (MOTD) und einem intelligenten Fristen-Schutz.
- **Überarbeitete Nutzerverwaltung:** Neues Profil-Modal mit Multi-Rollen-Auswahl und Kontostatus.

### 30. September – 1. Oktober 2026 — Sprung zur Multi-Veranstaltungs-Plattform & UCI-Radar
- **Mehrere Veranstaltungen parallel:** Einführung eines Foyer-Startbildschirms und eines schnellen Veranstaltungswechslers – die Anwendung wächst von einem Einzel-Event-Tool zu einer Plattform für ganze Saisons.
- **Zentrale Sportler-Stammdaten:** Einheitlicher Sportlerkatalog mit automatischem jährlichen Klassenwechsel (inklusive U23-Unterstützung) und Altersklassen-Prüfung.
- **UCI-Weltranglisten-Integration (UCI-Radar):** Direkte Einbindung der offiziellen UCI-Weltranglisten inklusive automatischer Setzung der Startlisten nach Bahnradsport-Regeln.

![Foyer-Startbildschirm zur Veranstaltungsauswahl](Screenshots/gen1/foyer.png)

<details>
<summary>📸 Weitere Screenshots anzeigen (3)</summary>

![Multi-Veranstaltungs-Übersicht im Admin-Bereich](Screenshots/gen1/multi-plattform.png)

![Startliste setzen mit UCI-Weltranglisten-Integration](Screenshots/gen1/starter-setzen.png)

![UCI-Weltranglisten-Radar](Screenshots/gen1/uci-radar.png)

</details>

### 5. – 19. Oktober 2026 — Design-Modernisierung, Meeting-Cockpit & Markenauftritt
- **Visuelles Facelift:** Einheitliches, modernes Design über alle Bereiche hinweg (Admin-Dashboard, Meldebüro, öffentliche Ansicht, Audit-Log und Foyer).
- **Meeting-Cockpit:** Fokussierte Startübersicht mit offenen Aufgaben pro Veranstaltung sowie automatischer Archivierung vergangener Meetings.
- **Markenauftritt:** Einführung des offiziellen Logos und Erscheinungsbildes (*Bahnsprinter Edition*).

### 14. – 24. November 2026 — Swiss-Timing-Export, Betreuer-Verwaltung & Release v1.0.0
- **Swiss Timing:** Eigener Export-Bereich zur direkten Übergabe sauberer Startlisten an die Zeitnahme.
- **Betreuer- & Delegator-Verwaltung:** Flexiblere Zuordnung von Betreuern und Teams direkt über das Foyer.
- **Abschluss von Generation 1:** Umfassende Sicherheits-Härtung und offizielles **Release v1.0.0** am 24. November 2026.

![Swiss-Timing-Export mit Race-Code-Konfiguration](Screenshots/gen1/swiss-timing-export.png)

---

## Generation 2: Track Cycling Manager — TCM (ab Ende November 2026)

Auf Basis aller Erfahrungen aus Büttgen, Dudenhofen und Generation 1 entsteht ab Ende November 2026 der **Track Cycling Manager (TCM)** als rundum erneuerte zweite Generation – modular, durchgängig vom Schalter bis zur Startlinie.

### 28. November 2026 — Neues Fundament, Onboarding & Wettbewerbs-Logik
- **Meilenstein 1:** Frisches Fundament für Veranstaltungs- und Starterverwaltung.
- **Onboarding (Schalter):** Schnelle Anmeldung und Freischaltung inklusive QR-Scanner und Landesverbands-Auswahl.
- **Wettbewerbe & Meldungen:** Unterstützung für Wettbewerbe mit Mehrfachklassen, flexiblen Wertungsmodi, Datumsschutz sowie sauberer Einzel- und Team-Meldelogik inklusive Finalisierung und Abmeldung.

![Onboarding-Schalter mit QR-Scanner und Landesverbands-Auswahl](Screenshots/gen2/onboarding.png)

<details>
<summary>📸 Weitere Screenshots anzeigen (1)</summary>

![Wettbewerb anlegen und bearbeiten mit Mehrfachklassen und Wertungsmodus](Screenshots/gen2/anlage-wettbewerb.png)

</details>

### 29. November 2026 — UCI-Abgleich, 3-Stufen-Setzung & Live-Countdown
- **Intelligente Startaufstellung:** Direkter UCI-Abgleich und eine 3-stufige Setzung per Drag & Drop.
- **Klare Rollen & Fristen:** Saubere Trennung der Aufgabenbereiche und ein Live-Countdown für laufende Meldefristen.

![Startliste setzen mit UCI-Abgleich und Jury-Hinweisen](Screenshots/gen2/startliste-setzen.png)

### 30. November 2026 — Kompletter Bahnwettkampf-Ablauf (Checkpoints)
Innerhalb eines großen Entwicklungsspurts wächst der TCM zu einer durchgängigen Komplettlösung für den gesamten Renntag:
- **Startaufstellung & Spezialdisziplinen:** Durchgängige Unterstützung für Teams, Madison und Nachmeldungen.
- **Stammdaten & UCI-Radar:** Zentrale Stammdaten-Verwaltung und integriertes UCI-Radar in der neuen Architektur.
- **Export-Suite:** Einheitliche Exporte für Meldelisten, Startlisten und Swiss Timing inklusive Druckansicht.
- **Fristen & Benachrichtigungen:** Aktive Fristen-Warnungen, Browser-Benachrichtigungen und Kalender-Abo (`.ics`).
- **Radkontrolle (Parc Fermé):** Eigener Bereich für die technische Kontrolle mit Team-Karten, Ersatzfahrer-Regel und aktuellem Startlisten-Status.
- **Startkontrolle (Startlinie):** Direkte Unterstützung an der Startlinie mit 2-Stufen-Fehlstart-Logik, digitaler Auslosung und aktuellem Rad-Status.

![Radkontrolle (Parc Fermé) vor dem Wettbewerb](Screenshots/gen2/radkontrolle.png)

<details>
<summary>📸 Weitere Screenshots anzeigen (3)</summary>

![Startkontrolle direkt an der Startlinie](Screenshots/gen2/startkontrolle.png)

![Digitale Startplatz-Auslosung für Sprint & Keirin (Start)](Screenshots/gen2/auslosung-startplatz-1.png)

![Digitale Startplatz-Auslosung mit zugewiesenen Plätzen](Screenshots/gen2/auslosung-startplatz-2.png)

</details>

### 8. Dezember 2026 — Live-Mitteilungen, Jury & Strafen, Ergebnisse & Qualifikation
- **Mitteilungen (MOTD):** Live-Pop-up-Nachrichten für alle Beteiligten mit zentraler Verwaltung und Lesebestätigung.
- **Jury & Strafen:** Eigener Bereich für das Kampfgericht mit 37-Punkte-Strafenkatalog, UCI-ID-Zuordnung, Vererbungs-Logik und schneller Lauf-Suche.
- **Ergebnisse & Qualifikation:** Vollständige Ergebnis- und Qualifikations-Verwaltung mit chronologischer Runden-Übersicht, korrekter IRM-Reihenfolge sowie laufbezogener Rad- und Startkontrolle.

![Ergebnisse und Qualifikation mit chronologischem Runden-Verlauf](Screenshots/gen2/ergebnis.png)

<details>
<summary>📸 Weitere Screenshots anzeigen (3)</summary>

![Mitteilungen (MOTD) zentral verwalten](Screenshots/gen2/motd.png)

![Jury-Entscheidung und Strafe erfassen](Screenshots/gen2/strafen-erfassen.png)

![Übersicht der erfassten Strafen](Screenshots/gen2/strafen-uebersicht.png)

</details>

### 16. Dezember 2026 — Zeitfahren & Verfolgung, Live-Ergebnisse & Jury-Erweiterungen
- **Zeitfahren & Verfolgung:** Neue Unterstützung für Zeitfahr- und Verfolgungsdisziplinen mit Live-Ergebnissen, Distanzrechner und sauberer Behandlung von Zeitgleichheit.
- **Jury & Rennleitung:** Tagesexport für erfasste Strafen, übersichtliche Karten-Badges, automatische Disqualifikation (Auto-DSQ) und Ergebnissperre für amtlich freigegebene Läufe.

![Zeitfahren-Ergebnis mit Zeitgleichheit, Geschwindigkeitsberechnung und Ergebnissperre](Screenshots/gen2/zeitfahren.png)

### 17. Dezember 2026 — UCI-Sprint-Turnier & Live-Turnierbaum
- **UCI-Sprint-Turnier:** Vollständige Turnier-Logik für Sprint-Wettbewerbe inklusive interaktivem Live-Turnierbaum und übersichtlicher Runden-Seitenleiste.
- **Echtzeit-Kontrolle:** Direkt angebundene Echtzeit-Rad- und Startkontrolle für die einzelnen Turnierrunden.

![UCI-Sprint Live-Turnierbaum mit Runden-Übersicht und Best-of-3-Wertung](Screenshots/gen2/sprint-turnierbaum.png)

<details>
<summary>📸 Weitere Screenshots anzeigen (1)</summary>

![Sprint-Laufergebnis im Finale mit Entscheidungsserie und Freigabe-Status](Screenshots/gen2/sprint-lauf-ergebnis.png)

</details>
