# Plan: nav-MCP Task-Profil und Brückenschlüssel zum Roslyn-MCP

**Stand:** 2026-12-04 · **Status:** angelegt, nicht begonnen · Journal: `doc/plans/Nav-Mcp-Task-Profil-Journal.md`
(legt Paket 1 an).

## Ziel

Ein Agent beantwortet für einen IXOS-Ablauf mit vielen Unter-Abläufen **in einem Aufruf** je Task:
welche Fenster (transitiv) kommen können, welche Logic-Methoden die Entscheidungen tragen, wer den Task
aufruft und welche Transitionen er hat. Das nav-MCP liefert dazu die **Schlüssel**, mit denen der
IXOS-Roslyn-MCP die handgeschriebene Implementierung in der `{Task}WFS` findet; den C#-Teil beantwortet
ausschließlich Roslyn.

Auslöser ist die Wunschliste der Spezifikation für ihren Skill `ablaufdiagramm` (sechs Wünsche, Stand
04.12.2026). Zuordnung:

| Wunsch der Spezifikation | Prio | Paket |
|---|---|---|
| 1 Fenster-Steckbrief je Unter-Ablauf | hoch | 1, 2 |
| 2 Knoten/Verbindungspunkt → Logic-Methode mit Datei:Zeile | hoch | 3, 4 (Datei:Zeile liefert Roslyn) |
| 3 Transitionen als Daten | mittel | 6, 7 |
| 4 Begin-Interface-Name bzw. Aufrufer | mittel | 4 (Name), 5 (Aufrufer über die NAV) |
| 5 Mehrere Abfragen in einem Aufruf | mittel | 2 (Gerüst) |
| 6 Begin-Parameter kompakt | nachrangig | 3, 4 |

## Festlegungen

**F1 — Kein C#-Parsen im nav-MCP; die Brücke sind Schlüssel.** Das nav-MCP liefert je Logic-Methode
Typ- und Methodennamen; Datei, Zeile und Rumpf liefert der Roslyn-MCP. *Warum:* Nur ein semantisches
Modell löst partielle Klassen, generierte Teildeklarationen und Überladungen sicher auf. *Verworfen:*
ein syntaktischer Override-Finder im nav-MCP (geht bei `partial`, generierten Teildeklarationen der
`{Task}WFS` und Überladungen schief) und das Paket `Microsoft.CodeAnalysis.CSharp` in `nav.mcp`
(Größe des getrimmten Single-File, zweite C#-Wahrheit neben dem Roslyn-MCP).

**F2 — Schlüssel-Set.** Je Task: `baseTypeFqn` (`{ns}.WFL.{Task}WFSBase`), `wfsTypeFqn`, `iwfsTypeFqn`,
`ibeginTypeFqn`. Je Logic-Methode: `role` (`begin` | `after` | `trigger` | `choice`), `abstract`
(Sonderzweig `[abstractmethod]`, F4), Nav-Anker (Knoten, bei `after` die Exit-Verbindungspunkte, bei
`trigger` der Trigger, Nav-Zeile), `methodName`, `returnType`, `parameters[]` (`name`, `type` wie
generiert, `typeFqn` wo die Engine ihn kennt, `origin` `nav` | `di` | `context`), `matchKey`. *Warum:*
Genau diese Felder musste der Roslyn-Agent im Test aus dem C#-Text der Codegen-Vorschau herauslesen.
*Verworfen:* eine DocumentationCommentId — kein Tool des Roslyn-MCP nimmt sie an, und ohne voll
qualifizierte Typen ist sie nicht bildbar.

**F3 — Parametertypen nicht voll qualifizieren, sondern per `matchKey` abgleichen.** Typen aus
`[params …]`/`[result …]` sind in der NAV Freitext; ihre Auflösung über `using` kann nur Roslyn.
Die Engine liefert `typeFqn` nur, wo sie ihn selbst bildet (Begin-Interfaces der DI-Parameter, TO-Typen,
Context-Typen der V2), und für alle Parameter einen `matchKey`: je Parameter der Typ mit abgeschnittenen
Namespaces in jedem Typbestandteil (`List<Foo>`, `Foo[]`, `Foo?`), CLR-Namen auf C#-Schlüsselwörter
normalisiert (`Boolean`/`System.Int32` → `bool`/`int`). *Warum diese Form:* Die Roslyn-`signature` aus
dem Test zeigt genau sie (siehe Bindungen); die Normalisierung fängt `[params]`-Freitext wie `Boolean`.
*Verworfen:* Usings der `.nav` selbst auflösen (nicht eindeutig ohne Compilation); CLR-Namen als
Schlüssel (Roslyn zeigt Schlüsselwörter).

**F4 — Signaturen aus derselben Quelle wie der Emitter.** Methodenname, Rückgabetyp und Parameterliste
jeder abstrakten Methode der `{Task}WFSBase` entstehen in **einem** internen Helfer je Generation; der
Basisklassen-Emitter benutzt ihn, die neue Übersicht auch. Erzeugter Code bleibt byte-identisch. *Warum:*
Beide Generationen haben den Sonderzweig `[abstractmethod]` an `init`- und `task`-Knoten: V1 schreibt dann
`public abstract IINIT_TASK Begin(…)` statt `BeginLogic` bzw. `protected abstract INavCommand
After{Node}Logic(…)` ohne DI-Parameter; V2 schreibt die Maschinerie-Methode selbst abstrakt
(`GenerateAbstractMachinery`) und lässt Logic und Context weg. Dazu hängt V2 einen Context-Parameter an.
Ein Nachbau driftet. *Verworfen:* Namen nach Konvention nachbauen; den Text aus `nav_preview_codegen`
parsen. *Nicht im Umfang:* der V1-OneShot-Emitter (`WfsOneShotEmitter`) — er erzeugt den einmaligen
Benutzer-Stub, nicht die Basisklasse; seine Abweichung beim `[abstractmethod]`-Exit steht als Restposten im
Backlog.

**F5 — Empfohlene Kette auf der Roslyn-Seite: `get_method_body`, nicht `find_overrides`.**
`get_method_body(typeName = wfsTypeFqn, memberName = methodName)` liefert alle Überladungen mit
Parametern, `file:line` und Rumpf; der Agent wählt per `matchKey` und verwirft `private`-Überladungen.
`find_overrides` taugt nur ohne Überladungen (wertet nur eine aus). Die Tool-Beschreibung nennt diese
Kette. *Verworfen:* auf Erweiterungen des Roslyn-MCP warten.

**F6 — Aufrufer kommen aus der NAV.** Der Roslyn-MCP findet keine C#-Aufrufer des Begin-Interfaces
(Aufrufe laufen nur durch generierten Code, den er herausfiltert). Die NAV kennt den aufrufenden Task und
die aufrufende Logic-Methode. Welche das ist, hängt an der Generation: **V1** ruft aus der Logic der
Quell-Transition (Choices plattgefaltet, `GetReachableCalls`); **V2** ruft hinter einer Choice aus
`{Choice}Logic` (`GetDirectCalls`, so wie der V2-Codegen). `ibeginTypeFqn` wird trotzdem geliefert
(Wunsch 4, Stufe 1). Die Aufrufer stehen als Abschnitt `callers` in `nav_task_profile`;
`nav_call_hierarchy` bleibt unverändert. *Verworfen:* Textsuche über `.cs` im nav-MCP (dupliziert `Grep`,
findet dasselbe Nichts); `nav_call_hierarchy` um die Logic-Methode erweitern (trennt Aufrufer vom Batch
und von den Schlüsseln, ändert ein bestehendes Tool).

**F7 — Fenster-Steckbrief sagt „kann“, nicht „wann“.** Je Task: enthaltene GUI-Knoten (View/Dialog, mit
Erreichbarkeit), aufgerufene Tasks, standardmäßig **vollständig transitiv** mit Zyklenschutz; `depth`
begrenzt optional; jeder Task erscheint nur einmal, weitere Vorkommen verweisen per Name. Ein Task ohne
auffindbare Nav-Definition heißt `opaque` mit Grund — „Fenster unbekannt“, nie stillschweigend „keins“.
*Warum:* Im ersten Test der Spezifikation ging genau so ein Fenster in einem tiefen Unter-Ablauf verloren.
*Verworfen:* Standard-Tiefe 1 (der Agent müsste selbst weiterfragen und übersieht wieder Tiefen).

**F8 — Transitionen als Daten sind das Engine-Modell des Diagramm-Vorhabens.** Paket 6 baut S1 aus
`doc/nav-diagram-status.md` §7 (`Nav.Language/Diagram/NavDiagramModel`), Paket 7 gibt es im Profil aus.
*Verworfen:* eine eigene Kantentabelle nur fürs MCP (zweites Modell derselben Kanten).

**F9 — Ein eigenes Tool `nav_task_profile` mit Batch.** Es nimmt Einträge als Paare `{path, task}` und
`include[]` (`windows`, `logic`, `begin`, `callers`, `transitions`) und liefert je Task nur die bestellten
Abschnitte; `windows` liefert die Pfade der Unter-Tasks gleich mit, sodass „erst `windows`, dann `logic`
für alle gefundenen Tasks“ in zwei Aufrufen geht. Die bestehenden Tools bleiben unverändert. *Warum:* Nur
so trägt der Batch (Wunsch 5); Paare sind eindeutig ohne Namensraten. *Verworfen:* Optionen an
`nav_outline`/`nav_preview_codegen`/`nav_call_hierarchy` (kein gemeinsamer Batch, drei Tools ändern sich);
Namen nur in `path` (ein Aufruf je Datei) oder solution-weit (Namensraten bei Gleichnamigen); ein
generisches `nav_batch` (teuer ist der Kontext je Ergebnis, nicht die Zahl der Aufrufe).

**F10 — Nur MCP.** LSP und VS-Extension bleiben bewusst aus: Das Profil ist eine Agentenfunktion; das
Diagramm im Editor kommt aus dem eigenen Diagramm-Vorhaben (dessen S2/S3).

**F11 — Frische.** Das nav-MCP rechnet aus der `.nav` auf der Platte, der Roslyn-MCP sieht den
generierten Code des letzten Builds. Die Tool-Beschreibung sagt: kein Treffer oder abweichende
Signatur bei Roslyn heißt zuerst „neu bauen“.

**F12 — Abnahme am IXOS-Bestand.** *Korpus* heißt in diesem Plan nicht `nav parity`, sondern: `nav.mcp`
gegen den Bestand unter `D:\tfs\Main` (liegt auf der Entwicklungsmaschine) bzw. die Kette mit dem
IXOS-Roslyn-MCP in einer IXOS-Sitzung. Was die Session selbst gegen `D:\tfs\Main` per stdio prüfen kann,
ist *Smoke*; was den Roslyn-MCP oder das Urteil der Spezifikation braucht, bleibt beim Nutzer offen.

**F13 — Budget: Seiten aus ganzen Tasks.** `offset`/`limit`/`truncated` nach dem Muster von
`nav_exit_usages`; dazu schließt eine Zeichen-Obergrenze von 60 000 je Seite (wie
`NavPreviewCodegenTool.MaxContentChars`) die Seite früher. Ein Task wird nie zerschnitten. *Verworfen:*
Inhalt ganz weglassen wie `nav_preview_codegen` (der Agent müsste neu und kleiner fragen); einzelne
Abschnitte kürzen (halbe Fenster- oder Kantenlisten sind gefährlicher als keine).

**F14 — Transitionen als JSON-Objekte mit kurzen Feldern.** Je Kante ein Objekt mit `line`, `src`, `exit`,
`op` (Kanten-Operator, z. B. `-->`), `dst`, `on` (Trigger), `if`, `do`, `cont` (Continuation-Ziel);
fehlende Felder entfallen. *Warum:* ohne eigenen Parser lesbar, keine Escaping-Fallen bei
Bedingungstexten; 100 Kanten bleiben deutlich im Budget. Die Spezifikation bekommt die Form mit der Doku.
*Verworfen:* eine Textzeile je Kante (`Quelle[:Exit] <Operator> Ziel [on …] [if …] …`), die der Skill
selbst parsen müsste.

**F15 — Inline-`taskref` werden über den Namen aufgelöst.** Eine Inline-`taskref X [namespaceprefix N]`
hat keinen Pfad zur Definition, und `N` ist nicht ihr Namespace (Bindungen). Gibt es in der Solution genau
eine Task-Definition `X`, gilt sie; bei mehreren gewinnt die, deren `CodeNamespace` ein Präfix von `N` ist;
bleibt es mehrdeutig, steht der Task als `opaque` mit Grund `ambiguous`, ohne Definition als `external`.
Jeder so aufgelöste Task trägt `resolvedBy: "name"`. Gilt für Fenster (Paket 1) und Aufrufer (Paket 5).
*Warum:* In IXOS ist das `.MI`-Begin-Interface das Modul-Interface derselben Task — eine Inline-`taskref`
auf `….MI` startet die Task `X` aus dem Projekt ohne `.MI` (Festlegung des Nutzers, 04.12.2026). Der Fall
ist häufig (79 Inline-Namen mit Definition) und trifft beide Testabläufe. *Verworfen:* nicht auflösen und
nur `external` melden (der Agent müsste jeden solchen Unter-Ablauf selbst nachfragen — genau die Lücke, die
das Vorhaben schließt); nur bei exakt gleichem Namespace auflösen (trifft wegen `.MI` praktisch nie).

## Bindungen an den Bestand

Engine:
- Knotenarten `IGuiNodeSymbol`/`IViewNodeSymbol`/`IDialogNodeSymbol`/`ITaskNodeSymbol`:
  `Nav.Language/SemanticModel/INodeSymbol.cs:160`, `:171`, `:182`, `:195`; Erreichbarkeit
  `INodeSymbol.IsReachable()` `:49`; `ITaskNodeSymbol.Declaration` (null, wenn nicht auflösbar).
- `ITaskDeclarationSymbol` (`Nav.Language/SemanticModel/ITaskDeclarationSymbol.cs:39`): `Origin` (`:87`,
  Enum `TaskDeclaration`/`TaskDefinition` `:13`), `IsIncluded` `:82`, `CodeNamespace` `:94`,
  `CodeNotImplemented` `:101` (`[notimplemented]` gibt es nur an `taskref`-Deklarationen). Bei
  inkludierten Deklarationen sind `Syntax` und `CodeGenerationUnit` (`:55`) **null** — die Definition muss
  nachgeladen werden.
- Zwei Arten, einen Task einer anderen Datei zu deklarieren:
  - Include `taskref "datei.nav";`: `Declaration.Location` zeigt auf die Definition in der
    Include-Datei; darauf beruht `GetIncomingCallsAsync` (`Nav.Language/CallHierarchy/NavCallHierarchyService.cs:88`, Vergleich `:103`).
  - Inline `taskref X [namespaceprefix …] { … }`: die Location liegt in der **aufrufenden** Datei
    (`Nav.Language/SemanticModel/TaskDeclarationSymbolBuilder.cs:279`–`:288`), kein Pfad zur Definition;
    `GetIncomingCallsAsync` findet solche Aufrufer nie. Korpus `D:\tfs\Main`: 827 Inline-`taskref`-Zeilen,
    142 Namen, 79 davon mit Definition im Korpus, u. a. `WareneingangBuchen.nav:84`
    (`DokumentVerknuepfenDialog`, definiert in `DMS.Shared/DokumentVerknuepfenDialog.nav`) und
    `ArtikelBearbeiten.nav:181` (`ArtikelAbschreiben`).
  - Der `[namespaceprefix]` einer Inline-`taskref` ist **nicht** der Namespace der Definition: In
    `WareneingangBuchen.nav:84` steht `Pharmatechnik.Apotheke.XTplus.DMS.MI`, die Definitionsdatei
    `DMS.Shared/DokumentVerknuepfenDialog.nav:1` trägt `Pharmatechnik.Apotheke.XTplus.DMS`
    (`TaskDefinitionSymbol.CodeNamespace` ist der Datei-Präfix, `Nav.Language/SemanticModel/TaskDefinitionSymbol.cs:57`).
    Zum `.MI`-Namespace gibt es ein handgeschriebenes Begin-Interface
    (`D:\tfs\Main\XTplusApplication\src\DMS.MI\WFL\IBeginDokumentVerknuepfenDialogWFS.cs`) neben dem
    generierten (`…\DMS\WFL\generated\IBeginDokumentVerknuepfenDialogWFS.generated.cs`).
- Nachladen: `ISemanticModelProvider.GetSemanticModel(path)` (`Nav.Language/Provider/ISemanticModelProvider.cs:23`);
  im MCP `NavSolution.SemanticModelProvider` (`Nav.Language/Workspace/NavSolution.cs:50`) bzw.
  `NavMcpWorkspace.GetFreshUnit` (`Nav.Language.Mcp/NavMcpWorkspace.cs:93`). Solution-weit iteriert
  `NavSolution.ProcessCodeGenerationUnitsAsync` (`Nav.Language/Workspace/NavSolution.cs:134`); im MCP erst nach
  `NavMcpWorkspace.EnsureSolutionLoadedAsync` (`Nav.Language.Mcp/NavMcpWorkspace.cs:56`).
- Aufrufhierarchie: `NavCallHierarchyService.GetOutgoingCalls` (`…/NavCallHierarchyService.cs:53`,
  überspringt nicht aufgelöste Ziele), `GetIncomingCallsAsync` (`:81`).
- Calls: `EdgeExtensions.GetReachableCalls(this IEdge)` (`Nav.Language/SemanticModel/EdgeExtensions.cs:104`,
  faltet Choices), `GetDirectCalls` (`:79`, Choice als eigener Call — V2), `GetReachableContinuationCalls`
  (`:23`); `Call` (`Nav.Language/SemanticModel/Call.cs:18`).
- Kanten: `ITaskDefinitionSymbol.NodeDeclarations`/`InitTransitions`/`ChoiceTransitions`/
  `TriggerTransitions`/`ExitTransitions` (`Nav.Language/SemanticModel/ITaskDefinitionSymbol.cs:63`–`:75`),
  `IEdge` (`Nav.Language/SemanticModel/IEdge.cs:13`). Bedingung/Do nur am Syntaxknoten:
  `TransitionDefinitionSyntax.cs:61`/`:64` und `ExitTransitionDefinitionSyntax` (Konstruktor `:25`–`:26`,
  `ConditionClause` `:32`).
- Namen: `TaskCodeInfo` (`Nav.Language/CodeGen/Shared/CodeInfo/TaskCodeInfo.cs`): `IwflNamespace` `:71`,
  `IWfsTypeName` `:73`, `FullyQualifiedWfsName` `:75`, `FullyQualifiedWfsBaseName` `:85`;
  `TaskDeclarationCodeInfo.FullyQualifiedBeginInterfaceName` (`…/CodeInfo/TaskDeclarationCodeInfo.cs:44`).
  `After{Node}Logic` gibt es **je Task-Knoten, nicht je Exit** (`…/CodeInfo/TaskExitCodeInfo.cs:22`).
- `[abstractmethod]`: `CodeGenerateAbstractMethod` für `init`/`task`-Knoten
  (`Nav.Language/SemanticModel/TaskNodeSymbolExtensions.cs:23`, `:33`); Schlüsselwort
  `SyntaxFacts.AbstractmethodKeyword` (`Nav.Language/Syntax/SyntaxFacts.cs:73`).
- Signaturquellen V1 (`Nav.Language/CodeGen/V1/Emitters/WfsBaseEmitter.cs`): `WriteInitTransition` `:211`
  (`[abstractmethod]`-Zweig `:216`–`:218`, `BeginLogic` `:240`), `WriteExitTransition` `:255`
  (`[abstractmethod]` `:260`–`:262`, regulär `:284`), `WriteTriggerTransition` `:298` (`:320`),
  `WriteParameterList` `:473`. V1-Regression deckt `[abstractmethod]` ab (`Nav.Language.Tests/Regression/Tests/Test.nav:57`, `:64`).
- Signaturquellen V2 (`Nav.Language/CodeGen/V2/Emitters/WfsBaseEmitterV2.cs`): `WriteTransition` `:138`
  (`[abstractmethod]`-Zweig `GenerateAbstractMachinery` `:150`, abstrakte Logic `:188`), `WriteChoice`
  `:205` (`:211`), `LogicSignatureDeclarations` `:441`, `ChoiceLogicDeclarations` `:447`;
  `TransitionCallContextCodeModel.GenerateAbstractMachinery` (`Nav.Language/CodeGen/V2/CodeModel/TransitionCallContextCodeModel.cs:59`).
  Context-Typ in die `{Task}WFSBase` geschachtelt (`CallContextCodeModel.ContextTypeName`,
  `…/V2/CodeModel/CallContextCodeModel.cs:63`). V2 schreibt Parameter über mehrere Zeilen ausgerichtet.
  **Keine V2-Regression-Fixture enthält `[abstractmethod]`.**
- CodeModels sind **internal** und verlangen `IPathProvider` + `GenerationOptions`
  (`WfsBaseCodeModel.FromTaskDefinition`, `Nav.Language/CodeGen/V1/CodeModel/WfsBaseCodeModel.cs:89`;
  `WfsBaseCodeModelV2.FromTaskDefinition`, `…/V2/CodeModel/WfsBaseCodeModelV2.cs:82`). Die Optionen
  ändern keine Logic-Signaturen; `PathProviderFactory.Default.CreatePathProvider(task, GenerationOptions.Default)`
  (`Nav.Language/Provider/PathProviderFactory.cs:25`) genügt.
- Versionsweiche: `VersionDispatchingCodeGenerator.GetGenerator` ist privat; Muster für eine eigene Weiche
  ist `NavCodeGenFacts.For` (`Nav.Language/CodeGen/Shared/Facts/NavCodeGenFacts.cs:27`) mit Fallback auf
  `NavLanguageVersion.Default`. Ablage der Nav→C#-Namensbrücke: `CodeGen/Shared/CodeInfo/`
  (`doc/nav-codegen-versioning.md`, 3-Ebenen-Struktur).

MCP:
- Tool-Muster (jüngstes): `Nav.Language.Mcp/Tools/NavExitUsagesTool.cs` (`[McpServerTool]` `:36`,
  `DefaultLimit`/`MaxLimit` `:28`/`:34`, Paging mit `offset`/`limit`/`truncated`).
- Registrierung **zweifach**: `.WithTools<…>` in `Nav.Language.Mcp/Program.cs:53`–`:66` **und**
  `[JsonSerializable(typeof(…Result))]` in `Nav.Language.Mcp/NavMcpJsonSerializerContext.cs:30`–`:43`.
- Symbolart-Klassifikation: `Nav.Language.Mcp/Tools/NavSymbolKind.cs:7` (laut Diagramm-Konzept in die
  Engine hochzuziehen).
- Tests: `Nav.Language.Mcp.Tests` (net10, `dotnet test`), Fixture-Helfer
  `Nav.Language.Mcp.Tests/Infrastructure/McpTestWorkspace.cs:47` (`WriteFile`); Engine-Vorbild
  `Nav.Language.Tests/CallHierarchy/NavCallHierarchyServiceTests.cs`.

Extern belegt (IXOS-Roslyn-MCP, Test des Roslyn-Agenten am 04.12.2026 an `ArtikelAbschreiben` und `Login`
(11 `BeginLogic`-Überladungen), nur lesend):
- `find_overrides(typeName, memberName, projectName?, live?)` → `overrides[{name, containingType, file, line}]`
  und `signature`; trifft die handgeschriebene Datei; nur Deklarationszeile; bei Überladungen wird **nur
  eine** ausgewertet. Deren `signature` lautete `BeginLogic(IRecht[], bool, bool, bool, bool,
  IBeginMessageBoxOkWFS, IBeginPasswordNewOrChangeWFS)` — einfache Namen, C#-Schlüsselwörter.
- `get_method_body(typeName, memberName, projectName?)` → `overloads[{signature, parameters["Typ name"],
  returnType, file, line, body}]`; mit `typeName` = WFS-Klasse kommt der handgeschriebene Teil.
- `get_overloads(className, methodName)` → Parameter voll qualifiziert, mit `accessibility`; enthält auch
  private Hilfsüberladungen.
- `find_references`/`find_callers` auf das Begin-Interface: 0 Treffer (generierter Code gefiltert).
- Kein Tool nimmt Parametertypen, Symbol-Key oder DocumentationCommentId an.
- Codegen-Vorschau und Platte stimmten für die verglichenen Signaturen überein.

Vermutungen (in den genannten Paketen prüfen):
- Vermutung: Ein Task, der nur als Continuation-Ziel erreicht wird, wird aus der Logic der Kante
  aufgerufen, die die Continuation trägt (`GetReachableContinuationCalls`) — prüfen in Paket 5 am
  V2-Codegen.

## Fallen

- Engine-Tests müssen auf **beiden** TFMs grün sein; `nav test` baut nicht selbst (`CLAUDE.md`,
  *Tests im Detail*).
- Neue MCP-Results ohne `[JsonSerializable]`-Eintrag laufen im Debug, fehlen aber im getrimmten Publish.
- Emitter-Umbau in Paket 3: Für V1 sichert der Snapshot das Byte-Gleich, für den V2-`[abstractmethod]`-Zweig
  **nicht** (keine Fixture) — Paket 3 sichert ihn per eigenem Test.
- Write/Edit erzeugen kein BOM — neue Dateien nachkodieren (`CLAUDE.md`, *Sprache / Schreibweise*).
- Glossar: **Transition** (nicht „Übergang“), **Verbindungspunkt** (nicht „Ausgang“), **Begin-Interface**,
  **WFS-Klasse**, **Teildeklaration** (`doc/Glossar.md`).

## Offene Weichen

Keine — entschieden in F3, F6, F7, F9 und F13 bis F15.

## 1 — Engine: Fenster-Steckbrief

**Umfang:**
- neu `Nav.Language/TaskProfile/NavWindowProfileService.cs` (Dienst + öffentliche Ergebnis-Records)
- neu `Nav.Language.Tests/TaskProfile/NavWindowProfileServiceTests.cs`

**Bindungen:** keine.

**Soll:** Für eine Task-Definition liefert der Dienst ihre GUI-Knoten (Name, View/Dialog, erreichbar,
Location) und je Task-Knoten den aufgerufenen Task samt Pfad seiner Definition und dessen Steckbrief,
transitiv nach F7, mit Zyklenschutz und jedem Task nur einmal. Definitionen anderer Dateien lädt er über
die übergebene `NavSolution` (`SemanticModelProvider`); Inline-`taskref`s löst er nach F15 über einen
Namensindex der Task-Definitionen der Solution auf, einmal je Aufruf gebaut
(`ProcessCodeGenerationUnitsAsync`). Nicht auffindbare Tasks stehen als `opaque` mit Grund (`notImplemented`, `unresolved`, `external`, `ambiguous`). Je
Fenster ist die Kette der Task-Knoten bis dorthin abrufbar.

**Fertig, wenn:**
- GUI-Knoten direkt, über einen Task-Knoten derselben Datei, über einen Include-`taskref` und über einen
  Inline-`taskref` mit `[namespaceprefix]` in eine zweite Datei werden gefunden (der Inline-Fall mit
  `resolvedBy: "name"`; bei zwei gleichnamigen Definitionen gewinnt die mit Namespace-Präfix) — *Repo*:
  `dotnet test Nav.Language.Tests\Nav.Language.Tests.csproj -f net10.0 --filter "FullyQualifiedName~NavWindowProfileService"` grün.
- Ein Zyklus (A → B → A) terminiert; jeder Task erscheint einmal — *Repo*: derselbe Filter.
- `[notimplemented]`-`taskref`, ein nicht auflösbarer Task-Knoten, ein mehrdeutiger Inline-Name und ein
  Inline-Name ohne Definition ergeben `opaque` mit dem richtigen Grund — *Repo*: derselbe Filter.
- Ein deklarierter, unerreichbarer GUI-Knoten trägt `reachable = false` — *Repo*: derselbe Filter.
- Dieselben Tests auf net472 — *Repo*: `nav build`, dann `nav test` grün.

## 2 — MCP: Tool `nav_task_profile` mit Abschnitt `windows`

**Umfang:**
- neu `Nav.Language.Mcp/Tools/NavTaskProfileTool.cs`, `Nav.Language.Mcp/Tools/NavTaskProfileResult.cs`
- `Nav.Language.Mcp/Program.cs` (Registrierung), `Nav.Language.Mcp/NavMcpJsonSerializerContext.cs`
- neu `Nav.Language.Mcp.Tests/NavTaskProfileToolTests.cs`

**Bindungen:** 1.

**Soll:** `nav_task_profile` nimmt Einträge `{path, task}` (F9), `include[]`, `depth?` und die Paging-Parameter (F13) und
liefert je Task die bestellten Abschnitte; in diesem Paket nur `windows`. Ein nicht gefundener Task steht
als Fehler je Eintrag, nicht als Abbruch des ganzen Aufrufs. Die Tool-Beschreibung nennt „kann, nicht
wann“ und `opaque`.

**Fertig, wenn:**
- Zwei Tasks aus zwei Dateien in einem Aufruf liefern je ihren Fenster-Abschnitt samt Pfaden der
  Unter-Tasks; ein unbekannter Eintrag liefert einen Fehler nur für sich — *Repo*:
  `dotnet test Nav.Language.Mcp.Tests\Nav.Language.Mcp.Tests.csproj --filter "FullyQualifiedName~NavTaskProfileTool"` grün.
- Paging nach F13 zerschneidet keinen Task und setzt `truncated` — *Repo*: derselbe Filter.
- Das Tool ist registriert und serialisiert im Publish — *Smoke*: `nav publish`, `tools/list` und ein
  `tools/call nav_task_profile` gegen `deploy\mcp\nav.mcp.exe`, Anfrage und Antwort im Journal.
- Für `D:\tfs\Main\XTplusApplication\src\Bestellwesen.Shared\Buchungen\WareneingangBuchen.nav` liefert
  `windows` die Fenster der Unter-Abläufe, darunter `DokumentVerknuepfenDialog` (Inline-`taskref`) aufgelöst (`resolvedBy: "name"`);
  die Liste steht im Journal — *Smoke*: `nav.mcp` mit Root `D:\tfs\Main`.
- Die Spezifikation bestätigt die Liste gegen ihren zweiten Test — *Korpus* (F12): offen beim Nutzer.

## 3 — Engine: Logic-Übersicht je Task

**Umfang:**
- neu `Nav.Language/CodeGen/Shared/CodeInfo/TaskLogicInfo.cs` (öffentliche Records + `FromTaskDefinition`,
  eigene Versionsweiche nach dem Muster `NavCodeGenFacts.For`)
- neu `Nav.Language/CodeGen/V1/LogicSignaturesV1.cs`, `Nav.Language/CodeGen/V2/LogicSignaturesV2.cs` (internal)
- `Nav.Language/CodeGen/V1/Emitters/WfsBaseEmitter.cs`, `Nav.Language/CodeGen/V2/Emitters/WfsBaseEmitterV2.cs`
  (auf die Helfer umgestellt, F4)
- neu `Nav.Language.Tests/CodeGen/TaskLogicInfoTests.cs`

**Bindungen:** keine.

**Soll:** `TaskLogicInfo.FromTaskDefinition(task)` liefert die Schlüssel aus F2 für V1 und V2, ohne dass der
Aufrufer Pfade oder Optionen übergibt: Typnamen des Tasks, das Begin-Interface und je abstrakter Methode
der `{Task}WFSBase` Rolle, `abstract`, Nav-Anker, Methodenname, Rückgabetyp, Parameter (`type`, `typeFqn`
nach F3, `origin`) und `matchKey` nach F3. Die Werte stammen aus denselben Helfern, mit denen der Emitter
die Methoden schreibt.

**Fertig, wenn:**
- V1: `BeginLogic` je Init, `[abstractmethod]`-Init als `Begin` mit `IINIT_TASK`, `After{Node}Logic` mit
  allen Exit-Verbindungspunkten des Knotens, `[abstractmethod]`-Task-Knoten als `INavCommand` ohne
  DI-Parameter, Trigger-Logic, DI-Parameter mit `typeFqn` — *Repo*:
  `dotnet test Nav.Language.Tests\Nav.Language.Tests.csproj -f net10.0 --filter "FullyQualifiedName~TaskLogicInfo"` grün.
- V2: Transition- und Choice-Logic mit Context-Parameter (`origin = context`, `typeFqn` geschachtelt in der
  `{Task}WFSBase`) und eine `[abstractmethod]`-Quelle als abstrakte Maschinerie-Methode ohne Logic —
  *Repo*: derselbe Filter.
- `matchKey`: `[params Boolean b]` und `[params bool b]` ergeben denselben Schlüssel — *Repo*: derselbe Filter.
- Jede gelieferte Signatur steht bis auf Leerraum gleich als abstrakte Methode in der generierten
  Basisklasse derselben Fixture (Test erzeugt den Code und vergleicht), V1 und V2 einschließlich
  `[abstractmethod]` — *Repo*: derselbe Filter.
- Erzeugter Code unverändert — *Snapshot*: `RegressionTests` grün, kein Snapshot-Diff.
- Beide TFMs — *Repo*: `nav build`, dann `nav test` grün.

## 4 — MCP: Abschnitte `logic` und `begin`

**Umfang:**
- `Nav.Language.Mcp/Tools/NavTaskProfileTool.cs`, `Nav.Language.Mcp/Tools/NavTaskProfileResult.cs`,
  `Nav.Language.Mcp/NavMcpJsonSerializerContext.cs`
- `Nav.Language.Mcp.Tests/NavTaskProfileToolTests.cs`

**Bindungen:** 2, 3.

**Soll:** `include` kennt `logic` und `begin`. `begin` liefert `ibeginTypeFqn`, die Begin-Signaturen und die
Parameter der `init`-Knoten (Wunsch 4 Stufe 1, Wunsch 6). `logic` liefert die Schlüssel aus F2. Die
Tool-Beschreibung nennt die Roslyn-Kette aus F5 und den Frische-Hinweis aus F11. Dateien mit Fehlern
liefern wie `nav_preview_codegen` die Diagnosen statt Schlüssel.

**Fertig, wenn:**
- `logic`/`begin` für eine V1- und eine V2-Fixture entsprechen `TaskLogicInfo` — *Repo*:
  `dotnet test Nav.Language.Mcp.Tests\Nav.Language.Mcp.Tests.csproj --filter "FullyQualifiedName~NavTaskProfileTool"` grün.
- Datei mit Fehler liefert `error` + Diagnosen — *Repo*: derselbe Filter.
- `logic` für `ArtikelAbschreiben` und `Login` aus `D:\tfs\Main` steht im Journal — *Smoke*.
- Mit `wfsTypeFqn` + `methodName` + `matchKey` daraus findet `get_method_body` des IXOS-Roslyn-MCP für
  `ArtikelAbschreiben` (`AfterLoginArtikelAbschreibenLogic`, `ZurueckLogic`, `BeginLogic`) und `Login`
  (11 `BeginLogic`-Überladungen) jeweils genau die richtige Überladung — *Korpus* (F12): offen beim Nutzer
  bzw. Roslyn-Agent.

## 5 — Aufrufer mit aufrufender Logic-Methode

**Umfang:**
- neu `Nav.Language/TaskProfile/NavTaskCallerService.cs`
- neu `Nav.Language.Tests/TaskProfile/NavTaskCallerServiceTests.cs`
- `Nav.Language.Mcp/Tools/NavTaskProfileTool.cs`, `…/NavTaskProfileResult.cs`,
  `Nav.Language.Mcp/NavMcpJsonSerializerContext.cs`, `Nav.Language.Mcp.Tests/NavTaskProfileToolTests.cs`

**Bindungen:** 3, 4.

**Soll:** Für einen Task liefert die Engine je aufrufendem Task die Task-Knoten — über Include-`taskref`
(wie `GetIncomingCallsAsync`) und über Inline-`taskref` nach F15 — und je Task-Knoten die Logic-Methoden
des Aufrufers, aus denen er aufgerufen wird, nach der Generationsregel aus F6, mit denselben Schlüsseln
wie `TaskLogicInfo`. Das MCP gibt das als Abschnitt `callers` aus.

**Fertig, wenn:**
- V1: Ein Aufrufer, der den Task aus einer Trigger-Transition und hinter einer Choice erreicht, liefert
  die Trigger-Logic und die Logic der Quell-Transition vor der Choice — *Repo*:
  `dotnet test Nav.Language.Tests\Nav.Language.Tests.csproj -f net10.0 --filter "FullyQualifiedName~NavTaskCallerService"` grün.
- V2: derselbe Aufbau liefert die Trigger-Logic und `{Choice}Logic` — *Repo*: derselbe Filter.
- Continuation-Ziel: die Vermutung aus den Bindungen ist am V2-Codegen geprüft und als Testfall
  festgehalten — *Repo*: derselbe Filter.
- Aufrufer über Include-`taskref` in anderen Dateien werden gefunden, über Inline-`taskref` nach F15 — *Repo*: derselbe Filter.
- Beide TFMs — *Repo*: `nav build`, `nav test` grün.
- `callers` im Tool — *Repo*: `NavTaskProfileTool`-Filter grün.

## 6 — Engine: Diagramm-Modell (S1)

**Umfang:**
- neu `Nav.Language/Diagram/NavDiagramModel.cs` (+ Node-/Edge-Records) nach `doc/nav-diagram-status.md` §7 S1
- `Nav.Language.Mcp/Tools/NavSymbolKind.cs` → Klassifikation in die Engine (`Nav.Language/Symbols/`),
  MCP-Verwender umgestellt
- neu `Nav.Language.Tests/Diagram/NavDiagramModelTests.cs`

**Bindungen:** keine (unabhängig von 1–5).

**Soll:** `NavDiagramModel.From(ITaskDefinitionSymbol)` liefert Knoten (Id = task-qualifizierter Name,
Art, Location) und Kanten (Quelle, Exit-Verbindungspunkt bei Task-Knoten-Kanten, Kantenmodus samt
Kanten-Operator, Ziel, Trigger, Bedingung und Do im Wortlaut — auch an Exit-Transitionen —,
Continuation, Location). Mehrere Transitionen in einer Zeile sind getrennte Kanten.

**Fertig, wenn:**
- Golden-Tests für Init-, Trigger-, Choice-, Exit- (mit Bedingung) und Continuation-Kanten und zwei
  Transitionen in einer Zeile — *Repo*:
  `dotnet test Nav.Language.Tests\Nav.Language.Tests.csproj -f net10.0 --filter "FullyQualifiedName~NavDiagramModel"` grün;
  `nav build`, `nav test` grün.
- `NavSymbolKind` hat genau eine Implementierung — *Repo*: `git grep -n "class NavSymbolKind"` liefert
  eine Fundstelle unter `Nav.Language/`; `Nav.Language.Mcp.Tests` grün.

## 7 — MCP: Abschnitt `transitions`

**Umfang:**
- `Nav.Language.Mcp/Tools/NavTaskProfileTool.cs`, `…/NavTaskProfileResult.cs`,
  `Nav.Language.Mcp/NavMcpJsonSerializerContext.cs`, `Nav.Language.Mcp.Tests/NavTaskProfileToolTests.cs`

**Bindungen:** 2, 6.

**Soll:** `include` kennt `transitions`; Ausgabe aus `NavDiagramModel` in der Form nach F14.

**Fertig, wenn:**
- Kantenzahl und Felder entsprechen `NavDiagramModel` für dieselbe Fixture — *Repo*:
  `NavTaskProfileTool`-Filter grün.
- Für `WareneingangBuchen.nav` aus `D:\tfs\Main` ist die Zahl der Kanten gleich der Zahl der Transitionen
  der Datei (die Spezifikation zählte rund 100; die Datei hat 101 Zeilen mit Kanten-Operator, Zeilen mit
  zwei Transitionen zählen doppelt), Zählweg im Journal — *Smoke*.

## N — Nachlese

*(leer — Zeilen schreiben die Pakete beim Bauen)*

**Fertig, wenn:** jede Zeile erledigt (Beleg je Zeile) oder mit Grund als Restposten ins Backlog
umgezogen; Build und Tests der berührten Projekte grün.

## D — Doku

**Umfang:**
- `doc/nav-mcp-status.md` (Tool-Tabelle §2, Design-Entscheidung zu `nav_task_profile` §3, Tests §4)
- `CLAUDE.md` (Tool-Liste im Abschnitt `Nav.Language.Mcp`)
- `doc/nav-mcp-agent-gap-analysis.md` (§3 B: Transitionen/Diagramm-Modell, Verweis auf den Plan)
- `doc/nav-diagram-status.md` (§7: S1 erledigt mit Verweis)

**Bindungen:** 7, N.

**Soll:** Die Dokumente nennen das neue Tool, seine Abschnitte, die Roslyn-Kette (F5) und die Grenzen
(F7, F11); die Gap-Analyse führt Transitionen und Diagramm-Modell nicht mehr als offen.

**Fertig, wenn:**
- `git grep -n "nav_task_profile" CLAUDE.md doc/nav-mcp-status.md` trifft beide Dateien — *Repo*.
- `git grep -n "Noch offen" doc/nav-mcp-agent-gap-analysis.md` trifft §3 B nicht mehr — *Repo*.
- `doc/nav-diagram-status.md` §7 S1 trägt den Erledigt-Verweis — *Repo*: Diff.
