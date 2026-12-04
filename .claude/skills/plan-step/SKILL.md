---
name: plan-step
description: Ein einzelnes Paket aus einem Plan unter `doc/plans/` bauen — Plan und Journal lesen, Bindungen prüfen, nur die Dateien des Pakets anfassen, jedes Fertig-Kriterium einzeln als belegt oder offen (Korpus, VS, VS Code) ausweisen, Journal fortschreiben, Commit-Vorschlag liefern. Ohne Paketangabe berichtet der Skill den Stand des Plans. Verwenden, wenn ein Paket aus einem Plan gebaut werden soll („mach Paket 2 aus dem Plan“, „nächster Step“, „bau das nächste Paket“, „wo stehen wir im Plan?“), wenn eine frische Session einen Plan aufnehmen soll, oder wenn `plan-autorun` einen Bau-Agenten startet.
---

# Ein Paket aus einem Plan bauen

Für Vorhaben, die als Folge von Paketen in einem Plan unter `doc/plans/` liegen und über mehrere
Sitzungen abgearbeitet werden. Jede Sitzung baut **genau ein Paket** und endet mit einem
Commit-Vorschlag; Review und Commit macht der Nutzer.

## Aufruf

```
/plan-step <Plan>            → Stand berichten (Betriebsart A)
/plan-step <Plan> <Paket>    → Paket bauen (Betriebsart B)
```

Ist der Plan nicht genannt und aus dem Gespräch nicht eindeutig: fragen, nicht raten.

## Ablage

- Plan: `doc/plans/<Thema>-Plan.md`, Journal daneben: `doc/plans/<Thema>-Journal.md`.
- Fertige Pläne gehen samt Journal per `git mv` nach `doc/plans/archive/` (Skill `plan-close`).
- `doc/nav-backlog.md` bleibt das einzige lebende Backlog. Ein laufender Plan steht dort mit einer
  Zeile und Verweis; die Pakete selbst stehen nur im Plan.
- Jedes neue Dokument kommt in `Nav.Language.Extensions.slnx`, in den Solution-Ordner seines
  Verzeichnisses (`/doc/plans/`). Fehlt der Ordner, legt ihn an, wer die erste Datei darin anlegt.
  Existiert das Journal noch nicht, legt das erste Paket es an, samt `.slnx`-Eintrag.

## Aufbau eines Plans

Ein Plan nennt oben das **Ziel** und die **Festlegungen**, die für alle Pakete gelten. Danach je
Paket ein eigener Abschnitt `## <Kennung> — <Titel>` mit:

- **Umfang:** die Dateien, die das Paket anlegt oder ändert.
- **Bindungen:** welche Pakete vorher fertig sein müssen.
- **Soll:** was am Ende gilt, als Aussage über das Verhalten, nicht über den Weg.
- **Fertig, wenn:** einzelne prüfbare Aussagen, je mit ihrer Abnahmeart (unten).

Pakete werden 1, 2, 3 … gezählt. **N — Nachlese** sammelt Kleinkram aus den Funden und läuft nach
dem letzten Bau-Paket.

## Abnahmearten

| Art | Wer belegt | Beleg |
|---|---|---|
| **Repo** | die Session selbst | `dotnet build` des betroffenen Projekts; `dotnet test Nav.Language.Tests\Nav.Language.Tests.csproj -f net10.0 [--filter …]`; net10-Testprojekte `Nav.Language.Mcp.Tests` und `Nav.Language.BuildTasks.Tests` per `dotnet test`, wenn betroffen; net472 (`Nav.Language.Tests`, `Nav.Language.CodeAnalysis.Tests`, `Nav.Language.Extension.Tests`) nur über `nav test`, vorher `nav build`, denn `nav test` baut nicht selbst; `git grep` |
| **Snapshot** | die Session selbst | Codegen-Regression: `RegressionTests` grün. Ändert sich der erzeugte Code geplant, erst den `[Explicit]`-Test `RegressionTests.GenerateFiles`, dann `nav snapshot`; der Snapshot wird nur angenommen, wenn sein Diff genau die geplante Änderung zeigt |
| **Smoke** | die Session selbst | stdio-Smoke gegen `nav.lsp` oder `nav.mcp`, Rezept in `doc/Development.md` („Hosts lokal starten & debuggen“); `stdin` muss offen bleiben, Anfragen und Antworten ins Journal |
| **Korpus** | Nutzer bzw. Korpus-Maschine | `nav parity` gegen den proprietären Bestand unter `D:\tfs\Main` (nicht im Repo); maßgeblich ist der normalisierte Vergleich |
| **VS** | Nutzer | VS-Extension in der Experimental Instance oder nach `nav install` |
| **VS Code** | Nutzer | Client `vscode-nav-lsp` (F5 aus dem Client-Ordner oder installiertes VSIX aus `nav publish`) |

`nav` gibt es nur in PowerShell, in einer frischen Shell erst `. .\Tools\Commands\Import-NavCommands.ps1`.
`dotnet test -f net472` läuft ins Leere (0 Tests) und ist kein Beleg. Neue Engine-Tests müssen auf
**beiden** TFMs grün sein.

*Repo*, *Snapshot* und *Smoke* belegt die Session; alles andere ist **offen** und trägt im Journal,
was genau zu tun und anzusehen ist. Ein offenes Kriterium ist ein zulässiger Ausgang, aber es muss
dastehen. „Build grün“ belegt kein Kriterium, das vom Verhalten im Editor spricht.

## Entscheidungsregeln

Kein Plan nimmt jede Wahl vorweg. Was eine dieser Regeln klärt, entscheidet die bauende Sitzung
selbst und schreibt es ins Journal unter *Entschieden*, mit Regel und Fundstelle. Eine Rückfrage
ist es nicht. `plan-review` und `plan-autorun` messen an genau diesen Regeln, was als offene Frage
gilt.

| Regel | Was sie entscheidet |
|---|---|
| **R1 Engine-first** | Sprachlogik gehört nach `Nav.Language`, in den Feature-Ordner ihres Themas; LSP, MCP, CLI und VS-Extension übersetzen nur zwischen ihrem Protokoll und dem Engine-Kern. Nennt der Plan ein Feature, aber nicht den Ort, liegt der Kern in der Engine und der Host bekommt nur die Übersetzung. |
| **R2 Muster aus dem Bestand** | Nennt der Plan eine Eigenschaft, aber nicht das Mittel, nimmt das Paket das Muster, das das Repo dafür hat: dieselbe Struktur wie die Nachbarn im Feature-Ordner, MCP-Tool wie die übrigen in `Nav.Language.Mcp/Tools/`, Befehl wie in `Tools/Commands/Functions/`, Test wie im passenden Testordner. Bei mehreren das jüngste (laut `git log`); Vorbild mit `Datei:Zeile` ins Journal. |
| **R3 CLAUDE.md schlägt Nachbarcode** | Regelt `CLAUDE.md` einen Punkt ausdrücklich (Records ohne Primär-Konstruktor, Raw-Strings, Umlaute, UTF-8 mit BOM, String-Properties non-null, CodeBuilder-Blöcke), gilt die Regel, auch wenn das Vorbild aus R2 sie verletzt. Das Vorbild wird dafür nicht umgebaut. |
| **R4 Bestandsverhalten bleibt** | Was der Plan nicht ausdrücklich ändert, verhält sich wie heute: Diagnosen, Editor-Verhalten, Protokollantworten und erzeugter C#-Code. |
| **R5 Folgeänderungen gehören zum Paket** | Bricht das Paket eine Datei außerhalb seines Umfangs und meldet das der Build oder ein Test — Aufrufer, Test-Fixture, `.projitems`-Eintrag, Snapshot —, zieht das Paket sie nach, und nur so weit. Einen Snapshot nimmt es an, wenn sein Diff genau die geplante Änderung zeigt. |
| **R6 Namen nach Bestand und Glossar** | Namen, die der Plan nicht nennt, bildet das Paket nach den Nachbarn (Namespace `Pharmatechnik.Nav.Language[.*]`, Präfixe wie `Nav…Service`); Prosa in Kommentaren, XML-Doku, Journal und Commit nach `doc/Glossar.md`. Was ein späteres Paket wiedererkennen muss, steht im Journal unter *Für später*. |
| **R7 Verwaister Code** | Was durch das Paket keinen Verwender mehr hat (per `git grep` belegt), löscht das Paket mit. |

**Eine Weiche bleibt es**, also anhalten und fragen, wenn:

- keine Regel greift oder zwei Regeln Verschiedenes ergeben;
- sich der **generierte C#-Code** über das Geplante hinaus ändert. Er landet in Kundencode;
  V1 bleibt byte-identisch, solange der Plan nichts anderes sagt;
- Grammatik, `.nav`-Syntax oder die Sprachversion (`#version`) sich ändern müssten, ohne dass der
  Plan es festlegt;
- sich öffentliche Engine-API oder die Protokollfläche von LSP oder MCP (Capabilities, Tools,
  Parameter, Antwortformen) ungeplant ändert;
- Versionierung oder Build-Infrastruktur betroffen sind (`Build\Version.targets`,
  `Directory.Build.*`, `Directory.Packages.props`, Targets der BuildTasks, `Tools/Commands`);
- eine Festlegung des Plans sich am Code als falsch erweist.

Größere Weichen lassen sich vor dem Bau mit `grill-me` durchgehen. Fehlt eine Regel, die eine
wiederkehrende Frage geklärt hätte, gehört sie hierher und nicht als Nachtrag in einen einzelnen Plan.

## Funde unterwegs

Was beim Bauen auffällt und nicht zum Paket gehört, kommt nicht in den Code des Pakets, bleibt
aber auch nicht liegen. Jeder Fund geht **sofort** an genau ein Ziel; ein Fund ohne Ziel ist ein
Mangel des Pakets.

| Ziel | Wann | Wohin |
|---|---|---|
| **Nachlese** | keine Weiche, kein neues Verhalten, eine Handvoll Zeilen: Kommentar oder Doku nachziehen, veralteter Verweis, Wortwahl nach dem Glossar, fehlende Testzeile, ein Satz in `CLAUDE.md` oder einem Skill | eine Zeile im Paket **N — Nachlese** des Plans: `Datei:Zeile` — was zu tun ist — Herkunft (Paket). Fehlt N, legt der erste Fund es an. |
| **Restposten** | braucht eine Entscheidung, ändert Verhalten, ist größer oder gehört zu einem anderen Vorhaben, **und** besteht den Backlog-Test | `doc/nav-backlog.md` im passenden Abschnitt, aus sich heraus verständlich: Gegenstand, Fundstelle, was offen ist, Herkunft und der Satz des Backlog-Tests. Kein „siehe Journal“. |
| **Verworfen** | besteht den Backlog-Test nicht: „wäre schöner“, theoretischer Randfall ohne belegten Weg, Vorsorge, die niemand bestellt hat | nur im Journal unter *Funde*, mit Grund in einem Satz |
| **Übergabe** | ein späteres Paket dieses Plans muss es wissen: Namen, Typen, belegte Werte | Journal unter *Für später* |

**Backlog-Test.** Ein Fund kommt nur ins Backlog, wenn eines davon zutrifft, und der Eintrag sagt in
einem Satz, welches:

- Ein Nutzer von VS-Extension, VS Code, MCP oder CLI merkt den Fehler bei der Arbeit, oder der
  Generator erzeugt falschen Code.
- Er steht einem nächsten Vorhaben im Weg.
- Daten oder Code werden falsch: Diagnosen, Rename-/Format-Edits, generierte Dateien.

„Offen: A oder B oder hinnehmen“ ist kein Restposten: Kann man es hinnehmen, wird es jetzt
hingenommen und verworfen. Im Zweifel zwischen Nachlese und Restposten: Restposten. Die Nachlese
baut nur, was ohne Rückfrage geht. Das Schreiben in N und ins Backlog gehört zum Umfang jedes
Pakets.

Belegt ein Paket ein Kriterium, das ein früheres als offen führt, streicht es den Eintrag dort
durch und nennt dahinter, wo es belegt ist („~~VS: …~~ — belegt in 3“). Im Backlog wird Erledigtes
dagegen gelöscht, nicht durchgestrichen.

## Betriebsart A — Stand berichten

`/plan-step <Plan>` ohne Paket. Plan und Journal lesen, dann in wenigen Zeilen:

- **Erledigt:** Pakete laut Journal.
- **Dran:** das nächste Paket, dessen Bindungen erfüllt sind.
- **Blockiert:** Pakete mit fehlender Vorbedingung, mit dem fehlenden Paket.
- **Offen beim Nutzer:** Kriterien der Arten Korpus, VS und VS Code aus fertigen Paketen. Diese
  Liste ist wichtiger als die der erledigten Pakete.
- **Nachlese:** Zahl der Zeilen in N, und Funde im Journal mit „Ziel offen“.

Nichts bauen, nichts ändern. Am Ende **Weiter:** `/plan-step <Plan> <Paket>`; ist alles gebaut,
`/plan-close <Plan>`.

## Betriebsart B — Paket bauen

`/plan-step <Plan> <Paket>`.

### 1. Lesen

Plan **und** Journal ganz lesen. Das Journal trägt, was frühere Pakete entschieden und eingeführt
haben; nichts davon neu erfinden. Dazu `git status` und `git log --oneline -5`: Ein schmutziger
Arbeitsbaum, der nicht vom Plan stammt, ist eine Rückfrage.

### 2. Eingangsprüfung

Nicht bauen, sondern den Mangel benennen und fragen, wenn:

- das Paket keinen eigenen Abschnitt oder kein *Fertig, wenn* hat;
- seine Bindungen laut Journal nicht erfüllt sind;
- es eine Wahl ausdrücklich offenlässt („im Paket entscheiden“, „prüfen, ob“) und keine
  Entscheidungsregel sie klärt;
- es vom **Ergebnis** einer Prüfung der Arten Korpus, VS oder VS Code abhängt, das noch nicht im
  Journal steht.

### 3. Bauen

- **Nur die Dateien des Pakets** und Folgeänderungen nach R5. Müsste darüber hinaus etwas geändert
  werden: anhalten und fragen.
- Kein Aufräumen nebenbei: keine Formatierungsläufe über fremde Dateien, keine Umbenennungen außer
  den beauftragten, kein Löschen über den Auftrag und R7 hinaus.
- Kodierung nach `CLAUDE.md`: UTF-8 mit BOM, echte Umlaute; vor dem Bearbeiten einer Umlaut-Datei
  die Kodierung prüfen (Windows-1252-Falle).
- **Code-Kommentare und XML-Doku verweisen nie auf Plan, Paket oder Step.** Sie beschreiben den Code,
  nicht den Weg dorthin.
- Prosa nach dem Glossar, auch wenn der Plan anders spricht; die Stelle im Plan wird eine Zeile der
  Nachlese.
- Funde nach [Funde unterwegs](#funde-unterwegs) einsortieren.

### Das Paket N — Nachlese

Es wird gebaut wie jedes Paket, mit zwei Besonderheiten. Sein **Umfang** sind die Dateien seiner
Zeilen. Sein **Fertig-Kriterium** steht fest: Jede Zeile ist erledigt (Beleg je Zeile: Diff,
`git grep`, Testname) oder mit Grund als Restposten ins Backlog umgezogen, weil sie sich als größer
oder als Weiche erwies; Build und Tests der berührten Projekte sind grün. Eine Zeile, die sich als
Weiche zeigt, wird nicht entschieden, sondern umgezogen.

### 4. Abnahme — jedes Kriterium einzeln

Das *Fertig, wenn* in seine Aussagen zerlegen und jede einzeln ausweisen:

| Aussage | Art | Beleg |
|---|---|---|
| … | Repo | `dotnet test … -f net10.0 --filter "FullyQualifiedName~X"` grün / `nav test` grün / `git grep X` leer |
| … | Snapshot | `RegressionTests` grün; Diff der `.expected.cs` zeigt nur … |
| … | VS | **offen** — was genau zu öffnen, zu tippen und anzusehen ist |

Ist ein Repo-Beleg nach dem zweiten Reparaturversuch rot: nichts wegwerfen, nichts committen,
Zustand stehen lassen, Grund in einem Satz melden. Aufräumen entscheidet der Nutzer.

### 5. Journal fortschreiben

Je Paket ein Abschnitt, immer dieselben fünf Felder, kurz:

```markdown
## <Paket> — <Titel>            *(<Datum>, Commit folgt / <Kurz-Hash>)*

**Gebaut:** was geändert wurde, mit Dateien.
**Entschieden:** jede Wahl, die der Plan offenließ, mit Regel und Fundstelle („R2, Vorbild
`Nav.Language.Mcp/Tools/NavGotoTool.cs:18`“); Folgeänderungen nach R5 mit Datei. Leer, wenn nichts.
**Nicht belegt:** Kriterien der Arten Korpus, VS und VS Code, je mit Art und was zu tun ist.
**Für später:** Übergaben an folgende Pakete.
**Funde:** je Fund ein Satz und sein Ziel („→ Nachlese“, „→ nav-backlog.md, Abschnitt 2“,
„verworfen: …“, „Ziel offen“). Leer, wenn nichts.
```

Das Journal ist der Fortschrittsanker; im Plan werden keine Häkchen gepflegt.

Der eigene Kopf steht auf „Commit folgt“, denn den Hash gibt es erst nach dem Commit. Trägt der Kopf
des **vorigen** Pakets noch „Commit folgt“ und ist dessen Commit da (`git log`), setzt dieses Paket
dort den Kurz-Hash; der Nachtrag geht mit seinem Commit mit. Was danach offen bleibt — immer das
letzte Paket —, trägt `plan-close` nach.

### 6. Bericht und Commit-Vorschlag

Geänderte Dateien, die Kriterien-Tabelle, *Entschieden*, *Funde*.

Davor die Zeile **Weiter:** nach Review und Commit `/plan-step <Plan> <nächstes Paket>` in einer
frischen Sitzung (`/clear`); nach dem letzten Paket `/plan-close <Plan>`.

Der Commit-Vorschlag ist der **letzte Block** der Antwort: die fertige Commit-Message nach
`CLAUDE.md` als ein Codeblock (```` ```text ````), darin nur Betreff, Leerzeile und Rumpf — keine
Markerzeilen, kein Kommentar. Deutsch, im Stil des `git log` (`<typ>(<Bereich>): …`, z.B.
`fix(BuildTasks): …`, `docs: …`). Diese Form gilt für alle Plan-Skills, auch für den Bericht eines
Bau-Agenten an `plan-autorun`. Journal, Nachlese-Zeilen und Backlog-Einträge gehören in denselben
Commit wie die Arbeit. Nie selbst committen; im Lauf von `plan-autorun` committet die Hauptsession,
nicht der Bau-Agent.

## Was dieser Skill nicht tut

Er ersetzt weder das Review noch die Prüfung in VS und VS Code. Er macht das Überschreiten des
Umfangs sichtbar und unwahrscheinlich; verhindern kann es nur, wer den Diff liest.
