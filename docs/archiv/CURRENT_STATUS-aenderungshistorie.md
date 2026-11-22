# CURRENT_STATUS — Änderungshistorie (Archiv)

Aus `docs/CURRENT_STATUS.md` unverändert hierher verschoben am 2026-11-20 (Stand der Quelle: 2026-10-08), damit der Agent-Handoff kurz bleibt.
Enthält die Abschnitte „Letzte/Vorherige Änderung“ bis Phase 23. Aktueller Stand: `docs/CURRENT_STATUS.md`.

---

## Letzte Änderung: Verkäufer-Alltagserweiterungen

- Tageseinträge können optional eine kurze Verkäufer-Abteilung/Warengruppe
  (`department`) wie „Textil" oder „Kasse" enthalten. Das Hive-Feld ist
  rückwärtskompatibel; alte Einträge lesen `null`.
- Die Angabe wird nur bei Verkäufer-Betriebstagen angeboten, in der Tages-
  übersicht und Wochenzusammenfassung berücksichtigt sowie im JSON-Export
  ausgegeben. Der UI-Hinweis warnt vor Kundennamen, Kaufdaten und IDs.
- Verkäufer-Berichte verwenden den Abteilungskontext und berufsspezifische
  Formulierungen. Private Notizen bleiben außerhalb von Bericht und KI-Payload.
- Die Picker-Empfehlung benennt bei Verkäuferprofilen die Wahlqualifikation
  sichtbar; die Auswahl bleibt über Suche und Kategorien vollständig.
- Verifiziert: `flutter analyze` 0 Issues; vollständiger Testlauf mit 320 Tests
  grün. Der Debug-APK-Build war in dieser Umgebung auch mit ARM64-Ziel nach
  300 Sekunden nicht abgeschlossen (Gradle/D8 wurde nur durch das Timeout
  unterbrochen; kein APK-Ausgabepfad entstand). Manueller Verkäufer-
  Release-Test bleibt offen.

---

## Letzte Änderung: Berufsspezifisches Verkäuferprofil

- `TrainingOccupation.verkaeufer` ergänzt: Ausbildungsjahre 1 und 2 sowie vier
  Wahlqualifikationen; Lagerprofile und persistierte Enum-/Hive-Verträge bleiben
  kompatibel.
- Zentrale `OccupationRegistry` steuert Verkäufer-Bereiche, Kategorien,
  `verkauf_*`-Katalog, Quick-Access, Berufsschulthemen und WQ-Empfehlungen.
- 138 additive Verkäufer-Tätigkeiten inklusive 20 Berufsschulthemen ergänzt.
  Berufsschulthemen werden im Picker jahrgangsbezogen angeboten; historische
  Lager- und Custom-IDs bleiben für gespeicherte Einträge auflösbar.
- Profilbearbeitung, Onboarding, Tages-/Vorlagenpicker, Berichtsgenerator und
  JSON-Export unterstützen das Verkäuferprofil. Der Export enthält die
  Wahlqualifikation; ein Import existiert weiterhin nicht.
- Verifiziert: `flutter analyze` 0 Issues; gezielte Picker-, Profil-,
  Katalog-, Bericht- und Exporttests grün. Der vollständige Testlauf ist mit
  311 Tests bestanden.

---

## Letzte Änderung: Allgemeine Belohnungswitze überarbeitet (Inhalt Phase 20i)

- Alle 300 Witze in `lib/core/data/lager_jokes.dart` wurden vollständig durch
  freundlichere, allgemeinere Alltags-, Sprach-, Technik-, Essen-, Wetter-,
  Freizeit- und Dialogwitze ersetzt; konkrete Berufsthemen dominieren nicht mehr.
- Auswahllogik (`jokeForDate`), Sheet-UI, Widget-Keys und Anzahl (300)
  bleiben unverändert; `CODEMAP.md` beschreibt die Sammlung entsprechend.
- Qualitäts-Guards bleiben aktiv: keine Duplikate, kein Rand-Leerraum,
  Maximallänge 160 Zeichen pro Witz.
- Verifiziert: Sammlungstest `test/lager_jokes_test.dart` mit 14 Tests und der
  vollständige Flutter-Testlauf mit 312 Tests bestanden.

---

## Vorherige Änderung: Phase 27 – Optionale OpenRouter-Berichtsnachbearbeitung

- `DailyReportGenerator` bleibt jederzeit der lokale, sofort sichtbare Fallback.
  Ohne `config/openrouter.private.json` und vollständige `--dart-define`-Werte
  startet kein Netzwerkrequest.
- Die neue Core-Grenze umfasst Compile-Time-Konfiguration, Positivlisten-
  Payload, strikte JSON-Validierung, isolierten HTTP-Transport,
  ZDR- und `data_collection: deny`-Regeln, getrennten
  `ai_reports`-Hive-Cache und einen deduplizierten Hintergrundkoordinator.
  `privateNote`, Profil, IDs und Zeitstempel können den Request nicht
  erreichen; der Cache wird bei Edit, Undo und Gesamtlöschung bereinigt.
- Heute und Wochenzusammenfassung verwenden denselben `ResolvedReport`; nur ein
  tatsächlich gültiger Cache-Bericht trägt „KI-optimiert“, und Kopieren/Export
  verwenden denselben Text. WeekScreen löst selbst keine Anfragen aus.
- Verifiziert: `flutter pub get`, `flutter analyze` (0 Issues), `flutter test`
  (300 bestanden) und Debug-APK erfolgreich. Repo-Hygiene nachgeholt:
  `node_modules/` und `.pi-subagents/` sind jetzt gitignored, der
  Phase-27-Arbeitsstand ist committet. Live-Smoke-Test gegen die echte
  OpenRouter-API über `scripts/smoke_openrouter.sh`: Endpoint, Modell-ID,
  ZDR-Routing und Antwort-Validierung funktionieren; dafür wurde
  `require_parameters: true` entfernt (verursachte HTTP 404 „No endpoints
  found“ für das konfigurierte Modell).
- Privater signierter Release-Build läuft über
  `scripts/build_private_release.sh` (liest `config/openrouter.private.json`).
  Der Build ohne `--dart-define` bleibt der veröffentlichbare Standard ohne
  Netzwerkfunktion.
- Offen: Android-Gerätetest der key-aktivierten APK; das kanonische
  `project_check verify` ist weiterhin nicht konfiguriert, weil
  `.pi/verify.json` fehlt. Die key-aktivierte APK und das
  Build-Skript-Ergebnis dürfen nicht veröffentlicht werden.

---

## Vorherige Änderung: Reminder-Stack Release-stabil und selbstprüfend

- Ursache des bisherigen Release-Ausfalls behoben: R8 entfernte die generische
  Gson-`TypeToken`-Signatur des Notification-Plugins. Eigene ProGuard-Regeln
  sichern nun `Signature` und `TypeToken`; ein Konfigurationstest schützt dies.
- Reminder werden als atomare V2-Einstellung gespeichert: aktiv/aus, genau eine
  Uhrzeit und mindestens ein Wochentag. Alte Preference-Schlüssel werden
  einmalig migriert; bei mehreren Altzeiten gewinnt die früheste gültige Zeit.
- Android plant pro Wochentag genau einen stabilen Alarm. Mit
  `SCHEDULE_EXACT_ALARM` wird minutengenau geplant; ohne Freigabe bleibt ein
  explizit angezeigter ungenauer Fallback aktiv.
- Profil zeigt den tatsächlichen Laufzeitstatus, bietet Reparatur und eine
  sofortige, wiederholbar alarmierende Testbenachrichtigung. Bei App-Start und Resume wird die Planung mit der
  gespeicherten Nutzerabsicht abgeglichen.
- Eigenes kräftiges Glocken-Icon, farblicher Teal-Akzent, Reminder-Kategorie
  und Resource-Keep-Regel ergänzt.
- Verifiziert: `flutter analyze` 0 Issues; gezielte Reminder-/UI-Tests grün;
  Debug-APK und signierte Release-APK erfolgreich gebaut; v1/v2-Signatur und
  Release-R8-Konfiguration geprüft. Installation als Update auf Samsung
  SM-S931B erfolgreich; der Boot-/Package-Replaced-Receiver lief im Release
  ohne den früheren `TypeToken`-Absturz. Status-UI meldete minutengenaue
  Planung für 7/7 Tage. Die sofortige Testnotification wurde von Android mit
  hoher Wichtigkeit aktiv gepostet; ein wiederholter Test löscht den alten
  Eintrag zuerst, damit Samsung ihn nicht nur still aktualisiert. Sichtprüfung
  des neuen Glocken-Icons und ein echter Geräteneustart sind noch offen.

---

## Vorherige Änderung: Phase 26d – Native Patterns & Bewegung (UX-4 B3, B5, B11)

- **B3 App-Shortcuts für Android:** `res/xml/shortcuts.xml` mit Shortcut `open_today` (Intent-Schema `berichtsheftmerker://shortcut/<id>`); `res/values/strings.xml` mit Label-Strings; `AndroidManifest.xml` um `<meta-data android:name="app_shortcuts">` ergänzt; `MainActivity.kt` liest Intent in `configureFlutterEngine` und `onNewIntent` und liefert initialen Shortcut bzw. Live-Aufruf via `MethodChannel` `app_shortcuts`; `lib/core/services/app_shortcut_service.dart` als Flutter-Bridge mit `AppShortcutAction`-Enum; `MainShell` schaltet bei `openToday` auf Tab 0. **Verhalten nur auf echtem Gerät verifizierbar** — manuelle QA im Phase-19-Gerätetest.
- **B5 AnimatedSwitcher zwischen Flow-Schritten:** Step-Inhalt in eigenes `_StepBody`-Widget extrahiert; in `TodayCheckInPage` mit `AnimatedSize` + `AnimatedSwitcher` (FadeTransition, 220 ms, `easeOut`/`easeIn`) umschlossen; stabiler Key enthält Step + DayType, damit State-Updates ohne Step-Wechsel keine neue Animation auslösen.
- **B11 SaveBar-Sichtbarkeit bei Tastatur:** bestehender Test „Heute-Notiz und Speichern bleiben mit Tastatur erreichbar" (`test/ui_layout_test.dart`, 360×640 + 280 dp Tastatur-Inset) deckt das Verhalten bereits ab — SaveBar bleibt nach Tastatur-Öffnung findbar. Zusätzliche `Scrollable.ensureVisible` wäre redundant; bewusst kein Code-Eingriff.
- **Bewusst zurückgestellt:** UX-3 A5 (bedingte Suchfeld-Sichtbarkeit), UX-3 B8 (Witz-Sheet-Toggle im Profil) und die umfangreichen Erweiterungen (Stepper-Pattern, Draft-Persistenz, First-Day-Erfahrung, Onboarding-Illustration, App-Icon-Badge) bleiben eigene zukünftige Phasen.
- **Neue Dateien:** `android/app/src/main/res/xml/shortcuts.xml`, `android/app/src/main/res/values/strings.xml`, `lib/core/services/app_shortcut_service.dart`, `test/app_shortcut_service_test.dart`.
- **Geänderte Dateien:** `android/app/src/main/AndroidManifest.xml`, `android/app/src/main/kotlin/.../MainActivity.kt`, `lib/app/app.dart`, `lib/features/today/widgets/today_flow.dart`.
- `flutter analyze` — 0 Issues; `flutter test` — 280/280 grün; `flutter build apk --debug` — erfolgreich; `scripts/check_repo_hygiene.sh` — OK.

---

## Vorherige Änderung: Phase 26 – UX-Quick-Wins

- **26a — Flow-Orientierung & Haptik:** Schritt-Labels aus `TodayFlowStep` + Tagestyp korrekt abgeleitet (Betrieb 1/4, Berufsschule 1/3, Abwesenheit 1/2) statt hartcodiertem „Schritt 2 von 4"; neuer `AppStepIndicator` (N Punkte, aktiver Schritt breiter in Primärfarbe); Picker-Header trägt Bereichs-Kontext; Haptic auf AreaGrid, `ActivityRow` und SpecialFlag; „Wie gestern starten" von FilledButton.tonalIcon auf OutlinedButton.icon; Abwesend-Chip mit Tooltip + `unfold_more`-Icon.
- **26b — UX-Patterns:** Pull-to-Refresh auf Heute- und Vorlagen-Screen (bisher nur Woche); Pop-Schutz-Differenzierung — reine Notiz-/Flag-Änderungen verwerfen ohne Bestätigungsdialog via `_hasStructuralChanges()`; expliziter Test dokumentiert, dass „Eintrag fehlt"-SnackBar bei Krank-Eintrag nicht mehr erscheint (war faktisch bereits durch `if (entry != null) return;` abgedeckt).
- **26c — Klarheit & Polish:** „Eigene Tätigkeit" von FilledButton.tonalIcon auf kompakten TextButton.icon; Notizfeld-Beschriftungen präzisiert („Notiz fürs Berichtsheft" + Klarheit in der Description); Suchfeld-Hint „Tätigkeiten suchen"; Wochenstatistik gekürzt („X eingetragen · Y offen" + Verteilung im Tooltip).
- **Bewusst zurückgestellt (separater Folge-Scope):** App-Shortcuts (Android-Kotlin), AnimatedSwitcher zwischen Flow-Schritten, SaveBar-Tastatur-Handling, bedingte Suchfeld-Sichtbarkeit, Witz-Sheet-Re-Trigger im Profil.
- **Dokumentation:** `TASKS.md` um Phase 26 erweitert; ADR folgt.
- **Neue Dateien:** `lib/features/today/today_flow_steps.dart` (reine Step-Logik), `test/today_flow_steps_test.dart` (16 Tests), `test/app_step_indicator_test.dart` (6 Tests).
- **Goldens regeneriert:** `today_empty.png` (35×36 px im Abwesend-Chip durch Icon-Wechsel) und `week_mixed.png` (großflächige Layout-Anpassung durch kürzere Wochenstatistik) — beide nach Sichtprüfung aktualisiert.
- `flutter analyze` — 0 Issues; `flutter test` — 274/274 grün; `flutter build apk --debug` — erfolgreich; `scripts/check_repo_hygiene.sh` — OK.

---

## Vorherige Änderung: Vorlagenkatalog fachlich bereinigt

- Passive Pflichtaussagen wie „Persönliche Schutzausrüstung getragen“ und
  „Sicherheitsvorschriften beachtet“ sowie doppelte Angaben zu Besonderheiten
  sind aus Vorlagenverwaltung und neuer Tagesauswahl entfernt.
- Alle 132 stabilen IDs bleiben für historische Einträge auflösbar; 123
  Tätigkeiten sind fachlich auswählbar, 38 davon standardmäßig aktiv.
- Unpassende aktive Vorlagen wurden durch konkrete Tätigkeiten zu
  Ladungsträgern, Qualitätsprüfung, 5S und Qualitätsmängeln ersetzt.
- Zahlreiche Vorlagentitel wurden handlungsorientierter und eindeutiger
  formuliert; Kategorie und Untergruppen heißen jetzt passend
  „Ordnung / Qualität / Unterweisung“.
- Repo-Hygiene OK; `flutter analyze` 0 Issues; `flutter test` 251/251 bestanden.

## Vorherige Änderung: Phase 25 – Geführter Today-Check-in

- TodayScreen als bedingter Ablauf neu aufgebaut: Tagtyp → Bereich (nur Betrieb) → vollflächige Tätigkeitsauswahl → Prüfen & Speichern.
- Die Tätigkeitsauswahl arbeitet bis „Auswahl übernehmen“ mit einer Arbeitsauswahl; Abbrechen verwirft nur diese noch nicht übernommenen Änderungen.
- Gespeicherte Einträge zeigen eine kompakte Tagesübersicht mit Bericht sowie gezielten Aktionen für Tagtyp, Tätigkeiten und Ergänzungen.
- „Wie gestern starten“ bleibt als bestätigter kontextueller Schnellzugriff erhalten.
- Tests und Golden-Referenz `today_empty.png` auf den neuen Flow umgestellt.
- `flutter analyze` — 0 Issues; `flutter test` — 248 bestanden; Repo-Hygiene OK; `flutter build apk --debug` erfolgreich.

---

---

## Historie: Phase 24 – UX-Upgrade (abgeschlossen)

### Abgeschlossen:
- **24a:** `AppSectionDivider`-Widget für dezente Sektions-Trenner im Heute-Screen
- **24b:** `EntryProgress` mit visuellen Fortschritts-Punkten + `_ReportPreview` für Live-Berichtsvorschau
- **24c:** Wochen-Screen Swipe-Gesten, Heute-Badge, Wochenstatistik-Übersicht
- **24d:** Haptic Feedback, Pull-to-Refresh, Success-Animation in SaveBar
- `flutter analyze`: 0 Issues ✅
- `flutter test`: 272/272 bestanden ✅
- `flutter build apk --debug`: erfolgreich ✅

---

## Abschluss Phase 24e – Undo & Tages-Duplikation

- **Undo-SnackBar nach Speichern:** Nach erfolgreichem Speichern eines neuen Eintrags erscheint eine SnackBar mit "Eintrag gespeichert." und einem "Rückgängig"-Button (5 Sekunden sichtbar)
- **"Wie gestern übernehmen"-Button:** Wenn heute noch kein Eintrag vorhanden ist, aber einer von gestern, erscheint ein Button mit Copy-Icon zum Übernehmen der Tätigkeiten
- **Duplikations-Dialog:** Bestätigungsdialog fragt nach, bevor Tagtyp, Bereiche und Tätigkeiten von gestern übernommen werden (Notizen und Besonderheiten bleiben leer)
- **Storage-Vorbereitung:** `delete(String id)` Methode zur DailyEntryStorage-Schnittstelle hinzugefügt für Undo-Funktionalität
- **Tests:** Alle 272 Tests bestanden, Golden `today_empty.png` regeneriert
- `flutter analyze` — 0 Issues; `flutter test` — 272/272 bestanden; `flutter build apk --debug` — erfolgreich.

- **Haptic Feedback bei Tagtyp-Auswahl:** `HapticFeedback.lightImpact()` bei jedem Chip-Tap in `day_type_row.dart`
- **Haptic Feedback bei Speichern:** `HapticFeedback.mediumImpact()` bei Erfolg, `HapticFeedback.heavyImpact()` bei Fehler in `today_screen.dart`
- **Pull-to-Refresh:** `RefreshIndicator` um ListView in Heute-Screen, ruft `_loadEntry()` auf
- **Success-Animation in SaveBar:** Nach erfolgreichem Speichern zeigt Button 1s lang ✓-Icon + "Gespeichert!"-Text, dann Rückkehr zum Normalzustand
- `flutter analyze` — 0 Issues; `flutter test` — 272/272 bestanden;
  `flutter build apk --debug` — erfolgreich.

---

## Letzte Änderung: Phase 24c – Wochen-Screen UX-Upgrade

- **Swipe-Gesten:** Horizontale Swipe-Gesten auf dem WeekHeader für Wochen-Navigation (links/rechts)
- **Heute-Hervorhebung:** Der heutige Tag wird in der Tagesliste mit einem Primary-Rahmen und "Heute"-Badge visuell hervorgehoben
- **Wochenstatistik:** Kompakte Typ-Übersicht im WeekHeader (z.B. "3× Betrieb, 1× Berufsschule, 1× offen")
- **Test-Fix:** Overflow-Fehler in `_DayCard` behoben (Row-Layout mit Flexible/Expanded optimiert)
- Golden `test/goldens/week_mixed.png` regeneriert
- `flutter analyze` — 0 Issues; `flutter test` — 272/272 bestanden;
  `flutter build apk --debug` — erfolgreich.

---

## Letzte Änderung: Phase 24a/b – Heute-Screen UX-Upgrade

- **24a:** `AppSectionDivider`-Widget für dezente Sektions-Trenner im Heute-Screen
- **24b:** `EntryProgress` mit visuellen Fortschritts-Punkten + `_ReportPreview` für Live-Berichtsvorschau
- `flutter analyze`: 0 Issues ✅
- `flutter test`: 272/272 bestanden ✅
- `flutter build apk --debug`: erfolgreich ✅

---

## Letzte Änderung: Phase 23 – Tagestyp-Auswahl im Heute-Screen

- Die Tagestyp-Auswahl wurde auf eine kompakte 3-Chip-Zeile reduziert
  (`DayTypeRow`): Betrieb, Berufsschule, Abwesend. Abwesenheitstage
  (Frei/Urlaub/Krank/Feiertag) und Sonstiges werden über ein Bottom-Sheet
  (`AbsenceSheet`) gewählt.
- `DayStatusCard` wurde durch einen kompakten `TodayHeader` ersetzt
  (Titel, Datum, Status-Chip in einer Zeile). Gespeicherte Abwesenheitstage
  zeigen den Status „Abwesenheit" statt „Gespeichert".
- Neue Dateien: `lib/features/today/widgets/today_header.dart`,
  `lib/features/today/widgets/day_type_row.dart`,
  `lib/features/today/widgets/absence_sheet.dart`.
- Tests an die neue Auswahl angepasst (geteilter Helper
  `selectAbsenceType` in `test/test_helpers.dart`); Golden
  `test/goldens/today_empty.png` regeneriert.
- `flutter analyze` — 0 Issues; `flutter test` — 272/272 bestanden;
  `flutter build apk --debug` — erfolgreich.
- **Hinweis:** Phase 23 ist nun in `TASKS.md` aufgenommen (UI-Stand Phase 23).
  Sie steht nicht im ursprünglichen Projektplan, sondern wurde als in-progress
  Redesign im Arbeitsverzeichnis vervollständigt. Aktive Phase bleibt 19
  (Gerätetest).

## Letzte Änderung: Reminder-Überarbeitung

- Die Benachrichtigungsfunktion wurde auf eine einfache tägliche Erinnerung
  reduziert: einmal pro ausgewähltem Wochentag zur festen Uhrzeit.
- Titel: "Heute schon eingetragen?" / Text: "Tippe, um schnell deinen
  Tageseintrag zu machen."
- Die Erinnerung kommt unabhängig vom aktuellen Eintragsstatus, da der Nutzer
  sich dafür entschieden hat.
- Folgeerinnerung (30 Min) und Wochencheck (Freitag 19:00) wurden entfernt.
- Im Profil kann nur noch eine einzige Uhrzeit festgelegt werden; sie wird per
  TimePicker geändert.
- `ReminderSettings` enthält direkt genau eine `ReminderTime`; alte gespeicherte
  Zeitlisten werden bei der V2-Migration auf die früheste gültige Zeit reduziert.
- `docs/QA_REMINDER_CHECKLIST.md` wurde an das neue Verhalten angepasst.
- `flutter analyze` 0 Issues; `flutter test` 267/267 bestanden;
  `flutter build apk --debug` erfolgreich.

## Vorherige Änderung: Speicher-Witz-Sheet

- Nach dem ersten erfolgreichen Speichern eines neuen Tageseintrags erscheint ein
  ruhiges Material-3-Bottom-Sheet mit lokalem allgemeinem Witz des Tages.
- Die Witze liegen statisch in `lib/core/data/lager_jokes.dart`; Auswahl ist
  deterministisch pro Kalendertag und robust gegen Uhrzeit-/Sommerzeit-Effekte.
- Bestehende Einträge zeigen beim Speichern von Änderungen nur eine kurze
  SnackBar-Bestätigung („Änderungen gespeichert."), damit der Flow nicht bei
  jedem Nachbearbeiten unterbrochen wird.

---
