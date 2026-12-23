# KapazitätenPlaner und Zeiterfassung

> Gemeinsame Regeln aller Werkzeuge stehen in `.claude/rules/` (Kette L1–L4, Schritte 1–11, gemeinsame Blöcke, Beispielmodus, Arbeitsweise). Werkzeug mit Maik durchgehen: Skill `werkzeug-durchgehen`. Ruhiger Aufbau, Bewegung und Lesbarkeit: Skill `usability`.

## Was es ist

- `index.html` = KapazitätenPlaner: Planungsdatei (ClearQuest-Export) einlesen, Auslastung nach BC/FC/Issue/Workitem und nach Mitarbeiter, BC-Planung, Umplanungsanalyse, Konsistenz-Check, Impact-Analyse (Schritt 1) und Aufwand je Schritt (Schritt 2). Schreibt die Lesekopien `wb-kapazitaetenplaner-auftraege`, `wb-kapa-bc`, `wb-kapa-woche`, `wb-kapa-stand`, die alle anderen Werkzeuge lesen.
- `zeit.html` = **Zeiterfassung** (Maik sagt auch „Stempeluhr“): Buchungen `ptool_time_entries`, eigene Aufträge `ptool_accounts`, Eingang `wb-zeit-eingang` (auch `{stop:true, wiId, zeit, kommentar}`), Outlook-Anbindung (`ptool_outlook_*`, Plan `ptool_outlook_plan` v2).

## Regeln hier

- **`CHANGELOG.md` bei jeder Änderung**: neue Version vX.Y.0 oben, Eintrag endet mit „(Maik)“; Versionsnummer im Code mitziehen. Bei parallelen PRs die nächste freie Nummer nehmen.
- Beispielmodus: Skript `KPB` sperrt Schreiben auf `ptool_*`/`wb-kapa*` (frei: `ptool_login_tag`, `recent_names`, `view`, `zoom`).
- Lizenzsperre blockiert Speichern ohne Lizenz. CSP-Meta im Kopf (`connect-src`) bei neuen Zielen erweitern.
- Workitem-Namen: „Präfix - Issue-Titel“; angezeigt wird nur das Präfix (`issueGliedern`, `issueAnzeigeTitel`, `wiPraefix`). Maik nutzt meist die Gruppierung nach Mitarbeiter.
- „Kann starten“: `freiPruefen` merkt in `ptool_frei`, welche Workitems auf offene Vorgänger warten; sind alle closed, Briefing-Zeile und Lesekopie-Feld `frei`. Product Owner (Rolle `po`) sieht alle.
- Vormerkungen aus `wb-produktiv-zuordnung` werden zu Workitems; Befund-Workitems „Befund SWE.x: …“ mit festen 2 h.
- SWE.4–6 bleiben offen, solange L4/L3/L2 des Issues ohne Test sind (liest `wb-testcasemanager-data`).
- Globale Regel `button{min-height:24px}` in `zeit.html`: Knöpfe in Flex-Spalten brauchen `flex-shrink:0`.

## Immer

- Gemergt wird erst nach Maiks ausdrücklichem „Merge“.
- Allein geöffnet und im Arbeitsplatz (`?im=arbeitsplatz`) prüfen, mit Beispieldaten und mit echten Daten.
