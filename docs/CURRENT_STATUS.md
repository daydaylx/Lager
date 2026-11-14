# CURRENT_STATUS.md — Aktiver Stand

Stand: 2026-11-14 (Inhalt bis 2026-10-08 aus `docs/archiv/CURRENT_STATUS-historie.md` übernommen; Verlauf in Git). Offene Aufgaben: `TASKS.md`.

## Stand

- Phasen 0–26 und 28–33 im Code umgesetzt und lokal verifiziert; Phase 27 (OpenRouter) bis auf privaten Nachweis umgesetzt.
- Letzte dokumentierte Verifikation (2026-10-08): `flutter analyze` 0 Issues; `scripts/verify.sh` 345 Tests bestanden, 1 übersprungen (OpenRouter-Live-Smoke ohne private Defines); Debug-APK gebaut (~99 MB, Build dauerte ~10 min). Auf diesem Rechner ist Flutter derzeit nicht installiert; Prüfungen laufen in CI oder auf dem Entwicklungsgerät.
- Release-APK ist mit lokalem Upload-Keystore signiert (v1/v2); manuelle Android-QA ist nur teilweise erfolgt (Samsung SM-S931B: Release-Update, Status, Testposting, Boot-Receiver).

## Nicht offensichtliche Entscheidungen und Besonderheiten

- **Datenmodell:** `DailyEntry` und sein Hive-Adapter blieben bei den Schulphasen unverändert. Schultage, Aufgaben und Leistungsnachweise liegen in eigenen Hive-Boxen; der Coordinator synchronisiert einen kompatiblen Berichtsheft-Snapshot und schützt andere Tagestypen vor Überschreiben. Enum-Namen, Adapter und Tätigkeits-IDs sind persistenzkritisch (`test/persistence_stability_test.dart`, `docs/DATA_MODEL.md`).
- **Curriculum DE-SN:** Quellen sind die sächsischen Lehrpläne (`schulportal.sachsen.de/lplandb/lehrplan/795` und `/434`) und die KMK-Rahmenlehrpläne (Fachlagerist, Fachkraft Lagerlogistik, Einzelhandel). Allgemeine Fächer mit Jahrgangszuordnung sind dort nicht belegt und wurden bewusst nicht erfunden; im Check-in kann ein schulspezifisches Fach frei benannt werden.
- **Verkäuferprofil:** Lager-IDs und Hive-TypeIDs unverändert; Verkäuferkatalog additiv mit `verkauf_*`-IDs. Fachlagerist: Jahre 1–2, Fachkraft Lagerlogistik: 1–3.
- **Phase 22 rückgängig:** UI-Stand entspricht Phase 20; Phase-21-Infrastruktur (CI, PR-Template, Hygiene-Skript) bleibt.
- **Privates:** Private Notizen gehen nie in Bericht oder KI-Payload. OpenRouter nur mit Positivlisten-Payload, ZDR, ohne private Notizen; Details `docs/PRIVACY_CONTEXT.md`, `docs/ki-openrouter/`.
- **Android:** Application ID `com.daydaylx.berichtsheftmerker`; Cloud-Backup und Gerätetransfer deaktiviert; NDK `27.0.12077973` gepinnt; Release-Signierung über ignorierte `android/key.properties` und `android/app/upload-keystore.jks` (Keystore sicher aufbewahren, spätere Updates brauchen dieselbe Signatur).
- **Bekannte manuelle Risiken:** Theme-Persistenz, Reminder unter Samsung, Backup-Sperre am Gerät.
- **Werkzeug:** Das Prüfprofil `project_check({profile:"verify"})` startete nicht, weil die Dependency-Suche durch die lokale Toolchain unter `.tooling/` das Limit von 512 Verzeichnissen erreichte.
- **Bewusst nicht gebaut:** Favoriten, Umbenennen eigener Tätigkeiten, Übernahme vom Vortag, lokaler Import (Entscheidung offen), „nur heute“-Tätigkeit ohne Vorlage, PDF, Cloud/Backend.

## Nächster Schritt

Manuelle Release-QA (Phase 19) mit installierter Release-APK nach `docs/QA_RELEASE_CHECKLIST.md`:

```bash
adb install -r build/app/outputs/flutter-apk/app-release.apk
```

Danach Phase 27 Schritt 5 (privater Build, ZDR-/Budgetprüfung).
