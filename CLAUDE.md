# TestcaseManager

> Gemeinsame Regeln aller Werkzeuge stehen in `.claude/rules/` (Kette L1–L4, Schritte 1–11, gemeinsame Blöcke, Beispielmodus, Arbeitsweise). Werkzeug mit Maik durchgehen: Skill `werkzeug-durchgehen`. Ruhiger Aufbau, Bewegung und Lesbarkeit: Skill `usability`.

## Was es ist

Schritte **9 (Unit-/Weakspottest, SWE.4)**, **10 (Integrationstest, SWE.5)** und **11 (Qualifikation, SWE.6)**. SWE.4 testet L4, SWE.5 L3, SWE.6 L2.

## Wichtige Stellen

- Auswahl „Issue“: L4 des aktiven Issues mit Komponente über `fn`-Tag, Signal oder ID; Review-Funktionen ohne L4; Wirkkette vorwärts.
- Signalgruppen an Clustergrenzen (Integrationstest); „+ Testfall“ wird aus Anforderung und Datenblatt vorbelegt.
- Liest `wb-anforderungsbuch-data` (`r.sig`), `wb-schaltplan-data`, `wb-wirkkette-ergebnis`, `wb-codecompare-stand` (Testumfang am Auftrag).
- Schreibt `wb-testcasemanager-data` / `-stand`; der KapazitätenPlaner hält SWE.4–6 offen, solange eine Anforderung ohne Test ist.
- Blöcke `WBBefund` (⚑ an fehlgeschlagenem Test) und `WBDockUnterpunkte`.

## Immer

- Gemergt wird erst nach Maiks ausdrücklichem „Merge“.
- Allein geöffnet und im Arbeitsplatz (`?im=arbeitsplatz`) prüfen, mit Beispieldaten und mit echten Daten.
