# TASKS.md — Projektphasen und Aufgaben

## Aktuelle Phase

**Phase 27: Optionale OpenRouter-Berichtsnachbearbeitung** 🔨 — Die Funktion bleibt ohne private Modell-/Key-Konfiguration deaktiviert; private ZDR-/Budget- und Gerätetests sind offen. Der zusätzlich beauftragte Schul-Ausbauplan für Phasen 28–33 ist implementiert und lokal verifiziert (Analyze 0 Issues, Tests bestanden, Debug-APK gebaut). Phase 19 (Release-QA auf echtem Android-Gerät) bleibt separat offen.

---

## (Abgeschlossene Phasen archiviert)

Der Abschnitt dieser Stelle steht unverändert in `docs/archiv/TASKS-abgeschlossene-phasen.md`.

---

## Phase 13: Robustheit und Release-Härtung 🔨

- [x] App-Startfehler sichtbar behandeln und ohne Datenlöschung erneut versuchen
- [x] Tageswechsel nach Resume in Heute- und Wochenansicht aktualisieren; offene Eingaben schützen
- [x] Notification-Taps bei laufender App und Kaltstart zuverlässig zum Heute-Tab leiten
- [x] Reminder-Plan normalisieren, auf 7 Uhrzeiten begrenzen und eindeutige IDs verwenden
- [x] Folgeerinnerung ehrlich formulieren und Mitternachtswechsel korrekt planen
- [x] Reminder-Speicherung und nativen Zeitplan bei Fehlern zurückrollen
- [x] Benachrichtigungsberechtigung nach Rückkehr aus Android-Einstellungen neu prüfen
- [x] Fehlgeschlagene SharedPreferences-Schreibvorgänge sichtbar machen
- [x] Hive-Dateien nach „Alle Daten löschen“ komprimieren
- [x] Android-Backup und Gerätetransfer für lokale App-Daten deaktivieren
- [x] Eindeutige Application ID und optionale lokale Release-Signierung konfigurieren
- [x] CI um Debug-APK-Build erweitern
- [x] `flutter analyze` — 0 Issues
- [x] `flutter test` — 145/145 bestanden
- [x] `flutter build apk --debug` mit NDK 27 — erfolgreich
- [x] Release-Build ohne Keystore ist unsigniert und nicht mit Debug-Key signiert
- [ ] Manueller Android-Gerätetest nach `docs/QA_REMINDER_CHECKLIST.md`
- [x] Release-Keystore lokal erstellen und signierten Release-Build prüfen

---

## Nächste Schritte: priorisierte Abarbeitung offener Issues #29–#49

Diese Reihenfolge ist bewusst nicht nach Issue-Nummern sortiert. Einige Issues hängen technisch voneinander ab. Vor allem darf der Tätigkeitskatalog nicht stark erweitert werden, bevor die UI und der `TodayScreen` dafür vorbereitet sind. Sonst entsteht nur eine größere Button-Tapete mit mehr Wartungsrisiko.

Detaillierter Umsetzungsplan mit Größenklasse, Risiko, Mindestumfang und „nicht akzeptabel“-Grenzen: [`docs/ISSUE_EXECUTION_PLAN.md`](docs/ISSUE_EXECUTION_PLAN.md)

### Phase 14: Dokumentations- und Datenmodell-Basis absichern

Ziel: Erst die Grundlagen korrigieren, damit Agenten und spätere Änderungen nicht gegen falsche Dokumentation oder fragile Persistenz arbeiten.

- [x] #43 `DATA_MODEL.md`: `TrainingOccupation`-Widerspruch korrigiert.
- [x] #44 `UI_UX_SPEC.md`: zweispaltige Bereichsauswahl dokumentiert.
- [x] #42 App-Version: Konstante + Test gegen `pubspec.yaml`; Strategie dokumentiert.
- [x] #48 Enum-/Hive-Persistenz: `LazyBox` + per-Entry-Fehlerhandling + Integrationstest.
- [x] #38 Ausbildungsjahr: Validierung zentral + Widget-Test für Profilbearbeitung mit Berufsänderung.
- [x] `flutter analyze` — 0 Issues
- [x] `flutter test` — 170/170 bestanden

### Phase 15: Heute-Screen entlasten, bevor neue UI-Features dazukommen

Ziel: Struktur schaffen, bevor weitere Tätigkeiten-, Such- und Berichtsfunktionen eingebaut werden. Ohne diese Phase wird jede spätere Änderung unnötig riskant.

- [x] #47 `TodayScreen` in kleinere wartbare Widgets/Dateien zerlegt.
- [x] Extraktion ohne Verhaltensänderung: `DayStatusCard`, `SaveBar`, `AreaGrid`, `DayTypeSelector`, `SpecialFlagsAndNoteSection`, `ActivitySection`-Widgets in `widgets/`-Unterordner.
- [x] Bestehende Widget-Tests unverändert grün (170/170).
- [x] `flutter analyze` — 0 Issues
- [x] `flutter test` — 170/170 bestanden

### Phase 16: Tagesbericht fachlich und sichtbar verbessern

Ziel: Erst Textqualität verbessern, dann die prominente UI-Karte einbauen. Eine schöne Karte mit schwachem Text wäre nur hübsch verpackter Mittelmaß-Kram.

- [x] #40 Tagesbericht-Generator: Besonderheiten und Notizen nach Tagtyp differenziert (Betrieb vs. Berufsschule).
- [x] #35 Tagesbericht-Generator: datumsbasierte Satzmuster-Variation; Berufsschule 3+ mit 3 Alternativen.
- [x] #49 Tagesbericht als prominente Berichtskarte im Heute-Screen; Bottom-Sheet-Preview entfernt.
- [x] Bestehenden Bottom-Sheet-Preview-Flow entfernt; durch Berichtskarte ersetzt.
- [x] Unit-Tests für Generator-Kombinationen erweitert (7 neue Berufsschule-Flag-Tests + 5 Datumsvarianten-Tests).
- [x] Widget-Tests für Berichtskarte (erscheint, Status, Kopieren) ergänzt.
- [x] `flutter analyze` — 0 Issues
- [x] `flutter test` — 184/184 bestanden

### Phase 17: Tätigkeitskatalog und Tätigkeiten-UI skalierbar machen ✅

Bereits in früheren Phasen implementiert; Phase-17-Einträge waren stale.

- [x] #30 Tätigkeiten-UI: Häufig genutzt, Suche, Auswahlchips (in `today_screen.dart` / `activity_section.dart`)
- [x] #31 Untergruppen via `activitySubcategories.dart` und `ActivityGroup`-Widget
- [x] #41 Eigene Tätigkeiten gegen normalisierte Duplikate prüfen (Fehlermeldung mit Konfliktnamen: s. Robustheitskorrekturen)
- [x] #29 Tätigkeitskatalog: 132 stabile IDs, davon 123 auswählbare Lagerlogistik-Tätigkeiten
- [x] #32 EDV-, Scanner- und Warenwirtschafts-Tätigkeiten
- [x] #34 Qualität, Ordnung und 5S
- [x] #33 Unterweisung punktuell über Tätigkeiten/Besonderheiten
- [x] #36 Ausbildungsjahr-Priorisierung als weiche Empfehlung

### Berufsspezifisches Ausbildungsprofil Verkäufer/in ✅

- [x] Zentrale `OccupationRegistry` für Berufe, Bereiche, Kategorien und Empfehlungen
- [x] Verkäuferprofil mit Ausbildungsjahren 1 und 2 sowie vier Wahlqualifikationen
- [x] Additiver Verkäuferkatalog mit 138 stabilen `verkauf_*`-IDs; Lager-IDs und Hive-TypeIDs unverändert
- [x] Verkäufer-spezifische Bereiche, Berufsschulthemen nach Jahr und Wahlqualifikations-Empfehlungen
- [x] Historische Einträge und eigene Tätigkeiten bleiben über ihre IDs auflösbar
- [x] JSON-Export um die Wahlqualifikation ergänzt
- [x] Verkäufer-Picker, Profilpersistenz und Berichtsgenerator getestet
- [x] Optionale Verkäufer-Abteilung/Warengruppe im Tagesfluss, Hive, Bericht und Export ergänzt
- [x] Wahlqualifikation im Tätigkeits-Picker als weiche Empfehlung sichtbar gemacht
- [x] Verkäufer-spezifische Berichtstexte und Android-UI-Regressionstests ergänzt
- [x] `flutter analyze` — 0 Issues; vollständiger Testlauf — 320 Tests bestanden

### Phase 18: Reminder-/Alltagskomfort und lokale Sicherung ✅ (Export erledigt; Import bewusst offen)

- [x] #45 Notification-Initialisierungsfehler sichtbar — in `profile_screen.dart`
- [x] #46 SnackBar „Eintrag fehlt” mit direkter Aktion — in `today_screen.dart`
- [x] #39 JSON-Export via System-Share-Sheet implementiert (`export_service.dart`, Commit 352c8f6)
- [ ] #39 Import: Produktentscheidung offen — erst implementieren, wenn Scope entschieden
- [ ] Export/Import nur lokal und einfach halten; keine Cloud, kein Account, kein PDF-Overhead.

### Phase 19: Release-QA auf echtem Android-Gerät

Ziel: Erst nach den obigen Änderungen ernsthaft testen. Vorher ist ein kompletter manueller Release-Test nur Beschäftigungstherapie, weil danach ohnehin wieder UI und Datenmodell verändert werden.

- [ ] #37 Manuellen Android-Release-QA-Durchlauf dokumentieren und durchführen.
- [ ] Offene manuelle Tests aus Phase 8–13 zusammenführen.
- [ ] Installation, App-Start, Tagesbericht, Woche, Vorlagen, Profil, Reminder, Theme-Persistenz und Datenlöschung prüfen.
- [ ] Verkäuferprofil: Abteilung/Warengruppe, Wahlqualifikations-Empfehlungen, Verkäufer-Berichte und Export prüfen.
- [ ] Signierte Release-APK auf echtem Android-Gerät testen.
- [ ] Ergebnis in QA-Dokumentation festhalten.

### Harte Arbeitsregel für die nächsten Phasen

- Pro Phase möglichst kleine PRs/Commits statt einem Riesenumbau.
- Nach jeder Phase mindestens `flutter analyze` und `flutter test`.
- Bei UI-Änderungen Screenshots/Golden-Referenzen prüfen.
- Keine neuen Features einbauen, die nicht durch ein Issue gedeckt sind.
- Keine KI/API/PDF/Cloud-Funktion einschleppen, außer der explizit freigegebenen, optionalen OpenRouter-Berichtsnachbearbeitung über ihre dokumentierte Servicegrenze.

---

## (Abgeschlossene Phasen archiviert)

Der Abschnitt dieser Stelle steht unverändert in `docs/archiv/TASKS-abgeschlossene-phasen.md`.

---

## Phase 24: UX-Upgrade 🔨

### Phase 24a: Sektions-Trenner im Heute-Screen ✅

- [x] Neues `AppSectionDivider`-Widget in `lib/shared/widgets/app_ui.dart` erstellt
- [x] Dezente visuelle Trenner zwischen Hauptsektionen in `today_screen.dart` eingefügt
- [x] Trenner zwischen: Tagtyp → Bereich → Tätigkeiten → Besonderheiten → Berichtskarte
- [x] Golden `today_empty` regeneriert
- [x] `flutter analyze` — 0 Issues; `flutter test` — 272/272 bestanden

### Phase 24b: Visueller Eingabe-Fortschritt & Live-Report-Preview ✅

- [x] `EntryProgress`-Klasse in `save_bar.dart` erstellt (Tagtyp, Bereich, Tätigkeiten)
- [x] `_ProgressDots`-Widget in `SaveBar` zeigt drei visuelle Fortschritts-Punkte
- [x] `_ReportPreview`-Widget in `today_screen.dart` zeigt Live-Vorschau bei teilweiser Eingabe
- [x] Preview erscheint wenn Tagtyp + Bereich (falls Betrieb) + mindestens 1 Tätigkeit gewählt
- [x] Preview zeigt generierten Berichtstext mit "Vorschau"-Label und Hinweis
- [x] Golden `today_empty` regeneriert
- [x] `flutter analyze` — 0 Issues; `flutter test` — 272/272 bestanden

### Phase 24c: Wochen-Screen: Swipe & Heute-Hervorhebung ✅

- [x] Horizontale Swipe-Gesten auf WeekHeader für Wochen-Navigation
- [x] Heute-Tag in Tagesliste visuell hervorheben (Primary-Rahmen oder Badge)
- [x] Wochenstatistik-Typ-Übersicht im WeekHeader (z. B. „3× Betrieb, 1× offen")
- [x] `flutter analyze` — 0 Issues
- [x] `flutter test` — alle Tests grün
- [x] Golden `week_mixed.png` regenerieren

### Phase 24d: Animationen, Haptic Feedback, Pull-to-Refresh ✅

- [x] Haptic Feedback bei Tagtyp-Chip-Auswahl (lightImpact)
- [x] Haptic Feedback bei Speichern (mediumImpact bei Erfolg, heavyImpact bei Fehler)
- [x] RefreshIndicator auf Heute-Screen für Pull-to-Refresh
- [x] Success-Animation in SaveBar nach Speichern (Icon-Wechsel zu Check für 1s)
- [x] `flutter analyze` — 0 Issues
- [x] `flutter test` — alle Tests grün
- [x] `flutter build apk --debug` — erfolgreich

### Phase 24e: Undo & Tages-Duplikation ✅

- [x] Undo-SnackBar nach erstem Speichern („Eintrag gespeichert. [Rückgängig]")
- [x] Undo löscht den gerade erstellten Eintrag via `storage.delete(id)`
- [x] „Wie gestern übernehmen"-Button im Heute-Screen (nur wenn heute leer und gestern vorhanden)
- [x] Duplikation kopiert Tagtyp + Bereiche + Tätigkeiten; Notizen/Besonderheiten bleiben leer
- [x] Klare Kommunikation: „Tätigkeiten von gestern übernehmen?"
- [x] `delete`-Methode in DailyEntryStorage-Schnittstelle hinzugefügt
- [x] `delete`-Implementierung in HiveDailyEntryStorage und InMemoryDailyEntryStorage
- [x] `flutter analyze` — 0 Issues
- [x] `flutter test` — alle Tests grün (272/272)
- [x] `flutter build apk --debug` — erfolgreich

---

## (Abgeschlossene Phasen archiviert)

Der Abschnitt dieser Stelle steht unverändert in `docs/archiv/TASKS-abgeschlossene-phasen.md`.

---

## Phase 27: Optionale OpenRouter-Berichtsnachbearbeitung 🔨

Der lokale Bericht bleibt der unverzügliche und verbindliche Fallback. Die
Nachbearbeitung bleibt ohne vollständige private `--dart-define`-Konfiguration
deaktiviert; Modell-ID, API-Schlüssel und Budget werden nachträglich gesetzt.

- [x] Phase 0: Architektur-, Datenschutz- und Agentenvertrag auf die eng
  begrenzte Netzwerk-Ausnahme konsolidiert.
- [x] Phase 1: Deaktivierbare Konfiguration, separaten KI-Cache und
  injizierbare Servicegrenzen ergänzt.
- [x] Phase 2: Positiv gelisteten OpenRouter-Client, Prompt und strikte
  Antwortvalidierung mit Fake-Transport getestet.
- [x] Phase 3: Nicht blockierenden, deduplizierten Hintergrundablauf mit
  Fingerprint-, Edit-, Undo- und Neustart-Schutz integriert.
- [x] Phase 4: Aufgelösten Bericht in Heute, Woche, Kopieren, Export und
  Löschpfaden verwendet und Daten-/UI-Dokumentation aktualisiert.
- [ ] Phase 5: Privaten Modell-/Key-Build, ZDR-/Budgetprüfung und Android-
  Gerätetest nach dem nachträglichen Setzen der privaten Konfiguration
  nachweisen. Automatisiert: `flutter analyze` 0 Issues, 300 Tests und
  Debug-APK erfolgreich.

---

## Beauftragter Ausbauplan: Phasen 28–33 — Berufsschule ✅

Umsetzung gemäß `Lager_Schulzeit_Ausbauplan/`; Analyse, vollständige Testsuite
und Debug-APK wurden mit der lokalen Toolchain erfolgreich verifiziert.

- [x] **Phase 28 — Ausbildungsprofil:** Kaufmann/Kauffrau im Einzelhandel mit
  Jahren 1–3; Grund-Wahlqualifikation und genau drei gültige
  Vertiefungswahlqualifikationen. Verkäuferprofile bleiben ohne Migration
  lesbar; bestehende Berufs- und Speicher-IDs bleiben erhalten.
- [x] **Phase 29 — Curriculum:** Offline-Registry `DE-SN` mit Lernfeldern nach
  Beruf und Jahr; allgemeine/benutzerdefinierte Unit-Typen vorhanden. Die
  offiziellen Lehrplanseiten nennen keine konkreten allgemeinen Fächer mit
  Jahrgangszuordnung, daher wurden solche Angaben nicht erfunden; im Check-in
  kann ein schulspezifisches allgemeines Fach wie Wirtschaftskunde frei benannt
  werden. Quellen:
  Sächsische Lehrpläne `https://www.schulportal.sachsen.de/lplandb/lehrplan/795`
  und `/434`; KMK-Rahmenlehrpläne für
  [Fachlagerist](https://www.kmk.org/fileadmin/Dateien/pdf/Bildung/BeruflicheBildung/rlp/fachlagerist.pdf),
  [Fachkraft Lagerlogistik](https://www.kmk.org/fileadmin/Dateien/pdf/Bildung/BeruflicheBildung/rlp/FKLagerlogistik.pdf)
  und [Einzelhandel](https://www.kmk.org/fileadmin/Dateien/pdf/Bildung/BeruflicheBildung/rlp/KfmEinzelhandelVerkaeufer04-06-17idF16-09-16-E.pdf).
- [x] **Phase 30 — Persistenz:** getrennte Hive-Boxen für Schultage, Aufgaben
  und Leistungsnachweise; `DailyEntry` und sein Hive-Adapter bleiben
  unverändert. Der Coordinator schützt andere Tagestypen und hält einen
  kompatiblen Berichtsheft-Snapshot synchron.
- [x] **Phase 31 — Navigation:** Tabs Heute, Woche, Schule und Profil;
  Vorlagenverwaltung bleibt über Profil erreichbar.
- [x] **Phase 32 — Schule-Startscreen:** heutiger Schultag, Aufgaben,
  Leistungsnachweise und vorhandene Einträge.
- [x] **Phase 33 — Check-in:** vier Schritte für Lerneinheiten, Themen,
  optionale Aufgaben/Nachweise/Notiz und Speichern; bestehende andere
  Tagestypen werden nicht still überschrieben.
- [x] Regressionstests für Profilkompatibilität, Curriculum, Hive-Sortierung,
  Koordinator, Export, Navigation und School-Widgets ergänzt.
- [x] `flutter analyze` — 0 Issues; vollständiges `flutter test` bestanden.
  Der optionale OpenRouter-Live-Smoke-Test wurde mangels privater Defines wie
  vorgesehen übersprungen.
- [x] `flutter build apk --debug` erfolgreich; APK unter
  `build/app/outputs/flutter-apk/app-debug.apk` erzeugt.
- [x] Doku- und Diff-Abgleich abgeschlossen.

---

## Spätere Phase: Toolchain- und Dependency-Modernisierung

- [ ] Flutter, Android Gradle Plugin, Kotlin und Dependencies gemeinsam aktualisieren
- [ ] Migration separat planen und mit vollständiger Regression absichern
