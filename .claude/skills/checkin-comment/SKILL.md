---
name: checkin-comment
description: Einen Checkin-Kommentar (Commit-Message) für die aktuellen, nicht eingecheckten Änderungen vorschlagen — kein PR-Text, keine Session-Zusammenfassung. Verwenden, wenn der Nutzer nach einem abgeschlossenen Step oder einer Änderung einen Checkin-Kommentar oder eine Commit-Message will („Checkin-Kommentar“, „Commit-Message“, „schlag mir eine Commit-Message vor“). Form, Inhalt und Umfang gelten unverändert aus `CLAUDE.md` → Commit-Messages; dieser Skill klärt nur, welcher Diff gemeint ist und wie er zu lesen ist. Committet nie selbst.
---

# Checkin-Kommentar

Kurzer Zwischenstand für **die aktuellen, nicht eingecheckten Änderungen**, nicht die ganze Session.

Ein Checkin-Kommentar ist kein eigenes Textformat, sondern eine Commit-Message zu einem Diff. Form,
Inhalt, Umfang und die Marker-Ausgabe stehen in `CLAUDE.md` → Commit-Messages und gelten hier
unverändert; dieser Skill bestimmt nur, **worauf** sich der Text bezieht.

## Vorgehen

1. Den Diff der nicht eingecheckten Änderungen ansehen (`git status`, `git diff`), einschließlich
   neuer, unversionierter Dateien (`??`). Frühere, bereits eingecheckte Steps gehören nicht dazu.
   Steckt darin noch ein früherer Step, der nicht eingecheckt wurde, beschreibt der Kommentar beide.
   Gibt es Änderungen in der Staging Area, den Nutzer fragen, ob sich der Kommentar nur auf die
   Staging Area oder auf alle Änderungen beziehen soll.
2. Richtig gewichten. Reines Rauschen nicht als Änderung beschreiben — etwa eine reine
   Zeilenende- oder BOM-Normalisierung. Regenerierte Regression-Snapshots (`.expected.cs`) als Folge
   einer Codegen-Änderung sind keine eigene Änderung, sondern gehören zum Codegen-Commit. Journal-,
   Backlog- und `.slnx`-Einträge gehören zu der Arbeit, die sie nachziehen.
3. Gemischte Diffs aufteilen. Betreffen die Änderungen getrennte Dinge (z.B. ein Engine-Fix und
   eine Skill- oder Doku-Änderung), je Commit einen eigenen Marker-Block mit erklärender Zeile davor
   vorschlagen und die zugehörigen Pfade nennen.
4. Betreffzeile und, falls der Diff das Warum nicht zeigt, Body nach `CLAUDE.md`. Ausgabe zwischen
   den dortigen Markerzeilen als letzter Block der Antwort.

## Abgrenzung

- Der Commit-Vorschlag nach einem Plan-Paket kommt aus `plan-step` und folgt denselben Regeln;
  dieser Skill ist dafür nicht nötig.
- Nie committen oder pushen, nur den Text liefern.
