---
name: plan-review
description: Einen Plan unter `doc/plans/` prüfen, bevor er gebaut wird, und die Befunde gleich einarbeiten — Vollständigkeit vom Ziel rückwärts (Rückbau, Verwender, Registrierung, beide Hosts, Codegen und Snapshots, Grammatik-Export, Tests auf beiden TFMs, Doku), belegbare Fertig-Kriterien mit Abnahmeart, Schnitt und Reihenfolge der Pakete, Bindung an den Code, Weichen, die als entschieden auftreten. Was Repo oder eine Entscheidungsregel klären, arbeitet der Skill selbst ein; für den Rest stellt er Fragen mit Vorschlag, die ohne Recherche beantwortbar sind, und urteilt, ob der Plan baubar und autorun-fähig ist. Im Modus „nur Prüfung“ (für den Review-Subagenten aus `plan-create`) liefert er nur den Bericht. Verwenden, wenn ein Plan geprüft, vervollständigt oder nachgeschärft werden soll („review den Plan“, „ist der Plan baubar?“, „arbeite die Befunde ein“, „hier meine Antworten zum Review“), vor `plan-autorun`, oder wenn ein halb gebauter Plan vom Code abgedriftet ist. Ändert nur Plan und Journal, nie Code.
---

# Einen Plan prüfen und baubar machen

Zwei Stufen in einer Sitzung: erst prüfen, dann einarbeiten, was ohne den Nutzer geht, und den Rest
als Fragen vorlegen. Gegenstand ist **die Tauglichkeit des Plans als Arbeitsanweisung**, nicht, ob
das Vorhaben eine gute Idee ist.

Maßstab für „offene Frage“ sind die **Entscheidungsregeln** (R1–R7), die **Weichen** und die
**Abnahmearten** aus `plan-step`. Was eine Regel klärt, ist keine Frage. Ohne diese Grenze findet
jede Prüfung mit frischem Blick neue Einzelheiten, und der Plan wird nie fertig.

## Aufruf

```
/plan-review <Plan>                → prüfen, einarbeiten, fragen
/plan-review <Plan> <Antworten>    → Antworten einarbeiten, erneut urteilen
/plan-review <Plan> nur Prüfung    → nur Bericht, nichts ändern
```

Ist der Plan nicht genannt und aus dem Gespräch nicht eindeutig: fragen, nicht raten. Das Journal
liegt daneben (`<Thema>-Journal.md`); existiert es, gehört es zum Lesestoff.

**Modus „nur Prüfung“.** So ruft `plan-create` den Review-Subagenten auf. Er durchläuft *Lesen* und
*Prüfachsen*, schreibt den Bericht nach [Bericht im Modus nur Prüfung](#bericht-im-modus-nur-prüfung)
und **ändert nichts**: keine Datei, kein Commit. Einarbeiten ist dann Sache der aufrufenden Sitzung.

**Antworten.** Der Nutzer antwortet mit Kennungen („F1 b, F2 wie empfohlen, W3 ja“). Diese Antworten
gehen allem vor, was die Sitzung selbst herausfände. Eine Gegenfrage („was heißt F2 genau?“) ist kein
Ja: Der Punkt wird erklärt und bleibt offen. Unbeantwortete Punkte bleiben offen und werden nicht
stillschweigend nach Empfehlung entschieden.

**Folge-Review.** Wurde der Plan schon geprüft und seitdem nur eingearbeitet (`git log -- <Plan>`,
oder der Plan ist in diesem Gespräch eingearbeitet worden), prüft das Review **den Diff seit dem
letzten Review** und was daran hängt: neue Typen, Namen, Dateien, ihre Verwender in anderen Paketen,
die Reihenfolge, in der sie entstehen. Den unveränderten Rest nur noch auf Blocker. Die Einarbeitung
schreibt neuen Entwurf in den Plan, und dort entstehen die neuen Fehler. Was baubar war, nicht neu
aufrollen.

## 1. Lesen

In dieser Reihenfolge:

1. **Der Plan**, ganz, einmal am Stück, bevor irgendetwas nachgeschlagen wird.
2. **Das Journal**, falls vorhanden.
3. **`CLAUDE.md`**, `.claude/skills/plan-step/SKILL.md`, die im Plan verlinkten Dokumente,
   `doc/Glossar.md` für die Wortwahl.
4. **Der Code, von dem der Plan spricht:** die Dateien der Umfänge und ihre Verwender (`git grep`).
   Namen, Pfade und Zeilenangaben werden **nachgeschlagen, nicht geglaubt**. Ein Plan altert an genau
   dieser Stelle, und zwar lautlos.

Viel Lesestoff (mehrere Hosts, große Feature-Ordner) an Subagenten geben: Befunde mit `Datei:Zeile`,
nichts ändern.

## 2. Prüfachsen

Nach Ertrag geordnet; geprüft werden alle.

### A. Vollständigkeit vom Ziel rückwärts

Nicht die Pakete durchgehen und fragen, ob sie stimmen, sondern **vom Ziel her** fragen, welcher
Schritt fehlt, damit am Ende gilt, was der Plan verspricht. Fehlende Abschnitte sind unauffällig; der
Blick klebt an dem, was dasteht. Die blinden Flecken dieses Repos:

- **Rückbau.** Der Plan baut das Neue und lässt das Alte stehen. Wer entfernt es, und wann?
- **Verwender.** Der Plan kennt die Komponente, die er ändert, aber nicht ihre Aufrufer. Nachzählen
  (`git grep`), nicht schätzen.
- **Registrierung.** MEF-Exports der VS-Extension (`[Export(typeof(…))]`) und der Eintrag in
  `Nav.Language.ExtensionShared/Nav.Language.ExtensionShared.projitems` für jede neue Datei des
  Shared-Projekts; LSP-Capabilities (`NavServerCapabilities` in `Nav.Language.Lsp/NavLanguageServer.cs`)
  und Handler; MCP-Tools per `WithTools<T>` in `Nav.Language.Mcp/Program.cs`, ihre DTOs in
  `Nav.Language.Mcp/NavMcpJsonSerializerContext.cs` (sonst bricht der getrimmte Single-File-Publish);
  neue Diagnosen in `Nav.Language/Diagnostic/DiagnosticDescriptors*.cs` und in `doc/Errors.md`.
- **Beide Hosts.** Engine-first (R1): Kern in `Nav.Language`, dann VS-Extension **und** LSP/MCP.
  Fehlt ein Host, muss der Plan ihn bewusst auslassen und das begründen.
- **Codegen.** Berührt das Vorhaben erzeugten C#-Code: V1 und V2 (`Nav.Language/CodeGen/`), die
  Regression-Snapshots, und welcher Diff erwartet wird. V1 bleibt byte-identisch, solange der Plan
  nichts anderes festlegt.
- **Grammatik und Sprache.** Neue oder geänderte Syntax braucht die EBNF-Fragmente an den
  `Parse*`-Methoden in `Nav.Language/Syntax/NavParser.cs` (Quelle für `Nav.Grammar.SourceGenerator`,
  `nav_grammar`, `nav grammar`), ggf. eine Sprachversion (`#version`) und Tests der Recovery.
- **Tests auf beiden TFMs**, und welches Projekt: `Nav.Language.Tests` (net472 und net10.0),
  `Nav.Language.Mcp.Tests`, `Nav.Language.BuildTasks.Tests`, `Nav.Language.CodeAnalysis.Tests`,
  `Nav.Language.Extension.Tests`.
- **Doku.** `CLAUDE.md`, Referenzdokumente (`doc/Features.md`, `doc/Errors.md`, Statusdokumente der
  Hosts), neue Dokumente in `Nav.Language.Extensions.slnx`; Dokumente, die durch das Vorhaben falsch
  werden.
- **Zustände jenseits des Normalfalls.** Unvollständiger Quelltext beim Tippen, leere Datei,
  Include-Fehler, fehlende Solution.

### B. Belegbarkeit der Fertig-Kriterien

Jedes *Fertig, wenn* in seine Aussagen zerlegen und für jede fragen: **womit wird das belegt?**
Zulässig sind die Abnahmearten aus `plan-step` mit ihren Belegen. Untauglich sind:

- **Tätigkeit statt Ergebnis.** „`Foo` ist umgebaut“ behauptet die Arbeit, nicht ihr Ergebnis; daran
  kann man nicht scheitern.
- **Nicht einlösbar mit den Mitteln des Repos.** `dotnet test -f net472` (0 Tests), ein Lauf über die
  ganze Solution ohne MSBuild.exe, ein Korpus-Vergleich auf einer Maschine ohne Korpus.
- **Editor-Verhalten mit Build-Beleg.** „Build grün“ belegt nichts an einem Kriterium, das von
  Verhalten in VS oder VS Code spricht. Das ist *VS* bzw. *VS Code* und muss so dastehen, samt dem,
  was zu öffnen, zu tippen und anzusehen ist. Lässt es sich nach außen verlegen (Engine-Test, Smoke
  gegen `nav.lsp`/`nav.mcp`), ist das der bessere Schnitt.
- **Ohne Abnahmeart.** Jede Aussage trägt ihre Art; Aussagen der Arten *Repo*, *Snapshot* und
  *Smoke* nennen Befehl und erwartetes Ergebnis.

Hängt ein Paket am **Ergebnis** einer Prüfung der Arten Korpus, VS oder VS Code, muss das als Bindung
im Plan stehen.

### C. Schnitt und Reihenfolge

- Ist jedes Paket **für sich baubar und committbar**? Bleibt zwischen zwei Paketen etwas halb liegen?
- Ist ein Paket in Wahrheit zwei (das „und“ im Titel, zwei Kriterien ohne Zusammenhang)? Teilen zwei
  Pakete dieselben Zeilen oder denselben Beleg? Dann gehören sie zusammen.
- Erzwingt die Sache die Reihenfolge, oder ist sie nur so aufgeschrieben? Sind Bindungen
  ausgesprochen? Überschneiden sich Dateiumfänge ohne Bindung?
- Hat der Plan **N — Nachlese** nach dem letzten Bau-Paket, vor einem Doku-Paket? Fehlt es: Befund.

### D. Bindung an den Code

Existieren die genannten Dateien, Typen, Methoden und Zeilen noch, und heißen sie so? Jede
Abweichung ist ein Befund, auch die harmlose: `plan-step` arbeitet nach dem Plan und legt die Datei
sonst ein zweites Mal an. Dazu die **Gegenrichtung**: Behauptet der Plan über den Code etwas, das
nicht stimmt („X wird nur an einer Stelle verwendet“, „Y ist zustandslos“)?

### E. Weichen

- **Offene Weichen, die als entschieden auftreten.** Stellen, die die Entscheidung verschieben:
  „prüfen, ob“, „ggf.“, „im Paket entscheiden“, „vermutlich“, „im Zweifel“. Jede ist eine Frage an
  den Nutzer — **es sei denn, eine Entscheidungsregel aus `plan-step` klärt sie.** Ebenso
  Festlegungen, die weder der Nutzer getroffen hat noch eine Regel trägt.
- **Entschiedene Weichen, die noch offen dastehen.** Nach einer Entwurfsphase der häufigere Fall:
  Die Entscheidung steht in den Festlegungen, aber Bindungen und Pakete sagen noch „ist vor X zu
  entscheiden“. Mechanisch prüfen: **jede Kennung `W…` im ganzen Dokument suchen** und jede
  Fundstelle gegen den Stand halten. Beschreibt eine Weiche noch eine Ausgangslage, die es nicht mehr
  gibt?
- **Dieselbe Entscheidung mit zwei Werten** (Festlegung gegen Paket, Plan gegen Journal): Namen,
  Zahlen, Pfade gegeneinander halten, statt sie je einmal zu lesen.
- Ist festgehalten, was **verworfen** wurde und warum? Fehlt es, rollt es der nächste Durchgang neu auf.

### F. Tragen die Begründungen?

Jede tragende Begründung einzeln nachrechnen. Der häufigste Fehler ist die richtige Entscheidung mit
einem Argument, das der Nachfrage nicht standhält; beim nächsten Umbau fällt sie mangels Halt. Das
ist kein Grund, die Entscheidung umzuwerfen. Der Befund lautet: Entscheidung bleibt, Begründung muss
ersetzt werden.

### G. Konventionen aus `CLAUDE.md`

Plant ein Paket Verweise auf Plan, Paket oder Step in Code-Kommentaren oder XML-Doku? Widerspricht
es Raw-Strings als Grundzustand, Records ohne Primär-Konstruktor, String-Properties non-null,
CodeBuilder-Blöcken als ein Raw-String, echten Umlauten und UTF-8 mit BOM, der Glossar-Wortwahl?
Sieht er Commits vor? Committet wird nie, außer im Lauf von `plan-autorun`; jedes Paket endet mit
einem Commit-Vorschlag.

### H. Risiko und Rückweg

- **Kundencode:** Erzeugter C# landet bei Kunden. Ändert ein Paket ihn, muss der Plan den Umfang
  festlegen und den *Korpus*-Beleg vorsehen.
- **Sprachversion:** Ändert ein Paket Grammatik oder Semantik, muss klar sein, ob alte `.nav` weiter
  gelten oder ein `#version` greift.
- **Build und Releases:** `Build\Version.targets`, `Directory.Build.*`, `Directory.Packages.props`,
  BuildTasks-Targets und `Tools/Commands` sind Weichen nach `plan-step`.
- **Liegenbleiben:** Was gilt, wenn der Plan nach der Hälfte stehen bleibt? Ist der Zwischenstand
  auslieferbar, oder hängt ein halbes Feature in einem Host?

### I. Abgleich mit dem Ist-Stand *(nur mit Journal)*

- Gebaut, aber nicht im Journal? Im Journal, aber nicht im Code (`git log`, `git diff master...HEAD`)?
- Welche Kriterien der Arten Korpus, VS und VS Code sind noch offen? Diese Liste ist wichtiger als die
  der erledigten Pakete.
- Haben alle Funde ein Ziel (Nachlese, Backlog, Übergabe, verworfen)? Ein Fund mit „Ziel offen“ ist
  ein Befund.
- Haben gebaute Pakete Entscheidungen getroffen, die **spätere Pakete überholen**? Ein Plan, der ab
  der Mitte von einem Zustand ausgeht, den es nicht mehr gibt, ist der teuerste Befund dieser Sitzung.

## 3. Befunde

Jeder Befund hat vier Teile:

- **Fundstelle** — Abschnitt oder Paket-Kennung im Plan; bei Code `Datei:Zeile`.
- **Zitat** — der Satz aus dem Plan, gekürzt auf das Tragende.
- **Was fehlt oder nicht stimmt.**
- **Was beim Bauen schiefgeht** — der konkrete Schaden für die Sitzung, die das Paket nimmt; nicht
  „ist unscharf“, sondern: was tut `plan-step` hier falsch, und merkt es jemand?

| Grad | Bedeutung |
|---|---|
| **Blocker** (`B1` …) | Das Paket hält an: Eine Weiche nach `plan-step` ist offen, oder der Plan widerspricht dem Code so, dass keine Regel es auflöst. Der Befund nennt die Weiche und warum keine Regel hilft. |
| **Lücke** (`L1` …) | Es kann gebaut werden, aber das Ziel wird damit nicht erreicht. |
| **Anmerkung** (`A1` …) | Es geht, wäre aber anders besser. Wo es Geschmack ist, steht das dabei. |

Jeden Kandidaten zuerst gegen `plan-step` halten: Klärt eine Regel ihn, ist er kein Blocker und meist
gar kein Befund. Meldet ihn der Build oder ein Test ohnehin, und zieht das Paket ihn nach R5 nach
(Aufrufer, Fixture, `.projitems`, Snapshot), ist er kein Befund.

- **Ohne Beleg kein Befund.** Kein Sammelurteil („insgesamt dünn“) ohne die Stelle.
- **Wissensfragen beantwortet das Review selbst** („wird X noch woanders verwendet?“ → `git grep`)
  und schreibt das Ergebnis in den Befund.
- **Was in Ordnung ist, wird nicht aufgezählt** — außer Stellen, die falsch aussahen und sich als
  begründet erwiesen; die kommen mit ihrer Begründung unter *Geprüft und in Ordnung*, sonst prüft das
  nächste Review sie noch einmal.
- **Nicht den Plan nacherzählen, nicht heimlich neu planen.** Ein besserer Schnitt ist ein Befund
  (meist Anmerkung), kein Umbau der Paketliste.

## 4. Sortieren und einarbeiten

*Entfällt im Modus „nur Prüfung“.* Zuerst die Befunde selbst am Code nachschlagen, auch die aus
einem fremden Bericht: Das Review kann irren, und was eingearbeitet wird, steht danach als
entschieden da. Dann jeden Befund genau einer Sorte zuordnen:

| Sorte | Woran erkennbar | Was geschieht |
|---|---|---|
| **Geklärt** | Code, Repo oder `CLAUDE.md` geben die Antwort, oder es gibt genau eine vernünftige Lösung. | sofort einarbeiten, im Bericht mit Beleg nennen |
| **Vorschlag** | Mehrere tragfähige Wege, einer lässt sich begründet empfehlen. | vorlegen, erst nach Zustimmung einarbeiten |
| **Frage** | Die Antwort kennt nur der Nutzer: Kundenpraxis, Korpus, Vorhaben jenseits des Plans, Geschmack. | stellen, mit Empfehlung, wo möglich |

- **Klärt eine Entscheidungsregel den Befund, gehört er nicht in den Plan.** Er ist gegenstandslos,
  samt Kennung der Regel; der Bau wendet sie selbst an. Fehlt eine Regel, die eine wiederkehrende
  Frage allgemein klären würde: die Regel für `plan-step` vorschlagen, nicht den Einzelfall eintragen.
- **Nie „Geklärt“:** was nach `plan-step` eine Weiche bleibt, Reichweiten, Ja/Nein-Weichen,
  Änderungen am erzeugten Code oder an der Sprache. Im Zweifel Vorschlag: Ein Vorschlag zu viel
  kostet ein „einverstanden“, eine stille Entscheidung zu viel einen Bau auf falscher Grundlage.
- **Gegenstandslos** ist ein zulässiges Ergebnis, samt Grund.

Beim Einarbeiten:

- **Jede Fundstelle nachziehen.** Eine entschiedene Weiche steht an mehreren Orten (Festlegungen,
  Bindungen, Pakete). Die Kennung im ganzen Dokument suchen und jede Stelle auf den Stand bringen;
  die Weiche wandert aus *Offene Weichen* in die *Festlegungen*, mit Grund und Verworfenem.
- **Entscheidungen beim Namen nennen:** Dateien, Typen, Tools aufzählen statt eine Kategorie
  beschreiben, damit der Bau sie abhaken kann.
- **Der Plan beschreibt den Stand, nicht das Review.** Keine Review-Kennungen („laut L3“), keine
  Nacherzählung der Diskussion; die Kennungen leben nur im Gespräch.
- **Nur Plan und Journal.** Andere Dokumente nur, wenn eine Antwort es ausdrücklich verlangt, und dann
  im Bericht genannt. Code nie, auch keinen Probe-Build.
- **Fehlt N — Nachlese**, legt die Einarbeitung es an: leer, nach dem letzten Bau-Paket, vor einem
  Doku-Paket, mit dem festen Fertig-Kriterium aus `plan-step`.
- **Eigene Zusätze selbst prüfen:** Für jeden Namen, Typ und jede Datei, die die Einarbeitung neu in
  den Plan schreibt — in welchem Paket entsteht er, braucht ihn ein früheres? Was diese Probe nicht
  besteht, ist der Blocker des nächsten Reviews.
- Konventionen wie überall: Glossar, echte Umlaute, UTF-8 mit BOM.

### Fragen stellen

Jeder offene Punkt ist **aus sich heraus verständlich**; der Nutzer soll nicht im Bericht nachlesen:

- **Kennung und Gegenstand in Worten**, nicht „L2“ allein und nie „der Abschnitt von oben“.
- **Was auf dem Spiel steht**, in einem Satz: was beim Bauen je nach Antwort anders wird.
- **Die Möglichkeiten**, höchstens drei, je mit ihrer Folge.
- **Empfehlung mit Grund**, der trägt (Achse F). Lieber ein ehrliches „Geschmack“ als ein Argument,
  das der Nachfrage nicht standhält.

Einfache Sätze. Fragt der Nutzer nach, was gemeint war, war der Punkt nicht aus sich heraus
verständlich: die übrigen offenen Punkte mit demselben Blick noch einmal lesen.

Ab etwa acht offenen Fragen anbieten, sie mit `/plan-checklist <Plan> fragen` als abhakbare Liste in
einem Artifact aufzubereiten; anbieten, nicht ungefragt tun.

## 5. Urteil

Am Ende genau eins:

- **Baubar und autorun-fähig:** keine offene Frage oder Weiche, jedes Paket besteht die
  Eingangsprüfung aus `plan-step` (Abschnitt 2), jedes hat mindestens ein Kriterium der Arten *Repo*,
  *Snapshot* oder *Smoke* mit Befehl und erwartetem Ergebnis (Maßstab wie `plan-autorun`, Phase 0),
  und kein Paket hängt am Ergebnis einer Prüfung der Arten Korpus, VS oder VS Code.
- **Baubar mit `plan-step`:** keine offene Frage, aber Pakete hängen an Prüfungen beim Nutzer; nennen,
  welche, und ab wo ein Autorun-Bereich möglich wäre (`/plan-autorun <Plan> 1–3`).
- **Nicht baubar:** die offenen Fragen und Weichen, nummeriert.

## Ausgabe

### Bericht mit Einarbeitung

1. **Gesamturteil** in einem Satz.
2. **Befunde** als Tabelle: Kennung, Achse, Befund in einem Satz, Sorte.
3. **Geklärt und eingearbeitet:** je Kennung ein Satz mit Beleg (`Datei:Zeile`, `git grep`), damit der
   Nutzer gegenlesen kann; gegenstandslose mit Grund.
4. **Offene Vorschläge und Fragen**, nummeriert, nach *Fragen stellen*.
5. **Urteil** nach Abschnitt 5.
6. **Weiter:** sind Punkte offen, `/plan-review <Plan> <Antworten>` mit Kennungen, in dieser Sitzung.
   Sonst nach dem Commit `/plan-step <Plan> 1` in einer frischen Sitzung (`/clear`), oder
   `/plan-autorun <Plan>` in einem Worktree-Branch (`nav newbranch <name>`, nie auf `master`).
7. **Commit-Vorschlag** als letzter Block nach `CLAUDE.md` → Commit-Messages, falls der Plan
   geändert wurde, auch wenn noch Punkte offen sind. Nicht selbst committen.

### Bericht im Modus nur Prüfung

1. **Gesamturteil** in einem Satz.
2. **Was gelesen wurde:** Plan, Journal, welche Code-Dateien. Macht den Umfang des Urteils prüfbar.
3. **Befunde**, gruppiert nach Blocker, Lücke, Anmerkung, durchnummeriert, je mit den vier Teilen
   aus Abschnitt 3.
4. **Geprüft und in Ordnung**, falls es solche Stellen gab.
5. **Offene Fragen**, nummeriert, nach *Fragen stellen*.

Kein `Weiter:`, kein Commit-Vorschlag; das liefert die aufrufende Sitzung nach dem Einarbeiten.

Der Bericht steht im Chat, nicht in einer Datei. Ab etwa zwölf Befunden anbieten, ihn als Datei
abzulegen; anbieten, nicht ungefragt tun.

## Fallstricke

- **Nicht selbst bauen.** Der Skill ändert Plan und Journal, nie Code.
- **Ein sauber formulierter Plan ist nicht deshalb vollständig.** Gute Prosa verdeckt die Lücke
  zuverlässiger als schlechte; deshalb Achse A zuerst, vom Ziel her.
- **Eine Antwort ist kein Freibrief für Nachbarstellen.** Sie gilt für ihren Punkt. Folgt daraus
  eine weitere Wahl, ist das ein neuer Vorschlag.
- **Bei einem Plan, der noch am Anfang steht**, ist Achse E die ergiebigste, und oft ist `grill-me`
  das bessere Werkzeug: Weichen entscheidet man im Gespräch, nicht im Bericht.
