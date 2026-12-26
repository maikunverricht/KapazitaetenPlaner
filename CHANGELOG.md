# KapazitätenPlaner – Versionsgeschichte

Neueste Version oben. Bis v3.38.3 stand die Geschichte als Kommentar in `index.html` (früher „CAPLAN“ bzw. „Planungstool“); der Wortlaut ist unverändert übernommen, nur nach Version sortiert.

## v3.87.0

- Auslastung: Wer in einer Woche ganz abwesend und trotzdem verplant ist, steht rot über 100 % statt bei 0 %. Last an freien Tagen zählt überall mit: Dashboard, Matrix, Zeitstrahl und Arbeitsplatz zeigen denselben Wert.
- BC-Planung: „% fertig“ zählt erledigte Workitems mit, wie der Flow und die Auswertung.
- Flow: Erledigte Issues stehen nicht mehr unter „Neu“, ein offenes Issue mit nur geschlossenen Workitems heißt „alle Workitems erledigt“ statt „ohne Workitem“. „Excel“ lädt die Ansicht wieder herunter.
- Zeiterfassung: Beim Nachbuchen steht ein Hinweis, wenn der Zeitraum schon gebucht ist.
- Das gelbe Band „Beispieldaten“ rückt nach oben, wenn es einen Knopf verdecken würde. (Maik)

## v3.86.0

- Datenschutz: Der Grund einer Abwesenheit (krank, Gleitzeit, Sonstiges) bleibt im Planer. Die anderen Werkzeuge bekommen nur noch „Urlaub“ oder „abwesend“. (Maik)

## v3.85.0

- Sicherheit: Die eingebaute Excel-Bibliothek ist auf dem aktuellen Stand (SheetJS 0.20.3 statt 0.18.5), auch in der Zeiterfassung. Datumswerte aus CSV-Dateien haben keinen Versatz durch die Zeitzone mehr. (Maik)

## v3.84.1

- Sicherheit: Das Hinweisfeld am Balken in der Auslastung zeigt Titel, BC, FC und Vorgänger aus der Planungsdatei immer als reinen Text. (Maik)

## v3.84.0

- Weiche Übergänge bei jeder Aktion, auch in der Zeiterfassung: Ansichten blenden ineinander, Fenster und Menüs blenden beim Öffnen ein und beim Schließen aus, Verschobenes gleitet an seinen Platz. Die Aktion selbst wirkt sofort. Bei „Bewegung reduzieren“ entfällt das. (Maik)

## v3.83.0

- Neuer Look wie im Arbeitsplatz: ruhende Kacheln und die Seitenleiste sind deckend mit heller Oberkante, drei Schattenhöhen, kühles Blau als Grund. Glas bleibt schwebenden Flächen wie Fenstern und Menüs. Gilt auch für die Zeiterfassung.
- Halten statt Rückfrage: Mitarbeiter, Abwesenheit (auch der Balken im Kalender), Sprint-Gruppe, Szenario und Planungsstand löscht man, indem man den Knopf 1 s gedrückt hält. Loslassen bricht ab. Geht auch mit Enter oder Leertaste.
- Ruhiger Aufbau: Dashboard und Zeiterfassung bauen sich beim ersten Öffnen der Sitzung nacheinander auf; Tippen oder eine Taste zeigt sofort alles. Umschalter und Menüs bewegen sich ruhig. Bei „Bewegung reduzieren“ entfällt das.
- Startbildschirm im Arbeitsplatz ohne den großen Schriftzug „KapazitätenPlaner“, der Name steht schon in der Kopfzeile. Allein geöffnet bleibt er. (Maik)

## v3.82.0

- Flow: Ein aufgeklapptes Issue zeigt seine Workitems als Kanban mit den Spalten Offen, In Arbeit, Blockiert und Erledigt. In der Darstellung „Status“ wechselt ein Umschalter „Ablauf · Kanban“ (gemerkt); in „Karten“ steht das Kanban in der aufgeklappten Karte statt der Textliste. Die Karte zeigt SWE.x (aus dem Ablauf oder dem Workitem-Namen), Review, „kann starten“ bzw. „wartet auf Vorgänger“, Person, Rest und Ende. Reihenfolge in der Spalte nach Ablauf. „Nur meine“ wie gewohnt: Fremde als „Kollegen“.
- Status per Ziehen (oder Karte antippen, dann Spalte): gilt nur im Planer (`ptool_flow_wistatus` = `{wid:{lcs,cq,zeit}}`), Marke „nur im Planer“ mit ↺ zurück. Meldet der nächste Import denselben Status, fällt der Eintrag weg. Eine Rückmeldung an ClearQuest gibt es noch nicht; „Liste kopieren“ liefert die Änderungen als Tabelle dafür. Ziehen darf der Product Owner bzw. wer alles sieht, sonst nur die eigenen Workitems. In der Datensicherung enthalten.
- Beispielmodus: Flow zeigt Beispiel-Issues (derselbe Index wie im Konsistenz-Check, nie gespeichert); zwei Beispiel-Workitems stehen auf „started“, eines im Planer auf „blockiert“. (Maik)

## v3.81.0

- Im Arbeitsplatz ohne Rahmen: Planer und Zeiterfassung malen dort keinen eigenen Hintergrund mehr (Verlauf, Lichtfelder, Körnung), der Arbeitsplatz scheint durch. Vorher zeichnete sich der Fensterrand als Kante ab. Hell/Dunkel folgt im Arbeitsplatz dessen Einstellung (`wb-cockpit-theme`/`wb-theme`), auch beim Umschalten; `ptool_theme` bleibt für den Alleinbetrieb unberührt (Maik).

## v3.80.0

- Kann starten: Sind alle Vorgänger eines Workitems closed (erst bei closed, nicht schon im Review), steht im Briefing oben eine grüne Zeile „Kann starten: … — Vorgänger … ist closed seit …“ mit „Auf die Uhr“. Gemeldet wird nur der Wechsel (das Workitem hat vorher gewartet), Zustand in `ptool_frei`. Die Zeile bleibt, bis Zeit auf dem Workitem läuft oder gebucht ist, es started/closed ist oder wieder wartet. Eigene Workitems sieht jeder, der Product Owner (Rolle „po“) alle mit Namen, damit er mit den Kollegen sprechen kann. Die Lesekopie `wb-kapazitaetenplaner-auftraege` trägt die Liste als `frei` (`[{id,titel,ma,issue,k,seit,vorg:[{id,titel,ma}]}]`) für den Arbeitsplatz. Beispieldaten: „E-Mail Service“ ist closed, „Push UI“ kann starten (Maik).

## v3.79.0

- Ketten-Review: Prozessleiste (WBMarke) zeigt „weiter“ nicht mehr auf das Werkzeug, in dem man gerade ist, und sagt ohne aktives Issue „im Arbeitsplatz oder KapazitätenPlaner wählen“ statt „im Kontor …“. Fenstertitel „… · Arbeitsplatz“. Gemeinsame Blöcke wie in allen Werkzeugen: WBBeispiel kennt die Beispiel-Kette des Arbeitsplatzes (der Planer selbst bleibt davon ausgenommen), WBTor/WBLizenz, WBAblage und WBGedaechtnis tragen Start/Ende-Marker; die Zeiterfassung bekommt den aktuellen WBTor-Stand („Lizenziert für …“ öffnet den Dialog) (Maik).

## v3.78.0

- Testschritte je Issue: SWE.4, SWE.5 und SWE.6 zählen jetzt auch die L4, L3 und L2 des Issues ohne Test ihrer Ebene („· 2 L4 ohne Test“). Solange eine fehlt, bleibt der Schritt offen, auch wenn alle vorhandenen Tests bestanden sind. Der TestcaseManager wählt dazu das aktive Issue als Auswahl und belegt neue Testfälle aus Anforderung und Datenblatt vor (Maik).

## v3.77.0

- Befund als Workitem: Anforderungsbuch und TestcaseManager haben am Befund (Lücke, fehlgeschlagener Test) den Knopf „⚑“ mit „Als Notiz“ oder „Als Workitem“. „Als Workitem“ merkt in `wb-produktiv-zuordnung` einen Eintrag mit `befund` vor; der Planer legt daraus ein eigenes Workitem „Befund SWE.x: …“ am Issue an (fester Aufwand 2 h, verteilt den Schritt nicht um, Verweis auf die Stelle in `befund`). ClearQuest-Workitems ersetzen Befund-Workitems nicht (Maik).
- Prozessleiste (WBMarke): folgt dem aktiven Issue. Steht es in einem anderen Schritt, zeigt die Leiste diesen Schritt, „weiter“ führt zum Werkzeug des nächsten Schritts dieses Issues, das eigene Werkzeug steht klein als „hier: … nachschlagen“ (Maik).

## v3.76.0

- Lizenz: Mit gültiger Lizenz steht allein geöffnet kein Knopf „Lizenz“ mehr in der Leiste (wie im Arbeitsplatz). Die Zeile „Lizenziert für …“ unten öffnet den Dialog zum Ansehen oder Ändern. Ohne Lizenz bleibt „Freischalten“ (Maik, Review Priorität 3).

## v3.75.0

- Beispieldaten im Arbeitsplatz: Planer und Zeiterfassung zeigen ihr gelbes Band nicht mehr unten links über dem Inhalt. Sie melden den Beispielmodus an den Arbeitsplatz, der ihn schmal im Kopf des Reiters zeigt („Eigene Daten laden“, „Ausblenden“). Allein geöffnet bleibt das Band; es schneidet seine Knöpfe nicht mehr ab (Maik, Review Priorität 2).

## v3.74.0

- Prozessleiste (WBMarke): Nummern und Namen wie die Schritte 1–11 im Produktiv-Dashboard des Arbeitsplatzes (③ System L1·L2 … ⑪ Qualifikation); „Einplanen“ ohne Nummer. Im Arbeitsplatz heißt der Hinweis ohne aktives Issue „an der Uhr im Produktiv-Dashboard wählen“ statt „im Kontor …“ (Maik, Review).
- Zeiterfassung im Arbeitsplatz: Das eigene Zahnrad steht als Text „Einstellungen“, damit es nicht wie ein zweites Zahnrad neben dem des Arbeitsplatzes aussieht (Maik, Review).

## v3.73.0

- Zeiterfassung im Arbeitsplatz (`zeit.html?im=arbeitsplatz`): keine eigene Kopfzeile mehr. Marke, Uhrzeit und Hell/Dunkel führt der Arbeitsplatz; Nachbuchen, Suchen, Outlook, Export und Einstellungen bleiben als schmale Leiste rechts oben. Hell/Dunkel folgt dem Arbeitsplatz. Allein geöffnet bleibt alles wie bisher (Maik).

## v3.72.0

- Zeiterfassung, Einplanen: Der Plan (`ptool_outlook_plan`) trägt jetzt auch Titel und Farbe der Blöcke, die Termine der Woche, die Arbeitszeit und die Warnungen. Daraus zeigt das Produktiv-Dashboard des Arbeitsplatzes die Kachel „Meine Woche“ und den Tagesring an der Uhr (Maik).
- `zeit.html#einplanen` öffnet gleich den Reiter „Einplanen“ (Knopf „Woche planen“ im Arbeitsplatz).

## v3.71.0

- Zeiterfassung, Eingang: Ein Stopp aus der Uhr kann jetzt auch ein Issue statt eines Workitems mitbringen (wenn man am Issue keine eigenen Workitems hat oder „Nur Issue“ wählt). Gebucht wird dann auf das Issue selbst, Titel und BC aus der Lesekopie. Ein mitgeschickter `kommentar` (z. B. „Support“) wird Kommentar der Buchung (Maik).

## v3.70.1

- Zeiterfassung, „Zeitbuchung bearbeiten“ / „Zeit nachbuchen“: Die Trefferliste der Workitems wurde gestaucht, Einträge überlappten sich und der letzte war abgeschnitten. Die Einträge behalten jetzt ihre Höhe, die Liste scrollt, und auf niedrigen Fenstern ist sie höchstens 38 % der Fensterhöhe hoch. Gilt auch für die Schnellsuche (Maik).

## v3.70.0

- Zeiterfassung, Eingang: Ein Stopp aus der Uhr des Arbeitsplatzes kann jetzt ein Workitem mitbringen (`{stop:true, wiId, zeit}` in `wb-zeit-eingang`). Dann wird die laufende Zeit bis zur Klickzeit auf dieses Workitem gebucht (Titel, BC, FC aus der Lesekopie), auch wenn vorher ein anderes lief. So lässt sich nachträglich wählen, woran man gearbeitet hat. Ohne `wiId` bleibt der Stopp wie bisher (Maik).

## v3.69.0

- Zeiterfassung, Outlook: Neuer Reiter „Einplanen (Plan)“ neben „Zuordnen (Ist)“. Er liest die Termine einer Woche (aus Outlook oder einer ICS-Datei) und füllt die freien Lücken der Arbeitszeit mit den eigenen offenen Workitems: frühestes Ende zuerst, je Workitem höchstens bis zum Rest, nicht vor dem Workitem-Start. Mittag, Puffer nach Terminen, kürzester Block und ob Termine „mit Vorbehalt“ blocken, sind einstellbar (`ptool_outlook_regeln`); Feiertage und Abwesenheiten kommen aus dem Planer. Blöcke lassen sich ziehen (dann fest 📌), festhalten, um 15 min kürzen/verlängern oder frei halten; „Neu verteilen“ plant den Rest um feste Blöcke herum. Eine Warnung zeigt, wenn ein Workitem bis zu seinem Ende nicht mehr in die Woche passt (Maik).
- Ausgabe: „Als ICS speichern“ (ohne neue Rechte, in Outlook öffnen bzw. importieren) und „In Outlook eintragen“. Das Eintragen meldet sich eigens mit Calendars.ReadWrite an (Lesen bleibt bei Calendars.Read) und ersetzt dabei die eigenen kommenden Blöcke der Woche. Blöcke heißen „Fokus: …“, tragen die Kategorie „Fokuszeit“ und im Text `[wb-plan:<Workitem>]`; beim Laden zählen sie nicht als belegt (Maik).
- Uhr: Liegt gerade ein eingeplanter Block, steht oben „Laut Plan jetzt: …“ mit „▶ Starten“. Gebucht wird weiter erst beim Stoppen (Maik).
- Lesekopie für die Zeiterfassung: Workitems tragen jetzt auch den Rest (`r`); ohne ihn rechnet die Zeiterfassung Plan minus Gebuchtes.
- Im Beispielbetrieb zeigt „Einplanen“ eine erfundene Terminwoche und trägt nichts in Outlook ein.

## v3.68.0

- Im Arbeitsplatz eingebettet: Der Inhalt von „Daten“ steht jetzt im Arbeitsplatz-Kopf im Menü „Plandaten“ (Pfeil neben „Planungsdatei laden“): Sicherung speichern/laden, Urlaube exportieren/importieren, Feiertage, Planungsstand merken, Planungsstand vs. heute, Link zur Quelldatei und der Einlese-Dialog. Dafür bietet `window.wbUnterpunkte` zusätzlich `daten()` und `datenTun(key)`. Die Tafel heißt dort „Zoom, Suche, Mehr“, der Knopf „Daten“ ist in ihr ausgeblendet. Für sich aufgerufen bleibt „Daten“ unverändert (Maik).
- Im Arbeitsplatz eingebettet: Rohdaten, Architektur, Anforderungen und Testfälle stehen jetzt mit im Wasserfeld am Dock (Gruppe „Mehr“, `wbUnterpunkte.liste()`); im Menü „⋯“ der Tafel bleiben Effekte, Thema und Drucken. Für sich aufgerufen bleibt „⋯“ unverändert (Maik).
- Dialog „Daten importieren“: Die zwei gleich beschrifteten Knöpfe „Stand sichern“ heißen jetzt „Sicherung speichern“ (JSON-Datei, daneben „Sicherung laden“) und „Planungsstand merken“ (Vergleich in Plan/Ist) (Maik).

## v3.67.0

- Umplanungsanalyse: Menü, Ansichtenliste am Arbeitsplatz-Dock und Druckauswahl heißen jetzt wie der Seitentitel „Umplanungsanalyse“ statt „Handlungsbedarf“ bzw. „Umplanung“. (Maik)
- Umplanungsanalyse, Priorität: Liste und Karten stehen jetzt nach Rang statt in Ladereihenfolge: Umplanen vor Puffer vor OK, dann frühestes BC-Ziel (ohne BC das FC-Ziel), wie die Prognose einplant, dann die höhere Überlast. Die Liste zeigt zuerst die ersten 10, „Weitere … anzeigen“ klappt den Rest auf. (Maik)
- Umplanungsanalyse, Ausschluss: Abgebrochene Workitems (canceled) erscheinen nicht mehr. „Umplanen“ nur noch, wenn das Workitem selbst Rest hat und unter einem freigegebenen Issue (evaluated/committed) hängt; Workitems mit 0 h Rest gelten als OK, Workitems unter nicht freigegebenen Issues höchstens als Puffer (Vorwarnung). (Maik)

## v3.66.0

- Auslastung nach Mitarbeiter, Issue-Ebene: Auch hier stehen unter BC bzw. FC jetzt die Issues als eigene Zeilen (Titel umbrechend, RQONE-Nummer, Klammer im Zeitstrahl), darunter die Workitems nur mit Präfix; ohne Issue unter „Ohne Issue“. Der Schalter „Issue“ in der Kopfzeile wirkt in beiden Gruppierungen (Maik).
- Präfix-Erkennung an echten ClearQuest-Namen geprüft („SWE1_SW_Req_Review - ##[SupCh-12345678] ReUse…“, „FC : Name - SWE3_Func_Spec_Review - …“): Ein Bindestrich ohne Leerzeichen, etwa in „[SupCh-12345678]“, trennt nicht mehr; führende „#“ im Titel stören den Vergleich nicht (Maik).

## v3.65.0

- Auslastung nach BC und BC-Planung: Das Präfix eines Workitems wird auch erkannt, wenn es hinter dem FC-Namen steht („FC-Name - SWE.1 - Issue-Titel“). Angezeigt wird dann nur „SWE.1“. Fehlt der Issue-Titel im Export, nimmt die Issue-Zeile den Rest, den die meisten Workitems des Issues teilen (Maik).

## v3.64.0

- BC-Planung, Issue-Bahnen: Kommen die Workitems einer FC aus Issues, steht neben der FC je Issue eine eigene Bahn. Links in der Bahn der Issue-Titel (umbrechend) mit kopierbarer RQONE-Nummer, rechts die Workitem-Kette, die Karten zeigen nur noch das Präfix (voller Name im Tooltip). Workitems ohne Issue stehen in der Bahn „Ohne Issue“; ohne Issue-Index bleibt die bisherige Kette. Titel und Präfix kommen aus denselben Regeln wie in der Auslastung (Maik).
- Auslastung nach BC, Issue-Ebene: Das Präfix der Workitems wird toleranter erkannt. Der Rest hinter „Präfix - “ muss nicht mehr wortgleich mit dem Issue-Titel sein; es reicht, wenn einer den anderen enthält oder die meisten Wörter übereinstimmen. Fehlt der Issue-Titel im Export (dann stand dort nur die RQONE-Nummer) oder passt er zu kaum einem Workitem, nimmt die Issue-Zeile den gemeinsamen Teil der Workitem-Namen als Titel, und die Workitems zeigen ihr Präfix (Maik).

## v3.63.0

- Im Arbeitsplatz eingebettet: Lädt der Arbeitsplatz den Planer mit `?im=arbeitsplatz`, ruhen Seitenleiste und Handy-Dock des Planers. Die Ansichten (Dashboard, Auslastung, BC-Planung, Handlungsbedarf, Flow, Sprints, Bericht, Mitarbeiter, samt Zählern) wählt man dort als Blasen am Dock-Symbol. Dafür bietet der Planer `window.wbUnterpunkte` (`liste()`, `zeige(key)`, `tafel()`) und meldet Ansichtswechsel per `postMessage` (`typ:"wb-unterpunkte"`). Zoom, Suche, Daten und „⋯“ holt die letzte Blase als schwebende Tafel herein; daneben tippen oder Escape schließt sie. Für sich aufgerufen bleibt der Planer unverändert (Maik).

## v3.62.0

- Konsistenz-Check (neue Ansicht unter „Auswertung“, erscheint auch in der Ansichtenliste am Arbeitsplatz-Dock): prüft alle geladenen Daten auf Widersprüche und listet Fehler, Warnungen und Hinweise nach Bereich, mit Suche, Filter und XLSX-Export. Zuordnung: Issue ohne BC, Issue ohne FC (PVER-SW-Issues ausgenommen), am Issue verknüpfte FC nicht unter dem BC geplant (dafür merkt sich der Issue-Index jetzt die Kinder-FCs des BC; ältere Stände brauchen einmal neu einlesen). Termine: FC-Plandatum nach dem Implementation Freeze des BC (Regel umschaltbar: bis Freeze, bis BC-Plandatum oder zwischen beiden; Auswahl in `ptool_konsistenz_regel`), Freeze nach BC-Plandatum, fehlende Plandaten/Freeze. FC-Reihenfolge: Versionen derselben FC (z. B. FC_X 1.1 → 1.2) mit fallenden oder gleichen Plandaten. Export-Widersprüche: ein BC oder eine FC mit verschiedenen Daten je Issue. Workitems: Ende vor Start, Start/Ende fehlt, Ende nach FC- bzw. BC-Plandatum, Restaufwand über Gesamtaufwand, überfällig und nicht gestartet, ohne Mitarbeiter, ohne Issue, offen unter geschlossenem Issue; committed/evaluated Issue ohne Workitems. Geschlossene Issues werden nicht bemängelt. Ohne erweiterte Ansicht prüft er nur die eigenen Workitems. Im Beispielbetrieb zeigt er fünf erfundene Issues mit absichtlichen Fehlern und speichert nichts (Maik).

## v3.60.0

- Auslastung nach BC, Issue-Ebene: Unter jeder FC steht jetzt je Issue eine eigene Zeile. Der Issue-Titel bricht um statt abgeschnitten zu werden (ohne vorangestellte RQONE-Nummer, die steht als kopierbares Kästchen darunter, daneben der Bedarf). Im Zeitstrahl zeigt eine schmale Klammer, wann das Issue läuft: vom frühesten Start bis zum spätesten Ende seiner Workitems. Darunter stehen die Workitems nur noch mit ihrem Präfix (z. B. „SWE.1“ statt „SWE.1 - Warnschwelle anpassen“), auch auf dem Balken. Passt der Rest hinter „ - “ nicht zum Issue-Titel, bleibt der volle Name. Workitems ohne Issue stehen unter „Ohne Issue“; kennt der Issue-Index der Planungsdatei für keins der Workitems ein Issue, bleibt es bei der bisherigen flachen Liste. Auch „Ohne FC-Zuordnung“ lässt sich jetzt aufklappen und zeigt seine Issues und Workitems. Issues lassen sich einzeln per Klick oder alle über den neuen Schalter „Issue“ in der Kopfzeile zuklappen; in der Gruppierung nach BC entfällt dort der wirkungslose Schalter „MA“ (Maik).

## v3.59.0

- Anforderungsgedächtnis, Issue-Archiv: Bei jedem Lesen der Planungsdatei merkt sich der Planer jedes Issue samt Freitext („Description Issue“), Titel, Status, BC und FCs dauerhaft in der IndexedDB `wb-gedaechtnis` (gemeinsamer Block `WBGedaechtnis`, gleich im Anforderungsbuch). Fällt ein Issue später aus dem Export, bleibt es im Archiv; ändert sich der Freitext, bleiben die letzten fünf Fassungen. Ausgeblendete Issues werden mit archiviert. Im Beispielbetrieb und ohne Lizenz schreibt der Planer nichts. Anzeige und Tags im Anforderungsbuch, Reiter „Gedächtnis“ (Maik)

## v3.58.0

- Beispieldaten, bis eigene Daten kommen: Ohne Mitarbeiter, Releases, Abwesenheiten und Rohdaten im Speicher startet der Planer mit den Demodaten, unten links deutlich als „Beispieldaten“ markiert („Eigene Daten laden“ öffnet den Import, „Ausblenden“ beginnt leer). Im Beispielbetrieb schreibt der Planer keinen seiner Schlüssel (`ptool_*`) und keine Lesekopie (`wb-kapa*`), damit Beispieldaten nie im echten Speicher, im Kontor oder im Arbeitsplatz-Dashboard landen. Der erste Import (Excel/CSV, Planungsdatei, JSON-Sicherung) verwirft das Beispiel vollständig, auch die Beispiel-Urlaube. Die Demodaten wandern mit und beginnen immer drei Wochen vor heute. Fehlt bei vorhandenem Bestand nur einzelnes (z. B. Abwesenheiten), bleibt es leer statt mit Demodaten aufgefüllt zu werden (Maik).
- Zeiterfassung (`zeit.html`): Ohne Buchungen, eigene Aufträge und Planung zeigt sie ein erfundenes Beispiel (Anna Mueller, zwei Wochen Buchungen auf Workitems und Abrechnungsnummern), ebenfalls als „Beispieldaten“ markiert und nie gespeichert. Die erste eigene Buchung, ein eigener Auftrag oder eine Schnellbuchung beendet das Beispiel; dann bleibt nur das Eigene (Maik).

## v3.57.0

- Planungsdatei aus dem Produktiv-Dashboard des Arbeitsplatzes: Lädt Maik den ClearQuest-Export dort („Planungsdatei laden“ über der Uhr), liest der Planer ihn beim Öffnen bzw. sofort, wenn er schon offen ist, ein – wie beim Ablegen hier, mit Import-Briefing. Übergabe über die gemeinsame Herkunft: IndexedDB `wb-planungsdatei` (Datei als Blob) und localStorage `wb-planungsdatei` als Signal; der Planer quittiert mit `wb-planungsdatei-ok`. Bei geschlossenem Lizenz-Tor bleibt die Datei liegen, bis freigeschaltet ist (Maik).

## v3.56.0

- Zeiterfassung, Uhr: Issue-Titel stehen kurz ohne vorangestellte RQONE-Nummer bzw. Issue-ID (`RQONE00123456 - …`, `[RQONE…] …`, `RQONE 123: …`); die Nummer bleibt klein in der grauen Zeile darunter. Titel im Bogen brechen auf zwei Zeilen um, der vordere auf drei, statt nach einer Zeile abzuschneiden. In der Uhrmitte steht der Kurztitel bis drei Zeilen, der volle Titel im Tooltip und unter den Minuten-Knöpfen – wie an der Uhr im Arbeitsplatz (Maik).

## v3.55.0

- Zeiterfassung (`zeit.html`): Fenster „Eigene Aufträge“ ist breiter (bis 980 px statt 540 px), die Spalten Nummer und Gruppe haben mehr Platz. Über der Liste steht kurz, wofür Nummer, Bezeichnung und Gruppe dienen; das Feld Gruppe schlägt bereits vergebene Gruppen vor (Maik).

## v3.54.0

- Auslastung: Beim Öffnen (Gruppierung Mitarbeiter oder BC) und beim Wechsel des Zooms springt der Zeitstrahl auf heute. Die Heute-Linie steht etwa ein Viertel in den sichtbaren Zeitbereich hinein, links bleiben die letzten Tage sichtbar (Maik).

## v3.53.0

- Lesekopie `wb-kapazitaetenplaner-auftraege`: `cq.frei` listet je Issue die ClearQuest-Workitems, die noch keinem Schritt zugeordnet sind (id, Bearbeiter, Titel, Status, Stunden, Termine, Rolle). Das Produktiv-Dashboard zeigt sie als Ablage „Nicht zugeordnet (CQ)“ über der Schrittkette (Maik).
- Vormerkungen mit `wi` dürfen jetzt auch ein noch nicht zugeordnetes CQ-Workitem tragen: Der Planer ordnet es dem Schritt zu (wie beim Ziehen im V-Durchlauf, ersetzt offene Planer-Workitems derselben Rolle) und merkt sich den Ablaufpunkt in `cqTeil` (Maik).

## v3.52.0

- Workitems ohne Ablaufpunkt (angelegt vor v3.51.0 oder ohne Teil) lassen sich im Produktiv-Dashboard des Arbeitsplatzes auf einen Ablaufpunkt bzw. seine Review-Raute ziehen. Die Vormerkung trägt dann die Workitem-ID (`wi`); der Planer legt kein neues Workitem an, sondern setzt `teil` (und bei der Raute die Rolle Review) am bestehenden Workitem. ClearQuest-Workitems merken sich den Teil am Auftrag (`cqTeil`), die Lesekopie gibt ihn als `teil` mit aus (Maik).

## v3.51.0

- Vormerkungen aus dem Produktiv-Dashboard können jetzt einen Ablaufpunkt (Teilschritt) und die Rolle tragen (`{k,ma,am,p,pn,r}`): Der Planer legt dann je Teilschritt und je Review ein eigenes Workitem an, z. B. „SWE.3 Modellieren“ und „Review SWE.3 Modellieren“. Das Workitem merkt sich den Teil (`teil`), die Lesekopie `wb-kapazitaetenplaner-auftraege` gibt `teil` und `rolle` je Workitem mit aus, damit das Dashboard die Bearbeiter am richtigen Punkt zeigt (Maik).

## v3.50.0

- Neue Lesekopie `wb-kapa-woche` für die Karte „Auslastung diese Woche“ im Produktiv-Dashboard des Arbeitsplatzes: aktuelle Woche Mo–Fr (`kw`, `tage`), je Person Team (Sprint-Team, eigene Zuordnung vor Abteilung), Rolle, Kapazität und geplante Stunden je Tag (wie die Auslastung, vergangene Tage mitgerechnet), Abwesenheit je Tag und die Workitems mit ihren Stunden in dieser Woche. Ausgeblendete Mitarbeiter fehlen (Maik).
- Lesekopie `wb-kapa-bc` erweitert für die Kachel „BC Planung“: je BC `fcListe` (Name, Ziel, offene und erledigte Workitems, Reststunden), `wocheEnde` (offene Workitems mit Ende in dieser Woche) und `lcs` (Maik).

## v3.48.0

- Vormerkungen aus dem Produktiv-Dashboard im Arbeitsplatz werden übernommen: Dort zieht man Mitarbeiter-Avatare auf Schritte des V-Durchlaufs, der Arbeitsplatz merkt das in `wb-produktiv-zuordnung` vor (`{Issue:[{k,ma,am}]}`). Beim Start, bei Fokus und sobald sich die Vormerkung ändert, legt der Planer daraus Workitems an wie beim Ziehen im V-Durchlauf (Aufwand verteilen, grob planen) und nimmt sie aus der Vormerkung. Unbekannte Issues oder Mitarbeiter bleiben vorgemerkt; Doppeltes und laut Impact-Analyse entfallene Schritte fallen weg. Ohne Lizenz und im Beispielbetrieb passiert nichts (Maik).

## v3.47.0

- Zeiterfassung (`zeit.html`): Knopf **Outlook** in der Kopfleiste liest die Termine von heute, gestern, dieser Woche oder einem Tag und schlägt je Termin ein Buchungsziel vor – eigenes Issue, Workitem oder eigener Auftrag. Gebucht wird erst nach Bestätigung, mit Von/Bis des Termins und Kommentar „Outlook: <Betreff>“ (Maik).
  - Vorschläge in dieser Reihenfolge: schon einmal so gebuchter Betreff (gelernt, `ptool_outlook_lern`), Issue-/Workitem-ID oder Auftragsnummer im Termin, Outlook-Kategorie gleich Bezeichnung/Gruppe eines eigenen Auftrags, gemeinsame Wörter in Betreff und Titel. Ab 40 % vorausgewählt; ganztägige, freie, abgesagte/abgelehnte und noch nicht beendete Termine bleiben abgewählt.
  - Quelle 1: Microsoft Graph (`/me/calendarView`), Anmeldung im Popup per OAuth-Code-Flow mit PKCE, Recht `Calendars.Read`. Braucht eine App-Registrierung in Entra ID (Single-page application, Redirect-URI = `zeit.html`); Client-ID und Mandant unter ⚙ → „Outlook-Verbindung“ (`ptool_outlook_cfg`). Token nur in sessionStorage. CSP `connect-src` erlaubt dafür `login.microsoftonline.com` und `graph.microsoft.com`.
  - Quelle 2 ohne Registrierung: ICS-Datei aus Outlook („Kalender speichern“). Serien (RRULE täglich/wöchentlich/monatlich/jährlich, EXDATE, geänderte Einzeltermine) werden im Zeitraum aufgelöst; Zeiten mit TZID gelten als Ortszeit.
  - Buchungen tragen `outlook` (Termin-Schlüssel); ein Termin wird nicht doppelt gebucht.

## v3.46.0

- Info (i) mit der Berechnungsgrundlage an Dashboard-Kacheln, Spaltenköpfen (BC-Planung, Flow, Bericht), Auslastung (Person, Team, Last je Workitem) und im Workitem-Fenster. Fenster als Portal, Maus/Fokus/Tippen; in Spaltenköpfen erscheint das (i) beim Überfahren (Maik).
- „Name wechseln“ sitzt in der Kopfleiste neben „Nur meine“ und zeigt den angemeldeten Namen (Maik).
- Dashboard: Kacheln so hoch wie ihr Inhalt (Mauerwerk-Raster), Titel brechen um, Listen mit „+ n weitere“ statt stillem Abschneiden (Maik).
- Flow: V-Durchlauf als Ablauf in einer Reihe von links nach rechts (wie Reiter Produktiv im Kontor). Spalten in Gruppen „Fortschritt & Status“ · „Base Component“ · „Function Component“, je Gruppe einklappbar (`ptool_flow_grp_zu`) (Maik).
- Auslastung: Teamzeile klebt unter dem Zeitkopf bis zum Ende des Teams, Personenzeile darunter bis zum Ende ihrer Aufträge (Maik).
- „Business Case“ heißt überall **Base Component** (BC) (Maik).
- Entwurf FC-Versionsfolge: BC mit höherer Version einer FC rückt in der BC-Planung unter den Vorgänger-BC ein („folgt auf 1.120.0 · DPF_Regen 3.4.0 → 3.5.0 · ab <Plandatum>“, rot wenn der Prognose-Start davor liegt); im Flow derselbe Hinweis in der FC-Spalte (Maik).

## v3.45.0

- Datum überall als JJJJ-MM-TT: eigenes Datumsfeld `DatumFeld` (Text in JJJJ-MM-TT, Kalenderknopf öffnet den Browser-Kalender, TT.MM.JJJJ wird beim Tippen umgewandelt) statt `<input type="date">`, das in englischem Edge MM/TT/JJJJ zeigte. Wochenköpfe, Sprints, Abwesenheiten, Stände, Dashboard-Datum, BC-Kette und Flow zeigen JJJJ-MM-TT (Maik).
- Zeiterfassung (`zeit.html`): Datum und Von/Bis als Textfelder, 24 h (HH:MM, auch 8:05 oder 0805), beim Verlassen in feste Form gebracht; Zeitraum-Filter ebenso (Maik).
- Auslastung: Verschieben hält die geplante Länge in Werktagen und den Rest. Vorher wurde das Ende aus Rest und voller Tageskapazität neu gerechnet – das Workitem schrumpfte und die Auslastung der Person sprang. Nachfolger rutschen ebenfalls mit gleicher Länge (Maik).
- Workitem-Fenster neu: zwei Spalten, als Portal (nicht mehr abgeschnitten), Titel vollständig; **Assignee** mit Liste aller Mitarbeiter und ihrer freien Kapazität im geplanten Zeitraum (eigene Last herausgerechnet, ohne erweiterte Ansicht nur man selbst); **Vorgänger** nur aus derselben Function Component (auch andere Version) oder demselben Issue, „Alle Workitems zeigen“ blendet den Rest ein (Maik).

## v3.44.0

- BC-Planung: Zeilen ausblenden – Auge in der Spalte „Details“, gemerkt nach BC-Name in `ptool_bc_aus`. Knopf „n ausgeblendet“ zeigt sie blass, einzeln wieder einblendbar (Maik).
- Flow: Ausblenden jetzt auch in der ausführlichen Ansicht (bisher nur kompakt), gleicher Knopf; ausgeblendete Zeilen blass, Knopf bleibt kräftig (Maik).

## v3.43.0

- BC-Planung: BCs mit Status closed oder canceled werden ausgeblendet. Der Status der BC kommt beim Import aus `hasMappedReleases.hasMappedRelease.LifeCycleState` und steht am Release als `lcs` (wirkt ab dem nächsten Import) (Maik).
- BC-Planung, aufgeklappte BC: statt der Liste „Feature Components“ je **Function Component** eine Zeile – links Name, Reststunden, Fortschritt und „n von m erledigt“, rechts die Workitems als Kette. Erledigte (aus `ptool_closed_wis`) zuerst und abgehakt, dann nach Bearbeitungszeitraum (Start, Ende) und Fortschritt. Je Workitem Fortschritt in %, Zeitraum, laufend markiert, Ende nach Zieltermin rot, das prognosebestimmende Workitem hervorgehoben; Klick öffnet das Workitem (Maik).

## v3.42.1

- Dashboard: Fenster „⚙ Kacheln“ öffnet nach rechts unter dem Knopf. Vorher ragte es nach links unter die Seitenleiste und war dort abgeschnitten, Häkchen und Namen waren nicht erreichbar (Maik).

## v3.42.0

- Zeiterfassung ganz ausgezogen: eigenes Werkzeug `zeit.html` im selben Repository, Design wie „Meine Firma“ (Maik). Uhr in der Mitte, rechts im Bogen die eigenen Issues, links die eigenen Aufträge (Abrechnungsnummern); Mausrad über der Uhr wechselt, der mittlere Eintrag ist scharf. Darunter Schnellbuchung (Anruf · Teams · Mail · Sonstiges, 5 · 15 · 30 min); ohne Wahl läuft die Uhr normal los. Reiter Überblick, Meine Zeiten, Auswertung mit allen bisherigen Funktionen (Nachbuchen, Suchen, Export mit Rundung, Inaktivität, Monatsübersicht, abrechenbare Stunden). Gleiche Speicher (`ptool_time_*`, `ptool_accounts`), läuft mit der Lizenz des Planers.
- Planer: Ansicht Zeiterfassung, Timer-Leiste, Schnellauswahl (Strg+K), Nachbuchen, Abrechnungsnummern-Fenster, Inaktivitätsdialog, Tastenkürzel und die Übernahme aus `wb-zeit-eingang` entfernt. `?variante=zeit` leitet auf `zeit.html` um. Buchungen werden nur noch gelesen (Dashboard, Plan vs. Ist, Sichern) und bei Änderung neu geladen.
- Lesekopie `wb-kapazitaetenplaner-auftraege` mit `zeit`: Workitems mit Plan (`wis`), Abwesenheiten je Mitarbeiter (`abw`), Feiertage (`ft`) und Bundesland (`land`).

## v3.41.0

- Flow zeigt nur noch Issues ohne Workitems oder mit mindestens einem Workitem eines eingeblendeten Mitarbeiters (Maik). Maßgeblich sind die offenen Workitems; Workitems ohne Mitarbeiter zählen wie „noch keine“, damit die offene Zuordnung sichtbar bleibt.
- Zeit-Lasche: Uhr und Fenster fahren gemeinsam von rechts rein und wieder raus (#70).

## v3.40.0

- Zeit-Lasche (WBZeit-Block) wie die Notiz-Lasche: Issue wählen, Timer starten/stoppen, 5 · 15 · 30 min (Maik). Die Zeiterfassung übernimmt aus `wb-zeit-eingang` jetzt auch Stopps; Start und Stopp gelten zur vermerkten Uhrzeit, Kommentar nennt das Werkzeug.

## v3.39.1

- Dashboard: Kacheln in voller Höhe, nichts rollt mehr in der Kachel (auch nicht die Spalten in „Heute“); die Seite rollt (Maik). Löst das Einpassen auf eine Seite aus v3.24.0 ab.

## v3.39.0

- Design wie „Meine Firma“ im Kontor (Maik): Dashboard beginnt mit einer Bühne – Datum und KW, Satz zum Stand, Chips (überfällig, startet heute, fällig) und ein Ring, wählbar „Woche“ (geplant gegen Kapazität) oder „Heute gebucht“ (`ptool_dash_ring`). Kacheln mit farbigem Symbol statt Kürzel-Kästchen. Lila wird Bernstein (Akzent, Avatare, erste Datenfarbe), aktive Navigation, Dock und Hauptknöpfe in Bernstein, Kopfzeile und Seitenleiste schweben als Glasflächen; Seitenleiste mit Bernstein-Strich an Ansicht, Zoom und Suche, aktive Ansicht hinterlegt, Zoom und „Daten“ in Bernstein. Türkis bleibt (ist schon das Kontor-Türkis).

## v3.38.5

- Fehler behoben: In Fenstern wie „Mitarbeiter hinzufügen“ ging nach jedem Tastendruck der Fokus verloren („Abc“ tippen ergab „A“). `Inp`, `Sel`, `ABtn`, `PillBtn` und `ModalWrap` waren innerhalb von `Planungstool` definiert und damit bei jedem Neuzeichnen ein neuer Komponententyp; React baute Felder und Fenster neu auf. Sie stehen jetzt außerhalb. Dieselbe Ursache machte die Diagnose aus v3.38.2 für die Dateiauswahl gefährlich.

## v3.38.4

- Aufgeräumt ohne Verhaltensänderung: ungenutzte Variablen und Funktionen entfernt (u. a. die alte Zeitachse der BC-Planung, eine leere Auslastungsrechnung im Tooltip, `daysToHours`, `calcAutoRemaining`), drei ungenutzte CSS-Regeln entfernt, Versionsgeschichte aus `index.html` hierher verschoben, Code-Landkarte aktualisiert.
- Entfernt (Maik, 07.12.2026): Abhängigkeitspfeile `DepArrows` (nie eingebunden; Anforderung V-07/V-11 und Tests V-11-A/B gestrichen), `timeSearch` (seit v2.58.0 durch `openWorkitems` ersetzt; Nachweis Z-10 angepasst), Hinweis „Im eigenen Tab einlesen“ samt Sprung `#import` (v3.38.3) und die Import-Diagnose (v3.38.2). Ursache des Edge-Problems: Edge auf dem Firmenrechner gibt Dateien nicht an github.io weiter, andere Seiten gehen – das kann der Planer nicht lösen. Der rote Hinweis bei geschlossenem Lizenz-Tor und die robustere Ablage aus v3.38.1 bleiben.
- Fehler behoben: Seit v3.38.2 las „Datei wählen“ in Chrome und Edge nichts ein. Der `change`-Lauscher der Diagnose zeichnete den Planer vor Reacts `onChange` neu; weil `ModalWrap` innerhalb von `Planungstool` definiert ist, wurde das Import-Fenster dabei neu aufgebaut und die Auswahl ging verloren. Mit der Diagnose ist auch der Fehler weg; Ablegen per Ziehen war nicht betroffen.

## v3.x

```text
v3.38.3: Im Kontor eingebettet kommen in Edge Ablegen und Dateiauswahl nicht an (Diagnose Maik 07.12.2026:
  "Ziehen erkannt", aber kein Ablegen, keine Auswahl; im eigenen Tab klappt es). Eingebettet zeigt das
  Import-Fenster deshalb oben "Im eigenen Tab einlesen" -- oeffnet den Planer mit #import, dort geht das
  Import-Fenster gleich auf. Der Kontor bekommt die Daten ueber die Lesekopie (gleiche Herkunft).
v3.38.2: Diagnose im Import-Fenster -- Lizenz-Tor (ohne Lizenz sperrt das Tor Dateiauswahl und Ablegen
  und oeffnet nur den Freischalt-Dialog), eingebettet im Kontor ja/nein, was zuletzt am Fenster ankam
  (Ziehen/Ablegen/Auswahl), Speicherbelegung der Herkunft. Hinweis in Rot, wenn das Tor zu ist.
v3.38.1: Import robuster -- Datei darf ueberall aufs Fenster gezogen werden (der Browser oeffnet sie nicht mehr
  selbst), Lesefehler und falsche Dateitypen melden sich, Status direkt unter dem Ablagefeld.
v3.38.0: Zuschnitt aus der Impact-Analyse (Kontor, wb-impact-analyse): entfallene Schritte bekommen keine
  Workitems mehr (Zuordnen gesperrt, offene unangetastete Planer-Workitems fallen beim Planen weg),
  der Stand ueberspringt sie, der V-Durchlauf zeigt sie als "entfällt", Lesekopie je Schritt mit entfaellt.
v3.37.0: Schnellbuchung aus dem Kontor -- die Zeiterfassung uebernimmt den Eingang wb-zeit-eingang automatisch:
  {min} = Dauer ohne Uhrzeit (Buchung heute, ohne Von/Bis), {start} = Timer auf das Workitem (Auftragswechsel wie gewohnt).
v3.37.0: Lesekopie je Mitarbeiter mit Wochenstunden (wstd) und Stunden je Tag (std) -- Kontor rechnet die Zeit-Uhr damit.
v3.36.0: Stand je Auftrag -- bei welchem Schritt er gerade steht, Arbeit oder Review. Lesekopie je Schritt mit arbeit- und review-Status,
  am Auftrag stand {k,phase,status,ma,text}. Anzeige im Kopf des V-Durchlaufs; Kontor zeigt ihn im Ablauf und im Dashboard.
v3.35.0: Rollen am Mitarbeiter (Product Owner, Entwickler, Kodierer, Tester) -- steuern das Rollen-Dashboard im Kontor; Lesekopie mit Rollen, Teams und Workitems je Schritt.
v3.34.0: Sprint-Karten zeigen Fortschritt (erledigt = Aufwand minus Rest, 50 %-Regel fuer in Arbeit ohne Rem_Eff); Ringe im Sprint-Sync und Bericht rechnen mit demselben Rest.
v3.33.0: Sprints -- in Arbeit ohne Rem_Eff zaehlt 50 % des Aufwands als Rest; Rem_Eff="0" wird uebernommen (fiel vorher auf den Gesamtaufwand zurueck); Liste zeigt "Rest x h".
v3.33.0: Sprint planen -- Kopf (Reiter, Takt, Teams, Hinweis) bleibt beim Rollen stehen (Maik).
v3.32.0: Bericht (Maik) -- Kapazitaet mit Geplant/Quote/Ueberlast-Wochen aus der Planung, neu: Fortschritt je BC/FC, Sprint-Bilanz, V-Status je Issue, Datenqualitaet.
v3.31.0: Bericht ohne erfasste Zeiten (Maik) -- Ist/Quote, Abrechnung und Verlauf entfernt; Kapazitaet (Soll) und Termine bleiben.
v3.30.0: Sprintplanung -- mehrere Workitems auf einmal einplanen (Maik): Antippen sammelt, "alle waehlen" je Bearbeiterblock, Ziehen eines gewaehlten zieht alle, Sprint antippen plant alle ein.
v3.29.1: Fix -- Sprints der Gruppen (takte) wurden beim Laden verworfen.
v3.29.0: Sprints -- Restaufwand: Last rechnet offene WIs hoechstens mit aktuellem Rest, Hinweis + "an Rest anpassen"; Gruppen zuklappbar, Einzelteams nur beim Ausklappen, dort aus der Gruppe nehmen (Maik).
v3.28.0: Sprintplanung -- Workitem-Liste je KW nach Bearbeiter gruppiert und zuklappbar (Maik).
v3.27.0: Separate Sprints je Gruppe (Maik) -- eigener Takt (Start, Laenge, Enden, Inhalte, Sync) in cfg.takte; beim Anlegen kopiert vom gemeinsamen Takt; Meldungen ueber alle Takte.
v3.26.0: Sprints -- gewaehlte Teams als Gruppe unter eigenem Namen speichern (Maik); ein Klick waehlt die Gruppe, Titel zeigt ihren Namen.
v3.25.0: Sprints fuer mehrere Teams parallel planen (Maik) -- Teams oben an-/abwaehlen, Liste und Sprints zeigen alle gewaehlten, Last je Team im Sprint.
v3.24.0: Dashboard passt auf eine Seite (Maik) -- Raster in der freien Hoehe, M0 zwei Zeilen, Inhalt rollt in der Kachel; schmal (<700px) oder zu eng rollt die Seite wie bisher.
v3.23.0: Anmeldung einmal am Tag (Maik) -- der Name aus dem Startbildschirm gilt bis Mitternacht; "Name wechseln" fragt neu.
v3.22.2: Dashboard M0 -- Zeile "Startet bis" entfaellt (Maik); in der Start-Uebersicht bleibt sie.
v3.22.1: Dashboard M0 -- Spalte/Zeile "Faellig bis" entfaellt (Maik); in der Start-Uebersicht bleibt sie.
v3.22.0: Dashboard-Kachel M5 "Ich warte auf" (Maik) -- offene Vorgaenger je eigenem WI mit Bearbeiter (immer mit Namen, Ausnahme ACC-08) und Prognose; die Warte-Zeilen unter "Heute" entfallen.
v3.21.1: Dashboard -- BC-Status nicht mehr unter "Heute" (M0), nur noch in M6 "Meine Business Cases".
v3.21.0: Testfaelle links im V (Maik): SWE.1 ist erst gruen, wenn jede L2/L3/L4 des Auftrags im TestcaseManager einen Testfall ihrer Ebene hat (spezifiziert genuegt); Anzeige "Testfaelle x/y" am Schritt.
v3.20.0: Planer- vs. CQ-Workitems (Maik): Solange es kein CQ-Workitem gibt, gelten die vom Planer; ein CQ-Workitem ersetzt die offenen Planer-Workitems seines Schritts (gleiche Rolle). Nach jedem Import automatisch, Schritt aus dem Titel (SWE.1-6); nicht Erkanntes bleibt zum Ziehen. Von Hand geloeste Zuordnungen bleiben geloest.
v3.19.0: Navigation gebuendelt (Design-Check Massnahme 5): "Handlungsbedarf" = Umplanung + Konflikte, "Auslastung" = heute + Prognose (Forecast); je ein Umschalter ueber dem Inhalt. Ansichtsschluessel bleiben.
v3.18.1: "Plan vs. Ist" heisst "Planungsstand vs. heute" (Terminvergleich gegen gesicherten Stand); Link zur Auswertung "Aufwand geplant vs. gebucht".
v3.18.0: Zuordnung nur noch im V (Design-Check Massnahme 5, Entscheidung 1a): ClearQuest-Workitems als Chips ziehen oder antippen, dann Schritt antippen; im V verschiebbar, auf "entfernen" geloest. Die Tabelle zeigt den Schritt nur noch an.
v3.17.3: Bedienelemente im Flow benannt (Schritt-Auswahl, Aufwand, Ordner).
v3.17.2: Name wie im Kontor: KapazitaetenPlaner statt CAPLAN (Design-Check Massnahme 3).
v3.17.1: Lesbarkeit (Design-Check): gedaempfte Textfarbe dunkler, Schriftstufen micro 10, 2xs 11, xs 12, sm 12.5, md 13 px; Klickziele mind. 24 px.
v3.17.0: Prozessmarke (WBMarke) ueber dem Inhalt: Schritt "0 Einplanen", aktives Issue, Status, weiter zu (1). In der Zeiterfassung nicht.
v3.16.0: Test als Arbeitsschritt -- (1) Ein Testschritt SWE.4-6 ist erst gruen, wenn seine Workitems geschlossen UND die Tests im TestcaseManager bestanden sind; Fehlschlag = blockiert, offene Tests = in Arbeit. (2) "Testschritte erkennen" ordnet ClearQuest-Workitems nach dem Titel SWE.4/5/6 zu.
v3.15.1: Lesekopie wb-kapa-bc -- BCs mit Ziel, Prognose, Ampel, offenen und geschlossenen Workitems (fuer den Contribution Dialog im Buero).
v3.15.0: Dashboard -- M2 (Ueberlastete Tage), M4 (Faellig in 14 Tagen) und M5 (Blockiert) entfallen; dasselbe steht in M0 (Spalten und Hinweise).
v3.14.1: Sprint -- Ringe (FC/BC) scrollen mit (sticky); Bearbeiter-Gruppen in Sprintkarten und Sprint-Sync auf-/zuklappbar (gemerkt).
v3.14.0: Geschlossene Workitems zaehlen beim Fortschritt mit. Der Import legt sie getrennt ab (ptool_closed_wis: id, Titel, Stunden, Bearbeiter, BC, FC, Issue) -- nicht in der Planung. Flow (Fortschritt/Gesamt je Issue) und die Ringe im Sprint-Sync rechnen sie als erledigt ein.
v3.13.0: Sprintkarten und Sprint-Sync -- Workitems stehen unter dem Namen ihres Bearbeiters (mit Last/Kapazitaet bzw. Stunden); erledigte ohne Bearbeiter unter "erledigt".
v3.12.0: Sprint-Sync -- Klick auf ein Workitem oeffnet daneben zwei Ringe: FC-Fortschritt (Stunden aller WIs der FC, erledigt = Plan - Rest) mit dem Status der Issues an der FC, und BC-Fortschritt.
v3.11.0: Sprint-Sync -- zweiter Reiter neben "Planen": voriger und aktueller Sprint nebeneinander. Je Workitem des vorigen Sprints: erledigt oder offen; offene werden in den aktuellen Sprint uebernommen (Rest) oder bewusst zurueck in die Liste gelegt (cfg.sync[nr][id]="zurueck").
v3.10.1: Sprints -- voll verplante Workitems verschwinden aus der Liste (Schalter "verplante zeigen"); teilweise verplante bleiben mit Rest.
v3.10.0: Sprints -- Workitem-Liste nach Kalenderwoche des Planendes gruppiert (ueberfaellig zuerst, ohne Datum zuletzt); in der Gruppe nach Dringlichkeit. Kopf mit Zeitraum, Sprint, Anzahl und Stunden.
v3.9.1: Anzahl steht hinten bei den Stunden (Spaltenkopf und Issue-Zeile).
v3.9.0: Dashboard M0 -- Ueberfaellig, Startet heute und Faellig als drei Spalten, darin nach Issue gruppiert (Issue-Index bzw. V-Durchlauf; sonst "ohne Issue"). Die Saetze dazu entfallen in der Kachel, das Fenster nach der Anmeldung bleibt wie es ist.
v3.8.0: Zeiterfassung ausgegliedert -- der Planer laeuft ohne Modul zeit; mit ?variante=zeit startet dieselbe Datei als eigene Zeiterfassung (nur Modul zeit + Kern). Daten bleiben dieselben (gleiche Herkunft, gleiche Schluessel).
v3.7.0: Sprints je Team -- gemeinsamer Takt fuer alle Teams; Team = Abteilung, im Sprint-Reiter anpassbar (mitglied). Liste, Karten, Kapazitaet und Meldungen gelten fuer das gewaehlte Team; Lesekopie mit Team und teams[].
v3.6.1: SWE.4 = Unit-/Weakspottest im TestcaseManager (L4); CodeCompare ist Review des Funktionsentwurfs, kein Prozessschritt.
v3.6.0: Sprints -- Team-Sprints mit festen Zeiten, Workitems nach Dringlichkeit in Sprints einplanen (auch ueber mehrere Sprints); Workitems im Sprintzeitraum ausserhalb des Sprints melden sich in der Umplanung. Lesekopie wb-kapazitaetenplaner-sprint fuer das Kontor-Widget.
v3.5.1: Review-Anteil im Schritt einstellbar (vlauf.review, Standard 20 %).
v3.5.0: Rolle Review je Prozessschritt (zweite Ablage im kleinen V, Review-Workitems aus ClearQuest am Titel erkannt); Lesekopie mit entwickler/reviewer je Schritt.
v3.4.3: Auftragsordner – vorhandenen Ordner zur Issue-ID weiterverwenden; beim Oeffnen/Fokus pruefen, ob die Ordner noch da sind (fehlt/umbenannt).
v3.4.2: Flow aufgeklappt -- vollstaendige Workitem-Liste (auch closed, Ausgeblendete, ohne Release), keine doppelten Zeilen mehr.
v3.4.1: Lesekopie traegt Plandaten der FCs (fcPlan) fuer die Issue-Kacheln im Kontor.
v3.4.0: ClearQuest-Workitems den Prozessschritten zuordnen (ersetzen eigene), Flow: BC nur BC-Release, FC nur verknuepfte FCs, Auftraege ausblenden; Szenarien dauerhaft aus.
v3.3.0: Forecast (aus der Auswertung umgezogen) -- offener Restaufwand je Mitarbeiter gegen Kapazitaet im Horizont, Prognose-Ende; Lesekopie wb-kapa-stand traegt forecast.
v3.2.0: Auftragsordner anlegen (Ablage-Wurzel, Unterordner, auftrag.json; ZIP-Fallback), aktiver Auftrag fuer alle Werkzeuge, Rueckmeldung der Werkzeuge je Schritt im V.
v3.1.0: Lesekopie mit allen Issues, Beteiligten und angemeldetem Mitarbeiter (Kontor: meine Auftraege, V-Ampel).
v3.0.0: V-Durchlauf je Auftrag -- Mitarbeiter je Prozessschritt (Flow, Drag & Drop),
  Workitems im Werkzeug, Grobplanung nach V und Kapazitaet, L1 aus der Issue-Beschreibung,
  Lesekopie wb-kapazitaetenplaner-auftraege fuer die V-Werkzeuge.
```

## v2.x

```text
v2.99.0: Import-Briefing -- was sich mit dem neuen Quellenmaterial geaendert
  hat. Beim Import vergleicht CAPLAN den bisherigen Plan mit dem neuen Stand
  (buildImportDiff, rein): je Workitem neu, geaendert, abgeschlossen,
  entfallen; geaendert = Start/Ende (+/- AT), Restaufwand, Bearbeiter,
  Status, Issue-Freigabe. Zuordnung ueber die Kennung, ohne feste Kennung
  ueber BC + Titel; Mitarbeiter ueber den Namen (Re-Import vergibt neue IDs).
  Fenster direkt nach dem Import, danach dieselbe Liste in der Kachel M0
  bis zum naechsten Import (ptool_import_diff, im Lizenztor). Je Workitem
  eine Zeile, Gruppen Geaendert / Neu / Abgeschlossen / Entfallen.
  Sicht: "Nur meine" -> nur Workitems, die vorher oder jetzt mir gehoeren,
  der andere Bearbeiter heisst "Kollege". "Alle Daten" -> alle eingeblendeten
  Mitarbeiter mit Namen. Gefiltert wird erst bei der Anzeige
  (viewImportDiff) -- Umschalten wirkt sofort, auch im offenen Fenster.
v2.98.0: Briefing -- was heute ansteht. Nach der Anmeldung einmal am Tag je
  Person ein Fenster, danach als Kachel M0 "Heute" oben im Dashboard. Beide
  zeigen dieselbe Liste (BriefingList): oben Kennzahlen (starten heute,
  faellig in 5 AT, ueberfaellig, BCs gelb/rot, Tage Ueberlast), darunter
  kurze Saetze. Eine Zeile springt in die passende Ansicht, eine Kennung
  oeffnet das Workitem. Gerechnet wird offline aus dem, was CAPLAN ohnehin
  hat: Analyse (Prognose), Lastkarte, Abwesenheitskarte, Feiertage
  (buildBriefing, rein und einzeln pruefbar). Horizonte tragen ihr Datum
  ("bis Fr 16.10.") statt "diese Woche".
  Die Import-Erinnerung (v2.75.0) ist darin aufgegangen: Ist der letzte
  Import nicht von heute, kommt das Fenster bei jedem Start, mit der
  Datenstand-Zeile oben und "Jetzt importieren".
  Sichtschutz: nur eigene Workitems. Ein fremder Vorgaenger erscheint mit
  Kennung und Titel, der Name nur in der erweiterten Ansicht (wie M5).
  ptool_brief_seen merkt "heute gezeigt" je Person ueber eine Pruefsumme
  des Namens -- Ansichtseinstellung, daher nicht im Lizenztor.
  Offline: React, ReactDOM, SheetJS und Schriften stehen seit 11.10. in der
  Datei; der Start ist mit gesperrtem Netz geprueft.
v2.97.1: Restaufwand aendern verschob fremde Termine. propagateDependencies
  ignorierte changedPkgId und schob JEDES Workitem im Plan, das vor dem Ende
  seines Vorgaengers startet (bei CQ-Daten viele). Jetzt nur das geaenderte
  WI und seine Nachfolger. Das Bearbeiten-Fenster schreibt nur, was sich
  geaendert hat: reiner Restaufwand -> keine Termine, keine Kette.
v2.97.0: Umplanung nennt den Grund (Entscheidung Maik: automatisch, kein
  Freitext). runAnalysis legt je Workitem r.grund an -- Auslastung (Spitze,
  Tag, gleichzeitige WIs), Vorgaenger, zu wenig Kapazitaet bis Planende,
  Vorrang anderer WIs mit frueherem BC-Ziel. Anzeige auf der Karte, Excel-
  Spalte \"Grund\". Fremde Namen erscheinen nie, nur Kennung und Titel.
v2.96.5: Flow-Sortierung ueberlebt den Neustart (ptool_flow_sort, Ansichts-
  einstellung wie ptool_bc_sort, daher nicht im Lizenztor). Ist die sortierte
  Spalte ausgeblendet, gilt die Ausgangsreihenfolge.
  Committed-Termin (ImplementationFreeze) wird beim Import wie BC-/FC-Ziel nach
  JJJJ-MM-TT gewandelt; ein bereits gespeicherter Issue-Index wird beim Lesen
  angeglichen. Vorher stand der Rohwert in der Spalte, im KW-Modus "KW NaN".
  Flow-KW nutzt jetzt isoWeek(): die eigene Formel lag an rund jedem dritten
  Tag eine Woche daneben (13.11.2026 zeigte KW 45 statt KW 46).
v2.96.4: Sortierungen geprueft.
  Flow-Tabelle: sortierte nach a[Spaltenschluessel] -- 9 von 13 Schluesseln
  (Status, Fehlt, BC, FC, Pred. Delivery, Rest, Gesamt, Entw., Fortschritt)
  gibt es am Issue nicht, der Klick zeigte nur den Pfeil. Jetzt eine
  Wertfunktion je Spalte (flowSortValue), Zahlen numerisch, Leerwerte immer
  ans Ende, dritter Klick = Ausgangsreihenfolge (wie Termin-Radar).
  Termin-Radar: Knopf \"zurueck zur Standardsortierung\" rief bcSortClick
  zweimal mit demselben alten Zustand auf -- bei aufsteigender Sortierung
  kippte er nur auf absteigend. Jetzt eigener Ruecksetzer.
  Rohdaten: Zahlen sortierten als Text (8 hinter 120), Leerwerte standen
  aufsteigend vorn; Zahl als Zellwert liess die Ansicht abstuerzen.
v2.96.0: Flow -- Issues an einem PVER (Typ des gemappten Release) erscheinen
         nicht als Issue-Zeile, sondern mit je einer Zeile pro Workitem
         (\u2699). Ebene nach WI-Status, Ampel und \"Fehlt\" gegen das
         geplante Ende des Workitems. Der Issue-Index traegt dafuer pver/pv
         (und den Issue-Typ); aeltere Staende brauchen einen neuen Import.
v2.95.2: Umplanung (Karten): Titel wurden fest nach 35 Zeichen abgeschnitten,
         egal wie breit die Karte war. Jetzt bis zwei Zeilen ueber die volle
         Breite, dann Auslassung; voller Titel im Tooltip. Ein Klick auf die
         Karte oeffnet das Workitem (wie in der Liste ueber \"Bearbeiten\").
         Flow-Blocker-Dialog: Titel fehlte ganz (las name statt title) und war
         auf 30 Zeichen gekuerzt.
v2.95.1: Flow -- Ablieferwunsch des Auftraggebers je Issue in der Spalte
         \"BC Wunsch\" (Datumsfeld in der Zeile, ptool_flow_wunsch). Liegt die
         Prognose dahinter, meldet \"Fehlt\" \"Wunsch +n AT\" (gelb).
         Dabei behoben: Blocker, Prioritaeten, Ebenen von Hand und
         WIP-Limits wurden nie gespeichert und waren nach jedem Neuladen
         weg. Ebenen von Hand setzt nur noch ein neuer Import zurueck.
v2.95.0: Flow als schnelle Statusuebersicht.
         1. Kompakte Zeilen (Voreinstellung, Umschalter \"Kompakt/Ausfuehrlich\",
            ptool_flow_compact): eine Zeile je Issue -- Titel mit Kennung,
            Prognose und BC-Ziel ohne zweite Zeile; Details im Tooltip.
         2. Neue Spalte \"Fehlt\" neben dem Status: was fehlt, damit der
            Issue seinen BC-Termin schafft -- Verzug/knapper Puffer, Start
            ueberfaellig, ohne Workitem/Mitarbeiter/Start, FC-Angaben
            unvollstaendig. Auch im Excel-Export.
         3. FC-Pruefung: Tags und Beschreibung kamen nie im Flow an (jede FC
            zeigte \u274c). Der Issue-Index traegt sie jetzt.
         4. Excel-Export: Spalte \"BC Plan\" war immer leer.
v2.94.1: Flow -- die Breite der Spalte \"Bezeichnung\" ging verloren, sobald
         man eine andere Spalte zog, eintippte, verschob oder ausblendete.
         Vier Setter bauten die Einstellung aus order/w/hidden neu und
         liessen labelW weg. Alle Setter (Flow und Termin-Radar) uebernehmen
         jetzt den bisherigen Stand und ersetzen nur ihr Feld.
         Lehre: Wer einem Objekt ein Feld hinzufuegt, muss jede Stelle
         finden, die es neu zusammenbaut -- Object.assign statt Literal.
         Zweite Haelfte desselben Befunds: Nach EINER Aenderung schloss sich
         das Spalten-Menue, und die Suche war leer -- Flow wurde bei jedem
         Rendern neu aufgebaut. 18 Ansichten laufen jetzt ueber ViewHost und
         behalten ihren Zustand.
v2.94.0: Prognose nacheinander je Mitarbeiter (Entscheidung Maik).
         Bisher rechnete jedes Workitem, als haette es den Mitarbeiter fuer
         sich allein, und eine Pauschale (Aufschlag ab 80 % Last, je WI)
         schob danach Tage auf -- zwei parallele WIs mit zusammen 70 h
         landeten beide hinter dem 10. Arbeitstag. Jetzt bucht runAnalysis
         je Mitarbeiter einen Kalender freier Stunden: Reihenfolge
         BC-Ziel, dann Planstart, dann Kennung; Start frueestens heute, am
         Planstart und am Tag nach den Vorgaengern; spaeter priorisierte
         WIs fuellen Luecken. WIs unter nicht freigegebenen Issues kommen
         zuletzt und belegen nichts. Die Pauschale entfaellt.
         Die Anzeige der Last (Zeitstrahl, Matrix, Ampel-Status) bleibt
         planbasiert -- sie zeigt, wo der Plan nicht aufgeht.
v2.93.3: Die Lastkarte verlor Restaufwand. Der Rest wurde ueber die ganze
         geplante Laufzeit verteilt, gebucht aber nur ab heute -- bei einem
         halb gelaufenen WI fehlte die Haelfte, ein ueberfaelliges WI
         verschwand ab heute ganz (8 h auf einem vergangenen Tag statt 40 h).
         Jetzt liegt der Rest vollstaendig ab heute: ueber die verbleibenden
         geplanten Tage, je Tag hoechstens die Tageskapazitaet, der Ueberhang
         laeuft ueber das geplante Ende hinaus. Noch nicht begonnene WIs
         bleiben, wie sie sind. Im Zeitstrahl zeigen vergangene Tage die
         geleistete Arbeit (Aufwand minus Rest).
         Wirkung: Auslastung, Matrix, Flow-Team, Dashboard und die
         Ueberlast-Pruefung der Analyse sehen mehr Last -- mehr Rot, und
         Prognosen koennen sich nach hinten verschieben.
         Lehre: Ein Restwert ist schon eine Differenz. Wer ihn noch einmal
         anteilig kuerzt, zieht das Geleistete zweimal ab.
v2.93.2: Flow-Team -- die Prozentzahl gilt fuer die naechsten 4 Wochen.
         Geplante Last im Fenster (dieselbe Lastkarte wie Zeitstrahl und
         Wochenmatrix) gegen die verfuegbaren Stunden ohne Abwesenheiten und
         Feiertage. Bisher stand der GESAMTE eigene Restaufwand -- auch was
         erst in Monaten geplant ist -- gegen pauschal 4 Wochen.
v2.93.1: Flow -- Restaufwand je Mitarbeiter. Ein Issue trug bisher seinen
         GESAMTEN Restaufwand bei jedem beteiligten Mitarbeiter: wer eines
         von vier Workitems hatte, bekam alle vier angerechnet (Anna 361 %).
         Jetzt zaehlt im Team nur der eigene Anteil; die Aufteilung steht an
         jeder Team-Zeile (\"70 h von 196 h\"), auf den Karten und als
         Tooltip in den Spalten Rest und Entw. Fremde bleiben \"Kollegen\".
v2.93.0: Aufraeumen nach der Durchsicht, Flow ohne Rohdaten.
         1. Flow hatte KEINEN Sichtschutz (elftes Leck): Team, Timeline und
            Karten nannten gesperrt alle Entwickler. Fremde heissen jetzt
            \"Kollegen\". Der Leck-Scan sah es nie -- Flow war mit den
            Testdaten leer. Lehre: Eine Ansicht, die im Test leer bleibt,
            ist nicht geprueft, sondern nur aufgerufen.
         2. Flow liest einen Issue-Index (ptool_issues) statt der Rohdaten.
            Die Rohdaten verwirft saveAll ohne Hinweis ab 4 MB oder bei
            vollem Speicher; nach dem Neustart war Flow leer. Der Index ist
            klein, wird separat gesichert und ist im Backup enthalten. Die
            Phasenlogik der Umbuchung liest ihn ebenfalls.
         3. Die Analyse rechnet auf den angezeigten Terminen: \u21c4 wirkt
            jetzt auch auf Termin-Radar, Ampel und Umplanung.
         4. Entfallen: der Knopf \"Simulation\" (allein ohne Wirkung) und das
            nie erreichbare Fenster \"Was-waere-wenn\".
         5. Flow-Team: Auslastung las emp.hoursPerWeek -- das Feld heisst
            weeklyHours. Jeder stand auf 40 h statt seiner Wochenzeit.
         6. Schalter \"Workitems\" mit Haken statt des Zustandstexts
            \"Nur FC-Ebene\".
v2.92.2: Zahlen vereinheitlicht -- Durchsicht aller Ansichten.
         1. EINE Ampel (bcAmpel/ampelOfDelta) fuer BC-Planung, Dashboard,
            Flow, die Farbe der Spalte Delta AT und Dashboard-Kachel M6.
            Gelb = 0..5 AT Puffer VOR dem Ziel, Rot = nach dem Ziel. Bisher
            hiess Gelb "bis 5 AT zu spaet", und ein BC genau auf dem Ziel
            war gruen -- obwohl die Legende "Knapp (<=5 AT Puffer)" sagte.
            Wirkung: die Ampel wird strenger.
         2. Szenarien und Bericht rechnen mit der Prognose (capEnd) wie das
            Termin-Radar. Mit dem geplanten Ende blieb ein Ausfall im
            Szenario wirkungslos ("Anna faellt 6 Wochen aus" -> "kein BC
            verschiebt sich", das Radar zeigte nach Anwenden +18 AT).
            Ein Szenario wird gegen den Plan OHNE aktives Szenario
            verglichen (baseAbsMap); vorher steckten dessen Ausfaelle
            schon im "heutigen Plan".
         3. AT-Werte tragen "AT": Umplanungskarten ("+7 Tage"), Zeitplan
            der Umplanungsliste, Szenarien und Bericht ("T").
         4. Ein Workitem mit Verzug steht nicht mehr gruen unter OK,
            sondern mindestens unter PUFFER.
         Lehre: Wer eine Kennzahl an zwei Stellen zeigt, muss sie an einer
         Stelle rechnen. Drei Enddaten fuer einen BC waren drei Funktionen.
v2.92.1: Die Startmaske lief beim Anmelden zweimal ab. Sie war innerhalb
         von Planungstool definiert; die Startmeldung "Daten vom ...
         geladen" loeste zwei Neuaufbauten aus (beim Erscheinen und nach
         3 s beim Verschwinden). Dabei ging auch ein schon getippter Name
         verloren. Jetzt BootScreenOverlay auf Modulebene.
v2.92.0: Navigation nach der Werkbank-Seite.
         Desktop: die Seitenleiste ist ein "roter Faden" -- eine feine
         Linie, die aktive Ansicht sitzt als leuchtende Raute darauf, ohne
         Kaesten um die Eintraege. Eingeklappt bleibt die Linie, die aktive
         Ansicht wird zur Kugel.
         iPhone (unter 768 px): die Symbolspalte entfaellt, dafuer ein
         glaesernes Dock unten mit fuenf Hauptansichten; die aktive hebt
         sich als Kugel heraus und traegt ihren Namen. "Mehr" oeffnet die
         volle Seitenleiste als Schublade (Suche, Zoom, Daten, Thema,
         Info-Ansichten); eine Wahl darin schliesst sie wieder. Steht man
         in einer Ansicht ausserhalb des Docks, traegt "Mehr" deren Kugel.
         Linien-Symbole (24er Raster, currentColor) statt Emoji in der
         Navigation -- sie folgen Thema und Zustand. Die Emoji in den
         Ansichten selbst bleiben vorerst.
         Bewusst nicht uebernommen: das Ziehen der Kugel und die Welle
         beim Wechsel. Auf einem Arbeitswerkzeug kostet beides Zeit, ohne
         etwas zu sagen.
v2.91.0: Dunkles Thema nach der Werkbank-Seite ("Nacht"). Umschalter im
         Mehr-Menue: System -> Hell -> Dunkel (ptool_theme). "System" folgt
         prefers-color-scheme; das Attribut setzt ein Skript im Kopf, bevor
         das erste Bild steht.
         Weil die Farben seit v2.89.0 Tokens sind, ueberschreibt das Thema
         nur den Token-Block. Zwei Dinge musste es trotzdem anfassen:
         1. Neue Rolle onLight -- dunkle Schrift auf hellen Fuellungen
            (Amber, Gruen, Mint). Bisher stand dort A.text, das im dunklen
            Thema hell wird: helle Schrift auf Amber (1,5:1). Betroffen
            waren die Prozentzahlen im Zeitstrahl, die Teamzeilen und
            Knoepfe auf Mint.
         2. --c-ink-rgb treibt Schatten und Abdunkelung. Im dunklen Thema
            ist es fast Schwarz, nicht die (helle) Textfarbe.
         3. Vier umgekehrte Pillen (aktiver Filter, Zieh-Etikett) trugen
            Weiss auf Textfarbe -- im dunklen Thema Weiss auf Hell. Jetzt
            Flaechenfarbe auf Textfarbe, in beiden Themen die Umkehrung.
         Kontrast vorab gerechnet: Text auf Grund 16,5:1, gedaempfter Text
         5,7:1, Ink-Farben auf ihren Tints >= 6,5:1, Weiss auf Coral/
         Violett/Lila >= 4,7:1. Das Signet zeichnet mit Tokens; das Favicon
         bleibt fest, Browser-Tabs haben kein Thema.
v2.90.1: Drei Anzeigefehler.
         1. Die Prozentzahl im Zeitstrahl stand weiss auf jedem Warnbalken --
            auf Amber 2,2:1. Jetzt weiss nur auf Coral (Ueberlast, 4,5:1),
            dunkel auf Amber (9:1); der Textschatten entfaellt.
         2. Das Avatar-Kaestchen im Dashboard: v2.89.0 hatte in jedem
            Stilobjekt mit Mint-Hintergrund die weisse Schrift auf onMint
            gestellt -- auch hier, wo Mint nur einer von zwei Zweigen war.
            Der andere Zweig ist Lila, dort stand seitdem dunkle Schrift.
            Die 26 uebrigen Stellen sind einzeln geprueft und richtig.
         3. Der Dashboard-Kopf drueckte Name und Stand auf schmalen
            Geraeten zu einer Spalte von Wortbreite zusammen, weil die
            beiden Knoepfe in derselben Zeile blieben. Jetzt bricht er um.
         Lehre: Eine Ersetzung, die nach "Mint irgendwo im Objekt" sucht,
         muss den Zweig pruefen, in dem die Farbe steht. Ternaere haben
         zwei Hintergruende.
v2.90.0: Werkbank-Optik, helles Thema. Gleiche Formensprache wie die
         Werkbank-Seite: Archivo und JetBrains Mono, Teal als Akzent,
         Milchglas auf kuehlem Papierweiss.
         1. Palette neu, jeder Wert vorab auf Kontrast gerechnet: Text auf
            Grund 15,6:1, Schrift auf Teal 6,0:1, Weiss auf Coral 4,5:1,
            alle Ink-Farben ueber 4,5:1. Amber ist nur noch Ampel und
            Warnung -- der Akzent ist Teal (Werkbank "frei").
         2. Die Abwesenheitsfarben kollidierten mit der Ampel (Krank war
            Coral, Gleitzeit Amber) -- derselbe Fehler wie bei den
            Avatarfarben in v2.42.0. Jetzt Blau, Magenta, Lavendel, Grau,
            Schiefer.
         3. Glas an Seitenleiste, Titelzeile, Dashboard-Kacheln, Menues und
            17 Dialogen. Gantt, Matrix und Tabellen bleiben deckend:
            backdrop-filter ueber mitscrollenden Zeilen ist auf iOS der
            teure Fall. Die drei Farbflaechen im Hintergrund stehen still,
            ein animierter blur(90px) wuerde jedes Bild neu rechnen.
            "Effekte aus" im Mehr-Menue schaltet Glas und Flaechen ab
            (ptool_fx); das System-Signal "weniger Transparenz" ebenso.
         4. Die Schrift wird im Kopf geladen. RICHTIGSTELLUNG zu v2.89.0:
            DM Sans fehlte nicht -- React haengte den Link in den Koerper,
            die Pruefung hatte nur den Kopf durchsucht. T-04 stand also zu
            Recht auf Bestanden; v2.89.0 hatte ihn faelschlich geoeffnet.
         5. Ueberschriften breit gesetzt (font-stretch), Abschnittslabels
            der Navigation in Mono mit Sperrung, Ziffern tabellarisch.
         Datenfarben (BC-Farben in ptool_releases, Avatare) bleiben wie sie
         sind -- sie gehoeren dem Nutzer, nicht dem Thema.
         Lehre: Eine Pruefung, die nur an einer Stelle sucht, beweist nur
         fuer diese Stelle etwas. "Kein Link im Kopf" ist nicht "kein Link".
v2.89.0: Design-Tokens. Farben, Radien, Schriftgroessen und Schriften
         stehen als CSS-Variablen in EINEM Block (:root im Kopf). Vorbereitung
         fuer die Werkbank-Optik (v2.90.0) und das dunkle Thema (v2.91.0).
         1. Die Palette A zeigt auf CSS-Variablen. A_HEX haelt die Hexwerte
            fuer alles, was gespeichert wird: BC-Farben landen in
            ptool_releases, und eine Variable in den Daten waere nach jedem
            Themenwechsel falsch. PKG_COLORS, Avatar- und Auswahlfarben
            bleiben deshalb Hex.
         2. 80 Alpha-Kuerzel (A.coral plus "55", statusColor plus "18") laufen
            ueber alpha(). An eine Variable angehaengt waere "55" ungueltiges
            CSS, und die Flaeche verschwaende still -- 28 dieser Stellen
            hingen nicht direkt an A, sondern an daraus abgeleiteten
            Variablen. alpha() baut fuer Variablen ein color-mix (iOS ab
            16.2, Chrome ab 111). solidTint der Flow-Ansicht nutzt tint().
         3. 226 feste Hex-Werte und die rgba()-Werte von Text, Flaeche und
            Rand stehen jetzt als Variable. Dabei wurden die Tailwind-Toene
            (Rot, Gruen und Gelb aus Tailwind) auf die Palette gezogen -- vorher
            gab es zwei Rot, zwei Gruen und zwei Gelb nebeneinander.
            Neue Rollen: onMint, onAccent, coral-/amber-/green-/mintInk
            (Schrift), coral-/amberLine (Rand), surfaceAlt, weekend,
            heatHigh, die fuenf Abwesenheitsfarben und die Scrollleiste.
         4. Weisse Schrift auf Mint hatte 1,8:1 Kontrast (WCAG verlangt
            4,5:1). 27 Stellen (Knoepfe, aktive Schalter, Haken) tragen
            jetzt onMint (11:1).
         5. 400 Radien in 15 Groessen -> 6 Stufen (--r-xs bis --r-pill).
            869 Schriftgroessen in 26 Groessen -> 10 Stufen (--fs-micro bis
            --fs-3xl). Sichtbare Folge: 14 px wird 15, 16/18 werden 17,
            19-24 werden 22, 4/5 px Radius werden 6, 10/11 werden 12.
         6. Sichtbarer Fokusrahmen (:focus-visible). Er ueberstimmt die
            zehn inline gesetzten outline:none.
         Bewusst NICHT in dieser Version: die Schrift selbst wird noch nicht
         geladen (kommt mit Archivo in v2.90.0), Glas-Optik, dunkles Thema,
         die Kollision der Abwesenheitsfarben mit der Ampel (die Werte
         aendern sich mit der neuen Palette ohnehin), die Pixelwerte in den
         HTML-Zeichenketten des Tooltips und der Startsequenz.
         Lehre, dieselbe wie v2.88.3 auf anderem Gebiet: Eine Farbe, die
         ueber Umwege weitergereicht wird, ist ein eigener Kandidat. Die
         Suche nach A.x plus "hh" allein haette 28 Stellen uebersehen.
v2.88.6: v2.88.5 aus v2.88.2 neu aufgebaut. Die vollstaendige Datei von
         v2.88.5 war nicht mehr greifbar (das Projekt liefert nur die ersten
         256 KB). Alle Aenderungen aus v2.88.3 bis v2.88.5 sind nach den
         Fundstellen im Projekt wortgleich nachgezogen und gegen den
         Pruefstand belegt.
         Dabei aufgefallen und mit behoben -- drei Stellen, an denen v2.88.5
         die Zahl auf AT umgestellt, die Beschriftung aber nicht mitgezogen
         hatte:
         1. Umplanungs-Export: die Zeile schrieb "Verschiebung (AT)", die
            Kopfzeile verlangte "Verschiebung (Tage)". json_to_sheet legte
            dadurch eine leere Spalte an und haengte die Werte hinten an.
         2. Umplanungskarte: "+n Tage Verschiebung" bei einem AT-Wert.
         3. Konflikt-Kaskade: "groesste Verzoegerung ... Tage" bei einem
            AT-Wert, waehrend die Zeile darueber schon "AT" sagte.
         Dieselbe Lehre wie v2.88.2: Zahl und Beschriftung gehoeren in
         dieselbe Pruefung.
v2.88.5: Anforderungsverzeichnis nachgezogen. 20 IDs waren doppelt
         vergeben; die erste Fundstelle behaelt ihre ID, jede weitere hat
         die naechste freie Nummer ihres Praefixes bekommen:
         G-23 -> G-27, Z-19 -> Z-37, Z-20 -> Z-38, Z-21 -> Z-39, Z-22 -> Z-40, Z-23 -> Z-41, Z-24 -> Z-42, Z-26 -> Z-43, Z-27 -> Z-44, Z-28 -> Z-45, Z-25 -> Z-46, ACC-10 -> ACC-13, ACC-09 -> ACC-14, ACC-08 -> ACC-15, R-04 -> R-06, F-25 -> F-32, F-26 -> F-33, F-27 -> F-34, F-28 -> F-35, F-29 -> F-36.
         Zwei Annahmen widersprachen dem Feiertagskalender aus v2.71.0
         ("Keine Feiertage", "Feiertage kennt CAPLAN nicht"). V-07 behauptete
         Abhaengigkeitspfeile, die Komponente wird aber nirgends eingebunden.
         Neu: D-10 localDay, D-11 Analyse auf der Abwesenheitskarte,
         D-12 Tageskapazitaet beim Nachziehen, V-12 ISO-Kalenderwoche,
         BC-A-2 AT ueberall ausser Countdowns. Keine Aenderung am Verhalten.
v2.88.4: Die Umplanung zeigte bei jedem ueberfaelligen Workitem "NaN Tage
         ueberfaellig". Gerechnet wurde new Date()+0 -- das Plus verbindet
         ein Date mit einer Zahl zur ZEICHENKETTE, und eine Zeichenkette
         minus ein Datum ist NaN. Jetzt die Differenz zweier Kalendertage
         ueber localDay. Kalendertage sind hier gewollt (Countdown,
         beschriftet mit "Tage"), siehe LH-OP-17.
v2.88.3: Rechenbasis vereinheitlicht -- vier Stellen rechneten auf einer
         anderen Grundlage als ihre Nachbarn.
         1. runAnalysis baute sich eine eigene Abwesenheitskarte nur aus
            den gemeldeten Abwesenheiten. Feiertage (v2.71.0) und Ausfaelle
            eines aktiven Szenarios (v2.72.0) kamen dort nie an: capEnd,
            Ampel, Termin-Radar und Umplanungsstatus waren zu optimistisch,
            waehrend Monats-Soll und Zeitstrahl sie laengst abzogen. Die
            Analyse nimmt jetzt absenceMap entgegen, die EINE Karte, die
            alle drei Quellen enthaelt. Ein aktives Szenario wirkt damit
            bewusst auch auf die Prognose.
         2. Zwei Lastkarten mit gleichem Tagessatz, aber verschiedener
            Auswahl: die Anzeige zaehlte Workitems unter nicht freigegebenen
            Issues mit, und ein ausgeblendeter BC senkte die angezeigte Last
            seiner Mitarbeiter. Jetzt rechnen Zeitstrahl und Wochenmatrix
            aus buildLoadMap. Ein Filter blendet aus, er entlastet nicht.
         3. Verzug in Szenarien, Umplanung, Konflikt-Kaskaden und
            Was-waere-wenn stand in Kalendertagen -- dieselbe Familie wie
            v2.88.2. Alle laufen jetzt ueber workdaysBetween2, beschriftet
            mit "AT".
         4. propagateDependencies rechnete Nachfolger mit fest 8 h pro Tag.
            Ein MA mit 35 h/Woche hat 7 h -- nach jeder Verschiebung lag das
            gespeicherte Ende also frueher als das, was die Analyse daraus
            machte. Jetzt die Tageskapazitaet des Mitarbeiters.
         Dazu: M5 "Blockiert durch Vorgaenger" nannte gesperrt den Namen
         des Kollegen (neuntes Leck derselben Bauart) und zeigt jetzt
         "Kollege"; die globale Suche lieferte gesperrt fremde Workitems
         samt Namen (zehntes Leck) und liefert jetzt nur eigene. kwNum lag 2026 das ganze Jahr eine Woche daneben und
         wird durch isoWeek ersetzt; wdBetween ist nur noch ein Verweis auf
         workdaysBetween2. Das Favicon-Attribut enthielt unmaskierte
         Anfuehrungszeichen und schob Zeichen in den Seitenkopf; hinter
         dem schliessenden html-Tag stand ein verwaistes Codestueck.
         Beim Testen gefunden: new Date("YYYY-MM-DD") liest UTC. Ueber das
         Sommerzeit-Ende verloren getDays und workdaysBetween2 den letzten
         Tag (Fr 23.10. -> Mo 26.10. = 0 AT). localDay liest jetzt lokal.
         Lehre: Wer eine Karte, eine Einheit oder eine Abwesenheitsquelle
         einfuehrt, muss jede Stelle finden, die sich bisher selbst eine
         gebaut hat. Eine zweite Quelle ist eine Frage der Zeit, bis sie
         von der ersten abweicht.
v2.88.2: Die Ampel der BC-Planung und die Kachel "Groesste Verzuege" im
         Dashboard massen den Verzug in KALENDERTAGEN, waehrend die Spalte
         daneben ihn in Arbeitstagen ausweist. Zwei Folgen: das gelbe
         Fenster von 5 schrumpfte ueber ein Wochenende auf drei Arbeitstage,
         und die Dashboard-Kachel beschriftete ihren Wert mit "AT", obwohl
         Kalendertage darin standen -- eine Zahl, die anders heisst, als sie
         gerechnet ist.
         Beide Stellen nutzen jetzt workdaysBetween2 gegen DEADLINE_BUFFER.
         Dabei fiel ein dritter Fehler derselben Familie auf: deltaAT, das
         die Spalte Delta AT fuellt, zog pauschal 1 ab, um das inklusive
         Startdatum wegzurechnen. Bei einem Zieltermin auf einem Wochenende
         war dieser Abzug zu viel -- die Spalte zeigte einen Arbeitstag zu
         wenig. Auch sie laeuft jetzt ueber workdaysBetween2, damit Ampel
         und Spalte dieselbe Zahl meinen.
         Wirkung auf die Anzeige: BCs, deren Verzug ueber Wochenenden
         laeuft, kippen von Gelb nach Rot -- die Ampel wird strenger, nicht
         milder, weil vorher Wochenendtage das Budget mitverbraucht haben.
         Lehre, verwandt mit dem Einheitenfehler aus v2.84.0: eine Zahl und
         ihre Beschriftung gehoeren in dieselbe Pruefung. "AT" am Label
         macht aus Kalendertagen keine Arbeitstage.
v2.88.1: Achtes Leck derselben Bauart, diesmal in der BC-Planung: die
         Kapazitaetstabelle je Mitarbeiter, die Engpass-Spalte und das
         kritische Workitem nannten Namen des ganzen Teams, auch ohne
         erweiterte Ansicht. Der Grund ist der bekannte: computeCapacity
         baut die Zeilen aus employees, und der Sichtschutz sass nur an
         den Ansichten, die Workitems auflisten -- nicht an denen, die
         RECHNEN. Aggregierte Zahlen fuehlen sich harmlos an, aber sobald
         eine Zeile je Person entsteht, ist es eine Namensliste.
         Gefixt an der Quelle: fremde Zeilen werden zu einer einzigen
         Sammelzeile ("N weitere Mitarbeiter") verrechnet. Bedarf,
         Verfuegbarkeit und Deckungsluecke bleiben dadurch unveraendert
         -- die Ansicht verliert nur die Namen, nicht ihre Aussage. Da
         die Engpass-Spalte aus derselben Zeilenliste liest, ist sie
         damit ebenfalls versorgt.
v2.88.0: Aus der Auslastung nach Mitarbeiter fuehrt ein Pfeil (\u2197) an
         jeder BC-Zeile direkt in die Auslastung nach BC: dieselbe BC,
         aufgeklappt, in die Mitte gescrollt und kurz umrandet. Der Klick
         auf die Zeile bleibt, was er war -- Auf- und Zuklappen. Ein
         Bedienelement, das schon eine Bedeutung hat, bekommt keine
         zweite; der Sprung ist deshalb ein eigenes, kleines Ziel.
         Das Hinscrollen kann erst NACH dem Rendern der Zielansicht
         geschehen. Der Wechsel merkt sich die Kennung im Zustand, ein
         Effekt loest sie ein und versucht es bis zu zwoelfmal -- findet
         er die Zeile nicht (Filter, ausgeblendete MA), sagt er das per
         Hinweis, statt still nichts zu tun.
v2.88.0: Kennungen sind ueberall anklickbar zum Kopieren. BC- und
         FC-Kennung in beiden Gruppierungen der Auslastung, BC-Planung,
         Dashboard-Zeilen, Zeiterfassung (Direktstart, Soll/Ist-Baum,
         Buchungs- und Auftragstabellen), Rohdaten-Tabelle und das
         Workitem-Fenster nutzen jetzt dieselbe CopyID-Komponente, die
         es seit Langem gibt -- vorher war sie nur an vier Stellen
         verdrahtet, und ueberall sonst musste man Kennungen abtippen.
v2.84.0: Zeiterfassung -- drei Reiter statt zehn gestapelter Bloecke.
         Die Ansicht stapelte Timer, Direktstart, Knopfreihe, Kennzahlen,
         Zeitraumfilter, Monatsuebersicht, abrechenbare Stunden,
         Soll/Ist-Baum, Buchungsliste und Tastenkuerzel untereinander --
         und der Direktstart aus v2.78 hat selbst dazu beigetragen.
         Der Grund war nicht die Menge, sondern dass DREI Aufgaben in
         ganz verschiedenen Rhythmen gemischt waren: buchen (vielmals am
         Tag), nachsehen (taeglich bis woechentlich), auswerten (einmal im
         Monat). Wer buchen wollte, scrollte an Monatsauswertungen vorbei;
         wer auswertete, brauchte den Timer nicht.
         Kein Block entfaellt, jeder bleibt unveraendert -- er steht nur
         woanders. Die Kennzahl "Zeitraum" steht ab jetzt nur dort, wo
         sich der Zeitraum auch einstellen laesst.
v2.84.0: Flow -- Pruefung der Ebenen-Zuordnung. Die vier Ebenen entstehen
         aus drei benannten Kriterien (ein Workitem auf "started" -> 4,
         Issue-Status "committed" -> 3, "evaluated" -> 2) und einem
         Auffangbecken: alles Uebrige faellt in Ebene 1. Ebene 1 ist damit
         kein Kriterium, sondern der Rest -- ein umbenannter oder neu
         eingefuehrter LCS rutscht still dorthin, und "closed"/"canceled"
         werden auf Issue-Ebene nirgends abgefragt.
         Statt diese Frage einmalig an fremden Daten zu beantworten,
         beantwortet sie das Werkzeug ab jetzt selbst: eine Aufstellung
         aller vorkommenden Statuswerte mit Anzahl und Zielebene, die
         Auffangbecken-Faelle eigens ausgewiesen. Steht dort etwas
         Unerwartetes, traegt die Schaltflaeche die Zahl sichtbar vor sich
         her. Keine Daten muessen dafuer das Haus verlassen.
v2.84.0: Flow -- neue Darstellung "Karten" neben Status, Team und
         Timeline. Die Tabelle mit dreizehn Spalten zwingt zum Scrollen
         nach rechts, und dabei verliert man die Zeile aus dem Blick.
         Die meisten dieser Spalten sind ausserdem Datumsangaben, die man
         nur IM VERHAELTNIS zueinander liest: die Frage ist nicht
         "Pred. Delivery" und "BC Plan" je einzeln, sondern ob das eine
         hinter dem anderen liegt. Auf der Karte steht das als EINE
         Aussage: "liefert 16.12. - Ziel 16.10. - +43 AT zu spaet".
         Der Aufbau folgt der Rangfolge der Fragen: Deadline zuerst
         (Ampelrand und Verzugszeile), dann der Arbeitsstand (die Spalte,
         in der die Karte steht), dann fehlende Zuordnung (Warnmarken),
         zuletzt der Restaufwand.
         Bewusst ZUSAETZLICH und nicht als Ersatz: die Tabelle bleibt
         unveraendert und bleibt Voreinstellung. Wer die Karten nicht
         mag, verliert nichts.
v2.84.0: Die Fusszeile der Seitenleiste ("Daten" und das Mehr-Menue)
         wurde nach unten aus der Leiste geschoben und abgeschnitten.
         Ursache war dieselbe Flexbox-Falle wie in v2.75.4, nur
         senkrecht: die mittlere Zone trug flex:1 und overflowY:auto,
         aber kein minHeight:0. Ein Flex-Element hat voreingestellt
         min-height:auto und schrumpft nicht unter seine Inhaltshoehe --
         statt zu scrollen wuchs die Zone und schob die Fusszeile aus der
         Leiste, die overflow:hidden traegt. Je mehr Mitarbeiter in den
         Filtern standen, desto frueher verschwand sie.
         Lehre, zum zweiten Mal: flex:1 mit overflow braucht IMMER die
         passende min-Angabe -- minWidth:0 in der Zeile, minHeight:0 in
         der Spalte. Ohne sie ist das overflow wirkungslos.
v2.84.0: Drei Anzeigekorrekturen.
         Erstens stand in der Auslastung der Titel NEBEN der Beschreibung
         statt darueber. Schuld war eine Regel aus v2.45.0: ab einer
         Spaltenbreite von 360 Pixeln wurde auf eine Zeile umgeschaltet,
         Titel links, Meta rechts. Das ist genau falsch herum -- breit
         zieht man die Spalte, WEIL die ClearQuest-Titel lang sind, und
         dann teilte die Regel die Zeile und schnitt beide Haelften ab.
         Jetzt immer zwei Zeilen: Titel oben auf voller Breite,
         Beschreibung darunter. Zwei Zeilen passen in ROW_H, drei taten
         es nie -- das war das eigentliche Problem von damals.
         Zweitens war im Flow ausgerechnet die Spalte "Bezeichnung" auf
         240 Pixel festgenagelt, also die mit den langen Texten. Sie
         bekommt dasselbe Ziehband wie alle anderen; die Breite liegt
         unter flowCols.labelW und nicht in w, weil die Spalte weder
         ausblendbar noch verschiebbar ist.
         Drittens kopierte die Umplanung "pkg.rn||pkg.id" -- rn ist der
         BC-NAME, und da er immer gesetzt ist, kam nie die Kennung
         heraus.
v2.84.0: Belastbares Laden der gespeicherten Daten. Eine Pruefung von 34
         Schluesseln gegen je zehn kaputte Werte ergab 23 Ausfaelle an
         sechs Schluesseln -- in jedem Fall eine weisse Seite ohne
         Rueckweg.
         Zwei Muster steckten dahinter. Erstens wurde nur auf null
         geprueft, nicht auf Form: releases/employees/absences machten
         "v!=null ? v : DEMO", eine Zahl oder ein Objekt kam also
         unveraendert durch und flog beim ersten Rendern als
         "releases.flatMap is not a function". Zweitens wurde der
         Behaelter geprueft, aber nicht sein Inhalt: [null,null] besteht
         Array.isArray und stirbt eine Ebene tiefer.
         Verhalten jetzt: teilweise beschaedigte Listen werden gerettet,
         verworfene Eintraege gezaehlt und gemeldet. Ein vollstaendig
         unbrauchbarer Bestand wird geleert und nachgefragt -- leeren
         oder importieren. Demodaten werden dabei NICHT eingesetzt; das
         saehe wie Datenverlust mit erfundenem Ersatz aus. Beim
         FEHLENDEN Schluessel bleiben sie die Erstausstattung.
         Lehre: Eine Null-Pruefung ist keine Formpruefung, und eine
         Formpruefung am Behaelter sagt nichts ueber seinen Inhalt.
v2.84.0: Der angezeigte Workitem-Titel laesst BC und FC weg. Beide
         stehen bereits kleingedruckt darunter; trugen die Titel aus
         ClearQuest denselben Namen noch einmal, stand er zweimal da und
         fuellte die knappe Breite mit einer Angabe, die eine Zeile
         tiefer ohnehin steht.
         Bewusst vorsichtig: entfernt wird nur ein ganzes Stueck,
         begrenzt von Trennern oder Rand -- eine FC "API" loescht also
         nichts in "APIs" oder "Rapid". Namen unter drei Zeichen bleiben
         unangetastet, und bleibt weniger als drei Zeichen uebrig, gilt
         der Originaltitel. Lieber doppelt als leer.
         Die Kuerzung ist REINE ANZEIGE. Gespeichert, exportiert und
         durchsucht wird weiterhin der Originaltitel -- sonst waeren
         Buchungen nach einer FC-Umbenennung nicht mehr wiederzufinden.
         Der volle Titel steht im Tooltip.
v2.84.0: Workitems mit Startdatum heute stehen ganz oben -- in der
         Schnellauswahl und als erste Gruppe im Direktstart.
         Die Schnellauswahl zeigte ohne Suchbegriff die ersten zwoelf
         Eintraege der Liste, also eine willkuerliche Auswahl: was heute
         anfaengt, konnte irgendwo dahinter liegen, obwohl es die
         wahrscheinlichste Antwort auf "worauf buche ich jetzt" ist.
         MIT Suchbegriff wird bewusst nicht umsortiert -- wer tippt,
         sucht etwas Bestimmtes und will die Treffer nicht nach einem
         fremden Kriterium verschoben bekommen.
         Im Direktstart werden diese Ziele aus "Zuletzt gebucht"
         herausgehalten, damit dieselbe Schaltflaeche nicht zweimal
         erscheint.
v2.84.0: Direktstart in der Zeiterfassung. Bis zu acht zuletzt gebuchte
         Workitems und alle aktiven Abrechnungsnummern liegen als
         Schaltflaechen offen -- ein Klick startet den Timer, ohne die
         Schnellauswahl zu oeffnen und zu suchen.
         Bisher fuehrten drei Wege zum Timer, und alle kosteten Schritte:
         Schnellauswahl (oeffnen, tippen, waehlen), Soll/Ist-Baum (BC
         aufklappen, FC aufklappen, winziges Dreieck treffen) oder
         Nachbuchung. Fuer die immer gleichen Ziele war das jedes Mal
         derselbe Umweg.
         Zwei Gruppen statt einer Liste: "Zuletzt gebucht" beantwortet,
         woran jemand gerade arbeitet, "Abrechnungsnummern" ist die feste
         Auswahl, die ohnehin gepflegt wird. Die erste Gruppe entsteht aus
         den eigenen Buchungen -- niemand muss eine Merkliste fuehren --
         und ist auf acht begrenzt; mehr waere wieder etwas zum Suchen,
         und dafuer gibt es die Schnellauswahl.
v2.84.0: Auslastung nach BC -- unter jeder FC lassen sich die zugehoerigen
         Workitems aufklappen, einzeln je FC und voreingestellt zu.
         v2.40.0 hatte diese Zeilen entfernt, weil sie IMMER mitliefen:
         ein BC mit acht FCs zu je zehn Workitems ergab achtzig Zeilen,
         und die Uebersicht war keine mehr. Der Klappzustand loest genau
         das -- geschlossen bleibt die Ansicht so knapp wie bisher.
         Der Zustand liegt im vorhandenen exC, nicht in einem eigenen
         State: so wirkt die Schaltflaeche "FC" der Ebenenleiste auch
         hier, und "FC aufgeklappt" bedeutet in beiden Darstellungen
         dasselbe. Ihre Sperre greift in der BC-Darstellung folgerichtig
         nicht mehr, denn unterhalb der FC gibt es jetzt etwas zu sehen.
         Die Zeilen kommen aus GanttRow, derselben Komponente wie in der
         Darstellung nach Mitarbeiter. Ziehen, Tooltip und
         Simulationssperre verhalten sich dadurch identisch, statt ein
         zweites Mal nachgebaut zu werden und beim naechsten Fix zu
         divergieren.
v2.84.0: Die erste Spalte der Auslastung nach BC war nicht lesbar, auch
         nach dem Verbreitern nicht. Der Grund war nicht die Breite,
         sondern die Aufteilung: In der voreingestellt 240 Pixel breiten
         Spalte draengten sich in EINER Zeile Farbpunkt, Titel,
         Termin-Abzeichen, bis zu drei Kapazitaets-Abzeichen, Pfeil und
         die Schaltflaeche "Umbuchen". Alles ausser dem Titel stand auf
         flexShrink:0 -- der feste Anteil war mit rund 240 bis 345 Pixeln
         so breit wie die ganze Spalte. Der Titel bekam den Rest von
         nichts, und Verbreitern half kaum, weil der Rueckstand mehrere
         hundert Pixel betrug.
         Jetzt zwei Zeilen: oben der Name auf voller Breite, unten Termin
         und Abzeichen. "Umbuchen" ist auf das Zeichen verkuerzt; das Wort
         kostete rund 80 Pixel in jeder BC-Zeile.
         Lehre: Wenn Verbreitern nicht hilft, ist nicht die Breite das
         Problem, sondern die Zahl der festbreiten Nachbarn in derselben
         Zeile.
v2.84.0: Die BC-Planung zeigte Liefertermine Monate hinter dem Plan.
         Ursache war ein Einheitenfehler im Ueberlast-Zuschlag von
         capEnd: die Summe der ueberzaehligen STUNDEN wurde ohne
         Umrechnung als Anzahl ARBEITSTAGE angehaengt. Ein Tag mit 2,75
         Stunden Ueberlast kostete dadurch vier volle Arbeitstage statt
         eines halben.
         Der Fehler blieb nicht bei einem Workitem: capEnd eines
         Vorgaengers ist der frueheste Start des Nachfolgers, der
         Zuschlag wanderte also die Abhaengigkeitskette entlang und
         multiplizierte sich. In den Demodaten rutschte p11 von Mai auf
         Dezember, obwohl an genau EINEM Tag eine Ueberlast steht.
         Lehre: Ein Stundenwert darf nie unmittelbar als Tagesanzahl
         weiterverwendet werden. Wo zwei Einheiten aufeinandertreffen,
         gehoert die Umrechnung sichtbar in die Zeile.
v2.84.0: Abrechnungsnummern lassen sich zu Gruppen buendeln. Bisher lagen
         alle eigenen Buchungsziele in EINEM Topf, getrennt nur nach
         abrechenbar/intern -- ab einer Handvoll Nummern keine Ordnung
         mehr. Neu ist ein frei waehlbares Feld "Gruppe" mit Vorschlaegen
         aus den bereits vergebenen Werten.
         Zwei Entwurfsentscheidungen dahinter. Erstens traegt die Gruppe
         die BC-Ebene des Buchungsziels, das Kennzeichen bleibt die
         FC-Ebene: so kreuzen sich beide Ordnungen, statt einander zu
         verdraengen, und die Buendelung wirkt ohne Sonderweg in
         Soll/Ist-Baum, Schnellauswahl und Export. Zweitens wird die
         Gruppe bei jeder Anzeige neu aufgeloest statt in die Buchung
         kopiert -- eine Umbenennung ordnet dadurch auch alte Buchungen
         um, ohne an den erfassten Zeiten etwas zu aendern.
         Bewusst NICHT aus dem Nummernpraefix abgeleitet: das waere still
         falsch, sobald eine Nummer aus dem Schema faellt.
v2.84.0: In der Umplanung blieben fremde Mitarbeiter sichtbar. Die
         Kartenansicht fuellt ihre Karten aus zwei Quellen: aus analysis
         und aus allPkgs. In v2.75.2 wurde nur die erste um den
         Sichtschutz ergaenzt, die zweite blieb offen. Fremde erschienen
         deshalb mit leeren Spalten UMPLANEN/PUFFER/OK und gefuelltem
         Zweig UEBERFAELLIG -- unauffaellig genug, um durchzurutschen.
         Lehre: Speist sich eine Ansicht aus mehreren Quellen, muss der
         Sichtschutz an JEDER Quelle stehen. Eine Pruefung an der
         Hauptquelle beweist nichts ueber die Nebenquelle.
v2.84.0: Gestoppte Zeiten kamen am Workitem nicht an. Geschrieben wurde
         der beim Start EINGETIPPTE Name, ausgewertet wurde gegen den
         kanonischen Namen des erkannten Mitarbeiters -- mit striktem
         Zeichenkettenvergleich. matchEmployeeByName erkennt aber ohne
         Ruecksicht auf Gross- und Kleinschreibung und an einem
         eindeutigen Namensteil. Wer "anna" eintippte, wurde richtig
         erkannt, bucht aber unter einem Namen, den anschliessend jeder
         Filter aussortierte: die Buchung lag im Speicher, erschien aber
         weder in der Liste noch im Soll/Ist-Baum.
         Ab jetzt wird der kanonische Name geschrieben, und jeder
         Vergleich laeuft ueber sameEmpName, das beide Seiten erst
         aufloest. Bereits gespeicherte Buchungen zaehlen dadurch wieder
         mit, ohne dass Daten umgebaut werden muessen.
         Lehre: Ein Name, der unscharf erkannt wird, darf nicht scharf
         verglichen werden. Wo matchEmployeeByName entscheidet, muss
         auch der Vergleich darueber laufen.
v2.84.0: Auslastung -- waagerechtes Scrollen und Ziehen wiederhergestellt.
         Drei Ursachen lagen uebereinander. Erstens war der waagerechte
         Scrollbalken 6 Pixel hoch auf durchsichtiger Bahn: vorhanden,
         aber weder zu sehen noch zu greifen. Zweitens fehlte in der
         Flex-Kette ueber #main-scroll das minWidth:0 -- ein Flex-Element
         schrumpft ohne diese Angabe nicht unter seine Inhaltsbreite, der
         Scrollcontainer wurde also breiter als das Fenster statt zu
         scrollen. Drittens hing das Ziehen allein an setPointerCapture;
         schlaegt der Aufruf fehl (aelteres iPadOS) oder ist der Balken
         nur wenige Pixel breit, verlaesst der Zeiger das Element sofort
         und pointermove/pointerup kommen nie an. Der Zugzustand liegt
         jetzt zusaetzlich in einem Ref, window-Listener fangen den
         Zeiger ueberall ein. Neu dazu: ein Zug auf freier Flaeche
         verschiebt den Ausschnitt, und die Sperre im Simulationsmodus
         sagt am Balken, warum sie greift, statt stumm nichts zu tun.
v2.84.0: Gebucht wird nur noch auf eigene Workitems. Die Schnellauswahl
         bot bis hierher ALLE Workitems an -- fachlich falsch (man bucht
         nicht auf fremde Arbeitspakete) und zugleich das achte Leck: die
         Leck-Suche hatte die Schnellauswahl nie geoeffnet.
         Eigene Abrechnungsnummern bleiben unabhaengig davon buchbar --
         sie gehoeren keinem Mitarbeiter.
v2.75.2: Sechs weitere Lecks im Sichtschutz geschlossen. Gefunden mit
         einer systematischen Suche, die jede Ansicht und jedes Menue im
         gesperrten Zustand rendert und nach dem Namen eines fremden
         Mitarbeiters durchsucht -- Umplanung, Zeiterfassung, Filtermenue
         (Mitarbeiter und Teams), Szenario-Maske und Monatsauswahl.
         Lehre: Sichtschutz an einer Stelle einzubauen genuegt nicht.
         Jede Liste, die auf employees oder analysis zugreift, ist ein
         eigener Kandidat.
v2.75.1: Der Sichtschutz liess sich umgehen. Die Regel lautete
         "extView ODER kein erkannter Mitarbeiter" -- wer den Namen
         uebersprang oder sich vertippte, hatte kein "eigenes" und sah
         deshalb ALLES. Ein Klick auf "Ohne Namen fortfahren" genuegte.
         Jetzt gilt: nur die erweiterte Ansicht oeffnet fremde Daten.
         Ohne erkannten Namen sind personenbezogene Daten leer, nicht
         vollstaendig. Die BC-Struktur bleibt sichtbar, sie ist nicht
         personenbezogen.
v2.75.0: Sichtschutz, Import-Erinnerung und Namenserkennung beim Start.

         ZUM SICHTSCHUTZ, damit niemand ihn falsch versteht: Das Kennwort
         steht im Klartext in dieser Datei. Es MUSS dort stehen -- die
         Anwendung laeuft ohne Server, es gibt niemanden, der pruefen
         koennte. Ein Hash aendert daran nichts: wer den Code liest, liest
         auch die Pruefung und kann sie entfernen. Es ist ein Schutz gegen
         VERSEHENTLICHES Mitlesen und eine sichtbare Rollentrennung, kein
         Zugriffsschutz. Sind die Daten wirklich vertraulich, darf die
         Datei nicht an alle verteilt werden -- das ist eine Entscheidung
         ueber die Verteilung, nicht ueber diesen Code.
v2.74.0: Drei kleine Luecken geschlossen: XLSX-Export der Zeiten (SheetJS
         war seit jeher eingebunden, aber nur fuer den Import genutzt),
         eine Dashboard-Kachel fuer die erfasste Zeit und ein Sprung aus
         der Wochenmatrix in den Zeitstrahl der angeklickten Woche.
v2.73.0: REPORT -- ein Blatt statt sieben Ansichten. Die Zahlen fuer den
         Monatsabschluss lagen ueber Kapa, Zeit und Vision verstreut; wer
         berichten wollte, musste sie zusammensuchen. Der Bericht fasst
         Kapazitaet, Abrechnung und Termine fuer einen Zeitraum zusammen
         und ist auf Papier ausgelegt. PDF entsteht ueber den Druckdialog
         des Browsers -- keine zusaetzliche Bibliothek fuer etwas, das
         jedes System bereits kann.
v2.72.0: VISION -- benannte Szenarien statt eines fluechtigen Modus.
         Bisher gab es genau einen Simulationszustand, der beim Ausschalten
         verschwand. Ein Szenario haelt seine Annahmen fest: welche BCs
         umgebucht werden, wer wie lange ausfaellt und wer mit welcher
         Wochenarbeitszeit rechnet. Mehrere Szenarien stehen nebeneinander
         und lassen sich gegen den Ist-Plan und gegeneinander vergleichen.
         Kennzahl ist der Terminverzug je BC -- die Frage, die beim
         Umplanen wirklich zaehlt.
v2.71.0: Feiertagskalender. Bis hierher mussten Feiertage als Abwesenheit
         gepflegt werden -- wer das vergass, bekam ein systematisch zu
         hohes Monats-Soll, zu lange Workitem-Dauern und eine geschoente
         Auslastung. Die Feiertage werden jetzt aus dem Bundesland
         berechnet und wirken ueberall dort, wo Kapazitaet gerechnet wird.
         Umsetzung bewusst ueber die Abwesenheitskarte: sie ist der EINE
         Punkt, an dem alle 44 Kapazitaetsstellen bereits vorbeikommen.
v2.70.0: Eingeklappte Seitenleiste zeigt eine Symbolleiste statt einer
         leeren Spalte -- Navigation, aktive Ansicht und die Aktionen
         bleiben erreichbar. Der Einklappknopf sitzt jetzt oben neben dem
         Signet statt unten in der Ecke.
v2.68.0: Eigene Abrechnungsnummern. Nicht jede Taetigkeit hat ein Workitem
         aus ClearQuest -- Teammeetings, Support, Weiterbildung. Solche
         Nummern werden selbst angelegt und sind vollwertige Buchungsziele
         neben den CQ-Workitems: Schnellauswahl, Nachbuchung, Export.
         Das Kennzeichen abrechenbar/intern wird beim Buchen in den
         Eintrag uebernommen -- eine spaetere Umwidmung der Nummer
         veraendert damit keine bereits erfassten Zeiten.
v2.67.0: Filter und Zeitraum sind Menues im Kopf, keine Dauerlisten mehr.
         Die Seitenleiste trug bislang die vollstaendige Release- und
         Mitarbeiterliste -- beides Filter, die dort dauerhaft Platz
         belegten. Sie liegen jetzt hinter einem Trichter-Knopf, der nur
         in Ansichten erscheint, in denen gefiltert werden kann, und der
         nach Teams, Mitarbeitern, BCs und BC-Versionen gliedert.
         Ebenso der Zeitraum. Der Umschalter der Auslastung trennt jetzt
         Dimension (Mitarbeiter / BC) von Darstellung (Gantt / Matrix).
v2.66.0: Auch die Releases-Ansicht geht in der Auslastung auf. Sie lief
         ohnehin im selben Rahmen (GanttHeader, Zeitachse, Zeitraum) und
         unterscheidet sich nur in der Gruppierung: nach Mitarbeiter oder
         nach BC. Der Umschalter hat jetzt drei Zustaende: ma / bc / matrix.
         BC-Planung bleibt eigenstaendig -- sie parst Versionsnummern,
         gruppiert nach Produkt und bringt eigenen Zoom mit; als vierter
         Zustand haette sie sich anders verhalten als die uebrigen drei.
         Die Seitenleiste gruppiert die Ansichten nun nach Zweck.
v2.65.0: Auslastung und Kapazitaet sind EINE Ansicht mit zwei
         Darstellungen. Beide beantworten dieselbe Frage aus derselben
         Quelle (buildLoadMap + dailyCapacity), nur einmal als Gantt-Baum
         und einmal als Wochen-Heatmap. Die Matrix folgt jetzt der
         Zeitraum-Leiste, statt stur 16 Wochen zu zeigen.
         Der alte Ansichtsschluessel "kapazitaet" wird beim Start auf
         Auslastung + Matrix umgeschrieben, damit gespeicherte Staende
         weiter funktionieren.
v2.64.0: Kopfbereich und Seitenleiste aufgeraeumt.
         Kopf: bis zu fuenf gestapelte Leisten auf hoechstens drei
         reduziert. Die Legende wandert in ein Aufklappmenue, die
         Import-Kennzahlen ins Import-Fenster, der Simulationshinweis in
         die Titelzeile (eine eingefaerbte Zeile statt Schalter oben und
         Banner darunter), der Workitem-Schalter zu den Ansichtsoptionen.
         Seitenleiste: Navigation oben fest, Filter scrollen, Aktionen in
         einer Fusszeile. Die vier Info-Ansichten und der bis dahin nie
         erreichbare Druckdialog liegen im Mehr-Menue der Fusszeile.
v2.63.0: Dauer per Ziehen an den Balkenenden. CAPLAN leitet das Ende aus
         Reststunden, Tageskapazitaet und Abwesenheiten ab -- eine
         Daueraenderung muss deshalb auf die RESTSTUNDEN zurueckschreiben,
         nicht auf das Datum. Aus der aufgezogenen Spanne werden die
         verfuegbaren Arbeitstage gezaehlt und mit der Tageskapazitaet
         multipliziert; das ist die exakte Umkehrung von calcEndDate.
v2.62.0: Workitems lassen sich im Gantt per Drag and Drop auf der
         Zeitachse verschieben. Losgelassen wird nur der START gesetzt;
         das Ende rechnet updatePkgDates aus Reststunden, Tageskapazitaet
         und Abwesenheiten neu und propagiert die Abhaengigkeiten.
         Nur waagerecht -- eine Zuordnung zu einem anderen Mitarbeiter
         bleibt der Umbuchen-Funktion vorbehalten. Im Simulationsmodus
         gesperrt, weil dort berechnete statt gespeicherter Termine stehen.
v2.61.0: Der FC-Schnellschalter (MA/BC/FC) ist in der Auslastung gesperrt,
         solange nur die FC-Ebene sichtbar ist. Dort ist die FC-Zeile das
         unterste Element -- es gibt nichts aufzuklappen. Bewusst NICHT so
         geloest, dass der Schalter die Workitem-Ebene heimlich mit
         einschaltet: ein Bedienelement veraendert nur seine eigene
         Einstellung, sonst wundert man sich spaeter ueber den Zustand.
v2.60.0: FC-Ebene in der Auslastung neu aufgebaut. Der Schalter steuert
         jetzt, ob die Workitems UNTER den FCs sichtbar sind:
           AUS -> nur FC-Zeilen, Aufwaende der darunterliegenden
                  Workitems des Mitarbeiters kumuliert (ein Sammelbalken)
           AN  -> FC-Zeilen aufklappbar mit den einzelnen Workitems
         Vorher blendete AUS die FC-Ebene ganz aus und zeigte alle
         Workitems flach -- der Schalter wirkte dadurch wie ohne Funktion.
v2.59.0: Abrechenbare Stunden je Monat -- anteilig aus den geplanten
         Workitems, gegenuebergestellt den darauf gebuchten Stunden.
         Das Monats-Soll rechnet jetzt je Mitarbeiter mit dessen eigener
         Wochenarbeitszeit; bei "Alle Mitarbeiter" wird ueber das Team
         summiert statt gar kein Soll auszuweisen.
v2.58.0: Monatsansicht in der Zeiterfassung -- Monatsfilter mit Blaettern
         sowie Soll/Ist fuer den gesamten Monat und fuer den bisher
         verstrichenen Teil. Soll ergibt sich aus der Wochenkapazitaet des
         Mitarbeiters abzueglich Wochenenden und erfasster Abwesenheiten.
         Fehlerbehebung: Schnellauswahl und Nachbuchung wurden bei jedem
         Tastendruck neu aufgebaut (Komponenten lagen innerhalb von
         Planungstool) -- jetzt modulweit mit lokalem Eingabezustand.
         Fehlerbehebung: timeCfg.empName ging beim Laden verloren.
v2.57.0: Zeiterfassung integriert ("Auftragstracker", Lastenheft v1.5).
         Neue Ansicht "Zeiterfassung" mit Live-Timer, Schnellauswahl (Strg+K),
         automatischem Workitem-Wechsel, Mitternachts-Split, Idle-Erkennung,
         manueller Nachbuchung, Soll/Ist-Kaskade BC->FC->WI und CSV-Export mit
         konfigurierbarer Rundung. Gebucht wird ausschliesslich auf Workitems;
         die Ebene "Auftraggeber" des Lastenhefts entfaellt bewusst.
         Neue Schluessel: ptool_time_entries / ptool_time_active / ptool_time_cfg.
v2.56.0: Umbenennung in CAPLAN (capacity planning) samt Signet und Wortmarke.
         Die localStorage-Schluessel behalten bewusst das Praefix ptool_ --
         eine Umbenennung wuerde alle bestehenden Daten unerreichbar machen.
v2.55.0: Versionsnummer kommt aus einer Konstante statt hartkodiert in der
         Seitenleiste (stand seit v2.41.0 falsch). Plan/Ist-Reiter entfernt;
         die Ansicht bleibt ueber die Seitenleisten-Knoepfe erreichbar.
v2.54.0: Haerte + Darstellung. WIs ohne Datum erzeugen keine NaN-Positionen
         mehr im Balkenplan, React-Keys ergaenzt, echter Mobile-Breakpoint
         fuer Dashboard-Raster, Dropdown-Panels und Startsequenz.
v2.53.0: Dashboard-Kacheln ein-/ausblendbar und sortierbar. Layout liegt
         in localStorage (ptool_dash_cards) und ueberlebt den Reload.
v2.52.0: Startsequenz: animierte Wortmarke (Gantt-Balken werden zu Buchstaben),
         die in die Namensabfrage uebergeht, plus persoenliches Dashboard.
         Name wird bei jedem Start neu erfragt; zuletzt genutzte Namen als Chips.
v2.51.0: Termin-Radar (BC-Planung): Spalten sortierbar per Kopfklick sowie
         frei konfigurierbar (Reihenfolge, Breite, Sichtbarkeit). Sortierung
         und Spaltenlayout ueberleben den Reload (ptool_bc_sort/ptool_bc_cols).
v2.50.0: Konfigurierbarer Link zur Quelldatei-Erstellung (ClearQuest-Query)
         im Import-Dialog. URL wird in localStorage (ptool_cq_url) gehalten.
v2.49.0: Mitarbeiterkalender mit Zeitraum-Filter.
  - Globale Zeitraum-Leiste jetzt auch in der Mitarbeiter-Ansicht.
  - Zusaetzliche Schnellwahl im Kalender (3/6/12 Monate, Gesamt) plus
    Blaettern um jeweils die Fensterlaenge. Schreibt in denselben
    rangeStart/rangeEnd-State, beide Bedienwege bleiben synchron.
  - Ohne gesetzten Zeitraum: heute bis +3 Monate statt kompletter Spanne.
  - Notbremse bei 420 Tagen (DOM-Groesse).
  - BUGFIX: Die Balkenberechnung setzte si=0 fuer Abwesenheiten komplett
    VOR dem Fenster und zeichnete einen falschen Ein-Tages-Balken. Jetzt
    ueberschneidungsbasiert mit sauberem Beschnitt am Fensterrand.
v2.48.0: Mitarbeiterkalender – Namensspalte bleibt beim horizontalen
  Scrollen stehen (position:sticky;left:0). Zeilen auf width:max-content
  umgestellt, deckender Hintergrund + z-index ueber den Abwesenheitsbalken,
  Namen mit Ellipsis statt hartem Abschnitt.
v2.47.0: Ausgeblendete Mitarbeiter werden in der Mitarbeiter-Ansicht
  wirklich aus dem Kartenraster entfernt. Bisher wurden sie nur mit
  opacity 0.5 abgeblendet -- man musste weiterhin an ihnen vorbeiscrollen.
  Leere Abteilungsgruppen entfallen automatisch. Wiedereinblenden ueber
  eine kompakte Chip-Leiste; die Kalenderansicht filtert identisch.
v2.46.0: Snapshot-Mechanismen zusammengefuehrt.
  - Einzel-Snapshot entfernt: makeSnapshot(), computeSnapshotDiff(),
    renderSnapshotModal(), State s_snapshot, Modal-Typ "snapshot".
    Er verglich nur Kalendertage und kannte keine BC-Termine.
  - migrateLegacySnapshot() uebernimmt einen vorhandenen ptool_snapshot
    genau einmal in die Planungsstand-Liste (Flag ptool_snap_migrated).
    Titel/BC/FC fehlen im Altformat und werden aus dem aktuellen Stand
    nachgezogen; BC-Termine gab es dort nicht, der Stand ist markiert.
  - Sidebar: "Snapshot"/"Vergleich" -> "Stand sichern"/"Plan vs. Ist",
    beide fuehren in die Plan/Ist-Ansicht.
v2.45.0:
  A. Titelspalte: Der Inhalt stapelte Titel + Sublabel + WI-ID in ROW_H
     (40px) -- die dritte Zeile war abgeschnitten. Verbreitern half nicht,
     weil die Begrenzung VERTIKAL war. Jetzt max. zwei Zeilen, ab LW>=360
     einzeilig mit Meta rechts, ab LW<200 nur Titel. Gleiches Muster in
     BC-/FC-Kopfzeilen (CQ-ID + Zieltermin in einer Zeile) und minWidth:0
     an allen Flex-Wrappern.
  B. Planungsstaende (Snapshots): kompakter Baseline-Dump statt kompletter
     releases (localStorage-Kontingent), max. 10 Staende,
     persistiert unter ptool_snapshots / ptool_baseline.
  C. Plan-vs-Ist-Ansicht: Vergleich gegen die gewaehlte Basislinie.
     Verschoben / Geaendert / Neu / Entfallen, Delta in Arbeitstagen,
     geaenderte BC-Zieltermine separat hervorgehoben.
v2.44.0 (Paket "gross"):
  1. Flow-Liste: Spaltenreihenfolge UND -breite frei konfigurierbar.
     FLOW_COL_DEFS global, Konfiguration im Planungstool-State (NICHT in
     FlowView -- die wird bei jedem Render neu definiert, lokaler State
     ginge verloren), persistiert unter ptool_flow_cols. Breite per
     Pointer-Drag am Spaltenrand oder per Zahlenfeld, Reihenfolge per
     Pfeiltasten (touch-tauglicher als Drag&Drop), Reset auf Standard.
     normalizeFlowCols() haelt alte Staende robust.
  2. BC-Planungsansicht -> Termin-Radar: eine Zeile je BC, sortiert nach
     Verzug. Ziel | Prognose | Delta AT | Rest | Engpass (MA mit dem
     schlechtesten Saldo). Aufgeklappt: kritisches Workitem (bestimmt die
     Prognose, oeffnet EditPkgModal), Kapazitaetssaldo je MA, FC-Liste mit
     Markierung geteilter FCs. Die Zeitachse entfaellt.
v2.43.0 (Paket "mittel"):
  A. Titelspalte: Pointer-Events statt Mouse-Events (iOS!), Breite
     persistiert (ptool_lw), Max 500 -> 900px, Doppelklick = Auto-Fit
     ueber die gerenderten .lwtitle-Elemente, Handle jetzt auch im
     Monatsmodus, Trefferflaeche 6 -> 14px.
  B. Clipping-Schutz: CSS-Klasse .lwtitle an allen Titelspalten
     (Gantt, MA, BC, FC, Releases) + title-Attribut mit dem Volltext.
     Der BC-Name in der Releases-Ansicht hatte GAR KEINEN Schutz.
  C. Umplanung: eigener MA-Filter (umplEmp), unabhaengig vom Team-Filter
     links. BUGFIX: Der Karten/Liste-Umschalter stand innerhalb von
     indirectNames.map() -- die Karten-Ansicht wurde als Chip in der
     Nachfolger-Liste gerendert statt als Seite.
  D. Mitarbeiter-Ansicht: MA ein-/ausblendbar (gleicher hiddenEmp-State
     wie der Team-Filter links) inkl. Sammelaktion.
v2.42.0 (Paket "klein"):
  1. simActive = simMode||anyUmbuch  -> Banner erscheint auch bei reiner
     Umbuchung. Vorher verschoben Umbuch-Toggles die Balken unsichtbar
     (Ursache fuer "WI steht woanders als Start/Planned Date").
  2. AVATAR_COLORS/PICKER_PALETTE ohne Coral/Amber/Gruen (Ampelkollision);
     autoEmpColor() schreibt die Auto-Farbe pro MA-NAME fest -> stabil
     ueber ClearQuest-Re-Imports (Index-Abhaengigkeit entfernt).
  3. Releases-Ansicht: MA/BC/FC-Toggles im GanttHeader ausgeblendet.
  4. Auslastung: FC-Zwischenebene optional (Default AUS), Toggle in der
     Zeitraum-Leiste, persistiert unter ptool_ausl_fclevel.
  5. Workitems mit Start in einer Abwesenheit: Marker in Abwesenheitsfarbe
     (A.sky + Flugzeug) -- bewusst KEINE Ampelfarbe.
```
