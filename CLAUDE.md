# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Sprache / Schreibweise

- **Immer echte Umlaute verwenden** (ä, ö, ü, Ä, Ö, Ü, ß) — in Code-Kommentaren, Commit-Messages,
  Dokumentation und sämtlichem erzeugten Text, insbesondere auch in `.cs`- und `.md`-Dateien.
  **Keine** ASCII-Ersatzschreibweisen wie „ae", „oe", „ue", „ss".
  **Echte Umlaute sind der Grundzustand — solange sie nicht ausdrücklich verboten wurden, werden sie
  verwendet.** Nicht mit einer ASCII-Fassung „auf Nummer sicher gehen" und nicht rückfragen oder eine
  ASCII-Variante anbieten (etwa aus Sorge um Terminal-/Kodierungsprobleme); auch echte typografische
  Zeichen (z.B. Pfeile im Fließtext) bleiben erhalten.
- **Standard-Dateikodierung ist UTF-8 *mit* BOM.** Gilt für **alle** Textdateien, die hier erzeugt
  oder bearbeitet werden — `.cs`, `.md`, sowie Projekt-/Build-Dateien (`.csproj`, `.props`, `.targets`
  und sonstige MSBuild-Files, `.slnx`/`.sln` etc.). Neue Dateien immer als UTF-8 mit BOM anlegen;
  bestehende Dateien beim Bearbeiten in dieser Kodierung belassen.
  **Ausnahme:** Markdown mit YAML-Frontmatter (`SKILL.md` unter `.claude/`) ist UTF-8 **ohne** BOM —
  der Frontmatter-Parser erkennt den öffnenden `---` hinter einem BOM nicht mehr. Der BOM-Hook
  (`.claude/hooks/Ensure-Utf8Bom.ps1`) lässt solche Dateien deshalb aus.
- **Windows-1252-Altlasten nie bloß mit BOM „reparieren".** Manche Quelldateien sind trotz der
  UTF-8-mit-BOM-Regel noch Windows-1252-kodiert. Beim Edit/Write-Round-Trip liest das Tooling sie als
  UTF-8 → die Umlaut-Bytes (`0xF6`=ö, `0xE4`=ä, `0xFC`=ü, `0xDF`=ß) werden **verlustbehaftet zu `U+FFFD`
  (`�`)** und sind aus den Bytes nicht mehr rekonstruierbar; ein bloßes „BOM davorsetzen" macht das
  **nicht** rückgängig. Vor dem Bearbeiten einer Umlaut-Datei die Kodierung prüfen
  (`iconv -f UTF-8 -t UTF-8 <file>` schlägt bei Win-1252 fehl; alternativ auf rohe Bytes `0xF6/0xE4/0xFC/0xDF`
  schauen). Ist die Datei Win-1252 (oder schon zu `U+FFFD` zerschossen): `git checkout HEAD -- <file>`,
  dann **`nav fixenc`** (liest Nicht-UTF-8 als Win-1252, schreibt UTF-8-mit-BOM, idempotent) — **danach**
  erst die inhaltlichen Edits erneut anwenden.
- **In der Quellcode-Dokumentation (Code-Kommentare, XML-Doku) nicht auf „Steps" eines Plans
  verweisen.** Plan-Steps sind ein temporäres Arbeits-Artefakt und haben im dauerhaften Code keinen
  Platz — Doku beschreibt den Code, nicht den Weg dorthin.
- **Neue `.md`-Dokumente, die hier im Projekt abgelegt werden, immer auch in die Solution
  (`Nav.Language.Extensions.slnx`) einhängen** — in den passenden Solution-Ordner (z.B. `doc/`-Dateien
  in den `/doc/`-Ordner, Repo-Wurzel-Dateien in `/Solution Items/`). So bleiben die Dokumente im
  Solution Explorer sicht- und pflegbar.

## Was ist das hier?

Die **Nav Language** ist eine DSL der Pharmatechnik zur Beschreibung von Workflows (im Stil von
UML-Aktivitätsdiagrammen). Aus `.nav`-Dateien wird beim Build **C#-Code generiert**. Dieses Repo
enthält die Sprach-Engine plus mehrere Hosts, die sie konsumieren (VS-Extension, LSP-Server,
MCP-Server, CLI).

## Architektur — eine Engine, mehrere Hosts

Zentrale Idee („eine Engine"): die VS-freie Sprachlogik liegt in **`Nav.Language`** (`netstandard2.0`,
Assembly `Pharmatechnik.Nav.Language`) und wird von **allen** Hosts geteilt. Ein Host fügt nur
Protokoll/UI hinzu, nie eigene Sprachlogik.

- **`Nav.Language`** (netstandard2.0) — der Engine-Kern. Pipeline: `Syntax/` (Lexer/Parser →
  `SyntaxTree`) → `SemanticModel/` (`CodeGenerationUnit`, Symbole) → `Generator/`
  (`NavCodeGeneratorPipeline`, StringTemplate-basierte C#-Erzeugung). VS-freie Feature-Kerne, die
  Hosts gemeinsam nutzen, liegen je Feature in eigenen Ordnern: `Completion/`, `CodeActions/`,
  `CodeFixes/`, `GoTo/`, `QuickInfo/`, `References/`, `FindReferences/`, `Rename/`, `Workspace/`
  (Solution-Discovery, Overlay, `IncludeDependencyGraph`). **Neue Sprach-Features hier bauen**, nicht
  im jeweiligen Host.
- **`Nav.Language.CodeAnalysis`** — Roslyn-Brücke (Nav ↔ generierter C#-Code: `FindSymbols`,
  `FindReferences`, `Annotation`). Bewusst VS/Roslyn-gekoppelt.
- **`Nav.Language.ExtensionShared`** (`.shproj`) + **`Nav.Language.Extension2026`** (net472, VSIX) —
  die Visual-Studio-Extension. Editor-Integration (Classification, Tagging, IntelliSense, Outlining,
  Optionen). Roslyn-/`Microsoft.VisualStudio.Text`-lastig. Die `.projitems` des Shared-Projekts ist
  eine **explizite Dateiliste (kein Glob)** — jede neue `.cs` dort eintragen, sonst `CS0246` (u.a. im
  `_wpftmp`-Teilbuild).
- **`Nav.Language.Lsp`** (net10.0, Assembly **`nav.lsp`**) — LSP-Server über `StreamJsonRpc` +
  `Microsoft.VisualStudio.LanguageServer.Protocol`. Stdio, JSON-RPC. Übersetzt nur LSP-DTOs ↔
  Engine-Kerne. Statusdokument: `doc/nav-lsp-status.md` (Pflichtlektüre für LSP-Arbeit).
- **`Nav.Language.Mcp`** (net10.0, Assembly **`nav.mcp`**) — MCP-Server (stdio), teilt die
  Workspace-Host-Schicht mit dem LSP. Tools in `Nav.Language.Mcp/Tools/`: `nav_validate`,
  `nav_diagnostics`, `nav_outline`, `nav_workspace`, `nav_find_symbol`, `nav_goto`, `nav_references`,
  `nav_rename`, `nav_code_actions`, `nav_format`, `nav_grammar`, `nav_preview_codegen`, `nav_call_hierarchy`,
  `nav_exit_usages`. `nav_diagnostics` ist das workspace-weite Gegenstück zu
  `nav_validate` (Pull-Äquivalent zum LSP-Diagnostics-Push): aggregiert Diagnostics über alle bzw. per
  `filter`/`severity` eingegrenzten `.nav`, gepaged. **Name-basiert** (ein Agent hat keinen Cursor — Symbole werden über ihren Namen
  adressiert, aufgelöst via `Nav.Language/Symbols/NavSymbolSearch`, dann in die positions-basierten
  Engine-Kerne gespeist). `nav_find_symbol` ist der Einstieg, wenn die Datei noch unbekannt ist: solution-
  weite Präfix-Suche nach Definitionen, deren Pfad dann an die übrigen (datei-gebundenen) Tools geht;
  die mutierenden Tools (`nav_rename`, `nav_code_actions`, `nav_format`) sind **read-only** und liefern
  nur das Edit-Set (`nav_format` zusätzlich den komplett formatierten Text). Statusdokument:
  `doc/nav-mcp-status.md`.
- **`Nav.Cli`** (net10.0, Assembly **`nav.exe`**) — Kommandozeilen-Codegenerator/Analyzer.
- **`Nav.Language.BuildTasks`** — MSBuild-Task + `Pharmatechnik.Nav.Language.targets`, übersetzt
  `.nav` beim Build zu C#.

`RootNamespace` ist überall `Pharmatechnik.Nav.Language[.*]` (auch wenn der `AssemblyName` abweicht,
z.B. `nav.lsp`) — Namespaces im Code bleiben dadurch stabil.

## Build / Test — Fallstricke zuerst

- **Der .NET-Teil (Engine, LSP, MCP, CLI, Tests) baut mit `dotnet build`/`dotnet publish`.** Die
  Codegen-Facts und -Emitter sind handgeschriebenes C# (`Nav.Language\CodeGen\Shared\Facts\NavCodeGenFacts.cs`
  plus die V1/V2-`CodeBuilder`-Emitter) — die frühere StringTemplate-/`.stg`-Erzeugung über einen
  file-based dotnet-Generator ist restlos abgelöst; es gibt keinen `dotnet run --file`-Schritt und
  keine `CodeTaskFactory` mehr im Build. Die Single-File-Publishes (LSP/MCP) in `nav publish` nutzen
  `dotnet publish`.
- **Die ganze Solution (`nav build`) braucht weiterhin Full-Framework `MSBuild.exe`** — nur wegen der
  VS-Extension (`Nav.Language.Extension2026`, VSIX/`VSSDK.BuildTools`), die `dotnet build` nicht baut.
- **Bevorzugt das `nav`-Command-System** (PowerShell-Dispatcher, Alias `nav`) statt MSBuild von Hand —
  es löst MSBuild via `vswhere` und den Repo-Root via `git rev-parse` selbst auf (funktioniert auch
  aus jedem Worktree). Setup: `Tools\Commands\Import-NavCommands.ps1` im `$PROFILE` dot-sourcen.

| Command | Zweck |
|---|---|
| `nav build` | Solution bauen (Restore + Build, MSBuild.exe). `-Configuration Release` wird durchgereicht. |
| `nav test` | Tests via gebündeltem NUnit-Console-Runner (net472). |
| `nav publish` | Solution (Debug) bauen und alle Deliverables unter `deploy\` bereitstellen: `Build Tools`, VS-Code-Extension (`deploy\vscode`, mit eingebettetem LSP) und MCP-Single-File (`deploy\mcp\nav.mcp.exe`). |
| `nav install` | VS-2026-Extension-VSIX in Visual Studio installieren. |
| `nav snapshot` | Regression-Snapshots (`.expected.cs`) neu erzeugen. Kopiert nur die vorhandenen `.cs` → `.expected.cs`; die `.cs` erzeugt vorher der `[Explicit]`-Test `RegressionTests.GenerateFiles`. |
| `nav incminor` / `incmajor` | Nächstes Minor-/Major-Version-Tag (`vX.Y.0`) auf HEAD anlegen (`-Push`/`-Force`). Der Patch zählt automatisch — kein `incbuild` mehr. |
| `nav release` | Aktuelle Version (`Major.Minor.(TagPatch+Commits)`) als `v<Version>`-Tag auf HEAD pinnen und nach origin pushen (Clean-Tree-Check + Sicherheitsabfrage, `-Force`) → löst den CI-Release-Build aus. |
| `nav newbranch <name>` / `rmbranch` | Branch + Geschwister-Worktree anlegen/entfernen. |
| `nav fixenc [-Path <dir>]` | Quelldateien auf UTF-8 **mit** BOM konvertieren (Nicht-UTF-8 wird als Windows-1252 gelesen; idempotent). Wartungswerkzeug. |
| `nav help` / `nav` | Übersicht / interaktives Menü. |

Quelle der Wahrheit für Commands sind die `.FUNCTIONALITY`-Tokens in `Tools\Commands\Functions\` —
neue Funktion mit `.FUNCTIONALITY <token>` genügt (Tab-Completion/Menü ziehen automatisch nach).

### Tests im Detail

- **In einer frischen/nicht-interaktiven Shell ist `nav` nicht geladen** (das `$PROFILE` läuft dort
  nicht). Einmal pro Sitzung `. .\Tools\Commands\Import-NavCommands.ps1` dot-sourcen, danach steht `nav`
  zur Verfügung. In der Bash-Shell gibt es `nav` gar nicht → `nav …` immer über PowerShell.
- **`nav test` baut nicht selbst** — es führt nur die vorhandenen Test-Assemblies aus. Vorher
  `nav build` (bzw. `dotnet build`), sonst läuft der Test gegen eine veraltete `Nav.Language.dll`.
- **net472:** ausschließlich `nav test` (gebündelter NUnit-Console-Runner unter
  `Build\nunit.consolerunner\`). **`dotnet test -f net472` läuft ins Leere (0 Tests)** — der
  VSTest-Adapter (`Microsoft.NET.Test.Sdk`/`NUnit3TestAdapter`) ist in der Test-`.csproj` bewusst nur
  für net10.0 referenziert. Ein Hand-Aufruf des Runners bräuchte den **flachen** Pfad
  `Nav.Language.Tests\bin\Debug\Nav.Language.Tests.dll` (net472 hat `AppendTargetFrameworkToOutputPath=false`,
  also keinen TFM-Unterordner) — aber `nav test` macht genau das richtig, daher immer `nav test`.
- **.NET 10:** `dotnet test Nav.Language.Tests\Nav.Language.Tests.csproj -f net10.0` (baut bei Bedarf
  selbst; `--no-build` nur als Beschleunigung, wenn vorher schon gebaut wurde). `--filter` funktioniert
  hier (VSTest-Adapter vorhanden), z.B. `--filter "FullyQualifiedName~Completion"`.
- `Nav.Language.Tests` ist multi-target (`net472;net10.0`) — neue Engine-Tests müssen auf **beiden**
  TFMs grün sein. Test-Framework ist **NUnit**.
- LSP-Features zusätzlich gern per stdio-Smoke gegen die laufende `nav.lsp` verifizieren.

### LSP-Server lokal (Debug)

- Bauen: `dotnet build Nav.Language.Lsp\Nav.Language.Lsp.csproj -c Debug` →
  `Nav.Language.Lsp\bin\Debug\net10.0\nav.lsp.dll`.
- Starten (framework-dependent): `dotnet Nav.Language.Lsp\bin\Debug\net10.0\nav.lsp.dll`.
- VS-Code-Client (`vscode-nav-lsp`): `npm install`, `npm run esbuild`, Ordner in VS Code öffnen → F5.
  Bündelung via **esbuild** zu `dist/extension.js` (`node_modules` NICHT ins VSIX). Solange der
  Dev-Host läuft, ist die Server-DLL gesperrt → vor Server-Rebuild den Host schließen.

## Arbeitsweise / Workflow

- **Große Aufgaben nach Möglichkeit in mehrere überschaubare Steps zerlegen** und sie nacheinander
  abarbeiten — statt einen großen Wurf auf einmal.
- **Nach jedem Step:** erst ein **Code-Review + Check** (Build/Tests), dann unaufgefordert ein
  Commit-Vorschlag nach [Commit-Messages](#commit-messages) — als Text, nicht als Aktion. Das gilt
  nach **jedem** abgeschlossenen Step und jeder abgeschlossenen Änderung, nicht nur in Plänen.
- **Niemals selbst einchecken/committen.** Den eigentlichen Commit macht ausschließlich der Nutzer
  (nach Review + Check). Die gelieferte Commit-Message ist genau dafür da.
  **Ausnahme:** Ein vom Nutzer gestartetes `/plan-autorun` ist die Commit-Anordnung für die Dauer des
  Laufs — ein Commit je Paket, dazu nach ausdrücklichem Go des Nutzers ein Plan-Nachtrag-Commit vor
  dem ersten Paket, `git add` nur mit einzeln genannten Pfaden, kein Push/amend; Grenzen im
  Skill, sie endet mit dem Abschlussbericht. `/plan-autorun` läuft **nie auf `master`**, sondern in
  einem Worktree-Branch, angelegt mit `nav newbranch <name>`.
- **Projektwissen gehört ins Repo, nie ins Auto-Memory.** Stand, Entscheidungen samt Begründung,
  Fallen und offene Punkte werden im Repo festgehalten: Stand/Plan in Arbeitsdokumenten unter `doc/`
  (Pläne unter `doc/plans/`), offene Punkte in `doc/nav-backlog.md`, dauerhafte Fallen/Konventionen im
  passenden Referenzdokument oder hier in CLAUDE.md — versioniert, in jedem Worktree und jeder Session
  gültig und ohne jede Session voll zu laden. Das Memory hält nur Persönliches/Arbeitsvorlieben des
  Nutzers, die nicht ins Repo gehören.

### Commit-Messages

Form, Inhalt und Abgrenzung des Commit-Texts stehen vollständig hier. Skills, die einen
Commit-Vorschlag erzeugen (`checkin-comment`, die Plan-Skills), verweisen auf diesen Abschnitt und
ergänzen höchstens, welcher Diff gemeint ist — ein unaufgefordert angebotener und ein per Skill
erzeugter Vorschlag sind derselbe Text.

**Form.** Deutsch, Conventional-Commit-Stil: `typ(Scope): Beschreibung`, z.B.
`fix(BuildTasks): Nav-Target ohne .nav-Dateien inkrementell überspringen`,
`docs(skills): plan-close zum Abschließen und Archivieren von Plänen` oder
`docs: Projektwissen aus dem Auto-Memory ins Repo überführen`. Scope ist das Projekt bzw. der
Bereich (`BuildTasks`, `Lsp`, `Mcp`, `Cli`, `Extension`, `CodeGen`, `skills`, `plans` …); bei
Querschnittsänderungen entfällt er. Die Betreffzeile bleibt unter 72 Zeichen und endet ohne Punkt;
ein Body folgt nach einer Leerzeile, auf 72 Zeichen umgebrochen.

**Inhalt und Umfang.** Die Betreffzeile trägt die Änderung. Ein Body kommt nur dazu, wenn der Diff
das *Warum* nicht zeigt — dann höchstens drei bis sechs Zeilen. Das gilt für den Abschluss-Commit
eines ganzen Vorhabens genauso wie für einen Zwischenstand: Der Diff wird größer, der Text nicht.

- **Rein gehört:** der Auslöser; eine verworfene Alternative samt Grund; eine Konvention, die der
  Commit setzt oder befolgt.
- **Raus bleibt:** was der Diff selbst zeigt (Anzahlen, Umbenennungen, Dateilisten), das Vorgehen
  („zuerst …, dann fiel auf …") und jede Nacherzählung des geänderten Inhalts. Verweise auf Plan,
  Paket oder Step sind nicht nötig.

**Abgrenzung durch Marker.** Ein vorgeschlagener Commit-Text steht immer zwischen zwei Markerzeilen,
damit Anfang und Ende unmissverständlich sind:

```
---BEGIN COMMIT MESSAGE---
typ(Scope): Betreffzeile

Fließtext des Body.
---END COMMIT MESSAGE---
```

- Die Marker stehen **allein auf ihrer Zeile**, exakt in dieser Schreibweise, und werden nie
  eingerückt oder umformuliert.
- **Zwischen den Markern steht ausschließlich die Commit-Message** — keine einleitenden Sätze, keine
  Meta-Kommentare wie „optional", keine Alternativvorschläge in Klammern.
- Der Vorschlag ist der **letzte Block der Antwort**. Offene Punkte, Rückfragen und die
  `Weiter:`-Zeile kommen davor, nie dahinter.
- Ein Marker-Paar je Commit. Stehen mehrere Commits an, gehört jeder in einen eigenen Block mit
  einer erklärenden Zeile davor.

### Arbeitsdokumente (Pläne)

Ein Vorhaben mit mehreren Paketen durchläuft `/plan-create` → (automatisch) `/plan-review` →
`/plan-step` je Paket oder `/plan-autorun` → manuelle Abnahme (Korpus, VS, VS Code; gesammelt im
Abschlussbericht bzw. Journal, bei vielen Punkten mit `/plan-checklist` als abhakbare Liste, ebenso
viele offene Fragen) → `/plan-close` (prüft den Abschluss samt `nav build`/`nav test` und
ReSharper-Inspektion der geänderten Dateien, trägt die Commit-Hashes nach, überführt Restposten ins
Backlog und archiviert). Ablage: `doc/plans/<Thema>-Plan.md` mit Journal
`doc/plans/<Thema>-Journal.md`, fertig per `git mv` nach `doc/plans/archive/`; in `doc/nav-backlog.md`
steht ein laufender Plan nur mit einer Zeile + Verweis. Sind vorab größere Weichen offen, ist `grill-me`
die Vorstufe. Jeder Schritt endet mit einer Zeile **`Weiter:`** — der nächste Aufruf, fertig zum
Einfügen, ggf. mit `/clear` — vor dem Commit-Vorschlag nach [Commit-Messages](#commit-messages)
(letzter Block). Details stehen in den Skills.

## Konventionen

- **Explizite Regel schlägt Nachbarcode:** Regelt diese Datei einen Punkt ausdrücklich (z.B. Records
  ohne Primär-Konstruktor, Raw-Strings, Umlaute, UTF-8 mit BOM), gilt die Regel — auch wenn der
  umgebende Code sie verletzt; nicht an regelwidrigen Nachbarn ausrichten.
- **Versionierung:** Die Version wird **git-abgeleitet** (`git describe`) — es gibt kein
  `Version.props` mehr. Kern (3-teiliges SemVer, Pflicht für vsce + VS-VSIX-Manifest +
  AssemblyVersion): `Major.Minor.(Patch des letzten vX.Y.Z-Tags + Commits seit Tag)`. Major/Minor
  werden per Tag gesteuert (`nav incminor`/`incmajor` → `git tag vX.Y.0`), der Patch zählt automatisch;
  ein getaggter Commit ist exakt die Release-Version. Branch + Kurz-SHA landen nur in
  `AssemblyInformationalVersion`/CLI, nie im Kern. **Einzige Autorität ist das MSBuild-Target
  `ComputeGitVersion`** (`Build\Version.targets`, über `Directory.Build.props` in jedem Build-Pfad
  aktiv) — es rechnet die Version selbst aus git, in `nav build`/MSBuild.exe genauso wie in
  `dotnet build`/`dotnet publish`/VS-IDE. PowerShell rechnet **nichts** nach und reicht **kein**
  `-p:ProductVersion` durch; `Get-ProductVersion` liest die berechneten Werte nur per
  `dotnet msbuild … -getProperty` (für vsce-/VSIX-Dateinamen). Bei git-Ausfall fällt das Target
  robust auf `0.0.<Commit-Anzahl>` zurück (nur reine Zahlen, kein git-Fehlertext). Für SDK-Hosts
  ohne `GobalAssemblyInfo.cs` (LSP/MCP) speist `SetSdkVersionFromGit` die Werte in die
  SDK-Assembly-Info-Pipeline. Die `version` in `vscode-nav-lsp\package.json` bleibt Platzhalter
  (`0.0.0`). `AssemblyVersion` ist bewusst `Major.Minor.0.0` (stabile Binding-Identität); die volle
  Buildnummer steht in `AssemblyFileVersion`. Die `MyAssembly.{ProductVersion,…}`-Konstanten (von
  `GobalAssemblyInfo.cs` in Attribute gehoben und zur Laufzeit gelesen) erzeugt der Roslyn-Generator
  `Nav.AssemblyInfo.SourceGenerator` — Opt-in je Projekt mit `<UseAssemblyInfoGenerator>true</…>`
  (zentrales Wiring: `Build\SourceGenerators\SourceGenerator.targets` via `Directory.Build.targets`).
  Generator-Output ist pro Compilation, nie eine geteilte Projektverzeichnis-Datei → immun gegen die
  frühere VS-Design-Time-Falle. **Erzwungene Ausnahme** `Nav.Language.Extension2026` (legacy, non-SDK,
  WPF): Im WPF-Markup-Temp-Teilprojekt (`…_wpftmp.csproj`) laufen Quellgeneratoren **nicht** — mit dem
  Generator bräche der Build dort mit `CS0122` (empirisch verifiziert per kontrolliertem Differenz-Test).
  Deshalb schreibt hier `WriteMyAssemblyFile` (in `CustomBuild.targets`) `MyAssembly` als **physische**
  obj-Datei, die als `@(Compile)` auch ins wpftmp fließt. Das ist die unvermeidbare WPF-Ausnahme, **kein**
  Fallback — und **nicht** strukturell immun wie der Generator, sondern am Design-Time-Guard (+ funktionierendem
  git) hängend. Details: `doc/nav-versioning-status.md`.
- **Stdio-Protokoll-Hosts (LSP, MCP):** `stdout` ist **exklusiv** fürs JSON-RPC-Protokoll. Alle Logs
  MÜSSEN nach `stderr` — sonst zerstören sie die Protokoll-Frames.
- **URI-Fallstrick (Windows):** LSP-Clients prozent-kodieren den Laufwerks-Doppelpunkt
  (`file:///d%3A/...`). `System.Uri.LocalPath` liefert dafür einen kaputten Pfad. **Jeder** URI→Pfad
  am Rand MUSS `NavUri.ToFilePath` nutzen, NIE `rootUri.LocalPath` direkt.
- **`.nav`-Endung exakt prüfen** via `NavSolution.HasNavExtension` — Windows-`EnumerateFiles` matcht
  `*.nav` sonst auch `.navignore` (3-Zeichen-Endungs-Falle).
- `LangVersion` ist projektweit **14.0** (`Directory.Build.props`) — ursprünglich für Raw-String-Literale
  (C# 11) in den CodeBuilder-Codegen-Emittern eingeführt, inzwischen auch für spätere rein compiler-seitige
  Features (`field`-Keyword, Extension-Members); alle ohne BCL-Abhängigkeit, tragen auf
  netstandard2.0/net472/net10. Bewusst eine **explizite** Version statt `latest` (reproduzierbar über alle
  Toolchains + harter Stopp gegen versehentlich runtime-abhängige Features wie Inline-Arrays,
  `System.Threading.Lock`, ref-struct-Interfaces, first-class Spans). NuGet via Central Package Management
  (`Directory.Packages.props`, transitives Pinning aktiv).
- **Records nie mit Primär-Konstruktor:** Records (class wie struct) deklarieren ihre Daten als
  `public required T Name { get; init; }`-Properties und werden per Objekt-Initialisierer konstruiert —
  **keine** Positional-Records (`record Foo(int X, …)`). Auf netstandard2.0/net472 liefert
  `Build\GobalAssemblyInfo.cs` die nötigen `required`-Polyfills (`RequiredMemberAttribute`,
  `CompilerFeatureRequiredAttribute`, `SetsRequiredMembersAttribute`); ab .NET 7 sind sie in der
  Runtime eingebaut.
- **String-Properties bestmöglich non-null:** Wo „abwesend" und „leer" dasselbe bedeuten, liefert eine
  String-Property `string` (nie `null`) und normalisiert im Zweifel auf `String.Empty`. `null` bleibt nur,
  wenn es einen **eigenen, ausgewerteten Zustand** kodiert — dann sitzt der `""`-Fallback am
  DTO-/Serialisierungs-Rand, nicht im Domänenmodell (z.B. `Location.FilePath` bleibt bewusst `string?`).
  Erspart Konsumenten Null-Checks und umgeht die netstandard2.0-Falle, dass `String.IsNullOrEmpty` die
  Nullability nicht verengt (→ CS8602). Playbook-Regel 4a in `doc/nav-nullable-status.md`.
- **String-Literale: Raw-Strings (`"""…"""`) sind der Grundzustand — kein `@"…"`-Verbatim und
  **kein** einzeilig-escaptes `"…\r\n…"`.** Gilt für Produktiv- **und** Testcode. **Jeder mehrzeilige
  Inhalt** — insbesondere `.nav`-Fixtures und -Erwartungswerte, egal ob in `yield return`, als lokale
  Variable **oder direkt als Methodenargument** (`Format("…")`, `Render("…")`, `AssertFormat("…", "…")`)
  — wird als Raw-String geschrieben, nicht als einzeilige Kette mit `\r\n`/`\n`-Escapes. Den Raw-String
  sauber auf Code-Ebene einrücken; die schließende `"""`-Zeile entfernt die Basis-Einrückung, die
  *relative* Struktur des Inhalts bleibt erhalten. **Eine abschließende Datei-Newline** (das frühere
  `… """ + "\r\n"`) wird durch **eine Leerzeile vor dem schließenden `"""`** ausgedrückt — der Raw-String
  verschluckt die Newline direkt vor `"""`, die Leerzeile liefert sie zurück; kein `+ "\r\n"`-Anhang.
  Escaptes `"…"` **nur** dort, wo ein Raw-String klar schlechter liest, weil die *unsichtbare* Whitespace
  selbst der Prüfgegenstand ist: Trailing-Spaces (`task A   `), Tab- vs. Space-Einzug, An-/Abwesenheit der
  Final-Newline, gezählte Leerzeilen am Dateiende, ein eingebettetes BOM (`﻿`) — sowie kurze
  Pfad-Fragmente mit Backslash (`@"V2\"`). Solche Ausnahmen **mit einem Kommentar begründen**, damit sie
  nicht versehentlich „aufgeräumt" werden (Muster: `Nav.Language.Tests\Formatting\NavFormattingServiceTests.cs`).
- **Codegen-Emitter (CodeBuilder): zusammenhängende Blöcke als *einen* Raw-String schreiben, nicht als
  Folge von `cb.Write`/`cb.WriteLine`.** Mehrere aufeinanderfolgende Schreibaufrufe mit
  statischem/interpoliertem Text — inkl. per `cb.Indent()` gestaffelter Zeilen — zu einem
  `$"""…"""`-Block zusammenfassen. Der `CodeBuilder` rückt **jede** Zeile neu auf die aktuelle Stufe ein,
  daher trägt die *relative* Einrückung im Raw-String direkt in die Ausgabe (führende Leerzeichen einer
  Zeile bleiben als Zusatz-Einzug erhalten). Enthält der **erzeugte** Code literale `{ }` (z.B. ein
  Inline-Konstruktorrumpf), `$$"""…"""` nutzen (Interpolation `{{…}}`, Klammer bleibt einfach). Einen
  Block-Rumpf via `cb.Write` (ohne abschließenden Umbruch) schreiben — `Block()` setzt den Umbruch vor
  dem `}` selbst. Ergebnis ist byte-identisch; über die Regression-Snapshots (`nav snapshot`)
  abgesichert.
