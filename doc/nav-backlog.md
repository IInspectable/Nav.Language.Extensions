# Nav — Offene Punkte / Backlog

> Stand: 2026-12-04. Das **eine lebende Backlog** des Repos: hier steht nur, was offen ist. Erledigtes
> wird gelöscht, nicht abgehakt — die Geschichte trägt Git. Jeder Eintrag ist aus sich heraus
> verständlich (Gegenstand, Fundstelle, was offen ist, Herkunft).
>
> Größere Vorhaben haben ein eigenes Arbeitsdokument; Pläne liegen künftig unter `doc/plans/` und stehen
> hier nur mit **einer Zeile + Verweis**. Abgeschlossene Status-Dokumente liegen in `doc/archive/` (reines
> Protokoll; offene Reste daraus sind unten übernommen).

## Laufende/geplante Vorhaben

- **Activity-Diagramm** (interaktiver `.nav`-Graph im VS-Code-Webview, Konzept abgestimmt, nicht umgesetzt) —
  [nav-diagram-status.md](nav-diagram-status.md)
- **Syntax Tree Visualizer** (VS-Toolfenster für Parser-Entwickler, Konzept/Handoff, nicht umgesetzt) —
  [nav-syntax-tree-visualizer.md](nav-syntax-tree-visualizer.md)
- **VS-Extension auf LSP umstellen** (`nav.lsp` als Gehirn der VS-Extension, Sondierung abgeschlossen) —
  [nav-vs-lsp-migration.md](nav-vs-lsp-migration.md). Der fortgeschriebene Stand (Solution-Root als Kern,
  Umsetzungsplan §9, Fallen §10) liegt bisher nur auf Branch `feature/nav-lsp` (`80d94dec`), nicht auf `master`.
- **MCP-Ausbau aus Agentensicht** (priorisierte Lücken des MCP-Servers) —
  [nav-mcp-agent-gap-analysis.md](nav-mcp-agent-gap-analysis.md)
- **nav-MCP Task-Profil** (`nav_task_profile`: Fenster, Logic-Schlüssel für den Roslyn-MCP, Aufrufer,
  Transitionen; Wünsche der Spezifikation) — [Nav-Mcp-Task-Profil-Plan.md](plans/Nav-Mcp-Task-Profil-Plan.md)
- **CodeAnalysis-Navigation: Test-Lücken & Konsistenz** (Review-Backlog der Roslyn-Brücke) —
  [nav-codeanalysis-navigation-review.md](nav-codeanalysis-navigation-review.md)

---

## 1. Direktiven / `#pragma`

Fundament: der Direktiv-Sub-Parser `NavDirectiveParser` (`Nav.Language/Syntax/NavDirectiveParser.cs`,
Keyword-Dispatch in `ParseDirective`, Z. 75 ff.). Heute kennt er nur `#version`; `#pragma` ist ein leerer
Erweiterungspunkt (`ParsePragma`, Z. 102 — jedes Subjekt → `Nav3001`). Herkunft:
`doc/nav-pragmas-versioning-status.md` (Roadmap), `doc/archive/nav-directive-subparser.md` („Nachgelagert").

- [ ] **`#pragma warning disable/restore <NavXXXX>`** — Diagnosen in `.nav`-Dateien gezielt unterdrücken.
  Fehlt komplett. Nötig: ein `WarningDirectiveSyntax` (analog `VersionDirectiveSyntax`) im
  `ParsePragma`-Zweig, die eigentliche Unterdrückung als eigener Durchlauf über alle Direktiven (Muster
  `NavParser.ResolveLanguageVersion`), plus die offene Lexing-Entscheidung, ob Komma und Zweitwörter
  (`disable`/`restore`/`once`) eigene Token werden (Komma ist heute ein 1-Zeichen-`PreprocessorText`).
- [ ] **QuickInfo/Hover auf Direktiven** — Hover über `#version`/`#pragma` liefert nichts:
  `NavHoverService.GetKeywordHover` (`Nav.Language/QuickInfo/NavHoverService.cs:60`) sucht nur im
  signifikanten Token-Strom (`SyntaxTree.Tokens`), Direktiven sind aber strukturierte Trivia.
- [ ] **Generische Direktiven `#region`/`#endregion`, `#if`/`#else`/`#endif`** — heute → `BadDirective` +
  `Nav3000`. Je Direktive ein Zweig in `NavDirectiveParser.ParseDirective` samt eigenem
  `DirectiveTriviaSyntax`-Knoten (`sealed partial`, `[SampleSyntax]`); `#if` braucht zusätzlich eine
  Bedingungsauswertung (Direktiven-Stack).

## 2. LSP

Herkunft: `doc/nav-lsp-status.md` §4.

- [ ] **`workspace/didChangeWorkspaceFolders` / Multi-Root** — in einem VS-Code-Multi-Root-Workspace
  lädt der Server nur den **ersten** Ordner (`rootUri`, `Nav.Language.Lsp/NavLanguageServer.cs:114`).
  Bewusst vertagt: das Protokoll-Paket 17.2.8 kennt Workspace-Folders nicht (DTOs müssten wie
  `callHierarchyProvider` in `Nav.Language.Lsp/CallHierarchy/NavServerCapabilities.cs` von Hand nachgerollt
  werden), und `NavWorkspaceCore` (`Nav.Language/Workspace/NavWorkspaceCore.cs`) hält genau **eine**
  `NavSolution` mit einem `SolutionDirectory`. Echter Nutzen nur mit vollem Multi-Root (Union aller
  Wurzeln). Wieder aufgreifen bei konkretem Multi-Root-Bedarf oder neuerem Protokoll-Paket.
- [ ] **Inkrementeller Dokument-Sync** — der Server meldet `TextDocumentSyncKind.Full`
  (`Nav.Language.Lsp/NavLanguageServer.cs:61`), jede Änderung überträgt die ganze Datei. Bewusst offen:
  bei typischen `.nav`-Größen kein spürbarer Nutzen; aufgreifen bei sehr großen Dateien/spürbarer Sync-Last.

## 3. MCP

Herkunft: `doc/nav-pragmas-versioning-status.md`.

- [ ] **Sprachversion in `nav_workspace`** — `nav_outline` weist `languageVersion`/`hasVersionDirective`
  aus (`Nav.Language.Mcp/Tools/NavOutlineResult.cs:27`), `nav_workspace` nicht
  (`NavWorkspaceResult`/`NavFileEntry` in `Nav.Language.Mcp/Tools/NavWorkspaceResult.cs`). Bewusst offen:
  das Tool listet Pfade **ohne** Parse; die Version je Datei kostete ein `#version`-Lesen pro Eintrag und
  kollidiert mit dem Paging-/Token-Budget.

## 4. V2-Codegen / V2-Navigation

- [ ] **Laufzeitverifikation der `--^`-Continuation (GoTo-Fortsetzung)** — der V2-Codegen erzeugt für
  `View --^ Task` den Ausdruck `_wfs.GotoGUI(to).Concat(GotoTask<…>(…))`
  (`Nav.Language/CodeGen/V2/CodeModel/CallContextCodeModel.cs:202`, Boundary aus `BuildTaskBegins`, Z. 246).
  Im Repo ist nur bewiesen, dass das gegen die Stubs kompiliert (`Nav.Language.Tests/Resources/FrameworkStubs.cs:96`).
  Der `TWO_STEP`-Pfad `GotoGUI(…).Concat(GotoTask(…))` ist im echten Framework un-exerziert (Framework-Autor-TODO
  im `TWO_STEP…`-Konstruktor des Framework-Repos). Offen: ein Laufzeit-Smoke-Test **im Framework-Repo**;
  schlägt er fehl, ist `--^` zu gaten (Nav5000-Mechanik, `NavLanguageFeature`). `o-^` ist davon nicht
  betroffen. Herkunft: `doc/archive/nav-codegen-v2-status.md` („Offene Gating-Entscheidungen", Punkt 1).
- [ ] **Find-References für Nav-Symbole: C#-Aufrufstellen fehlen für Choices (und uneinheitlich für alle
  Symbole)** — „Alle Referenzen" auf eine V2-Choice liefert nur die Nav-Kanten (`--> Choice_X`), keine
  C#-Aufrufstellen `next.Choice_X(…)` im Nutzer-Logic-Code. `WfsReferenceFinder.FindReferencesAsync`
  (`Nav.Language.CodeAnalysis/FindReferences/WfsReferenceFinder.cs:64`) behandelt nur
  `ITaskDefinitionSymbol`. Ein Choice-Sonderzweig wurde gebaut und wieder entfernt (er fand nur generiertes
  Delegations-Plumbing in `{Task}WFSBase`). Offen: Find-References **einheitlich** für Trigger/Task/Choice
  auf die echten `next.X(…)`-Aufrufstellen ausrichten. Herkunft:
  `doc/archive/nav-codegen-v2-choice-navigation-status.md` (Abschnitt D).
- [ ] **VS-Klickpfad der V2-Choice-Navigation verifizieren** — die Glyphen „Go To Choice Definition" auf
  `{Choice}Logic` und auf `next.{Choice}(…)` (`IntraTextGoToTagSpanBuilder.VisitNavChoiceAnnotation`/
  `VisitNavChoiceCallAnnotation` mit `NavChoiceCallerLocationInfoProvider`/`NavChoiceCallLogicLocationInfoProvider`
  in `Nav.Language.ExtensionShared`) sind in Visual Studio nie geklickt worden. Die Roslyn-Ebene ist in
  `Nav.Language.CodeAnalysis.Tests` (Choice-Tests) abgedeckt; offen ist der Durchstich in der IDE. Werkzeug:
  `Demos/NavV2NavigationDemo` (Checkliste in deren `README.md`, Abschnitt C „Choice", noch nicht abgehakt).
  Herkunft: `doc/archive/nav-codegen-v2-choice-navigation-status.md` („Feature komplett").
- [ ] **V1-OneShot-Stub passt bei `[abstractmethod]`-Task-Knoten nicht zur Basisklasse** — für einen
  Exit mit `[abstractmethod]` schreibt der Benutzer-Stub `protected override INavCommand After{Node}(…)`
  (`Nav.Language/CodeGen/V1/Emitters/WfsOneShotEmitter.cs:127`–`:128`; Snapshot
  `Nav.Language.Tests/Regression/Tests/WFL/TestWFS.expected.cs:41`), die Basisklasse deklariert aber nur
  `protected abstract INavCommand After{Node}Logic(…)` und referenziert `After{Node}` lediglich als Delegat
  (`…/WFL/generated/TestWFSBase.generated.expected.cs:166`, `:282`). Nach Lesart der Emitter kompiliert der
  frisch erzeugte Stub nicht (kein überschreibbares `After{Node}`, `After{Node}Logic` nicht implementiert);
  nicht per Compiler geprüft. Offen: Soll-Signatur für `[abstractmethod]` in V1 klären, Stub angleichen.
  Backlog-Test: Der Generator erzeugt falschen Code. Herkunft: Review zu
  `doc/plans/Nav-Mcp-Task-Profil-Plan.md` (Festlegung F4).

## 5. Tests / Infrastruktur

- [ ] **Flaky Semantik-Cache-Tests unter Volllast** — `NavWorkspaceCoreSemanticCacheTests`
  (`Nav.Language.Tests/Workspace/NavWorkspaceCoreSemanticCacheTests.cs`), insbesondere
  `OutOfBandChange_SecondScanRebuildsOnlyThatFile` (Z. 105) und `SecondScan_ReturnsSameUnitInstances` (Z. 89),
  schlagen im vollen net10-Lauf sporadisch fehl und sind isoliert grün. Mehrfach beobachtet, Ursache nicht
  untersucht. Stört jede Verifikation („ist das rot echt?"). Herkunft: `doc/archive/nav-cancel-keyword-status.md`
  (Verifikation S2–S6).

- [ ] **`DiagnosticTests.FixTests` baut ohne Dateipfad** — der (auskommentierte) Regenerator in
  `Nav.Language.Tests/Diagnostics/DiagnosticTests.cs:107` ruft `BuildCodeGenerationUnit(source)` ohne
  `testcase.FilePath` (der echte Test übergibt ihn, Z. 96) und erzeugt deshalb für `taskref`-/Include-Fixtures
  falsche `Nav0003`-Erwartungen. Offen: Pfad mitgeben, damit der Helfer für alle Fixtures taugt.

## 6. Manuelle Verifikation offen

Herkunft: `doc/archive/nav-skiped-tokens-as-trivia.md` (Verifikation, Punkte 4/5).

- [ ] **VS-Extension:** `init [];` öffnen — Klammern weiterhin rot, Fehler-Tooltip korrekt?
- [ ] **LSP-Smoke:** Diagnose (Squiggle) für `init [];` unverändert, keine Semantic-Token-Farbe für die Klammern?

## 7. Code-Hygiene / Kandidaten

- [ ] **Copy-Paste-Verdacht im MEF-Export eines Lightbulb-Providers** —
  `Nav.Language.ExtensionShared/CodeFixes/RemoveUnusedTaskDeclarationSuggestedActionProvider.cs:20` exportiert mit
  `[ExportCodeFixSuggestedActionProvider(nameof(RemoveUnusedNodesSuggestedActionProvider))]`, also unter dem
  Namen des RemoveUnusedNodes-Providers. Der Name ist MEF-Metadatum (u.a. für `Common/ExtensionOrderer.cs`);
  Auswirkung der Dublette ungeprüft. Offen: auf `nameof(RemoveUnusedTaskDeclarationSuggestedActionProvider)`
  korrigieren und die Lightbulb-Reihenfolge prüfen. Herkunft: Nebenbefund der XML-Doku-Kampagne
  (`doc/archive/nav-extension-xmldoc-status.md`).
- [ ] **SemanticModel: zwei bekannte, undokumentierte Schwächen** — (a) `FinalConstruct` läuft für
  Task-Definitionen zweimal (`Nav.Language/SemanticModel/CodeGenerationUnitBuilder.cs:80` gegen das
  Analyse-Zwischenmodell, Z. 102 gegen das finale Modell); das ist nirgends begründet. (b) Bei doppelten
  Task-Definitionen verworfene Definitionen hinterlassen ihre verdrahteten `References` an geteilten
  `TaskDeclarationSymbol`s. Offen: (a) dokumentieren oder zusammenlegen, (b) prüfen, ob die Fremd-Referenzen
  bei Find-References/Analyzern sichtbar werden. Herkunft: SemanticModel-Review (Juli 2026, nicht im Repo
  dokumentiert).
- [ ] **Feinschliff `doc/Formatter-DeepDive.md`** — bewusst offen gelassene Kleinigkeiten aus dem Review:
  Continuation wird nie an einem Beispiel erklärt; der Spalten-Nullpunkt („ab Inhaltsbeginn") ist nicht
  explizit; gekürzte Code-Snippets (§3.6/§5.4/§8.2) sind nicht als gekürzt markiert; §8.5 zitiert
  `GapRules.cs:31` (Listen-Eintrag) statt der Regel-Klasse.
