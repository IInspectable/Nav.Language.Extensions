# Nav-Parser „Kolibri" — handgeschriebener Lexer/Parser für Nav

> **Codename Kolibri:** klein, extrem schnell, ein Durchlauf (Single-Pass) statt der früheren
> Zwei-Phasen-ANTLR-Pipeline. Diese Datei ist der dauerhafte Handoff zum Lexer/Parser der
> `Nav.Language`-Engine — von der Ausgangsanalyse (ANTLR → handgeschrieben) bis zum aktuellen Stand.
> Quelle der Wahrheit bleibt der Code; Pfade/Zeilen sind Einstiege.

---

## Stand & Performance (aktuell)

**Status:** Der handgeschriebene Recursive-Descent-Parser (`Nav.Language/Syntax/NavParser.cs` +
`NavLexer.cs`) ist die **alleinige** Syntax-Implementierung. ANTLR ist als Parser/Lexer vollständig
ausgebaut (`StringTemplate4` bleibt — nur für die Codegenerierung). Sicherheitsnetz:
`SyntaxGoldenTests` (Token/Baum/Diagnostics/Trivia byte-genau gepinnt) + Regression (`.expected.cs`).

**Trivia-Modell komplett (Stand Juli 2026):** Auch die vom Panik-Modus **übersprungenen** Token und
lexikalisch **unbekannten** Zeichen sind aus dem flachen Strom gezogen — je Lauf eine strukturierte
`SyntaxTokenType.SkippedTokensTrivia` mit `SkippedTokensTriviaSyntax`-Knoten (lokale Token,
Klassifikation `Skiped`), gebaut in der Trivia-Finalisierung **nach** dem Parsen (`FinalizeTrivia`).
`SyntaxTree.Tokens` enthält seitdem nur noch konsumierte Token + `EndOfFile`; gemeinsame Basis der
strukturierten Trivia ist `StructuredTriviaSyntax` (Direktiven + Skips). Details/Handoff:
`doc/nav-skiped-tokens-as-trivia.md`. Ältere Abschnitte unten, die Skiped-Token „an der Wurzel"
beschreiben, sind Protokoll dieses früheren Zwischenstands.

**Korpus-Validierung (gegen `D:\tfs\Main`, 1912 `.nav`):** Alle Dateien parsen ohne Exception;
**Error-Diagnostics nur in 4 Dateien — alle via `.navignore` ausgeschlossen** (`.MI.`-Varianten mit
nicht unterstützter `taskref … [namespaceprefix …]`-Syntax), **0** nicht-ignorierte Fehler. Der
**erzeugte C#-Code ist byte-identisch** zum alten ANTLR-Generator (9229 Dateien, MD5-gleich) — der
Handparser ist also ein exakter Ersatz end-to-end.

**Performance — reines Parsen** (ganzer Korpus 7,2 MiB, in-process, Minimum aus 10 Iterationen, Debug):

| Parser | Beste Parse-Zeit | Durchsatz | Allokiert/Iteration |
|---|---|---|---|
| ANTLR (vor Cutover) | 682 ms | 10,5 MiB/s | 374 MiB |
| Kolibri (Cutover, vor Opts) | 371 ms | 19,3 MiB/s | 302 MiB |
| Kolibri + Allokations-Opts | **340 ms** | **21,0 MiB/s** | **258 MiB** |

→ **~2,0× schneller** als ANTLR beim reinen Parsen, bei ~31 % weniger Allokation.

**Performance — End-to-End über die CLI** (alte `nav.exe` v6.0.2 mit ANTLR vs. neue mit Kolibri;
`nav.exe -d D:\tfs\Main -g None`, also voller Parse **+ Semantic Model** über 1895 verarbeitete `.nav`,
**ohne** Codegen/File-Write — quellschonend; gemessen der interne Engine-Timer „Completed in … seconds",
Median aus 6 Läufen, warmer OS-Cache):

| Build | Parser | Engine-Zeit (Median) | Wall (Median) | Durchsatz |
|---|---|---|---|---|
| alt `v6.0.2` (Release/Debug¹) | ANTLR | ~6,69 s (6,37–6,80) | ~7,47 s | ~283 Dateien/s |
| neu Release `v6.0.166` | Kolibri | **~3,65 s** (3,56–3,86) | ~4,35 s | ~519 Dateien/s |
| neu Debug | Kolibri | ~3,74 s (3,59–3,91) | ~4,45 s | ~507 Dateien/s |

→ **~1,8× schneller** end-to-end (Engine-Zeit −45 %). Der reine Parser-Vorteil (~2,0×) verwässert
über die volle Pipeline inkl. Semantic Model erwartungsgemäß leicht. Alle Builds verarbeiten
deckungsgleich 1895 Dateien / 7 Task-Defs mit identischen Semantik-Diagnosen — es wird gleich viel
Arbeit gemessen.

**Output-Identität — exe-gegen-exe verifiziert.** Beide `nav.exe` (alt v6.0.2 ANTLR, neu v6.0.166
Kolibri) mit **vollem Codegen** (`-g All`) über eine Scratch-Kopie des Korpus laufen lassen und die
Ausgaben byte-genau verglichen: **alle 9229 `.cs` byte-für-byte identisch** (gleiche Pfade, gleiche
MD5, 0 Abweichungen; 1948 Task-Defs). Der generierte Header trägt weder Version noch Zeitstempel, der
Vergleich ist also ohne Normalisierung gültig. Bestätigt die frühere Golden-Aussage jetzt direkt gegen
das deployte Alt-Binary. Nebenbefund: **`-g All` end-to-end** (Parse + Semantic Model + StringTemplate-
Codegen + IO, 9229 Dateien geschrieben) alt ~17,1 s vs. neu ~13,9 s — nur noch ~1,23×, weil Codegen +
IO dominieren (deckt sich mit Erkenntnis 1: Parsen ist < 2 % der Generatorzeit).

> ¹ **Debug ≈ Release** beim neuen Parser (nur ~2 % Unterschied) → der Gewinn ist **algorithmisch**
> (ANTLR-Overhead entfällt), nicht optimizer-abhängig. Die alte Deploy-`nav.exe` ist Debug-gepublisht
> (Deploy-Pipeline baut Debug); da die Config hier kaum durchschlägt, ist der Vergleich fair.
> Nicht gemessen: End-to-End **inkl.** Codegen (`-g All`) — das würde `.cs` in die Quelle schreiben und
> war daher ausgeschlossen; `-g None` isoliert ohnehin genau den geänderten Teil (Parser + Semantik).

### Erkenntnisse (durabel — bitte beim Weiterarbeiten beachten)

1. **Der Parser ist *nicht* der Flaschenhals des Build-Generators.** Parsen ist **< 2 %** der
   End-to-End-Generatorzeit (37,7 → 33,5 s alt/neu); den Rest dominieren Semantik-Modell +
   StringTemplate-Codegen + IO. Parser-Mikro-Optimierungen zahlen daher auf **Editor-/LSP-Reparse-
   Latenz** ein (Reparse pro Tastendruck, weniger GC-Pausen), **nicht** auf den Batch-Generator.
2. **Allokationen messen, nicht raten — und mit dem richtigen Maß.** `GC.GetTotalAllocatedBytes()`
   ist deterministisch und deckt Regressionen auf, die der **Gen0-Sammlungszähler verschleiert**
   (zu grob). Parse-Zeit als **Minimum aus N Iterationen** (CPU-stabil), und Enumeration/IO **getrennt**
   von der reinen Parse-Zeit messen — Letztere sind FS-/Cache-abhängig und beim 2. Lauf „unfair" schnell.
3. **Geteilte Datenstruktur schlägt viele kleine — aber nur, wenn die Hilfsindizes nicht wachsen.**
   Beim Trivia-Umbau (alle Trivia in *einem* geteilten Array, Token halten nur Index-Bereiche, View-Typ
   `SyntaxTriviaList`) brachte die erste Fassung mit **drei** Dictionaries eine *Verschlechterung*
   (+16 MiB); erst die Fassung mit **einem** Dictionary sparte −44 MiB. Lehre: der Positions→Bereich-
   Lookup über Dictionaries ist der eigentliche Allokationsposten — ein Flach-Array gewinnt nur, wenn
   die Dictionary-Zahl dabei **nicht** steigt.
4. **Wenig-invasiver Span-Ersatz schlägt breite `ReadOnlySpan<char>`-Migration.** Der Lexer arbeitet
   index-basiert auf dem Original-`string`; der einzige Hotspot war der `Substring` je Identifier nur
   fürs Keyword-Lookup. Ein Guard (Lauf kann nur Keyword sein, wenn alle Zeichen `a–z`, Länge 2–15)
   entfernt fast alle diese Allokationen ohne span-basierten Dictionary-Lookup (`GetAlternateLookup`
   gibt es auf `netstandard2.0` ohnehin nicht).

---

> **Ursprünglicher Zweck (historisch):** Festhalten der Analyse, ob/wie der **ANTLR-basierte**
> Lexer/Parser durch einen **handgeschriebenen** ersetzt werden kann — Grundlage des Umbaus, ergänzt
> den Test-Plan [`nav-parser-test-plan.md`](./nav-parser-test-plan.md). Der folgende Teil ist als
> Protokoll der Umsetzung erhalten.

---

## Motivation

Zwei Schmerzpunkte mit ANTLR:

1. **Doppeltes Objektmodell:** Das mutable ANTLR-Parse-Tree muss in den immutable `SyntaxNode`-Baum
   transformiert werden (Visitor). Zwei Repräsentationen, eine davon nur Durchgangsstation.
2. **Trivia:** ANTLR wirft Whitespace/Kommentare auf separate Channels. Sie werden heute **nachträglich**
   rekonstruiert (`PostprocessTokens`), statt sie natürlich als Leading/Trailing-Trivia zu führen.

Ein eigener Parser löst beides: ein Durchlauf, der direkt die immutable Nodes baut **und** alle Token
inkl. Trivia in einem Strom liefert.

---

## Kernbefund (in einem Satz)

**Der Parser selbst ist einfach** (die Grammatik ist winzig, LL(1), ohne Linksrekursion/Präzedenz) —
Aufwand und Risiko liegen im **Lexer-Detailkram** (Modes/Unicode-Trivia) und im **exakten Reproduzieren**
des heutigen Outputs (Token-Classifications + Diagnostics + Snapshot-Tests), nicht im Parsen.

Realistische Schätzung: Lexer 1–2 Tage, Parser ~1 Tag, Error-Recovery + Diagnostics-Parität +
Tests-grün 2–4 Tage.

---

## Ausgangslage im Code

### Grammatik (winzig, ~25 Regeln)

- `Nav.Language\Grammar\NavGrammar.g4` — Parser-Grammatik. **LL(1)**, keine Linksrekursion, keine
  Präzedenz. Lookahead nur an **drei** trivialen Stellen:
  1. `memberDeclaration`: `taskref` + `StringLiteral` → Include; `taskref` + `Identifier` →
     TaskDeclaration; `task` → TaskDefinition (LA(2) nach `taskref`).
  2. `transitionDefinition` vs. `exitTransitionDefinition`: letzteres ist `Identifier ':' …`
     (nach Identifier auf `:` schauen).
  3. `codeType`: `simpleType`/`genericType`/`arrayType` starten alle mit `Identifier`; `<` ⇒ generic,
     `[` ⇒ array (LA(1)).
- `Nav.Language\Grammar\NavTokens.g4` — Lexer-Grammatik. ~30 Keywords + Einzelzeichen-Punctuation +
  drei Mehrzeichen-Operatoren (`-->`, `o->`, `==>`). Identifier inkl. Umlauten (`Ä Ö Ü ä ö ü ß`),
  `_`, Ziffern, `.`. Trivia auf `TriviaChannel`, Präprozessor auf `PreprocessorChannel`.
  Lexer-**Modes**: `DEFAULT`, `PreprocessorMode`, `PreprocessorTextMode`. NL-Varianten:
  `\r\n \r \n     `. Whitespace: Unicode-Klasse `Zs` + Tab/VT/FF.

### Heutige Pipeline (ANTLR → immutable)

- `Nav.Language\Syntax\SyntaxTree.cs` — `ParseText(...)`: Lexer/Parser-Setup, dann
  `NavGrammarVisitor.Visit(tree)` (baut Nodes + signifikante Token), dann **`PostprocessTokens`**:
  gleicht die Visitor-Token gegen `cts.AllTokens` ab und ergänzt Trivia/Unknown. Diese
  Reconciliation (`-T---TTT-`-Mechanik) **entfällt** beim eigenen Parser.
- `Nav.Language\Internal\NavGrammarVisitor.cs` — **die De-facto-Spezifikation des neuen Parsers.**
  Jede `VisitXxx` zeigt 1:1: welche Node-Klasse mit welchen Kindern entsteht und welches Token welche
  `TextClassification` bekommt (derselbe `Identifier` wird kontextabhängig `TaskName`, `GuiNode`,
  `TypeName`, `ParameterName`, `Identifier` …). Diese Logik wandert in die jeweilige Parse-Methode.
- `Nav.Language\Internal\SyntaxTokenFactory.cs`, `TextExtentFactory.cs` — Token/Extent-Erzeugung.
- Immutable Nodes: `Nav.Language\Syntax\*.cs` (Konstruktoren nehmen Kinder + Extent, `AddChildNode`,
  `FinalConstruct`). Generiert: `Syntax\Generated\Syntax.Generated.cs` (die `Syntax.ParseXxx`-Einstiege),
  `SyntaxNodeVisitor.Generated.cs`, `SyntaxNodeWalker.Generated.cs`.

### Token-Modell (wichtig!)

`Nav.Language\Syntax\SyntaxTokenList.cs` ist eine **flache, sortierte Liste *aller* Token**
(signifikant + Trivia gemischt), jedes Token mit `Parent`-Zeiger; Knoten finden ihre Token per
Extent-Überlappung (`ChildTokens()`). **Das ist *nicht* Roslyns angehängte Leading/Trailing-Trivia.**
Trivia sind heute gleichberechtigte Geschwister im Strom (Parent = Root, mit `// TODO echten Parent`).

---

## Entwurf: Lexer

Ein Durchlauf liefert **alle** Token als flache Liste, inkl. Trivia + genau einem `EndOfFile`.

```csharp
readonly record struct RawToken(SyntaxTokenType Type, TextExtent Extent) {
    public bool IsTrivia => Type is SyntaxTokenType.Whitespace or SyntaxTokenType.NewLine
                                  or SyntaxTokenType.SingleLineComment or SyntaxTokenType.MultiLineComment;
}
```

Scan-Reihenfolge je Position: Trivia (Whitespace/NL/Kommentare) → **Mehrzeichen-Operatoren vor
Identifier** (`-->`, `==>`, `o->` — sonst frisst der Identifier-Scanner das `o`) → Einzelzeichen-
Punctuation → `#` (Präprozessor, bis EOL) → `"` (StringLiteral) → Identifier (Buchstabe inkl. Umlaute,
`_`, Ziffer, `.`; danach Keyword-Lookup per Dictionary) → sonst `Unknown`.

Zwei Feinheiten, die heute Sonderbehandlung brauchen und hier **natürlich** reinfallen:

- **SingleLineComment ohne EOL:** Der Kommentar-Scanner stoppt vor dem Zeilenende; das `NewLine` wird
  als eigenes Token gelext. → ersetzt `SplitSingleLineCommenTokens`.
- **`o->` vs. Identifier `oXyz`:** Mehrzeichen-Operator-Check steht vor dem Identifier-Scan.

Mehr Arbeit als der Parser: Unicode-`Zs`, die NL-Varianten, der Präprozessor-Mode.

---

## Entwurf: Parser (Recursive Descent)

Läuft über die rohe Token-Liste, hält einen Index aufs nächste **signifikante** Token, sammelt beim
Konsumieren signifikante (klassifizierte) Token **und** übersprungene Trivia in die Output-Liste.
Helfer:

- `PeekType(n)` — n-tes signifikantes Token (Trivia überspringend), Identifier→Keyword gemappt.
- `Eat(expected, classification, parent)` — flusht Leading-Trivia, konsumiert das erwartete Token
  (klassifiziert anhängen) oder synthetisiert ein **zero-width Missing-Token** + Diagnose (Roslyn-Stil,
  **kein** Vorrücken).
- `SkipTo(parent, …sync)` — Panic-Mode, überzählige Token als `Skiped`-Trivia anhängen.

Am Ende: `SyntaxTokenList.AttachSortedTokens(tokens)` (unverändert). Jede der ~25 Parse-Methoden
entspricht 1:1 einer `VisitXxx`. Die immutable Nodes werden über **einen** Konstruktor mit gesammelten
Kindern gebaut.

---

## Error-Recovery (Detail, weil hier das meiste Abweichungsrisiko sitzt)

**Leitregel:** Kein Zeichen wird je weggeworfen — jedes Token landet in einem Node oder als
`Skiped`-Trivia. Der Baum deckt **immer** den ganzen Text ab.

Zwei Mechanismen:

1. **Insertion / Missing-Token** (erwartet, fehlt): zero-width `SyntaxToken.Missing` + Diagnose, nicht vorrücken.
2. **Deletion / Skipped-Token** (da, nicht erwartet): als `Skiped`-Trivia konsumieren + Diagnose, retry.

**Wiedereinstieg über Sync-/Anchor-Token.** Die Nav-Grammatik ist dafür ideal:

| Sync-Token | Bedeutung |
|---|---|
| `;` | beendet **jede** Node-/Transition-Deklaration |
| `}` | schließt Block (`nodeDeclarationBlock`, `task{}`) |
| `task`, `taskref` | Start neues Top-Level-Member |
| `init`,`exit`,`end`,`choice`,`dialog`,`view` | Start neue Node-Deklaration |

Implementiert in den **Listen-Schleifen** (`*`-Wiederholungen) mit zwei Invarianten:

1. **Garantierter Fortschritt** — pro Schleifendurchlauf mind. ein Token konsumieren (sonst
   Endlosschleife, sobald nur Missing-Token synthetisiert werden). Defensiv: prüfen, ob `_pos` sich bewegt hat.
2. **FOLLOW gewinnt** — bei `}`/`task` Schleife abbrechen statt es als Müll zu fressen.

**Gestaffelte Sync-Sets:** Jede Recovery skippt nur bis zum nächsten lokalen **oder übergeordneten**
Anchor (`;` lokal, aber `}`/`task` der äußeren Regel überlassen) — sonst reißt lokale Recovery die
äußeren Strukturen mit. Technik wie Roslyns C#-Parser (Anchor-Set-Stack).

Heutige `NotifyErrorListeners`-Fälle, die nachgebildet werden müssen (`NavGrammar.g4`,
`transitionDefinition`): **„missing edge"** und **„missing target node"**.

**Zeilengrenze als weicher Anker beim Zielknoten.** Eine unvollständige Transition (nur Quellknoten
getippt, Kante fehlt noch) saugte sonst den Zielknoten der **nächsten** Zeile ein und parste weiter
bis zum nächsten `;` — die Fehler-/Skip-Region „blutete" über mehrere, für sich genommen korrekte
Folgezeilen. Da von den Folgebestandteilen nur der Zielknoten mit einem Identifier beginnt (Trigger/
Condition/Do sind Keywords), genügt ein Gate dort: Steht der Zielknoten-Kandidat auf einer **neuen
Zeile** und leitet das **darauffolgende** Token eine neue Transition ein — eine Kante oder ein `:`
(Exit-Transition) —, dann gehört er zur nächsten Transition; die laufende endet hier
(`NavParser.TargetStartsNextTransition`). Es bleibt **eine** treffende Diagnose (`missing edge` bzw.
`missing target node`); das mechanisch ebenfalls fehlende `;` wird auf der abgebrochenen Zeile
unterdrückt (`TryEatSemicolonQuiet`, analog zur EOF-Kaskade `_reportedMissingAtEof`).

Dieselbe Stellschraube greift in der Exit-Transition (`Node:Name …`) auch **eine Stufe früher**: nach
dem `:` erwartet der Parser den Exit-Konnektor-Namen (Pflicht-`Eat(Identifier)`). Beginnt der Kandidat
auf einer neuen Zeile bereits eine neue Transition (`TargetStartsNextTransition`), würde sonst der
Quellknoten der Folgezeile als Name eingesaugt. Stattdessen: **eine** Diagnose `missing identifier`
direkt hinter dem `:`, Transition endet. Same-line-Fälle (`I1 e1;`, `Node:OK -->…`) bleiben unverändert;
echter Nav-Code bricht eine Transition nie über Zeilen um (Korpus: 1104/1104 einzeilig). Golden:
`IncompleteEdgeBleed.nav` / `IncompleteTargetBleed.nav` / `IncompleteExitColonBleed.nav`.

**Eckige Klammern als geschlossene Recovery-Region.** Das Pendant zur Zeilengrenze für die
`[ keyword … ]`-Code-Deklarationen: Ein unvollständiges `[ … ]` (beim Tippen noch nicht geschlossenes
`[params …`, oder ein `[`, das keiner bekannten Deklaration entspricht wie das leere `[]` oder
`[foo]`) darf nicht in die folgenden Deklarationen ausbluten — sonst bricht die Knoten-Deklaration ab
und die restlichen Body-Zeilen laufen als Kaskade auf (jedes Knoten-Keyword wird übersprungen, der
folgende Identifier als Transitions-Quelle fehlgedeutet → „halbe Datei rot"). Zwei Stellschrauben,
beide auf den Anker `ClosesBracketRegion` (`]` selbst plus die harten äußeren Anker `;`, `{`,
Knoten-Start, `BreaksBody`) gestützt: (1) alle `code*`-Parser schließen mit `EatCloseBracket()` statt
`Eat(CloseBracket)` — ein gezielter Panic-Mode resynchronisiert vor dem `]` auf die Region, statt das
`]` still zu synthetisieren; (2) an den Wirten (Init-/Task-Knoten, Task-/Taskref-Kopf) verschluckt
`SkipMalformedBrackets` ein nicht zuordenbares `[` als Fehlerproduktion mit **einer** Diagnose über die
ganze Klammer (`ParseMalformedBracketDeclaration`). Wie bei der Transition wird — wenn die Klammer die
Divergenz war — das mechanisch fehlende `;` unterdrückt (`TryEatSemicolonQuiet`). Golden:
`EmptyBracketInInit.nav` / `IncompleteParamsBleed.nav`.

---

## Präprozessor-Direktiven

**Ist-Zustand:** Nav lext `#` über `HashToken` → `PreprocessorMode` → Keyword + Text bis EOL (das `#`
beginnt eine Direktive **nur** als erstes Nicht-Whitespace-Zeichen der Zeile, sonst `Unknown`/`Nav0000`),
klassifiziert das, und meldet Unbekanntes als **nicht unterstützt** (`Nav3000InvalidPreprocessorDirective`).
Es gibt (außer der Sprach-Version, s.u.) **keine** echte Direktiven-Semantik. Includes laufen bewusst auf
**Grammatik**-Ebene (`taskref "…"`), nicht über den Präprozessor.

**Wie Roslyn es macht:** Direktiven sind **Trivia** — der Hauptparser sieht sie nie. Aber
**strukturierte** Trivia: `#if DEBUG` ist ein kleiner Syntaxteilbaum (`DirectiveTriviaSyntax`:
`#`, `if`, Expression, `EndOfDirectiveToken`), erreichbar via `trivia.HasStructure`/`GetStructure()`.
Konditionale Direktiven (`#if/#elif/#else/#endif`) tragen **Zustand über die Datei** (immutable
`DirectiveStack` im Lexer; toter Code wird als `DisabledTextTrivia` geschluckt). Diese Verzahnung von
Lexen und Direktiven-Auswertung ist die eigentliche Komplexität.

**Für Nav (vereinfacht) — umgesetzt:** Kein konditionaler Stack, kein Disabled-Text, keine
Symbol-Auswertung — nur der zustandslose Teil. Beim `#` läuft ein **Mini-Sub-Parser**, der `#` + Keyword +
Text-bis-EOL zu **einer** `DirectiveTriviaSyntax` zusammenfasst; der Hauptparser sieht nur Trivia. Details
in „Stand: `#version`" unten und in `doc/nav-weg-b-structured-trivia.md`.

### Stand: `#version` + Sprach-Versionierung (Fundament, umgesetzt)

Der erste strukturierte Direktiven-Fall ist implementiert — als Träger einer **Sprach-/Schema-Version**
je `.nav`-Datei (Grundlage für künftige versionsabhängige Syntax-/Codegen-Elemente):

- **Syntax** `#version <int>` → `VersionDirectiveSyntax: DirectiveTriviaSyntax`.
  Umgesetzt als **Weg B** (siehe „architektonischer Gabelpunkt"): die Direktive ist **strukturierte
  Trivia** — ein `SyntaxTokenType.DirectiveTrivia`-Stück im angehängten `_allTrivia`, dessen
  `GetStructure()` auf den `DirectiveTriviaSyntax`-Knoten zeigt. Der Knoten hält seine Präprozessor-Token
  in einer **eigenen, lokalen** `SyntaxTokenList` (`SetLocalTokens`/`ChildTokens()`-Override), **nicht**
  im flachen `SyntaxTree.Tokens`-Strom, und ist **kein** Kindknoten der Wurzel mehr.
  `SyntaxTree.Directives()` sammelt sie über `DescendantTrivia().Where(HasStructure)`.
- **Erkennung** durch einen cursor-basierten Direktiv-Sub-Parser (`NavDirectiveParser`,
  `Nav.Language\Syntax\NavDirectiveParser.cs`), der pro `#`-Lauf per **Keyword-Dispatch über die Token-Art**
  entscheidet. Der **Lexer** erkennt die Direktiv-Schlüsselwörter bereits tabellengesteuert
  (`PreprocessorKeywords`) als eigene Token (`PragmaKeyword`, `VersionKeyword`) — der Sub-Parser dispatcht
  über `At(VersionKeyword)`/`At(PragmaKeyword)` statt per `Substring`-Textvergleich, und das Argument ist
  genau ein bereits gelextes `PreprocessorNumber`-Token:
  `#version <int>` → **immer** `VersionDirectiveSyntax`; ein `#pragma <subjekt>` (auch `version`) → unbekanntes
  Pragma `Nav3001`, ein `#pragma` ohne Subjekt bzw. **jede andere, unbekannte** Direktive →
  `BadDirectiveTriviaSyntax` + `Nav3000`. Fehlender/nicht-ganzzahliger/mehrfacher Wert → genau eine `Nav3002`, Rückfall
  auf `NavLanguageVersion.Default` (= 1). Welche Versions-Direktive **wirksam** ist, entscheidet **separat**
  `NavParser.ResolveLanguageVersion` (nur die erste ganz oben, nur Trivia davor): eine weiter unten stehende
  meldet `Nav3003`, eine doppelte `Nav3004` (erste gewinnt) — beide bleiben eigenständige
  `VersionDirectiveSyntax`-Knoten, aber unwirksam, ihre Token normal eingefärbt. Die Zeilenanfang-Regel
  erzwingt der **Lexer** (mid-line-`#` → `Unknown`/`Nav0000`). Das frühere Zeilenanfang-`Nav3001` ist entfallen;
  die ID wird jetzt für „Unknown pragma" wiederverwendet.
  `BuildTrivia` faltet jeden Präprozessor-Lauf zu einem `DirectiveTrivia`-Stück und hängt es als
  Leading-Trivia des Folge-Tokens (bzw. `EndOfFile`) an.
- **Fallstrick (wichtig):** Der Lexer beendet eine Direktive im Textmodus **nur bei `\r\n`** (einzelnes
  `\n` bleibt `PreprocessorText` — Alt-Grammatik-Verhalten, gilt für **alle** `#`-Direktiven). Ein
  `#version` auf einer reinen-LF-Zeile verschluckt daher den Rest bis zum nächsten `\r\n`/EOF.
  `.nav`-Fixtures/Dateien sind CRLF; Tests entsprechend `\r\n`.
- **Durchgereicht:** `CodeGenerationUnitSyntax.LanguageVersion` → `CodeGenerationUnit.LanguageVersion` →
  `CodeGeneratorContext.LanguageVersion` (Durchreiche-Punkt in die StringTemplates). Gate-Mechanik in
  `NavLanguageFeature`/`NavLanguageFeatures` (`Nav5000`) steht bereit, **noch ohne** registrierte
  Features (permissiv parsen + semantisch diagnostizieren, Roslyn-Stil). Default ohne Direktive = Version 1
  ⇒ Bestand bit-identisch.
- **Tests:** `LanguageVersionTests` + Golden-Fixtures `VersionDirective(Invalid).nav` (`.tokens`/`.tree`/
  `.trivia`); `AllRules.nav` trägt ein `#version 1`. `BadDirectiveTriviaSyntax` deckt
  `SyntaxTreeAllRulesTests` über ein **eigenes Fehler-Schnipsel** ab (Zähler 47 → 48), damit `AllRules.nav`
  fehlerfrei bleibt.

---

## Strukturierte Trivia & der architektonische Gabelpunkt

> **Entschieden & umgesetzt:** Beide Wege sind gegangen — erst **Weg A** (Direktive als Kindknoten mit
> flachen Token, als Fundament der `#pragma version`-Erkennung), dann der Umbau auf **Weg B** (Direktive
> als strukturierte Trivia, Token lokal, `SyntaxTrivia.GetStructure()`). Details:
> `doc/nav-weg-b-structured-trivia.md`. Der folgende Abschnitt bleibt als Begründung der Entscheidung.

„Trivia" heißt nicht „flacher Span". Strukturierenswert: Direktiven, Region-Marker, Doc-Kommentare.
Whitespace/NewLine/normale Kommentare bleiben flach.

Hier musste eine bewusste Entscheidung fallen, weil Nav **nicht** Roslyns Trivia-Modell hat:

- **Weg A — flache Liste behalten (kleiner Eingriff):** Direktiven-Token bleiben im flachen Strom;
  zusätzlich optional ein `DirectiveTriviaSyntax`, das diese Token referenziert und in eine
  `Directives`-Collection am Root (`CodeGenerationUnitSyntax`) gehängt wird. Minimal-invasiv,
  passt zur jetzigen `SyntaxTokenList`.
- **Weg B — Roslyn-Stil Leading/Trailing-Trivia (großer Eingriff):** `SyntaxToken` bekommt
  `LeadingTrivia`/`TrailingTrivia`-Listen, strukturierte Trivia als Spezialfall (`GetStructure()`).
  Das ist der ursprünglich gewünschte „echte" Trivia-Wunsch — aber ein **Bruch** am Token-Modell;
  alles, was `SyntaxTokenList` per Position liest (Classification, GoTo, QuickInfo, FindReferences …),
  muss mitziehen.

**Empfohlene Reihenfolge (Risiken entkoppeln):**

1. Zuerst handgeschriebener Parser, der das **flache Token-Modell beibehält** — Output 1:1 wie ANTLR
   (Token-Strom gegen `cts.AllTokens` diffbar als Sicherheitsnetz). Direktiven als flache Token wie heute.
2. **Danach** separat das Trivia-Modell auf angehängt + strukturiert heben — ohne ANTLR im Weg,
   mit dem eigenen Parser, der die Trivia ohnehin in einem Durchlauf sieht. Direktiven werden der
   erste „Kunde" der strukturierten Trivia.

---

## Was der Tausch gewinnt

- ANTLR-Dependency + Grammatik-Codegen (`NavGrammarBaseVisitor` etc.) entfallen.
- Two-Phase-Visitor + `PostprocessTokens`-Reconciliation entfallen.
- Trivia natürlich in einem Durchlauf; Basis für strukturierte Trivia (Direktiven) und späteres
  inkrementelles Reparsen.
- Volle Kontrolle über Error-Recovery und Fehlermeldungen.

---

## Risiken / offene Punkte

- **Diagnostics-Parität:** exakte IDs/Locations/Messages treffen (`Nav0000`, `Nav3000/3001`, die
  `NotifyErrorListeners`-Fälle). Größtes Abweichungsrisiko.
- **Classification-Parität:** kontextabhängige `TextClassification` je Token exakt wie im Visitor.
- **Snapshot-Oberfläche:** Token-Strom treibt Classification/QuickInfo/etc. in **allen** Hosts +
  `.expected.cs`-Regression. → Deshalb erst der Test-Plan, dann der Umbau.
- **Inkrementelles Reparsen** ist eine **separate, spätere** Optimierung — nicht Teil des ersten Umbaus.

---

## Empfohlene Schritte (nach dem Test-Plan)

1. **Lexer** schreiben; gegen ANTLR-`cts.AllTokens` auf identische Token-Sequenz verifizieren. — **erledigt**
   (`Nav.Language\Syntax\NavLexer.cs`, Gate `NavLexerDifferentialTests`).
2. **Recursive-Descent-Parser**, der direkt die immutable Nodes baut (Visitor-Logik 1:1), Trivia
   gleich mit anhängen; flaches Token-Modell beibehalten. — **erledigt (Schritt A, Happy Path)**
   (`Nav.Language\Syntax\NavParser.cs`, Gate `NavParserDifferentialTests`).
3. Error-Recovery + Diagnostics-Parität; Golden-/Snapshot-Tests als Gate. — **erledigt (Schritt B)**:
   B1 (lexikalische Diagnostics `Nav0000`/`Nav3000`; `Nav3001` inzwischen entfallen) **erledigt** (Commit `e0d35c99`);
   B2 (Golden-Verifikationsstrang für den Handparser, `*.hand.*`) **erledigt**; B3 (Error-Recovery:
   Missing-/Skipped-Token, gestaffelte Sync-Sets, missing edge/target) inkl. Tipp-Präfix-Robustheit
   **erledigt**.
4. *(Separat, erledigt)* Trivia-Modell auf angehängt + strukturiert; Direktiven als strukturierte Trivia
   (Weg B, `doc/nav-weg-b-structured-trivia.md`).
5. **Cutover (Schritt C):** `SyntaxTree.ParseText` auf den Handparser umstellen, ANTLR ausbauen.
   - **Step 1+2 (ParseText-Umstellung + Golden-Cutover) erledigt** — siehe Abschnitt
     „Stand nach Cutover Step 1+2" unten.
   - **Verbleibend: Rename `Syntax.Generated.cs` + ANTLR-Ausbau** — ebenda.

---

## Stand nach Cutover Step 1+2 (erledigt, uncommitted — Einstieg für die nächste Session)

> **Whole-File-Parsing läuft jetzt produktiv auf dem Handparser. Beide TFMs grün**
> (net10 1099 pass / 0 fail, net472 1099 pass / 0 fail, Regression/`.expected.cs` inklusive).
> ANTLR ist noch da, wird aber nur noch von den per-Regel-Test-Einstiegen und den Differential-Gates
> benutzt. Quelle der Wahrheit bleibt der Code.

### Was in dieser Session geändert wurde (alles uncommitted)

- **`Nav.Language\Syntax\SyntaxTree.cs`:** Der öffentliche `ParseText(text, filePath, ct)` ruft jetzt
  `NavParser.Parse`. Die alte ANTLR-Whole-File-Logik (interne `treeCreator`-Überladung) bleibt erhalten,
  erreichbar über den **neuen internen** `ParseTextAntlr(text, filePath, ct)` — der existiert **nur** für
  die Differential-Gates und fällt mit dem ANTLR-Ausbau weg.
- **`Nav.Language\Syntax\Generated\Syntax.Generated.cs`:** `ParseCodeGenerationUnit` (der einzige
  Produktions-Einstieg der Klasse; genutzt von `SyntaxProvider`/`OverlaySyntaxProvider`/`ParserService`)
  ruft jetzt den öffentlichen `SyntaxTree.ParseText` (= hand). Die **~50 per-Regel-`Syntax.ParseXxx`
  bleiben unverändert auf ANTLR** (sie sind test-only) — **bewusst nicht verschoben** (Nutzerentscheid:
  bleiben in `Nav.Language`, „schadet nicht"; werden beim ANTLR-Ausbau an Ort und Stelle umgebogen).
- **T4 stillgelegt:** `Syntax.Generated.tt` **gelöscht**; das Generator-Wiring (`<None Update>` +
  `<Compile Update>`-Block) für diese Datei aus `Nav.Language.csproj` entfernt. `Syntax.Generated.cs`
  wird ab jetzt **von Hand** gepflegt (Header entsprechend angepasst). Die anderen `.tt`
  (`SyntaxNodeVisitor`/`SyntaxNodeWalker`) sind unberührt und laufen weiter.
- **Differential-Gates umgebogen:** `NavParserDifferentialTests` und `NavLexerDifferentialTests` nutzen
  als ANTLR-Referenz jetzt `SyntaxTree.ParseTextAntlr` (sonst verglichen sie hand-gegen-hand).
- **Golden-Cutover:** `Syntax\Tests\*.nav.{tokens,tree,diag}` der 8 Recovery-Dateien (`BrokenGenerics`,
  `MissingCloseBrace`, `MissingEdge`, `MissingSemicolon`, `MissingTargetNode`, `PrematureEof`,
  `StringsAndGenerics`, `UnexpectedCharacter`) über `SyntaxGoldenTests.UpdateGolden` neu erzeugt —
  **byte-identisch zu den reviewten `.hand.*`** (per `diff` verifiziert). Alle wohlgeformten
  Korpus-Dateien unverändert.
- **`Nav.Language.Tests\Diagnostics\Tests\SyntaxErrorTokenRecognitionError.nav`:** ANTLRs spuriöses
  `Nav0002 token recognition error at '字'` aus den erwarteten Markern entfernt — der Handparser
  behandelt `字` als Preprocessor-Text und meldet sauber nur `Nav3000`.

### Verbleibend in Schritt C (Arbeit für die nächste Session)

1. **Rename `Syntax.Generated.cs` — erledigt.** Per `git mv` nach `Nav.Language\Syntax\Syntax.cs`
   verschoben (raus aus dem `Generated\`-Ordner, da dort nur noch echte Generate liegen). Namespace
   `Pharmatechnik.Nav.Language` unverändert; der SDK-Glob zieht die Datei automatisch (keine
   csproj-Compile-Einträge nötig — es gab auch keine). Header-Kommentar angepasst. Beide TFMs grün
   (net10 1099/0, net472 1099/0).
2. **ANTLR-Ausbau (der Rest):**
   - **Per-Regel-Einstiege auf den Handparser heben — erledigt.** `NavParser` hat jetzt einen
     uniformen per-Regel-Einstieg `ParseRule(text, Rule, filePath, ct)` (Cursor aufsetzen → die zur
     `Rule` gehörende private `Parse*` rufen → Rest als nicht-signifikant an die so entstandene Wurzel
     → `SyntaxTree` bauen); dispatcht über die nested `enum NavParser.Rule` (hält alle `Parse*` privat).
     Die 44 `Syntax.ParseXxx` rufen das (statt der ANTLR-Regel-Delegaten); `ParseArrayType` → `ParseCodeType`
     (deckt die Array-Regel mit ab). `ParseCodeGenerationUnit` bleibt Whole-File. Die ANTLR-`treeCreator`-
     Überladung wird damit nur noch von `ParseTextAntlr` (Differential-Gate) benutzt. Beide TFMs grün
     (net10 1099/0, net472 1099/0; generierte `SyntaxTests`/`ParseEmptyStringTests`, `SyntaxNodeTriviaTests`,
     `SyntaxTokenTests` inklusive).
   - **`SyntaxTokenType.cs` entkoppeln — erledigt.** Enumwerte `= NavTokens.X` auf feste Integer
     eingefroren (heutige ANTLR-Nummern 1:1, `using ...Generated` entfernt). Die Werte stimmen weiter mit
     ANTLRs `NavTokens` überein — wichtig, solange die Differential-Gates via `SyntaxTokenFactory` aus
     `IToken.Type` (ANTLR-Int) in den Enum casten.
   - **`SyntaxFacts.cs` entkoppeln — erledigt.** Keyword-/Punctuation-Literale fest hinterlegt (1:1 wie
     vormals über `NavGrammar.DefaultVocabulary`); `GetLiteralName`/`GetLiteralNameAsChar` und das
     `using ...Generated` entfernt. Beide TFMs grün (net10 1099/0, net472 1099/0).
   - **ANTLR-Plumbing löschen, Build-Wiring + Test-Cleanup — erledigt (Step 2c).** ANTLR ist als
     Parser/Lexer vollständig ausgebaut; der Handparser ist jetzt die alleinige Syntax-Implementierung.
     Details im Abschnitt **„ANTLR-Teardown — durchgeführt (Step 2c)"** unten.
3. **Verifikation:** beide TFMs (net10 + net472) + Regression grün halten — nach jedem Teilschritt.

### Risiko-Hotspots (unverändert)

(a) `SyntaxTokenType`/`SyntaxFacts`-Entkopplung (stille Wertverschiebung) — bereits erledigt, blieb grün,
(b) die per-Regel-Einstiege — bereits erledigt, (c) dass `StringTemplate4` nicht versehentlich mit
ausgebaut wird — **das ist beim noch offenen Teardown (Step 2c) der entscheidende Punkt.**

---

## ANTLR-Teardown — durchgeführt (Schritt C, Step 2c)

> **Stand: erledigt (uncommitted — Einstieg für die nächste Session).** ANTLR ist als Parser/Lexer
> vollständig ausgebaut; der Handparser (`NavParser`) ist die **alleinige** Syntax-Implementierung.
> `Antlr4`/`Antlr4.Runtime`/`Antlr4.CodeGenerator` sind aus allen Projekten + `Directory.Packages.props`
> entfernt; **`StringTemplate4` (Codegenerierung) ist geblieben.** Es gibt kein Differential-Netz gegen
> ANTLR mehr — `SyntaxGoldenTests` (kanonisches Golden, jetzt Handparser-Output) + Regression
> (`.expected.cs`) sind das Sicherheitsnetz.
>
> **Verifikation:** Engine-Build 0 Fehler / 0 Warnungen; net10 906 pass / 0 fail; net472 906 pass /
> 0 fail (je 4 Ignored + 2 Explicit übersprungen); volle Solution (`nav build`, MSBuild.exe, inkl. VSIX
> + Extension-Tests) 0/0 — der IncrementalClean hat dabei die letzte verwaiste `Antlr4.Runtime.dll` aus
> dem Extension.Tests-Output entfernt. Die Gesamt-Testzahl ist von 1099 auf 906 gesunken (gelöschte
> Differential-/`.hand.`-Golden-/Mapping-Fälle), plus der nach `SyntaxGoldenTests` gerettete
> Tipp-Präfix-Test.
>
> Die folgende Liste protokolliert den durchgeführten Ausbau (war zuvor die vorbereitete Anleitung).
> Über die im Befund genannten Stellen hinaus betraf der Ausbau drei Build-Wiring-Stellen außerhalb von
> `Nav.Language` (Test-csproj-`Antlr4`-PackageRefs, `Nav.Language.BuildTasks\CustomBuild.targets`
> `.g4`-Deploy, `Nav.Language.Extension2026\Additional.VsixItems.targets` VSIX-Pack-Zeile) — alle drei
> mit ausgebaut.
>
> **Befund (vor dem Ausbau per grep verifiziert):** `using Antlr4.Runtime` kam **nur** in
> `Nav.Language` vor (kein anderer Host); `Antlr4.StringTemplate` nur in `CodeGen\CodeGenerator.cs`
> (geblieben). `NavGrammar`/`NavTokens` nur in `Internal\NavGrammarVisitor.cs` und der ANTLR-Hälfte von
> `SyntaxTree.cs`. `ParseTextAntlr` nur in den zwei Differential-Gates.

### A. Engine — Dateien komplett löschen

- `Nav.Language\Internal\NavGrammarVisitor.cs` (der ANTLR→immutable-Visitor; die Logik lebt 1:1 in `NavParser`).
- `Nav.Language\Internal\NavCommonTokenStream.cs`
- `Nav.Language\Internal\NavLexerErrorListener.cs`
- `Nav.Language\Internal\NavParserErrorListener.cs`
- `Nav.Language\Internal\DiagnosticFactory.cs` (enthält `SyntaxErrorFactory`; nur von den zwei
  ErrorListenern genutzt).
- `Nav.Language\Internal\SyntaxBuildingExtension.cs` (Extensions `OfSyntaxType`/`Optional`/`ZeroOrMore`/
  `GetLocation(this IToken,string)` — **nur** vom Visitor bzw. von `PostprocessTokens` genutzt; die
  engine-weiten `GetLocation()` sind eigene Methoden auf `SyntaxNode`/`SyntaxToken`/`SourceText`, **nicht**
  betroffen).
- `Nav.Language\Internal\TextExtentFactory.cs` (komplett ANTLR: alle Methoden über `IToken`/
  `ParserRuleContext`; einzige Verbraucher = Visitor + die zu entfernende `IToken`-`SyntaxTokenFactory`-
  Überladung → wird vollständig tot).
- `Nav.Language\Syntax\SourceTextCharStream.cs` (`ToCharStream`, nur vom ANTLR-Lexer-Setup genutzt).
- `Nav.Language\Grammar\NavGrammar.g4` und `Nav.Language\Grammar\NavTokens.g4` (Ordner `Grammar\` fällt weg).

### B. Engine — Dateien editieren

- **`Nav.Language\Syntax\SyntaxTree.cs`** — die ANTLR-Hälfte entfernen:
  - usings raus: `Antlr4.Runtime`, `Antlr4.Runtime.Tree`, `Pharmatechnik.Nav.Language.Generated`
    (und `System.Text`/`System.Collections.Generic`, falls danach ungenutzt — Compiler/Review prüfen).
  - `ParseTextAntlr(...)` löschen.
  - die interne Überladung `ParseText(text, Func<NavGrammar,IParseTree> treeCreator, …)` löschen.
  - `PostprocessTokens(...)`, `SplitSingleLineCommenTokens(...)`, `FindNewLineIndexInSingleLineComment(...)`
    löschen — der `NavLexer` macht den SingleLineComment-/EOL-Split bereits selbst.
  - **behalten:** der interne `SyntaxTree(…)`-Konstruktor + Properties **und** der öffentliche
    `ParseText(text, filePath, ct)` (delegiert an `NavParser.Parse`). Dessen Kommentar entschlacken
    (kein Verweis mehr auf `ParseTextAntlr`/ANTLR-Pipeline).
- **`Nav.Language\Internal\SyntaxTokenFactory.cs`** — die zwei ANTLR-Überladungen
  `CreateToken(ITerminalNode,…)` und `CreateToken(IToken,…)` löschen; usings `Antlr4.Runtime`/
  `Antlr4.Runtime.Tree` raus. **Behalten:** `CreateToken(TextExtent, SyntaxTokenType, TextClassification,
  SyntaxNode)` (von `NavParser` an drei Stellen genutzt).

### C. Build-Wiring

- **`Nav.Language\Nav.Language.csproj`:** die PackageReferences `Antlr4` und `Antlr4.Runtime` entfernen
  (war Zeilen 41–45); die ItemGroup mit `<Antlr4 Update="Grammar\NavGrammar.g4">` + `NavTokens.g4`
  entfernen (war Zeilen 53–60). **`StringTemplate4` (Zeile 46) MUSS bleiben.**
- **`Directory.Packages.props`:** die `PackageVersion`-Zeilen `Antlr4`, `Antlr4.Runtime`,
  `Antlr4.CodeGenerator` entfernen (war Zeilen 35–37). **`StringTemplate4` (Zeile 39) MUSS bleiben.**
- `obj\…\NavGrammar.cs`/`NavTokens.cs` usw. sind generiert + gitignored — kein Eingriff; werden nach
  dem Ausbau schlicht nicht mehr erzeugt.

> **Häufigste „grün, aber kaputt"-Falle:** `StringTemplate4` liefert `Antlr4.StringTemplate` für die
> **Codegenerierung** (`CodeGen\CodeGenerator.cs`), nicht den Parser. Nur `Antlr4` + `Antlr4.Runtime`
> (+ `Antlr4.CodeGenerator`) fliegen raus.

### D. Tests (`Nav.Language.Tests\Syntax\` bzw. `…\`)

- **Zuerst retten:** `NavParserGoldenTests` enthält genau **einen** einzigartigen, ANTLR-unabhängigen Test:
  `ParsesAndRoundTripsAllTypingPrefixes` (Tipp-Präfix-Robustheit, nutzt `NavParser.Parse`). Diesen Test
  nach `SyntaxGoldenTests` verschieben (RoundTrip-Helfer existiert dort bereits). **Alle anderen**
  `NavParserGoldenTests`-Tests sind Duplikate der `SyntaxGoldenTests` (die jetzt via
  `SyntaxTree.ParseText` = Hand denselben Output über `.nav.{tokens,tree,diag}` pinnen).
- `Nav.Language.Tests\Syntax\NavParserGoldenTests.cs` löschen.
- `Nav.Language.Tests\Syntax\NavParserDifferentialTests.cs` löschen (nutzt `ParseTextAntlr`).
- `Nav.Language.Tests\Syntax\NavLexerDifferentialTests.cs` löschen (nutzt `ParseTextAntlr`).
- alle **48** `Nav.Language.Tests\Syntax\Tests\*.hand.{tokens,tree,diag}` löschen (redundant zu `.nav.*`).
- **`Nav.Language.Tests\CodeSanityTests.cs`:** den Test `TestSyntaxTokenTypeMapping` löschen (reflektiert
  über `NavTokens` → kompiliert ohne ANTLR nicht; er verifizierte genau die in Step 2b eingefrorene
  Kopplung `SyntaxTokenType` == `NavTokens`) und das `using Pharmatechnik.Nav.Language.Generated;` entfernen.
- **Bleiben** (ANTLR-frei): `SyntaxGoldenTests.cs` (kanonisches Golden, jetzt Handparser-Output),
  `SyntaxLexerTests.cs`, `SyntaxNewLineTests.cs`.

### E. Reihenfolge & Verifikation

1. Test-Rettung (`ParsesAndRoundTripsAllTypingPrefixes` → `SyntaxGoldenTests`), dann die test-seitigen
   Löschungen (B-Listen oben) — so kompiliert das Testprojekt nach dem Engine-Umbau ohne Dangling-Refs.
2. Engine editieren (`SyntaxTree.cs`, `SyntaxTokenFactory.cs`), dann die `Internal\`-/`Grammar\`-Dateien löschen.
3. csproj + `Directory.Packages.props`.
4. `dotnet build Nav.Language\Nav.Language.csproj -c Debug` → **0 Fehler, 0 Warnungen**. Der Compiler
   listet jede übersehene ANTLR-Referenz; iterativ schließen.
5. Beide TFMs: net10 `dotnet test Nav.Language.Tests\Nav.Language.Tests.csproj -f net10.0`; net472
   bauen + `nunit3-console` (`Build\nunit.consolerunner\3.8.0\tools\`). **Kriterium: 0 Fehler.** Die
   Gesamt-Testzahl sinkt (gelöschte Differential-/`.hand.`-Golden-/Mapping-Fälle) und steigt um den
   verschobenen Prefix-Test — die absolute Zahl ist also nicht mehr 1099.
6. Regression (`RegressionTests`/`.expected.cs`) grün — End-to-End-Netz über die Codegenerierung.
7. **Volle Solution `nav build`** (MSBuild.exe wegen VSIX) — fängt, falls doch ein Host an ANTLR hing
   (sollte nicht: nur `Nav.Language` nutzte `Antlr4.Runtime`).
8. Neue/verschobene `.cs` als **UTF-8 mit BOM, CRLF** (`.gitattributes`: `eol=crlf`).

### Risiko-Hotspots (für Step 2c)

(a) `StringTemplate4` nicht mit ausbauen (siehe Falle oben). (b) Vergessene `using ...Generated`/
`Antlr4.Runtime` → Compilerfehler, leicht zu finden. (c) Den Tipp-Präfix-Robustheitstest nicht verlieren.
(d) Nach dem Ausbau ist der Handparser **alleinige** Quelle der Wahrheit — es gibt kein Differential-Netz
gegen ANTLR mehr; `SyntaxGoldenTests` (kanonisches Golden) + Regression sind das Sicherheitsnetz.

---

## Stand & Handoff (Schritt A + B erledigt → Cutover (Schritt C) als Nächstes)

> **Schritt B vollständig erledigt.** Der Handparser ist jetzt fehlertolerant: `Eat` synthetisiert
> bei fehlendem Pflicht-Token ein nullbreites Missing-Token + Diagnose (Insertion, kein Vorrücken);
> der Panic-Mode `Recover` überspringt unerwartete Token bis zu einem Wiedereinstiegs- oder äußeren
> Anker-Token (`BreaksBody`: `}`/`task`/`taskref`/EOF) mit garantiertem Fortschritt (Deletion);
> übersprungene signifikante Token hängt `AttachNonSignificantTokens` — wie die Trivia — als
> `Skiped`-Token an die Wurzel (Round-Trip bleibt lückenlos). „missing edge"/„missing target node"
> sind in `ParseTransitionDefinition`/`ParseExitTransitionDefinition` nachgebildet. Abgesichert über
> den **Golden-Strang `NavParserGoldenTests`** (`*.hand.tokens/.hand.tree/.hand.diag`, [Explicit]
> `UpdateGolden`) plus **Tipp-Präfix-Robustheit** (jedes Präfix parst ohne Exception und round-trippt).
> Der Handparser liefert dabei bewusst **knappere** Diagnosen als ANTLR (eine treffende Meldung statt
> Kaskaden) und bei `StringsAndGenerics` sogar den **besseren Baum** (Body + zweiter Task erkannt,
> nur der ungültige Kopf-`[params …]` als Skiped). `SyntaxTree.ParseText` läuft weiterhin auf ANTLR —
> Umstellung erst beim Cutover (Schritt C). Beide TFMs grün.
>
> **Erledigt (vormals offener Review-Punkt):** Bei `PrematureEof` (`I1 -->`⟂EOF) meldete der Handparser
> drei kaskadierende „missing" (target node / `;` / `}`) an derselben EOF-Position. `ReportMissing`
> bricht die Kaskade jetzt nach der **ersten** Meldung am Dateiende ab (`_reportedMissingAtEof`): es
> bleibt nur `missing target node` (benennt den unvollständigen Bau; `;`/`}` sind bloße Folgefehler beim
> Aufrollen der Regeln). Golden `PrematureEof.nav.diag` entsprechend neu (3 → 1 Zeile).

---

## Schritt C — Cutover (Plan für die nächste Session)

**Ziel:** `SyntaxTree.ParseText` von ANTLR auf den Handparser umstellen und ANTLR **als Parser/Lexer**
vollständig ausbauen. Danach gibt es nur noch eine Syntax-Implementierung. Hartes Cutover ohne
Runtime-Schalter (so entschieden); die Golden-Diffs sind das Review-Artefakt.

### Befund-Lage (in dieser Session verifiziert — Einstieg, Quelle der Wahrheit bleibt der Code)

- **Produktion parst nur ganze Dateien.** Alle drei produktiven Aufrufer nutzen ausschließlich
  `Syntax.ParseCodeGenerationUnit` (Whole-File): `Nav.Language\Provider\SyntaxProvider.cs`,
  `Nav.Language\Workspace\OverlaySyntaxProvider.cs`, `Nav.Language.ExtensionShared\ParserService\ParserService.cs`
  (Default `GetParseMethod`). Das deckt `NavParser.Parse` bereits 1:1 ab.
- **Die per-Regel-Einstiege `Syntax.ParseXxx` sind test-only.** `Nav.Language\Syntax\Generated\Syntax.Generated.cs`
  (aus `.tt`) erzeugt je Grammatikregel ein `Syntax.ParseXxx`, das
  `SyntaxTree.ParseText(text, parser => parser.<rule>(), …)` mit **ANTLR-Regel-Delegat** aufruft.
  Konsumenten sind die generierten Tests (`Generated Tests\SyntaxTest.cs` = `SampleSyntax` je Regel,
  `ParseEmptyStringTests.cs`) und diverse Feature-Test-Helfer, die Snippets parsen. **Kein**
  Produktionscode. → Das ist die **eine echte Designfrage** des Cutovers (siehe unten).
- **`SyntaxTokenType` ist an ANTLR gekoppelt:** `Nav.Language\Syntax\SyntaxTokenType.cs` definiert jeden
  Enumwert als `= NavTokens.X` (ANTLR-generierte Konstante; nur `EndOfFile = 255` ist schon hart). Beim
  ANTLR-Ausbau müssen diese auf **feste Integer** eingefroren werden (die Zahlen lecken nirgendwo in
  Golden — `DumpTokens` schreibt den Namen —, aber sicherheitshalber die heutigen Werte 1:1 übernehmen).
- **`SyntaxFacts` ist an ANTLR gekoppelt:** `GetLiteralName(int)` nutzt `NavGrammar.DefaultVocabulary`,
  und viele `public static readonly string XxxKeyword = GetLiteralName(NavGrammar.Xxx)`. Beim Ausbau →
  hartkodierte Literal-Map (das Muster gibt es schon: `ModalEdgeKeyword = "o->"`, `ModalEdgeKeywordAlt = "*->"`).
- **StringTemplate bleibt!** `Nav.Language\CodeGen\CodeGenerator.cs` nutzt `using Antlr4.StringTemplate;` —
  das kommt aus dem **separaten** NuGet `StringTemplate4` (csproj-Zeile 46), **nicht** aus dem Parser-ANTLR.
  Nur `Antlr4` + `Antlr4.Runtime` (csproj-Zeilen 41–45) sind Parser/Lexer und fliegen raus; `StringTemplate4`
  **muss bleiben**, sonst bricht die Codegenerierung.
- **ANTLR-Plumbing zum Löschen/Entkoppeln** (`Nav.Language\Internal\`): `NavGrammarVisitor.cs`,
  `NavCommonTokenStream.cs`, `NavLexerErrorListener.cs`, `NavParserErrorListener.cs`, `DiagnosticFactory.cs`
  (`IToken`-basiert), `SyntaxBuildingExtension.cs`; `Nav.Language\Syntax\SourceTextCharStream.cs`;
  die `IToken`/`ITerminalNode`-Overloads in `SyntaxTokenFactory.cs`/`TextExtentFactory.cs`. Plus die
  ANTLR-Pfad-Hälfte von `SyntaxTree.ParseText` und `PostprocessTokens`/`SplitSingleLineCommenTokens`.
- **Build:** `Nav.Language\Nav.Language.csproj` Zeilen 53–60 (`<Antlr4 Update="Grammar\NavGrammar.g4"/>`
  + `NavTokens.g4`) und die zwei PackageReferences entfernen; `Grammar\*.g4` aus dem Build nehmen.
  Der `Build\CodeGen\GenerateCodeGenFacts.cs`-Generator (StringTemplate-Facts) hat **nichts** mit der
  Grammatik zu tun — bleibt.

### Die eine Designfrage: per-Regel-Einstiege (`Syntax.ParseXxx`) ohne ANTLR

Empfohlen: **`NavParser` per-Regel-Einstiege geben** und `Syntax.Generated.tt` so umschreiben, dass jede
`Syntax.ParseXxx` statt `parser => parser.<rule>()` einen Handparser-Einstieg ruft. Mechanisch: ein
uniformer Wrapper „Cursor aufsetzen → `ParseXxx()` → Rest als nicht-signifikant an die Wurzel →
`SyntaxTree` bauen", parametrisiert über die schon vorhandene private `Parse*`-Methode je Regel. Die
~25 Methoden existieren bereits — sie müssen nur als Einstieg aufrufbar werden (intern sichtbar reicht;
Tests haben `InternalsVisibleTo`). Damit bleiben `SyntaxTest`/`ParseEmptyStringTests` unverändert nutzbar.
Alternative (mehr Test-Churn): die per-Regel-Tests auf Whole-File umstellen — nicht empfohlen.

### Verifikation des Cutovers (Reihenfolge)

1. `SyntaxTree.ParseText(text, filePath, ct)` (Whole-File) intern auf `NavParser.Parse` umlegen, ANTLR-Pfad
   daneben **vorerst stehen lassen**, Solution baut (`dotnet build` für den .NET-Teil; volle Solution via
   `nav build` / MSBuild.exe wegen der VSIX).
2. **Golden-Cutover:** Die bestehenden ANTLR-Golden `Syntax\Tests\*.nav.{tokens,tree,diag}` werden jetzt
   vom Handparser erzeugt. Praktisch: `SyntaxGoldenTests.UpdateGolden` neu laufen lassen und die Diffs
   gegen die schon reviewten `*.hand.*` prüfen (müssen identisch sein → die `.hand.*` werden redundant und
   können samt `NavParserGoldenTests`/`NavParserDifferentialTests` entfernt werden, sobald ANTLR weg ist).
3. `.expected.cs`-Regression (`RegressionTests`) und die volle Suite auf **net10 + net472** grün halten —
   das ist das End-to-End-Netz über die Codegenerierung (fängt subtile Baum-/Token-Abweichungen).
4. Erst **dann** ANTLR ausbauen (Pakete, `.g4`, Plumbing, `SyntaxTokenType`/`SyntaxFacts` entkoppeln) und
   erneut beide TFMs + Regression grün ziehen.

> **Risiko-Hotspots:** (a) `SyntaxTokenType`/`SyntaxFacts`-Entkopplung (stille Wertverschiebung), (b) die
> per-Regel-Einstiege, (c) dass `StringTemplate4` nicht versehentlich mit ausgebaut wird. (a)/(c) sind die
> häufigsten „grün, aber kaputt"-Fallen.

---

### Was steht (Schritt A)

- **`Nav.Language\Syntax\NavParser.cs`** — handgeschriebener Recursive-Descent-Parser über den
  `RawToken`-Strom des `NavLexer`. Eine `Parse*`-Methode je Grammatikregel (1:1 zu `NavGrammarVisitor`),
  baut die immutablen Nodes direkt, vergibt die kontextabhängige `TextClassification` je signifikantem
  Token und hängt es an seinen Knoten. Einstieg: `NavParser.Parse(text, filePath, ct) : SyntaxTree`.
- **`Nav.Language.Tests\Syntax\NavParserDifferentialTests.cs`** — Gate: difft Baum (`DumpTree`),
  Token-Strom (`DumpTokens`) und Round-Trip von `NavParser.Parse` gegen `SyntaxTree.ParseText` (ANTLR)
  über den `Syntax\Tests`-Korpus. Nicht-wohlgeformte Dateien (ANTLR meldet Diagnostics) werden via
  `Assert.Ignore` zurückgestellt.
- **`SyntaxTree.ParseText` ist unverändert auf ANTLR** — der neue Parser läuft nur hinterm Gate
  (wie beim Lexer). Umschalten erst in Schritt C.
- Verifiziert (beide TFMs grün): die 6 wohlgeformten Korpus-Dateien; ad-hoc zusätzlich `AllRules.nav`
  (nutzt jede Regel), die Regression-`.nav` und `LargeNav.nav` (2869 Zeilen) — Baum/Token/Round-Trip
  jeweils byte-identisch zu ANTLR.

### Kalibrierte Invarianten (an den Golden festgenagelt — beim Recovery-Umbau nicht brechen)

- **Trivia/Unknown/lose Präprozessor-Token/EOF hängen an der Wurzel** (`AttachNonSignificantTokens`),
  nicht am umschließenden Knoten — exakt wie das heutige `PostprocessTokens`. **Ausnahme (seit Weg B):** die
  Token einer Direktive gehören ihrem `DirectiveTriviaSyntax`-Knoten und liegen in **strukturierter Trivia**,
  nicht im flachen Strom (früher: Kindknoten mit materialisierten Token, via `consumedStarts` übersprungen —
  siehe `doc/nav-weg-b-structured-trivia.md`). Der Parser selbst sieht nur signifikante Token.
- **EOF** ist ein nullbreites Token am Textende, Parent = Wurzel, Klassifikation `Whitespace`.
- **Wurzel-Extent** = `[Start des ersten signifikanten Tokens … EOF-Position]`; ohne signifikante
  Token (leere Datei, nur Whitespace/Kommentar) `[eof, eof]`.
- **Leere Knoten-/Transitionsblöcke** ⇒ Extent `TextExtent.Missing` (Knoten existiert trotzdem).
- **`TransitionDefinitionBlock` gruppiert im Baum erst alle `TransitionDefinition`, dann alle
  `ExitTransitionDefinition`** — *nicht* in Quelltext-Reihenfolge (die `(... | ...)*` mischen darf).
- **`init`-Disambiguierung:** `init` gefolgt von einer Kante ⇒ Transition (`initSourceNode`), sonst
  Knoten-Deklaration (`StartsNodeDeclaration`).
- **Knoten-Extent** = Min-Start/Max-End über konsumierte signifikante Token + Kindknoten
  (`ExtentBuilder`); entspricht ANTLRs `context.Start/Stop`.

### Schritt B — Aufgaben (Error-Recovery + Diagnostics-Parität)

1. **Lexikalische Diagnostics** (heute in `SyntaxTree.cs` `PostprocessTokens` erzeugt) — **erledigt (B1)**:
   - `Nav0000UnexpectedCharacter` je `Unknown`-Token.
   - `Nav3000InvalidPreprocessorDirective` je `HashToken` **und** je `PreprocessorKeyword`.
   - *(historisch)* `Nav3001…MustAppearOnFirstNonWhitespacePosition` für `HashToken`, wenn vor dem `#` in der
     Zeile nicht nur Whitespace stand.
   Umgesetzt in `NavParser.ReportLexicalDiagnostics` (aufgerufen aus `AttachNonSignificantTokens`).
   Die Location wird über `NavParser.LexicalLocation` gebaut — Start-/End-Zeilenposition **identisch**
   an der Token-Startposition (im Test-Formatter nullbreit), exakt wie ANTLRs `IToken.GetLocation`
   (nicht der Zeilen*bereich* aus `SourceText.GetLocation`).
   **Update (Direktiv-Sub-Parser `NavDirectiveParser`):** `Nav3000` entsteht strukturiert im Direktiv-Sub-Parser
   (genau eine je `#`-Lauf, nicht mehr je `HashToken`+`PreprocessorKeyword`); `ReportLexicalDiagnostics` meldet
   nur noch `Nav0000`. **`Nav3001` ist entfallen:** die Zeilenanfang-Regel erzwingt jetzt der **Lexer** (ein `#`
   mitten in der Zeile ist gar keine Direktive, sondern ein `Unknown`/`Nav0000`), nicht mehr eine Parser-Diagnose.
   (Die frühere `ParseDirectives`/`ReportDirectiveDiagnostics`-Vorlaufmechanik ist durch `NavDirectiveParser`
   ersetzt — siehe `doc/archive/nav-directive-subparser.md`.)
   Das Gate (`NavParserDifferentialTests`) vergleicht jetzt zusätzlich die Diagnostics
   und stellt nur noch Dateien mit ANTLR-**Parser**-Recovery (`Nav0002`) zurück — die beiden reinen
   Präprozessor-Dateien (`PreprocessorDirective.nav`, `PreprocessorNotAtLineStart.nav`) laufen voll mit.
2. **`Eat` umgebaut — erledigt (B3):** bei Mismatch meldet `Eat` jetzt `missing '<token>'` (Insertion)
   und rückt **nicht** vor; die `null`-Rückgabe trägt nichts zum Extent bei (kein Token im Strom). Plus
   Panic-Mode `Recover(Func<bool> recovered)` (Deletion): überspringt unerwartete Token bis zum
   Wiedereinstiegs-/Anker-Token, meldet `unexpected input '<token>'` einmal je Lauf, garantiert
   Fortschritt. Übersprungene signifikante Token werden nicht beim Skippen, sondern abschließend in
   `AttachNonSignificantTokens` als `Skiped`-Token an die Wurzel gehängt (Reconciliation über die
   Start-Position — nichts geht verloren, Round-Trip lückenlos).
3. **Gestaffelte Sync-/Anchor-Sets — erledigt (B3):** `BreaksBody()` (= `}`/`task`/`taskref`/EOF) ist
   der äußere Anker jeder Body-Schleife (Connection-Points, Transitionen); lokale Recovery überlässt
   diese Token der äußeren Regel. Die Listen-Schleifen (`memberDeclaration*`, Connection-Points,
   Transitionen) prüfen je Durchlauf erst Start, dann Anker, sonst `Recover` — Fortschritt ist über
   die `Recover`-Garantie sichergestellt. Vor dem Body-`{` überspringt ein gezielter `Recover` bis zum
   `{`/Body-Start/Anker (so wird z.B. ein ungültiges `[params …]` im Task-Kopf geskippt, der echte
   Body aber geparst).
4. **Die zwei `NotifyErrorListeners`-Fälle — erledigt (B3):** `missing edge` (Source ohne Kante) und
   `missing target node` (Kante ohne Ziel) in `ParseTransitionDefinition` **und** — symmetrisch —
   `ParseExitTransitionDefinition`.
5. **Verifikationsstrategie für die Recovery — erledigt (B2):** zweiter Golden-Satz `*.hand.tokens/`
   `.hand.tree/.hand.diag` über `NavParserGoldenTests` (Klon von `SyntaxGoldenTests`, gespeist von
   `NavParser.Parse`, [Explicit] `UpdateGolden`). `NavParserDifferentialTests` bleibt das Gate für den
   Bereich `hand == ANTLR` (wohlgeformt + lexikalisch; `Nav0002`-Dateien via `Assert.Ignore`); die
   `.hand.*` pinnen den divergenten Recovery-Output. Die `.hand.*` werden von den bestehenden
   csproj-Content-Globs (`**\*.tokens` usw.) und der `.gitattributes` (`-text`) automatisch miterfasst.
6. **Tipp-Präfix-Test — erledigt (B3b):** `NavParserGoldenTests.ParsesAndRoundTripsAllTypingPrefixes` —
   jedes Präfix jeder Korpus-Datei parst ohne Exception und round-trippt lückenlos (kein
   ANTLR-Vergleich, da Recovery divergiert). Dazu der korpusweite `TokenStreamRoundTrips`.

> **Erwartung:** An den `.diag`-Golden (`Syntax\Tests\*.nav.diag`) wird es **bewusste, reviewbare
> Diffs** geben — der Handparser darf bessere Meldungen liefern als ANTLR. Diffs gemeinsam prüfen,
> nicht blind übernehmen. ANTLR liefert z.B. `Nav0002 no viable alternative` (so in `StringsAndGenerics.nav`
> bei `taskref … [params …]` und massenhaft in `LargeNav.nav`) — diese ANTLR-spezifischen Meldungen sind
> *nicht* 1:1-Ziel.

### Korpus-Baseline (in Session zu B1 gemessen — Beleg, dass der Ansatz trägt)

Ad-hoc-Lauf über **alle 1912 `.nav` unter `D:\tfs\Main`** (temporärer `[Explicit]`-Harness im
Testprojekt, danach wieder entfernt — `NavParser.Parse` vs. `SyntaxTree.ParseText`):

- **0 Abstürze** im Handparser über den gesamten Korpus.
- **0 unerwartete Abweichungen**: Für **alle** Dateien ohne ANTLR-`Nav0002` (1908 Stück) sind Baum,
  Token-Strom, Diagnostics **und** Round-Trip byte-identisch zu ANTLR. Nur die 4 `Nav0002`-Dateien
  weichen ab (= die noch ausstehende Parser-Recovery).
- **Performance ~2x**: net10.0 Release ANTLR 251 ms vs. Handparser 122 ms je Volllauf (Debug
  611 ms vs. 304 ms) — der Gewinn kommt aus dem Wegfall von Visitor + `PostprocessTokens`-Reconciliation.

So lässt sich der Lauf reproduzieren: `[Explicit]`-NUnit-Test im Testprojekt, der den Korpus
rekursiv einliest (Endung exakt `.nav`), je Datei beide Parser aufruft, Ausnahmen sammelt, die
Dump-Helfer aus `NavParserDifferentialTests` zum Vergleich nutzt und mit `Stopwatch` (Warmup + 3
Iterationen) misst.

### Verifikation (beide TFMs Pflicht)

- net10.0: `dotnet test Nav.Language.Tests\Nav.Language.Tests.csproj -f net10.0`
- net472: Testprojekt mit `dotnet build …\Nav.Language.Tests.csproj -f net472` bauen, dann
  `Build\nunit.consolerunner\3.8.0\tools\nunit3-console.exe Nav.Language.Tests\bin\Debug\Nav.Language.Tests.dll`.
- **Neue `.cs` als UTF-8 mit BOM anlegen** (der Write-Standard erzeugt *ohne* BOM — danach umkodieren).

---

## Schritt 5 — Flache Trivia-Liste abschaffen (Bestandsaufnahme, Stand Juni 2026)

> **Erklärtes Ziel:** Weg von der dual-track-Phase hin zum reinen Roslyn-Modell — Trivia hängt **nur**
> noch als Leading/Trailing an den `SyntaxToken`, der flache `SyntaxTokenList` führt **keine**
> Trivia-Token (Whitespace/Zeilenende/Kommentar) mehr. Schritt 4 (Trivia an die Token anhängen) ist
> erledigt; aktuell liegt Trivia **doppelt** vor (flach im Strom *und* angehängt). Dieser Abschnitt ist
> die vor dem Umbau erhobene Bestandsaufnahme — Quelle der Wahrheit bleibt der Code, Pfade/Zeilen als
> Einstieg (zum Erhebungszeitpunkt verifiziert).

### Kernbefund

**Whitespace und NewLine sind im flachen Strom bereits totes Gewicht.** Kein Produktionscode
klassifiziert oder liest sie sinnvoll: der LSP mappt `Whitespace → None`
(`Nav.Language.Lsp\SemanticTokensBuilder.cs`), die VS-Klassifizierungs-Map kennt sie gar nicht
(`Nav.Language.ExtensionShared\Classification\ClassificationTypeDefinitions.cs`). Die einzigen *tragenden*
Trivia im flachen Strom sind **Kommentare**, plus die Invariante „`FindToken`/`FindAtPosition` liefert an
jeder Position ein Token". Ziehen diese beiden Dinge auf das angehängte Modell um, kann die flache Trivia
fallen.

### Die echten Blocker (vor dem Entfernen auf angehängtes Trivia umstellen)

1. **Kommentar-Klassifizierung** — beide Klassifizierer iterieren den flachen Strom und geben für
   Kommentar-Token Spans aus:
   - `Nav.Language.ExtensionShared\Classification\SyntacticClassificationTagger.cs` (`SyntaxTree.Tokens[extent, includeOverlapping: true]`)
   - `Nav.Language.Lsp\SemanticTokensBuilder.cs` (`foreach … syntaxTree.Tokens`; `TextClassification.Comment => 2`)
   - *Migration:* über die signifikanten Token laufen und für deren Leading/Trailing-Trivia vom Typ
     Kommentar Spans emittieren. Whitespace/NewLine fallen ersatzlos weg.

2. **Multiline-Kommentar-Folding** — zieht Kommentare direkt aus dem Strom:
   - `Nav.Language.ExtensionShared\Outlining\OutlineTagger\MultilineCommentOutlineTagger.cs` (`Tokens.OfType(SyntaxTokenType.MultiLineComment)`)
   - `Nav.Language.Lsp\FoldingRangeBuilder.cs` (dito)
   - *Migration:* braucht einen neuen Einstieg über die angehängte Trivia (z.B. `syntaxTree.DescendantTrivia()`
     bzw. eine `Comments`-Sicht).

3. **„Position in Kommentar?"** via `FindToken(position)` — verhindert Vervollständigung in Kommentaren:
   - `Nav.Language\Completion\NavCompletionService.cs` (`triggerToken.Type is SingleLineComment or MultiLineComment`)
   - `Nav.Language.ExtensionShared\Completion\NavCompletionSource.cs`
   - `Nav.Language.ExtensionShared\Completion\EdgeCompletionSource.cs`
   - *Migration:* Helfer „Position liegt in einer Kommentar-Trivia". **Riskantester Teil:** diese hängen an
     der Invariante, dass `FindToken` an einer Trivia-Position *etwas* zurückgibt. Fällt die flache Trivia
     weg, liefert `FindToken` dort `Missing` — **alle** `FindToken`/`FindAtPosition`-Konsumenten
     (Completion, BraceMatching, GoTo, Hover) müssen auf graceful `Missing` geprüft werden.

4. **Golden-/Round-Trip-Tests** pinnen den flachen Strom **inklusive** Trivia (`SyntaxTokenTests`,
   `SyntaxGoldenTests`, `SyntaxNodeTriviaTests`, `Syntax\SyntaxLexerTests`/`SyntaxNewLineTests` …). Müssen
   auf die trivia-bewusste Rekonstruktion umgestellt und neu erzeugt werden. Der lückenlose Round-Trip
   (jedes Zeichen abgedeckt) muss dann aus signifikanten Token **plus** angehängter Trivia rekonstruiert
   werden statt aus dem flachen Strom.

### Nebenprodukte (lösen sich beim Umbau auf oder schrumpfen)

- `Nav.Language\CodeFixes\SyntaxTreeExtensions.cs` `FirstNoneWhitespaceToken` — das
  `SkipWhile(token => token.Type == SyntaxTokenType.Whitespace)` wird **gegenstandslos**, sobald
  `Tokens[extent]` nur noch Signifikantes enthält (`FirstOrDefault()` genügt). Wird durch das Entfernen
  *aufgelöst*, nicht nur verschönert.
- Im selben File die `ColumnsBetween…`/`WhiteSpaceBetween…`/`ComposeEdge`-Maschinerie: rekonstruiert den
  Abstand zwischen Token per Spaltenarithmetik — angehängte Trailing-Trivia hätte den Whitespace-Text
  direkt. (Nur teilweise: beim Rename wird der Abstand bewusst *neu berechnet*, nicht kopiert.)
- `GetRemoveSyntaxNodeChanges` (ebenda): das manuelle NL-Wieder-Einfügen kann sich auf
  `GetTrailingTriviaExtent` stützen.
- Outline-Tagger `TaskReferenceOutlineTagger.cs` / `TaskDefinitionsOutlineTagger.cs` —
  `nameToken.NextToken()` + `nameToken.End + 1`-Offsetarithmetik statt Trailing-Trivia.

### Strukturiertes Trivia-Parsen — für Direktiven umgesetzt, Rest zurückgestellt

`GetStructure()` **existiert** und hat mit den Präprozessor-Direktiven seinen ersten Kunden (Weg B, s.o.
und `doc/nav-weg-b-structured-trivia.md`): eine `#…`-Zeile ist eine strukturierte
`SyntaxTokenType.DirectiveTrivia`, deren `GetStructure()` den `DirectiveTriviaSyntax`-Knoten liefert.
**Weiterhin zurückgestellt** (kein Kunde): Doc-Kommentare und Region-Marker hat Nav nicht; der einzige
semantik-tragende Kommentar `// disable <DiagnosticId>`
(`Nav.Language\SemanticAnalyzer\AnalyzerContext.cs`) liest bereits sauber die Trailing-Trivia-Extent. Ein
strukturiertes Parsen dafür erst angehen, wenn `// disable` formalisiert werden soll.

### Empfohlene Reihenfolge

1. **Trivia-Sicht am Baum anbieten** (`DescendantTrivia()` / `Comments`-Helfer + „Position-in-Kommentar"-Helfer)
   — additiv, bricht nichts.
2. **Klassifizierer (1.), Folding (2.), Completion-Kommentar-Check (3.)** darauf umstellen; flacher Strom
   bleibt vorerst.
3. **`FindToken`/`FindAtPosition`-Konsumenten** auf `Missing`-an-Trivia-Position härten.
4. **Trivia aus dem flachen Strom ziehen** (Parser hängt sie nur noch an Token), Golden neu erzeugen,
   Round-Trip-Test auf trivia-bewusste Rekonstruktion umstellen.
5. Nebenprodukte (`FirstNoneWhitespaceToken` etc.) entrümpeln.

> **Nebenbei:** `Nav.Language\CodeFixes\SyntaxTreeExtensions.cs` und
> `Nav.Language.ExtensionShared\Outlining\OutlineTagger\TaskReferenceOutlineTagger.cs` enthalten zerstörte
> Umlaute (U+FFFD an Stelle von „gelöschte", „Zusammenhängende Blöcke") — beim Anfassen gleich mitreparieren.

---

## Schritt 5.4 — Detail-Handoff (Stand: 5.4.1–5.4.4 + 5.5 erledigt — Schritt 5 komplett)

> **Zweck:** Selbsttragender Einstieg für eine **frische Session ohne Gesprächskontext.** Quelle der
> Wahrheit bleibt der Code; Pfade/Zeilen als Einstieg (zum Erhebungszeitpunkt verifiziert).

### Wo wir stehen (Schritt 5 insgesamt)

`SyntaxToken` trägt seit Schritt 4 Leading/Trailing-Trivia (echtes Roslyn-Modell); zusätzlich liegen
Whitespace/Zeilenende/Kommentar **noch** als eigene Token im flachen `SyntaxTokenList` (`SyntaxTree.Tokens`)
— **dual-track**. Schritt 5 zieht die Trivia aus diesem flachen Strom, sodass sie **nur** noch angehängt ist.

- **5.1** (committed) — additive Trivia-Sicht am Baum: `SyntaxTree.DescendantTrivia()`/`Comments()`/`FindTrivia(int)`/`IsPositionInComment(int)`, `SyntaxTrivia.IsComment`.
- **5.2** (committed) — Kommentar-Konsumenten auf angehängte Trivia: `SyntacticClassificationTagger`, `SemanticTokensBuilder` (`CollectSpans`: signifikante Token + `Comments()`), Folding (`MultilineCommentOutlineTagger`/`FoldingRangeBuilder` via `DescendantTrivia()`), Completion (`IsPositionInComment`).
- **5.3** (committed) — Positions-Lookup nach Roslyn: `SyntaxNode.FindToken` = **owning** (`SyntaxTokenList.FindOwningToken`), `SyntaxTokenList.FindAtPosition` bleibt exakt. Neuer Helfer `SyntaxFacts.IsTrivia(SyntaxTokenType)`.
- **5.4.1** (committed) — Trivia-Attachment **vollständig**: die Trivia vor einem Trenner (Präprozessor/Unknown) wird als dessen Leading angehängt (`NavParser.BuildTokenTrivia` IsHidden-Zweig; `AttachNonSignificantTokens` zieht Trenner-Leading aus `_tokenTrivia`). Jetzt hängt **jedes** Zeichen an genau einem Strom-Token. Gate-Test: `SyntaxGoldenTests.TokenStreamRoundTripsFromAttachedTrivia` (grün über den Korpus).
- **5.4.2** (committed) — `ClassifiedTextExtensions.GetClassifiedText` auf das angehängte Modell (Stücke aus signifikant/Trenner-Token + Leading/Trailing-Trivia, flache Trivia-Token übersprungen). Test `ClassifiedTextExtensionsTests`.
- **5.4.3** (erledigt, uncommitted) — Trivia tatsächlich aus dem flachen Strom gezogen: `NavParser.AttachNonSignificantTokens` überspringt jetzt die Trivia-Typen (`if (SyntaxFacts.IsTrivia(raw.Type)) continue;`), `_tokens` enthält nur noch signifikante Token + Trenner + `EndOfFile`. Trivia liegt **ausschließlich** angehängt vor. Golden via `UpdateGolden` neu (`.tokens` schrumpft; `.diag`/`.trivia` byte-identisch). Beide TFMs grün (net10 1013/0, net472 1021/0). Details/Abweichungen siehe unten.

### 5.4.3 — Trivia tatsächlich aus dem flachen Strom ziehen — **erledigt**

> **Durchgeführt wie unten geplant**, mit drei Befunden, die der Plan nicht vorhersah:
>
> 1. **`.tree`-Golden ändern sich doch** (Plan sagte „byte-identisch"): genau **eine** Zeile je Datei — die
>    Wurzel `CodeGenerationUnitSyntax` listete die Trivia-Token bisher als ihre Child-Tokens (Parent==Root),
>    jetzt nur noch `{EndOfFile}` (+ etwaige Trenner). Das ist die korrekte, gewollte Folge des Ziehens.
>    `.diag`/`.trivia` bleiben byte-identisch.
> 2. **Rename-Pfad war NICHT in der „Produktion bereits geprüft"-Liste, brach aber:**
>    `CodeFixes\SyntaxTreeExtensions.cs` `FirstNoneWhitespaceToken` (`Tokens[extent].SkipWhile(Whitespace).FirstOrDefault()`)
>    stoppte früher am Kommentar-**Token** zwischen Quellname und Kante; da Kommentare jetzt Trivia sind, fand
>    `SkipWhile` direkt die Kante und der Kommentar landete im Replace-Extent → ging verloren
>    (`RenameChoiceCodeFixTests` „Rename with comment between source and edge"). **Fix:** Helfer ersetzt durch
>    `FirstNonWhitespacePosition(extent) : int?`, der die erste Kommentar-Trivia **oder** das erste signifikante
>    Token (Minimum der Startpositionen) liefert; beide `GetRenameSourceChanges` darauf umgestellt (Location via
>    `SourceText.GetLocation`).
> 3. **Weitere Strom-Coverage-Tests gefunden** (nicht in der 5.4.3-Liste): `SyntaxTreeNavigationTests`
>    `TestTokenGaps`/`TestTokenGapsWithError` (Lückenlosigkeit) und `SyntaxStressTests` `CheckRoundTrip` — alle
>    drei auf trivia-bewusste Rekonstruktion (Leading + Token + Trailing) umgestellt.
>
> **Nebenbei mitrepariert** (Kodierungs-Hygiene, vom Anfassen ausgelöst): ein echtes **NUL-Byte** in
> `NavLexer.cs` (`'\0'`-Sentinel war als rohes 0x00 statt Escape gespeichert → Datei galt als „binär", Grep
> blockiert) zu `'\0'` korrigiert; `CodeFixes\SyntaxTreeExtensions.cs` (fehlendes BOM + Latin-1-`ö` in
> „gelöschte") und `SyntaxTreeNavigationTests.cs` (fehlendes BOM + U+FFFD in „unterstützt") auf UTF-8-mit-BOM
> gebracht; `SyntaxStressTests.cs` BOM ergänzt.

**Geplant war (Referenz):**

**Kern-Änderung (eine Stelle):** `Nav.Language\Syntax\NavParser.cs`, `AttachNonSignificantTokens` — im
`if (TryClassifyNonSignificant(...))`-Zweig die **Trivia-Typen nicht mehr** zu `_tokens` hinzufügen. Konkret:
Whitespace/NewLine/SingleLineComment/MultiLineComment **überspringen** (z.B. `if (SyntaxFacts.IsTrivia(raw.Type)) continue;`
**bevor** das Token erzeugt wird). **Behalten** im Strom: `EndOfFile` (mit `_eofLeadingTrivia`), die Trenner
`Unknown`/`HashToken`/`PreprocessorKeyword`/`PreprocessorText`/`PreprocessorNewLine` (jeweils mit ihrer in 5.4.1
angehängten Leading) sowie die `Skiped`-Token (Panic-Mode) und die signifikanten Token. `ReportLexicalDiagnostics`
für `Unknown`/`HashToken` **muss weiter laufen** — also nicht den ganzen Trenner-Pfad überspringen, nur die
Trivia-Typen. **`BuildTokenTrivia` bleibt unverändert** (die Attachment-Berechnung braucht den `_raw`-Strom, nicht `_tokens`).

**Folge-Anpassungen (Tests/Helfer, die den flachen Strom als „enthält Trivia" lesen):**

1. **Round-Trip trivia-bewusst.** `Nav.Language.Tests\Syntax\SyntaxGoldenTests.cs`: `RoundTrip(tree)` (concat `token.ToString()`
   über `tree.Tokens`) wird nach dem Ziehen **verlustbehaftet**. Body durch die Logik von `RoundTripFromAttachedTrivia`
   ersetzen (Trivia-Token überspringen, je Token Leading + eigener Text + Trailing). Danach sind `TokenStreamRoundTrips`
   und `TokenStreamRoundTripsFromAttachedTrivia` äquivalent — einen der beiden behalten (Empfehlung: `RoundTrip` wird
   trivia-bewusst, `TokenStreamRoundTripsFromAttachedTrivia` als redundant entfernen, oder als expliziten Invarianten-Test
   lassen). `ParsesAndRoundTripsAllTypingPrefixes` nutzt denselben `RoundTrip` → muss für **Präfixe** verlustfrei bleiben
   (Attachment ist auch für Teil-Eingaben total — der Prefix-Test verifiziert das).
2. **`.tokens`-Golden neu.** `DumpTokens` (ebenda) listet `tree.Tokens` → schrumpft (keine Trivia-Zeilen mehr). Über den
   `[Explicit]`-Test `SyntaxGoldenTests.UpdateGolden` neu erzeugen. **Erwarteter Diff:** nur entfernte Trivia-Zeilen in
   `*.nav.tokens`; `*.nav.tree`, `*.nav.diag`, `*.nav.trivia` **byte-identisch** (mit `git status` prüfen — ändern sich
   `.tree/.diag/.trivia`, stimmt etwas nicht). Den Doku-Kommentar oben in `SyntaxGoldenTests` anpassen (`.tokens` ist
   dann **nicht mehr** „inkl. Trivia").
3. **Strom-Form-Tests anpassen** (pinnen heute Trivia im Strom — werden rot):
   - `Nav.Language.Tests\SyntaxTokenTests.cs`: `TestFindAtPositionWith{Odd,Even}NumberOfTokens` (erwarten `Whitespace`
     an Position 0/7/10… → jetzt `Missing`), `TestFindAtExtent`/`TestFindAtExtentIncludeOverlapping` (erwarten
     `Whitespace`-Token im Extent → weg), `TestNewLineAfterSingleLineComments`/`…2`/`TestNewLineAfterMultiLineComments`
     (erwarten `tokens[0]=Comment`, `tokens[1]=NewLine` … → das ist **Lexer-Verhalten**, siehe Punkt 4), `Count % 2`-Asserts.
     **Nicht betroffen** (bleiben grün): die 5.3-`FindToken_*`-Owning-Tests, `TestCommentAtEndOfFile`/`TestEndOfFile*`
     (prüfen nur das letzte `EndOfFile`-Token). `FindAtPosition` an einer Trivia-Position liefert nach dem Ziehen `Missing`
     — Erwartungen entsprechend umschreiben (bzw. auf signifikante Positionen testen).
   - `Nav.Language.Tests\SyntaxTreeAllRulesTests.cs:71-73`: `tree.Tokens.OfClassification(Comment).Count()==2` →
     auf `tree.Comments().Count()==2` umstellen (Kommentare kommen aus der angehängten Trivia).
   - `Nav.Language.Tests\SyntaxNodeTriviaTests.cs`: Helfer `tree.Tokens.Where(IsTriviaToken)` (Z.179),
     `tree.Tokens.Single(t => t.ToString()==zs)` (Z.271, ein `Zs`-Whitespace), `SignificantTokens`/Z.292/297 — die
     Trivia-bezogenen über `DescendantTrivia()` beziehen statt über den Strom.
   - `Nav.Language.Tests\Syntax\TriviaViewTests.cs:41`: `tree.Tokens`-Rekonstruktion prüfen/umstellen.
   - `Nav.Language.Tests\Syntax\TokenTriviaTests.cs`: Z.119 (`Where(HashToken|Preprocessor…)`) und Z.141
     (`Where(!IsTriviaType && !=EndOfFile)`) bleiben gültig (Trenner bleiben im Strom, Trivia war dort schon ausgefiltert) —
     nur gegenprüfen.
4. **Lexer-Tests auf `NavLexer` umlenken** (sie testen den **Lexer**, lesen aber `tree.Tokens`):
   - `Nav.Language.Tests\Syntax\SyntaxLexerTests.cs` (`AssertSequence`/`Significant(tree)`/`RoundTrip(tree)`, Z.198-219)
     und `Nav.Language.Tests\Syntax\SyntaxNewLineTests.cs` (analoge Helfer, Z.98/103) erwarten die rohe Lex-Folge
     **inkl. Whitespace/NewLine/Kommentar**. Quelle umstellen auf **`NavLexer.Lex(source)`** (`public static
     ImmutableArray<RawToken>`; `RawToken` ist intern, Testprojekt hat `InternalsVisibleTo`): Typ-Sequenz aus
     `NavLexer.Lex(source).Where(t => t.Type != EndOfFile).Select(t => t.Type)`, Round-Trip aus dem Concat der
     `RawToken`-Ausschnitte (`source.Substring(t.Extent)`), bleibt verlustfrei. So testen diese Dateien wieder den
     Lexer und nicht den (jetzt trivia-freien) Parser-Strom.

**Produktion — bereits geprüft, kein weiterer Eingriff nötig:** `SyntaxNode.ChildTokens()` (`Tokens[Extent].Where(Parent==this)`
— Trivia hatte nie `Parent==node`), `CodeFixContext.FindTokens` (`Tokens[Range]` → `.Parent.OfType<T>`), die `FindToken`/
`FindAtPosition`-Konsumenten (5.3 gehärtet/owning), `SemanticTokensBuilder`/`SyntacticClassificationTagger` (5.2),
`GetClassifiedText` (5.4.2). **`NextToken()`/`PreviousToken()` ohne Argument** überspringen nach dem Ziehen Trivia
(liefern das nächste signifikante/Trenner-Token) — `NextToken(type)`/`NextToken(classification)`-Aufrufer unberührt;
die einzigen no-arg-Aufrufer sind die OutlineTagger (siehe 5.5, nur kosmetisch).

### 5.4.4 — `FindOwningToken` auf Binärsuche (nach dem Ziehen) — **erledigt (uncommitted)**

`SyntaxTokenList.FindOwningToken` scannte bisher linear (mit monotonem Early-Out). Da der Strom jetzt trivia-frei ist,
kacheln die FullSpans (Leading + Extent + Trailing) der signifikanten/Trenner-Token den Text lückenlos. Umgesetzt:
neue private Lower-Bound-Binärsuche `FindFirstIndexAfterPosition(position)` (erstes Token mit `Start > position`, robust
gegen gleiche Starts) — liegt die Position nicht auf einem Token-Extent, wird sie als Trailing-Trivia des Vorgängers
(`next-1`) **oder** Leading-Trivia des Nachfolgers (`next`) aufgelöst → O(log n) statt O(n). Der frühere
`SyntaxFacts.IsTrivia`-Filter im Exact-Zweig entfällt (es gibt keine Trivia-Token mehr im Strom); der Doku-Kommentar von
`FindAtPosition` (Trivia-Position ⇒ `Missing`) auf Gegenwart umgestellt. Beide TFMs grün (net10 1013/0, net472 1021/0).
Einziger Heißpfad-Aufrufer wäre `NavCodeActionService.ExpandCaret` (nicht heiß), daher reine Aufräum-Optimierung.

### 5.5 — Nebenprodukte (kosmetisch / Aufräumen) — **erledigt (uncommitted)**

- `Nav.Language\CodeFixes\SyntaxTreeExtensions.cs` `FirstNoneWhitespaceToken`: bereits in 5.4.3 durch
  `FirstNonWhitespacePosition(extent)` ersetzt (samt U+FFFD/BOM-Reparatur) — nichts mehr offen.
- OutlineTagger `TaskReferenceOutlineTagger.cs`/`TaskDefinitionsOutlineTagger.cs`: Die `nameToken.NextToken()`-Abhängigkeit
  entfernt. Befund: im alten lückenlosen Flachstrom begann das Folgetoken stets exakt bei `nameToken.End`, sodass
  `Math.Min(nameToken.End + 1, rgnStartToken.Start)` **immer** `nameToken.End` ergab. Nach dem Ziehen liefert `NextToken()`
  das nächste **signifikante** Token (Trivia ist nicht mehr im Strom) → der `Math.Min` wäre auf `nameToken.End + 1`
  gesprungen (1-Zeichen-Verschiebung). Statt das hinzunehmen ist die Region-Startgrenze jetzt direkt `nameToken.End` —
  **verhaltensgleich zu vorher**, ohne `NextToken()`. Die `rgnStartToken.IsMissing`-Guard entfällt (der `length <= 0`-Guard
  deckt den Randfall ab); ungenutztes `using System;` (nur für `Math.Min`) entfernt; beide Dateien auf UTF-8 mit BOM
  gebracht und die U+FFFD-Umlaute in `TaskReferenceOutlineTagger.cs` repariert. Der zweite Block dort
  (zusammenhängende `taskref`-Include-Regionen) nutzte mit `keywordToken.End + 1` dieselbe fragile
  „genau-ein-Leerzeichen"-Annahme; das ist jetzt über die Trailing-Trivia des `taskref`-Keywords abgeleitet
  (`keywordToken.FullExtent.End`) — im Ein-Leerzeichen-Fall identisch, bei mehr/keinen Trennzeichen korrekter.
  Einzige no-arg-`NextToken()`/`PreviousToken()`-Caller sind danach
  nur noch zwei `SyntaxTokenTests` (testen `Missing.NextToken()`).

### Verifikationsprotokoll (jeder Teilschritt)

`nav build` (volle Solution inkl. VSIX, MSBuild.exe) **und** net10 (`dotnet test … -f net10.0`) **und** net472
(net472-Testassembly bauen, dann `nav test` — `nav test` baut **nicht** selbst, sonst läuft die alte DLL!) je 0 Fehler;
Regression (`.expected.cs`) grün. Golden nur über `UpdateGolden` neu, Diffs reviewen. Neue/überschriebene `.cs` als
**UTF-8 mit BOM** (Write erzeugt keins → nachkodieren), auf `U+FFFD` scannen. **Alias ist `nav`** (nicht `nav`); im
nicht-interaktiven Shell vorher `. "Tools\Commands\Import-NavCommands.ps1"` dot-sourcen. **Nicht selbst committen** —
Commit-Message liefern, Nutzer checkt nach Review ein.

---

## Abschluss — Parser-Umbau vollständig (Stand Juni 2026)

> **Der handgeschriebene Lexer/Parser ist die alleinige Syntax-Implementierung; der Umbau ist
> abgeschlossen.** Working tree sauber, alles eingecheckt (letzter Commit `64707253`, Parser/Trivia 5.5).

Damit sind **alle** geplanten Schritte erledigt:

- **Schritt A/B** — Recursive-Descent-Parser inkl. Error-Recovery + Diagnostics-Parität.
- **Schritt C** — Cutover (`SyntaxTree.ParseText` auf den Handparser) und **ANTLR-Teardown** (Parser/Lexer,
  Pakete, `.g4`, Plumbing, `SyntaxTokenType`/`SyntaxFacts` entkoppelt). `StringTemplate4` (Codegenerierung)
  bewusst geblieben.
- **Schritt 5** — flache Trivia-Liste abgeschafft (5.1–5.5), reines Roslyn-Modell: Trivia hängt **nur** noch
  als Leading/Trailing an den `SyntaxToken`. `FindOwningToken` auf Binärsuche (5.4.4), Nebenprodukte
  entrümpelt (5.5).

### Punkt 6 (`CodeFixes\SyntaxTreeExtensions.cs`) — geprüft, bewusst unverändert

Das letzte 5.5-Nebenprodukt (die `ColumnsBetween…`/`WhiteSpaceBetween…`/`ComposeEdge`-Maschinerie samt
`GetRemoveSyntaxNodeChanges`-NL-Wiedereinfügen) wurde geprüft und **bewusst nicht geändert**:

- **Rename/Compose** (`GetRenameSourceChanges`, `ColumnsBetweenKeywordAndIdentifier`,
  `WhiteSpaceBetweenSourceAndEdgeMode`) rechnen den Abstand bei geänderter Namenslänge **neu**
  (`oldOffset + oldLength − newLength`) — Neuberechnungs-, kein Kopier-Code; die Trailing-Trivia kennt die
  neue Länge nicht.
- **`ComposeEdge`/`WhiteSpaceBetweenEdgeModeAndTarget`** flachen Tabs gezielt zu Spalten-Spaces ab und
  zwingen auf eine Zeile — Trailing-Trivia direkt einzusetzen wäre eine Verhaltensänderung (Tabs/NL/Kommentare
  der Vorlage), keine Vereinfachung.
- **`GetRemoveSyntaxNodeChanges`** nutzt für den Lösch-Extent mit `GetFullExtent(onlyWhiteSpace: true)` bereits
  das angehängte Trivia-Modell; die NL-Wiedereinfügung braucht „Knoten allein in der Zeile?" + „Zeilenende
  mitgelöscht?" — beides ist über die Zeilengrenze direkter ausgedrückt als über `GetTrailingTriviaExtent`, ein
  Umbau wäre ein Seitwärtszug mit Edge-Case-Risiko ohne echten Gewinn.

Encoding der Datei sauber (UTF-8 mit BOM, kein `U+FFFD`).

### Verbleibend — bewusst zurückgestellte Zukunftsthemen (nicht Teil des Umbaus)

1. **Strukturiertes Trivia-Parsen** (`GetStructure()` für Direktiven/Region/Doc-Kommentare) — zurückgestellt,
   erst angehen, wenn ein echter Kunde entsteht (z.B. Formalisierung von `// disable <DiagnosticId>`).
2. **Inkrementelles Reparsen** — separate, spätere Optimierung.

Beide sind Erweiterungen **auf** dem neuen Parser, keine Restschuld **im** Parser.
