# TASKS.md — Offene Arbeit

Einzige Quelle für aktive Phase und offene Aufgaben. Abgeschlossene Phasen 0–33 und Einzelnachweise: `docs/archiv/TASKS-historie.md` (nur Nachschlagen).

## Aktive Phase

**Phase 27: Optionale OpenRouter-Berichtsnachbearbeitung** 🔨 — Phasen 0–4 (Vertrag, Konfiguration, Client, Hintergrundablauf, UI/Export) sind umgesetzt und getestet. Ohne private `--dart-define`-Konfiguration bleibt die Funktion deaktiviert; der lokale Bericht ist der verbindliche Fallback. Plan: `docs/ki-openrouter/`.

- [ ] Phase 5: privater Modell-/Key-Build, ZDR-/Budgetprüfung und Android-Gerätetest nach dem Setzen der privaten Konfiguration (`scripts/smoke_openrouter.sh`, `scripts/build_private_release.sh`)

## Offen (braucht Nutzer oder echtes Gerät)

- [ ] Phase 19 / #37: manuelle Release-QA auf echtem Android-Gerät nach `docs/QA_RELEASE_CHECKLIST.md` und `docs/QA_REMINDER_CHECKLIST.md` (Theme-Persistenz, Reminder unter Samsung, Backup-Sperre, Verkäuferprofil, Berufsschul-Check-in). Ein Agent darf Release-QA nicht als erledigt markieren.
- [ ] #39: lokaler JSON-Import — Produktentscheidung offen (Export ist implementiert). Erst nach Entscheidung bauen.
- [ ] Niedrige Priorität aus Phase 26: UX-3 A5 (bedingte Suchfeld-Sichtbarkeit), UX-3 B8 (Witz-Sheet-Toggle im Profil), weitere UX-Themen aus dem Plan (Stepper-Pattern, Draft-Persistenz).

## Geplant (noch nicht begonnen)

- Schul-Ausbau Phasen 34–41 (Aufgaben/Prüfungen, Schularchiv, Karteikarten, Schwächen, Fachrechnen, Prüfung, Materialien, KI): `Lager_Schulzeit_Ausbauplan/phasen/`. Umsetzung nur nach ausdrücklichem Auftrag.
- Toolchain-/Dependency-Modernisierung (Flutter, AGP, Kotlin, Dependencies gemeinsam): separat planen, mit vollständiger Regression absichern.

## Stand erledigter Phasen (Kurzfassung)

| Phasen | Inhalt |
|---|---|
| 0–13 | Grundgerüst, Onboarding, Heute/Woche/Vorlagen/Profil, Hive-Speicherung, Reminder, UI-Redesign, Robustheit, Release-Signierung |
| 14–18 | Doku-/Datenmodell-Basis, TodayScreen zerlegt, Tagesbericht-Generator, Tätigkeitskatalog (132 IDs), JSON-Export |
| 20–21 | Freundlichere UX (#50–#57); CI, PR-Template, Hygiene-Skript |
| 22 | Daily-Check-in-Redesign — am 2026-07-10 selektiv rückgängig gemacht (UI-Stand Phase 20) |
| 23–26 | Tagestyp-Auswahl, UX-Upgrade, geführter Check-in, UX-Quick-Wins |
| Verkäuferprofil | `OccupationRegistry`, `verkauf_*`-Katalog, Abteilung/Warengruppe |
| 28–33 | Berufsschul-Ausbau: Profil Einzelhandel, DE-SN-Curriculum, getrennte Schulpersistenz, vier Tabs, Schule-Startscreen, Check-in |
