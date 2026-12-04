---
name: plan-autorun
description: Einen geprüften Plan unter `doc/plans/` unbeaufsichtigt abarbeiten — je Paket ein Bau-Subagent nach `plan-step`, ein adversarialer Prüf-Subagent gegen Umfang und Fertig-Kriterien, danach ein Commit je Paket durch die Hauptsession; zum Schluss ein Gate über die ganze Solution (`nav build`, `nav test`, die net10-Testläufe). Vorher prüft ein Subagent, ob der Plan fragenfrei ist, und der Lauf beginnt sonst nicht. Abnahmen der Arten Korpus, VS und VS Code sammelt der Lauf für den Nutzer. Der Aufruf ist die auf diesen Lauf begrenzte Commit-Anordnung nach `CLAUDE.md`; läuft nie auf `master`, pusht nie.
disable-model-invocation: true
---

# Einen Plan unbeaufsichtigt durchbauen

`plan-step` baut ein Paket, und der Nutzer reviewt und committet, bevor das nächste beginnt. Dieser
Skill macht dasselbe für einen Bereich von Paketen: bauen, prüfen, committen, weiter. Der Nutzer
sieht erst den Abschlussbericht und macht dann Code-Review und Abnahmen am Stück. Die Hauptsession
bleibt schlank: Lesen, Bauen und Prüfen geschehen in Subagenten, sie steuert nur und committet.

Das trägt nur, wenn **unterwegs keine Weiche fällig wird** und kein Paket auf dem Ergebnis einer
Abnahme aufbaut, die nur der Nutzer machen kann (Korpus, VS, VS Code). Deshalb steht vor dem ersten
Paket die Prüfung, ob der Plan fragenfrei ist. Alle Fragen kommen dort auf einmal auf den Tisch,
nicht einzeln mitten im Lauf.

„Fragenfrei“ heißt nicht, dass der Plan jede Wahl vorwegnimmt. Was eine der
**Entscheidungsregeln** R1–R7 aus `plan-step` klärt, entscheiden die Bau-Agenten selbst und
schreiben es ins Journal unter *Entschieden*. Gefragt wird nur nach dem, was dort als Weiche steht.
Ohne diese Grenze findet jede Prüfung mit frischem Blick neue Fragen, und der Lauf beginnt nie.

## Aufruf

```
/plan-autorun <Plan> [<von>–<bis>]  [Hinweise]
```

- Ohne Bereich: alle Pakete, die laut Journal noch offen sind, in Planreihenfolge.
- Paket **N — Nachlese** gehört dazu, wenn es Zeilen trägt, auch wenn es erst im Lauf entsteht. Es
  läuft nach dem letzten Bau-Paket des Bereichs, vor einem Doku-Paket.
- Hinweise sind freier Text: welche Tests je Paket laufen, was nicht angefasst wird, Besonderheiten
  einzelner Pakete. Sie gelten zusätzlich zum Plan und haben Vorrang vor diesem Skill.

Ist der Plan nicht genannt und nicht eindeutig: fragen, nicht raten.

## Die Freigabe und ihre Grenzen

Der Aufruf ist die Commit-Anordnung im Sinne von `CLAUDE.md` (*Arbeitsweise / Workflow*,
Ausnahme zu „Niemals selbst einchecken“), **für diesen Lauf** und nur so weit:

- **Erlaubt:** `git add` mit einzeln genannten Pfaden und `git commit -F <Datei im Scratchpad>`,
  ein Commit je Paket; dazu der Plan-Nachtrag aus Phase 0, wenn der Nutzer ihn freigibt.
- **Nicht erlaubt:** `git add -A` / `git add .`, `git push`, PR, `--amend`, `--no-verify`,
  `git reset`, `git stash`, Branchwechsel, Commits auf `master`; `nav release`, `nav incminor`,
  `nav incmajor` und Tags; `nav install`, `nav publish`, `nav deploy`, `nav tfsdeploy`; `nav undo`,
  `nav newbranch`, `nav rmbranch`.
- **Die Freigabe endet mit dem Abschlussbericht.** Nachbesserungen aus Review oder Abnahme, neue
  Pakete, Plan-Nachträge: wieder nach `CLAUDE.md`, also Commit-Vorschlag statt Commit — außer der
  Nutzer ordnet den Commit ausdrücklich an.

## Phase 0 — Ist der Plan fragenfrei?

### Umgebung zuerst

Die Hauptsession prüft selbst, bevor sie einen Subagenten startet:

- **Branch:** `git branch --show-current` ist `master` → nicht starten. Vorschlagen:
  `nav newbranch <name>` anlegen, in dessen Worktree eine neue Sitzung öffnen und dort
  `/plan-autorun <Plan> …` erneut aufrufen (`CLAUDE.md`: `/plan-autorun` läuft nie auf `master`).
- **Arbeitsbaum:** `git status --porcelain` nicht leer → nicht starten. Die Dateien nennen; der
  Nutzer committet oder räumt auf.

Ob eine offene VS-Instanz oder ein VS Code-Dev-Host aus diesem Worktree Server-DLLs oder
Build-Ausgaben sperrt, lässt sich nicht sicher erkennen. Das blockiert nicht, steht aber als Hinweis
im Startsatz (unten).

### Die Prüfung

Die Prüfung macht ein **Subagent** (`general-purpose`), nicht die Hauptsession. Die hat den Plan oft
selbst geschrieben oder eingearbeitet und liest mit, was im Gespräch geklärt, aber nie
aufgeschrieben wurde. Der Subagent liest ihn so wie später die Bau-Agenten: nur mit dem, was im Repo
steht.

Sein Auftrag: Plan und Journal **ganz** lesen, dazu `CLAUDE.md` und `plan-step` (Abnahmearten,
Entscheidungsregeln, Weichen, Eingangsprüfung), `git status` und `git log master..HEAD --oneline`.
Dann jedes Paket im Bereich der Eingangsprüfung aus `plan-step` (Betriebsart B, Abschnitt 2)
unterziehen, alle vorab, nicht erst beim Bauen. Er ändert nichts. Das ist kein Review: Ob der Plan
vollständig ist, prüft `plan-review`. Hier zählt nur, ob der Lauf ohne Frage durchkommt.
Zusätzlich gilt für den ganzen Lauf:

| Prüfpunkt | Blockiert, wenn … |
|---|---|
| Weichen | eine als offen, vorläufig oder „im Paket zu entscheiden“ dasteht und keine Entscheidungsregel sie klärt; oder ein Paket absehbar eine Weiche nach `plan-step` berührt, die der Plan nicht entscheidet (Codegen über das Geplante hinaus, Grammatik/`#version`, öffentliche Engine-API, Protokollfläche von LSP/MCP, Versionierung/Build-Infrastruktur) |
| Fertig-Kriterien | ein Paket keins hat, oder keins der Arten *Repo*, *Snapshot* oder *Smoke*; oder eine dieser Aussagen keinen Befehl mit erwartetem Ergebnis nennt (`dotnet test … -f net10.0 --filter …` grün, `nav test` grün, `git grep X` leer, `RegressionTests` grün ohne Snapshot-Diff) |
| Freiheitsgrade | der Plan einem Paket etwas überlässt, das keine Entscheidungsregel klärt; oder offen ist, **welches** Paket einen Typ, eine Datei oder einen Namen anlegt, den spätere Pakete brauchen (den Namen selbst bildet das Paket nach R6) |
| Offene Prüfaufträge | ein Paket vom **Ergebnis** einer Abnahme der Arten Korpus, VS oder VS Code abhängt — aus einem früheren Paket des Bereichs oder aus dem Journal, wo es noch nicht steht |
| Dateiumfang | ein Paket seine Dateien nicht nennt, oder sie sich mit einem anderen Paket ohne Bindung überschneiden; Folgeänderungen nach R5 und Funde (Nachlese-Zeilen, Backlog) zählen nicht |
| Tests | unklar ist, welche Testprojekte und TFMs je Paket als Beleg laufen (`Nav.Language.Tests` net10.0 und net472, `Nav.Language.Mcp.Tests`, `Nav.Language.BuildTasks.Tests`, `Nav.Language.CodeAnalysis.Tests`, `Nav.Language.Extension.Tests`) |
| Umgebung | Branch `master` oder Arbeitsbaum nicht sauber (falls sich das seit der Prüfung der Hauptsession geändert hat) |

**Jede Frage, die er findet, hält er zuerst gegen die Entscheidungsregeln.** Klärt eine Regel sie,
kommt sie nicht in die Fragenliste, sondern als *Hinweis* zum Paket in die Laufliste: Regel und
Ergebnis in einem Satz („3: R2, Tool nach `Nav.Language.Mcp/Tools/NavGotoTool.cs`“; „4: R5,
`.projitems`-Eintrag gehört dazu“). Die Bau-Agenten bekommen diese Hinweise mit. In die Fragenliste
kommt nur, was nach den Regeln eine Weiche bleibt.

Abnahmen der Arten Korpus, VS und VS Code, deren Ergebnis kein späteres Paket des Bereichs braucht,
blockieren **nicht**; sie werden gesammelt und stehen im Abschlussbericht.

Der Subagent liefert eines von beiden zurück:

- **Fragenliste**, wenn etwas blockiert: nummeriert, je mit Fundstelle im Plan, was beim Bauen
  davon abhängt, und wo möglich einer Empfehlung.
- **Laufliste**, wenn nichts blockiert: je Paket Kennung, Titel, Dateiumfang, Belege mit Befehl
  (Testprojekte und TFMs; ob `nav build` + `nav test` nötig ist, weil das Paket Engine oder Tests
  berührt; Snapshot; Smoke), gesammelte Abnahmen mit Art, Hinweise aus den Regeln. Mit der Laufliste
  steuert die Hauptsession den Lauf; den Plan muss sie dafür nicht ganz lesen.

**Bei einer Fragenliste:** nicht anfangen. Die Fragen gehen gesammelt an den Nutzer, auch die, die
die Hauptsession selbst beantworten zu können glaubt. Die Antworten arbeitet die Hauptsession in den
Plan ein (Weiche als entschieden, nach `plan-review`, *Einarbeiten*), zeigt den Diff und startet erst
nach ausdrücklichem Go. Der Plan-Nachtrag ist ein eigener Commit vor dem ersten Paket
(`docs(plans): …`). Danach prüft ein **neuer** Subagent; der alte hat die Lücke ja schon im Kopf
geschlossen. Der zweite Durchgang prüft **nur den Nachtrag** (`git diff` des Plans seit dem vorigen
Durchgang) und die Pakete, die er berührt. Was der erste Durchgang als baubar gemeldet hat, rollt er
nicht neu auf.

**Bei einer Laufliste:** in einem Satz melden, welche Pakete in welcher Reihenfolge laufen, mit dem
Hinweis, dass eine offene VS-Instanz oder ein VS Code-Dev-Host aus diesem Worktree Builds sperren
kann und jetzt geschlossen werden sollte — und sofort beginnen.

## Phase 1 — Je Paket: bauen, prüfen, committen

Strikt **sequenziell**: nie zwei Pakete, nie zwei Builds gleichzeitig, auch nicht Bau- und
Prüf-Agent. Die Subagenten laufen im Hintergrund; die Hauptsession wartet auf die Benachrichtigung
und pollt nicht.

### 1. Bauen

Ein Subagent (`general-purpose`) mit dem Auftrag:

- Skill `plan-step`, Betriebsart B, genau dieses Paket, mit den Hinweisen aus Laufliste und Aufruf.
- **Nicht committen.** Abnahmen der Arten Korpus, VS und VS Code als **offen** ausweisen, mit dem,
  was genau zu öffnen, zu tippen und anzusehen ist; nicht simulieren. Kein VS und kein VS Code
  starten, kein `nav install`, kein `nav publish`. Ein stdio-Smoke gegen `nav.lsp`/`nav.mcp` aus der
  Build-Ausgabe ist erlaubt, wenn das Paket ihn als *Smoke* vorsieht.
- **Builds nie parallel.** Nur die Tests der berührten Projekte, net10.0 per
  `dotnet test <Projekt> -f net10.0 [--filter …]`. net472 nur über `nav build` und danach
  `nav test` in PowerShell (vorher `. .\Tools\Commands\Import-NavCommands.ps1`), und das nur, wenn
  das Paket Engine oder Tests berührt. `dotnet test -f net472` ist kein Beleg.
- **Snapshots** nach `plan-step` (Abnahmeart *Snapshot*): Ändert sich erzeugter C#-Code über das
  Geplante hinaus, ist das eine Weiche — anhalten.
- Journal fortschreiben; ist es neu, sofort in `Nav.Language.Extensions.slnx`, Ordner
  `/doc/plans/`. Den Kopf des vorigen Pakets von „Commit folgt“ auf dessen Kurz-Hash setzen
  (`plan-step`, Abschnitt 5); den des letzten Pakets im Lauf trägt `plan-close` nach.
- Entscheidungsregeln aus `plan-step` anwenden; jede Entscheidung mit Regel und Fundstelle unter
  *Entschieden*. Prosa nach `doc/Glossar.md`, auch wenn der Plan anders spricht.
- Funde nach `plan-step`, *Funde unterwegs*, **sofort** einsortieren: Nachlese-Zeile im Plan,
  Restposten nach `doc/nav-backlog.md`, Übergabe unter *Für später*, Verworfenes ins Journal.
- **Anhalten statt improvisieren** bei einer Weiche nach `plan-step`, einer Datei außerhalb des
  Umfangs, die keine Folgeänderung nach R5 ist, oder einem Beleg, der nach zwei Reparaturversuchen
  rot ist. Das steht dann als Erstes im Bericht.
- Im Bericht: geänderte Dateien, Folgeänderungen nach R5, Kriterien-Tabelle, *Entschieden*, *Funde*
  mit Ziel; als letzter Block der Commit-Vorschlag nach `CLAUDE.md` → Commit-Messages (zwischen
  den Markerzeilen).

### 2. Prüfen

Ein **zweiter** Subagent mit frischem Kontext, ausdrücklich adversarial. Er ändert nichts. Er
bekommt Plan, Journal, Paket-Kennung und Hinweise, **nicht** den Bericht des Bau-Agenten als
Wahrheit, und hält den nicht committeten Diff (`git status`, `git diff`, neue Dateien ganz) gegen:

- **den Umfang des Pakets** — keine Datei außerhalb, nichts aus späteren Paketen vorweggenommen;
- **jedes Fertig-Kriterium einzeln:** belegt (mit Testname, `Datei:Zeile` oder Befehl) / unbelegt /
  offen beim Nutzer. Build und Tests führt er **selbst** aus, statt dem Bericht zu glauben, nach
  denselben Regeln wie der Bau-Agent (net10.0 per `dotnet test`, net472 per `nav build` + `nav test`);
- **`CLAUDE.md`:** echte Umlaute, keine `U+FFFD`; UTF-8 mit BOM, Markdown mit YAML-Frontmatter
  (`SKILL.md`) ohne BOM; Raw-Strings als Grundzustand; Records mit `required`-init-Properties statt
  Primär-Konstruktor; String-Properties non-null; CodeBuilder-Blöcke als ein Raw-String; keine
  Verweise auf Plan, Paket oder Step in Code-Kommentaren und XML-Doku; Engine-first (R1);
- **das Glossar:** Er greppt die hinzugefügten Zeilen auf die Begriffe, die `doc/Glossar.md`
  verwirft. Jeder Treffer in Prosa ist ein Befund, auch wenn der Plan das Wort vorgibt;
- **die *Entschieden*-Einträge:** Lag die Wahl wirklich offen, oder hatte der Plan sie getroffen?
  Deckt die genannte Regel sie, und stimmt die Fundstelle?
- **die Folgeänderungen:** nur nachgezogen, was das Paket gebrochen hat (R5), nichts darüber hinaus;
- **erzeugtes C# und Snapshots:** ein `.expected.cs`-Diff nur, wenn der Plan ihn vorsieht, und dann
  genau der geplante;
- **die *Funde*:** Hat jeder ein Ziel? Ist eine Nachlese-Zeile wirklich ohne Weiche und ohne neues
  Verhalten, ist ein Backlog-Eintrag aus sich heraus verständlich und nennt seinen Backlog-Test? Steht
  im Diff etwas, das als Fund hätte einsortiert werden müssen, statt gebaut zu werden?

Urteil: **commitfähig** oder **blockierend** mit Befundliste, je Befund `Datei:Zeile`.

Bei reinen Doku-Paketen oder sehr kleinen Diffs darf die Hauptsession die Prüfung selbst machen.

### 3. Befunde

- **Blockierend** → zurück an den Bau-Agenten (SendMessage, sein Kontext bleibt), danach prüft ein
  neuer Prüf-Agent. Höchstens zwei Runden; bleibt es blockierend, greift der Abbruch.
- **Kosmetisch** (Wortwahl, fehlende `<param>`-Doku, Tippfehler) → behebt die Hauptsession selbst.
- **Nützlich, aber außerhalb des Pakets** → als Fund nach `plan-step` einsortieren (Nachlese oder
  Backlog), nicht in den Code des Pakets.

### 4. Committen

Nur wenn Build und Tests grün sind und kein Kriterium der Arten *Repo*, *Snapshot* oder *Smoke*
unbelegt ist. Offene Abnahmen der Arten Korpus, VS und VS Code blockieren nicht.

1. `git status --porcelain`: Jede Datei gehört zum Umfang des Pakets, zu seinen Folgeänderungen
   nach R5, zum Journal, zu einer Nachlese-Zeile im Plan, zu einem Backlog-Eintrag eines Funds oder
   zum `.slnx`-Eintrag eines neuen Dokuments. Sonst Abbruch.
2. Den Text zwischen den Markerzeilen des Bau-Agenten-Vorschlags (nach Korrekturen der Prüfung),
   ohne die Markerzeilen selbst, als UTF-8 ohne BOM in eine Datei im Scratchpad schreiben; Form nach
   `CLAUDE.md` → Commit-Messages.
3. `git add <Pfad>` je Datei einzeln genannt, dann `git commit -F <Datei>`; keine Here-Strings im
   Commit-Befehl, keine Kette mit `;`.
4. `git show --stat HEAD` prüfen: genau die erwarteten Dateien, `git status --porcelain` leer.
5. Kurz melden: Paket, Kurz-Hash, weiter mit dem nächsten.

## Schluss-Gate

Je Paket liefen nur Teilmengen der Tests. Nach dem letzten Paket des Bereichs, vor dem
Abschlussbericht, einmal in PowerShell (nach `. .\Tools\Commands\Import-NavCommands.ps1`):

- `nav build` — die ganze Solution mit MSBuild.exe;
- `nav test` — net472 (`Nav.Language.Tests`, `Nav.Language.CodeAnalysis.Tests`,
  `Nav.Language.Extension.Tests`) und `Nav.Language.Mcp.Tests`;
- `dotnet test Nav.Language.Tests\Nav.Language.Tests.csproj -f net10.0` und
  `dotnet test Nav.Language.BuildTasks.Tests\Nav.Language.BuildTasks.Tests.csproj` — beide deckt
  `nav test` nicht ab.

Grün → Abschlussbericht. Rot → nichts reparieren und nichts mehr committen; der Bericht wird zum
Abbruch-Bericht, mit dem roten Projekt bzw. Test und dem Paket, das ihn vermutlich verursacht hat.

## Abbruch

Nicht committen, stehen bleiben, den Zustand unverändert lassen und berichten, wenn:

- Build oder Tests nach zwei ernsthaften Korrekturversuchen rot sind;
- ein Kriterium der Arten *Repo*, *Snapshot* oder *Smoke* sich nicht belegen lässt;
- sich eine Weiche als offen oder der Plan als widersprüchlich zum Code erweist;
- eine Änderung über den Umfang des Pakets und seine Folgeänderungen hinaus nötig wäre;
- die Prüfung nach zwei Runden noch blockiert;
- ein Agent eine Wahl treffen müsste, die weder Plan noch Journal noch eine Entscheidungsregel
  deckt;
- das Schluss-Gate rot ist.

Im Zweifel, ob eine Regel greift, anhalten statt entscheiden. Bereits committete Pakete bleiben
stehen; aufräumen entscheidet der Nutzer. Der Bericht nennt das Paket, den Grund in einem Satz und
die Frage, die beantwortet werden muss, damit es weitergeht.

## Abschlussbericht

Nach dem Schluss-Gate oder beim Abbruch, auf Deutsch:

1. **Commits** als Tabelle: Paket, Kurz-Hash, Betreffzeile.
2. **Je Paket:** Kriterien belegt (mit Testname oder Befehl) / offen beim Nutzer; *Entschieden*-
   Einträge, die der Nutzer gegenlesen sollte.
3. **Offene Abnahmen** als abhakbare Liste, getrennt nach **Korpus**, **VS** und **VS Code**, je
   Punkt mit Paket und dem, was genau zu tun und anzusehen ist (Datei öffnen, tippen, erwartetes
   Ergebnis; bei Korpus der `nav parity`-Aufruf). Jeder Punkt aus sich heraus verständlich. Sind
   es mehr als eine Handvoll, anbieten, sie mit `/plan-checklist <Plan> abnahmen` als abhakbare
   Liste aufzubereiten.
4. **Schluss-Gate:** jeder Lauf mit Ergebnis.
5. **Abweichungen vom Plan** und, falls abgebrochen, wo.
6. **Funde:** was die Nachlese erledigt hat, was ins Backlog ging (mit Abschnitt), was verworfen
   wurde; ein Fund mit „Ziel offen“ ist ein Mangel und steht hier.
7. Ausdrücklich: **Die Commit-Freigabe ist mit diesem Bericht erloschen.**
8. **Weiter:** in dieser Reihenfolge, nur was ansteht — Code-Review der Commits des Laufs (z.B.
   `/code-review` über `master..HEAD`), die manuellen Abnahmen aus Punkt 3, danach
   `/plan-close <Plan>`. Bei Abbruch stattdessen die zu beantwortende Frage und der Aufruf, der den
   Lauf fortsetzt: `/plan-autorun <Plan> <Paket>–<Paket>`.

Kein Push, kein PR — das entscheidet der Nutzer.

## Was dieser Skill nicht tut

Er ersetzt weder das Code-Review noch die Abnahmen in Korpus, VS und VS Code; beide kommen nach dem
Lauf. Er macht einen Plan nicht fragenfrei — das tun `plan-review` und die Antworten des Nutzers. Er
archiviert nichts; das macht `plan-close`.
