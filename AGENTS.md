# AGENTS.md — Regeln für Coding-Agenten

Dieses Dokument gilt für **alle** Coding-Agenten: Claude Code, Codex CLI,
Gemini CLI, OpenCode, Cursor, Kilo Code, Copilot und ähnliche Tools.
Tool-spezifische Dateien bleiben dünne Verweise auf diese kanonischen Regeln.
Dokumentation folgt dem globalen Standard `~/g/agenten/DOKUMENTATIONSSTANDARD.md`;
dieses Projekt ergänzt ihn nur um die Angaben unten.

---

## Projektziel

Kleine private Android-App für Auszubildende in der Lagerlogistik.
Die App speichert täglich kurz, was getan wurde — als Gedächtnisstütze für das wöchentliche Berichtsheft.
Sie ist keine offizielle Anwendung und hat kein Backend.

---

## Einstieg

**Immer lesen:** `TASKS.md` (aktuelle Phase, offene Aufgaben) und `docs/CURRENT_STATUS.md` (aktiver Stand, nächster Schritt).

**Bei Bedarf:** `docs/AGENT_CONTEXT_PACKS.md` (Mindestkontext je Aufgabentyp; Aufrufer, Tests und Konfigurationen zusätzlich lesen),
`docs/CODEMAP.md` (Pfade), `docs/DATA_MODEL.md` (Persistenz), `docs/UI_UX_SPEC.md` (UI), `docs/PRIVACY_CONTEXT.md` (Datenschutz),
`docs/VALIDATION_MATRIX.md` (welche Checks wann), `DECISIONS.md` (vor Architektur- oder Scope-Fragen).

**Archiv (nicht als Anweisung verwenden):** `docs/archiv/` und `Lager_Schulzeit_Ausbauplan/archiv/`; Verlauf steht in Git.

---

## Aktuelle Phase

Die einzige Quelle für aktive Phase und offene Aufgaben ist `TASKS.md`.

---

## Harte Nicht-Ziele — baue das NICHT

- PDF-Export oder Druckfunktion (nicht in V1/MVP; nur nach expliziter neuer Entscheidung)
- Cloud-Sync, Firebase, Supabase oder ähnliches
- Login, Registrierung, Authentifizierung
- Backend, REST-API, GraphQL
- KI-Chat, Sprachsteuerung oder freie LLM-Autovervollständigung; ausschließlich die dokumentierte, optional deaktivierte OpenRouter-Nachbearbeitung gespeicherter Berichte ist erlaubt
- Kalender-Sync (Google Calendar, iCal)
- Digitale Unterschrift
- Ausbilderportal oder Mehrbenutzer-Verwaltung
- Offizielles IHK-/Kammerformular
- iOS-spezifische Funktionen
- State-Management-Framework (BLoC, Provider, Riverpod, GetX) ohne explizite Anforderung

---

## Arbeitsregeln

1. **Erst analysieren, dann umsetzen.** Relevante Dateien lesen bevor du änderst.
2. **Kein Feature ohne Plan.** Größere Änderungen erst abstimmen.
3. **Phase einhalten.** Nur bauen was in `TASKS.md` steht oder vom User
   ausdrücklich beauftragt wurde. Bugfixes, Sicherheitskorrekturen und
   Dokumentationskorrekturen dürfen nicht wegen einer Phasenbezeichnung ignoriert
   werden.
4. **Keine Architektur-Inflation.** `setState` reicht für den MVP.
5. **Keine Dependencies ohne Grund.** Pakete nur hinzufügen wenn konkret benötigt.
6. **UI/UX respektieren.** Material 3, Bottom Navigation, große Touchflächen, kein Web-App-Feel.
7. **Analyze nach jeder Dart-Änderung.** 0 Issues ist Pflicht.
8. **Doku nur bei Anlass.** Nach Phase-Abschluss `TASKS.md` und `docs/CURRENT_STATUS.md` aktualisieren (Stand und nächster Schritt, keine Chronik); Entscheidungen nach `DECISIONS.md`. Sonst siehe Abschnitt „Dokumentation“.
9. **Fremde Änderungen schützen.** Bestehende uncommittete Änderungen nie
   verwerfen, überschreiben oder ungefragt in den eigenen Scope aufnehmen.
10. **Git-Aktionen nur auf Auftrag.** Nicht ungefragt committen, pushen, resetten,
    auschecken oder Dateien stagen. Destruktive Git-Befehle sind ohne explizite
    Freigabe verboten.
11. **Toolchain nicht nebenbei aktualisieren.** Flutter, Dart, Gradle, AGP,
    Kotlin, NDK und Dependencies nur im Rahmen einer separat geplanten
    Modernisierung ändern.

---

## Pull Requests und Übergaben

- Änderungen laufen über Pull Requests gegen `main`. Die CI (`Flutter CI`, `.github/workflows/flutter-ci.yml`) prüft `flutter analyze`, `flutter test` und den Debug-APK-Build und muss grün sein.
- Das PR-Template (`.github/pull_request_template.md`) enthält Summary, Validation und Risk Check.
- Übergabe an den nächsten Agenten kurz: Ziel, Zustand, Änderungen, Prüfungen, Offenes, Risiken (`docs/AGENT_HANDOFF_TEMPLATE.md`).

---

## Dokumentation

- Nur aktualisieren bei: neuer Entscheidung, schwer rekonstruierbarer Erkenntnis, nachweislich falscher Doku, geänderten Build-/Test-Befehlen, Nicht-Zielen, Datenschutz-/Berechtigungs-/Signing-Besonderheiten oder Phasenabschluss. Bestehendes korrigieren statt neue Dateien anlegen.
- Nicht dokumentieren: Funktionen, Dateilisten, Testlisten oder Chroniken, die Code, Tests oder Git zeigen.
- Kein „Documentation Freshness Check“ als Pflicht in Übergaben oder PRs.
- Tool-Dateien (`CLAUDE.md`, `GEMINI.md`, `CODEX.md`, `opencode.json`, `.cursor/rules/agents.mdc`, `.github/copilot-instructions.md`) bleiben dünne Verweise.

**Quelle der Wahrheit bei Widerspruch** (oben nach unten): Code → Build-/Konfigurationsdateien → Skripte → CI-Workflows → `AGENTS.md` → `docs/` → Tool-Dateien. Ursache des Widerspruchs klären; verbindliche Anforderungen nicht verwerfen, nur weil sie noch nicht umgesetzt sind.

---

## Codierungs-Patterns

**Dateinamen:** `snake_case.dart` — Klassen: `PascalCase`

**Imports innerhalb von lib/:** relativ (nicht absolut)

```dart
import '../../shared/widgets/app_ui.dart';  // korrekt
import 'package:berichtsheft_merker/shared/...';        // vermeiden
```

**Const wo möglich** — `flutter analyze` erzwingt es:

```dart
const SizedBox(height: 12)  // korrekt
SizedBox(height: 12)        // vermeiden
```

**Leere und Fehlerzustände:** Vorhandene Bausteine aus
`lib/shared/widgets/app_ui.dart` verwenden. Keine neuen Placeholder-Screens für
bereits implementierte Features einführen.

**Theme:** In Widgets immer aus dem Context lesen. Die App wählt das persistierte
`ThemePreset` zentral über `buildThemeForPreset()`:

```dart
final theme = Theme.of(context);          // korrekt
final color = theme.colorScheme.primary;
```

---

## Häufige Agenten-Fehler

- Absoluten Import statt relativen verwenden → `flutter analyze` schlägt an
- `setState` vergessen nach Zustandsänderungen in StatefulWidgets
- Neue Pakete in `pubspec.yaml` eintragen ohne danach `flutter pub get` auszuführen
- Features aus späteren Phasen einbauen ohne Abstimmung
- Theme-Presets oder `ThemePresetStorage` bei UI-Änderungen übersehen

---

## Flutter-Befehle

Flutter muss im PATH liegen oder mit vollem Pfad aufgerufen werden (Stand 2026-10-07 auf diesem Rechner nicht installiert).

```bash
flutter pub get       # nach pubspec-Änderungen
flutter analyze       # nach jeder Dart-Änderung — muss 0 Issues zeigen
flutter test          # nach Feature-Implementierung
flutter run           # App starten (Gerät/Emulator)
flutter build apk --debug  # Android-Konfiguration prüfen
```

---

## Technologie-Stack

- Flutter 3.32.1 / Dart 3.8.1
- Android-first (Kotlin-Wrapper generiert)
- Material 3
- Lokale Speicherung: Hive CE für Tageseinträge und eigene Tätigkeiten
- SharedPreferences: Profil, Onboarding, Reminder und Theme-Preset
- Deterministischer lokaler Tagesberichtsgenerator als verbindlicher Fallback; optionale OpenRouter-Nachbearbeitung nur über die dokumentierte Servicegrenze, mit ZDR und ohne private Notizen
- Kein Backend, keine Cloud-Synchronisation, kein Login
