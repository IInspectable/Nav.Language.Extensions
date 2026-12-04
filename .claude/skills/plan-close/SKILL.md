---
name: plan-close
description: Einen fertig gebauten Plan unter `doc/plans/` samt Journal abschließen und archivieren — prüfen, ob wirklich nichts mehr offen ist (alle Pakete im Journal, Abnahmen der Arten Korpus, VS und VS Code erledigt, Nachlese leer, kein Fund ohne Ziel, `nav build` und `nav test` grün, ReSharper-Inspektion der geänderten Dateien ohne neue Treffer), „Commit folgt“ durch die Kurz-Hashes ersetzen, Restposten nach `doc/nav-backlog.md` überführen, den Status-Kopf auf den Endstand setzen, Plan und Journal per `git mv` nach `doc/plans/archive/` verschieben und `.slnx`-Einträge und Verweise mitziehen. Verwenden, wenn ein Plan durch ist („schließ den Plan ab“, „Plan und Journal ins Archiv“, „der Plan ist durch, räum ihn weg“, „Hashes nachtragen und archivieren“), typischerweise nach dem letzten Paket und den manuellen Abnahmen, auch nach einem `plan-autorun`-Lauf. Ändert nur Dokumente, nie Code; committet nie selbst.
---

# Einen Plan abschließen und archivieren

Der letzte Schritt eines Vorhabens, das mit `plan-step` oder `plan-autorun` gebaut wurde. Danach
liegen Plan und Journal unverändert lesbar in `doc/plans/archive/`, und nichts, was noch zu tun ist,
liegt nur dort.

## Aufruf

```
/plan-close <Plan>  [Hinweise]
```

Ist der Plan nicht genannt und aus dem Gespräch nicht eindeutig: fragen, nicht raten. Das Journal
liegt daneben: `doc/plans/<Thema>-Journal.md` zu `doc/plans/<Thema>-Plan.md`.

## 1. Abschließbar?

Plan und Journal ganz lesen, dazu `git status` und `git log --oneline -5`. Abschließbar ist der Plan
erst, wenn

- jedes Paket des Plans im Journal einen Abschnitt hat oder im Plan ausdrücklich gestrichen ist;
- jedes Kriterium, das das Journal als **nicht belegt** führt (Arten Korpus, VS, VS Code nach
  `plan-step`), inzwischen abgenommen ist: durchgestrichen mit Beleg im Journal (auch durch
  `/plan-checklist <Plan> auswerten`), oder per Aussage des Nutzers in diesem Gespräch;
- das Paket **N — Nachlese** gebaut ist und keine offene Zeile mehr trägt;
- kein Fund im Journal „Ziel offen“ hat (`plan-step`, *Funde unterwegs*);
- `git status` für Plan und Journal sauber ist — sonst gehört der offene Stand zuerst in einen
  eigenen Commit;
- die **Gates** grün sind (unten).

### Gates

In PowerShell, in einer frischen Shell erst `. .\Tools\Commands\Import-NavCommands.ps1`:

1. `nav build` — die ganze Solution mit MSBuild.exe.
2. `nav test` — net472 (`Nav.Language.Tests`, `Nav.Language.CodeAnalysis.Tests`,
   `Nav.Language.Extension.Tests`) und `Nav.Language.Mcp.Tests`.
3. `dotnet test Nav.Language.Tests\Nav.Language.Tests.csproj -f net10.0` und
   `dotnet test Nav.Language.BuildTasks.Tests\Nav.Language.BuildTasks.Tests.csproj` — beide deckt
   `nav test` nicht ab.
4. **ReSharper-Inspektion der geänderten Dateien** nach dem Skill `resharper-sweep` (dort Werkzeug,
   ruleIds und die Multi-Target-Falle), ohne neue Treffer.

**Bezugsbasis für „geändert“.** Sie hängt davon ab, wo der Plan gebaut wurde; im Bericht nennen,
welche genommen wurde:

- **Auf einem Branch** (`plan-autorun`, Worktree aus `nav newbranch`): alles seit der Abzweigung,
  `git diff --name-only master...HEAD`.
- **Auf `master`** (`plan-step` ohne autorun): ab dem ersten Commit des Plans. Das ist der Commit,
  der die Plan-Datei angelegt hat:
  `git log --diff-filter=A --format="%h %s" -- doc/plans/<Thema>-Plan.md`; die Dateien dann per
  `git diff --name-only <erster Plan-Commit>^ HEAD`. Liegen in diesem Bereich Commits, die nicht zum
  Plan gehören (`git log --oneline <erster Plan-Commit>^..HEAD` gegen die Paket-Commits aus Schritt 2
  halten), stattdessen nur die Dateien der Plan-Commits nehmen:
  `git show --name-only --format= <Hash> …`.

Von dieser Liste zählen die `.cs`- und `.xaml`-Dateien. Ist sie leer (reiner Doku-Plan), entfällt
die Inspektion; das steht im Bericht.

**Lauf.** Nach `nav build`, dann `--no-build`, Ausgabe in den Scratchpad:

```
jb inspectcode Nav.Language.Extensions.slnx --output=<Scratchpad>\inspect.xml --severity=WARNING --no-build
```

Die Ausgabe ist trotz `.xml` SARIF-JSON (`ConvertFrom-Json`); die Ergebnisse auf die Dateien der
Liste filtern (Pfad aus `locations[0].physicalLocation.artifactLocation.uri`, Trenner vor dem
Vergleich angleichen). Ein Treffer ist **neu**, wenn er in einer Zeile liegt, die der Plan geändert
hat (`git diff -U0 <Basis> HEAD -- <Datei>`). Treffer in unveränderten Zeilen sind Bestand: Sie
blockieren nicht und werden als Fund nach `plan-step` eingeordnet (meist verworfen, sonst Backlog).

**Neue Treffer** werden vor dem Abschluss in einem **eigenen Commit behoben, nicht unterdrückt**:
kein `// ReSharper disable`, kein `.editorconfig`-Eintrag, außer `resharper-sweep` ordnet den Treffer
als geprüften Keep ein (Auflösungs-Reihenfolge dort, Suppress als letzte Wahl). Dieser Skill ändert
keinen Code: Er listet die Treffer mit `Datei:Zeile` und ruleId, schlägt die Behebung samt
Commit-Message vor und archiviert erst im nächsten Aufruf, wenn die Inspektion sauber ist. Auch auf
Wunsch wird mit neuen Treffern nicht archiviert.

### Wenn etwas fehlt

Wurde der Plan nach `plan-step` mit *Funde* gebaut, ist Schritt 1 eine Prüfung, kein Sammeln: Die
Funde stehen schon an ihrem Ziel. Fällt dabei doch Kleinkram auf, wird er nicht zum Restposten: in
Dokumenten (ein veralteter Satz, ein Verweis) gleich hier erledigt und im Bericht genannt; im Code
(Kommentar, fehlende Testzeile) im Bericht als eigener kleiner Commit nach dem Abschluss angeboten.
Eine Weiche bleibt Restposten.

Fehlt etwas sonst: **nichts ändern**, die offenen Punkte mit Fundstelle auflisten und fragen, ob
gewartet oder trotzdem abgeschlossen wird. Im zweiten Fall wird jeder offene Punkt zu einem
Restposten (Schritt 3) — außer roten Gates und neuen Inspektionstreffern; die werden vorher behoben.
Still übergehen ist keine Option.

## 2. Hashes nachtragen

Jedes „Commit folgt“ in Journal und Plan bekommt den Kurz-Hash des Commits, der das Paket gebaut
hat. `plan-step` lässt den Kopf beim Bau auf „Commit folgt“; ein `plan-autorun`-Bau-Agent setzt den
Kopf des **vorigen** Pakets nach, und so bleibt nach einem Lauf mindestens das letzte Paket offen.
Hier wird jeder verbliebene nachgetragen. Weil das Journal im selben Commit wie die Arbeit
fortgeschrieben wird, findet ihn

```
git log --format="%h %s" -S "## <Paket> — " -- doc/plans/<Thema>-Journal.md
```

als ältesten Treffer. Die Betreffzeile muss zum Paket passen; hat ein Paket eine Nachbesserung,
kommen beide Hashes dazu (`1a2b3c4d`, Nachbesserung `5e6f7a8b`). Passt kein Treffer eindeutig, den
Kandidaten mit Betreffzeile nennen und fragen, statt zu raten.

## 3. Restposten überführen

Einsammeln, was nach dem Abschluss noch gilt: offene Weichen und Folgevorhaben im Plan, nicht
erledigte Punkte aus Schritt 1, Funde mit „Ziel offen“. *Für später* trägt nur Übergaben zwischen
Paketen und fällt mit dem Bau weg.

- Was ein späteres Paket desselben Plans schon erledigt hat, fällt weg.
- **Jeder Posten durchläuft den Backlog-Test** aus `plan-step` (*Funde unterwegs*). Was ihn nicht
  besteht, wird verworfen: Es bleibt im archivierten Journal stehen und wird nicht übertragen.
  „Hinnehmen“ wird beim Abschluss entschieden, nicht als offener Punkt weitergereicht.
- Den Rest als **eine Liste mit Ziel** vorlegen: Abschnitt in `doc/nav-backlog.md` samt dem Satz des
  Backlog-Tests, oder „verwerfen“ mit Grund. Im Zweifel ist der Vorschlag „verwerfen“. Der Nutzer
  entscheidet; **erst danach schreiben.**
- Ein überführter Posten ist **aus sich heraus verständlich**: Gegenstand, Fundstelle
  (`Datei:Zeile`), was entschieden und was offen ist, Herkunft mit Verweis auf den archivierten Plan
  (`plans/archive/<Thema>-Plan.md`). Kein „siehe Journal“.
- Im Backlog Erledigtes löschen, nicht durchstreichen; ein lebendes Backlog führt nur Offenes.
- Die Zeile des Vorhabens unter *Laufende/geplante Vorhaben* entfernen.

## 4. Endstand festschreiben

- **Status-Kopf des Plans:** „Abgeschlossen am <Datum>.“ plus, wo die Restposten stehen. Sätze, die
  in die Zukunft zeigen („sobald gebaut wird“, „kann ins Archiv“), auf den Endstand bringen.
- **Journal:** ein kurzer Schlusseintrag mit Datum: welche Gates liefen (mit Bezugsbasis der
  Inspektion), welche Abnahmen der Arten Korpus, VS und VS Code wie belegt sind, wohin die
  Restposten gingen.
- Sonst **nichts am Inhalt.** Das Archiv ist ein Protokoll.

## 5. Verschieben

- `git mv` für Plan und Journal nach `doc/plans/archive/`, dazu Dateien, die **nur** diesem Plan
  dienten (etwa ein abgelegter Review-Bericht `<Thema>-Plan-Review.md`).
- **Name:** unverändert, außer das Archiv hat ihn schon — dann mit Monat: `<Name>-JJJJ-MM.md`.
- **`Nav.Language.Extensions.slnx`:** jeden `<File Path=…>` der verschobenen Dateien aus
  `/doc/plans/` in den Solution-Ordner `/doc/plans/archive/` ziehen. Fehlt der Ordner, nach dem Muster
  von `/doc/archive/` anlegen, direkt hinter `/doc/plans/`. Bleibt `/doc/plans/` leer, den Ordner
  entfernen.
- **Verweise:**
  - in den verschobenen Dateien: relative Links eine Ebene tiefer nachziehen (`../nav-backlog.md` →
    `../../nav-backlog.md`); Links zwischen Plan und Journal bleiben; `/plan-…`-Aufrufe im Text
    zeigen auf den neuen Pfad;
  - von außen: `git grep -n "<Dateiname>" -- . ":!doc/plans/archive" ":!doc/archive"` — erfasst
    `doc/`, `CLAUDE.md`, `.claude/skills/` und Code. Verweise aus den Archiven bleiben, wie sie
    sind; sie veralten bewusst. Ein Verweis aus einem **Code-Kommentar** auf einen Plan verstößt
    gegen `CLAUDE.md`: nicht hier ändern, sondern als Fund im Bericht melden.
- **Konzept-Dokument:** Wurde ein Dokument aus `doc/` in den Plan überführt und bei `plan-create` als
  Referenz behalten, fragen, ob es jetzt per `git mv` nach `doc/archive/` geht (samt `.slnx`-Eintrag
  im Ordner `/doc/archive/`). Nicht ungefragt verschieben.

## 6. Kein Memory — dauerhaftes Wissen ins Repo

Kein Memory-Eintrag (`CLAUDE.md`, *Arbeitsweise*). Stattdessen das Journal auf Fallen und
Konventionen durchsehen, die über das Vorhaben hinaus gelten (*Entschieden*, *Für später*, *Funde*):
Stehen sie in `CLAUDE.md` oder einem Referenzdokument (`doc/Development.md`, Statusdokumente der
Hosts, `doc/Glossar.md`)? Fehlt etwas, kommt es als **Vorschlag** mit Zieldatei in den Bericht; nicht
ungefragt eintragen.

## 7. Bericht

Knapp, deutsch, in dieser Reihenfolge:

1. **Gates:** `nav build`, `nav test`, die beiden `dotnet test`-Läufe, Inspektion mit Bezugsbasis
   und Ergebnis.
2. **Nachgetragene Hashes** als Tabelle: Paket, Kurz-Hash, Betreffzeile.
3. **Restposten:** je Posten das Ziel (Abschnitt in `doc/nav-backlog.md`), oder verworfen mit Grund.
4. **Verschoben und nachgezogen:** Dateien, `.slnx`-Einträge, geänderte Verweise mit Datei; Funde
   (Plan-Verweise aus Code-Kommentaren).
5. **Vorschläge** aus Schritt 6, falls welche.
6. **Weiter:** haben Restposten das Backlog bekommen, der Abschnitt; steht ein Folgevorhaben an,
   `/plan-create <Thema>`; sonst „Vorhaben abgeschlossen, nichts offen“.
7. **Commit-Vorschlag** als letzter Block, nach `CLAUDE.md` → Commit-Messages, Betreff z.B.
   `docs(plans): <Vorhaben> abgeschlossen und archiviert`. Nie selbst committen — die Freigabe eines
   `plan-autorun`-Laufs ist mit dessen Abschlussbericht erloschen.

## Fallstricke

- **Ein Abschluss ist kein Durchwinken.** Schritt 1 ist der Grund für diesen Skill; ein Plan, der
  mit einer offenen Abnahme im Archiv liegt, wird nie wieder geöffnet.
- **Kein Code.** Fällt beim Abschließen ein Fehler auf, ist er ein Restposten oder ein eigener
  Commit-Vorschlag, kein Nachbessern „schnell noch“.
- **Keine Neuauflage der Entscheidungen.** Wer beim Durchlesen eine Weiche anders sähe, schreibt einen
  Restposten — der Plan beschreibt, was gebaut wurde.
