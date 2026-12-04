---
name: plan-create
description: Aus einer Diskussions- oder Recherche-Sitzung oder aus einem bestehenden Konzept-Dokument unter `doc/` einen Plan `doc/plans/<Thema>-Plan.md` im Format von `plan-step` machen — Ziel, Festlegungen mit Gründen und Verworfenem, Bindungen an den Bestand, offene Weichen mit Vorschlag, commit-große Pakete mit prüfbaren Fertig-Kriterien, Paket N — Nachlese —, ihn in `.slnx` und Backlog einhängen und ohne Rückfrage von einem Subagenten mit frischem Blick prüfen lassen; beim Nutzer kommen nur die verbleibenden Fragen an. Verwenden, wenn die Vorarbeit fertig ist und gebaut werden soll, auch in einer frischen Sitzung („Plan anlegen“, „mach daraus einen Plan“, „Handoff“, „für neue Session vorbereiten“, „Kontext ist voll“, „nächsten Schritt in neuer Session starten“, „überführ das Konzept in einen Plan“).
---

# Einen Plan anlegen

Die Vorarbeit ist teuer, der Kontext auch. Dieser Skill überführt das Ergebnis einer Diskussions-
oder Recherche-Sitzung, oder ein Konzept-Dokument unter `doc/`, in einen Plan, mit dem eine Sitzung
ohne Vorgeschichte sofort Paket 1 baut. Format, Abnahmearten und Entscheidungsregeln stehen in
`plan-step`; dieser Skill wiederholt sie nicht, er wendet sie an.

Der Plan ist gelungen, wenn `plan-step` bei Paket 1 **keine Frage stellen muss**, die nicht als
Weiche im Plan steht.

## Aufruf

```
/plan-create <Thema>                 → Plan aus dieser Sitzung
/plan-create <Thema> doc/<Konzept>.md  → Plan aus einem bestehenden Konzept-Dokument
```

Ist das Thema nicht genannt und aus dem Gespräch nicht eindeutig: fragen. Der Dateiname folgt dem
Thema (`doc/plans/<Thema>-Plan.md`, z.B. `Activity-Diagramm-Plan.md`).

## 1. Bestandsaufnahme statt Gedächtnis

**Nichts aus dem Kopf schreiben, was der Code beantwortet.** Vor dem Schreiben:

- `git status --short`, `git log --oneline -5`, aktueller Branch. Uncommittete Änderungen, die zum
  Vorhaben gehören, benennt der Plan; die übrigen nicht.
- Gibt es zum Thema schon einen Plan unter `doc/plans/` oder ein Konzept-Dokument unter `doc/`
  (Verweis in `doc/nav-backlog.md`, Abschnitt *Laufende/geplante Vorhaben*)? Einen bestehenden Plan
  fortschreiben, keinen zweiten anlegen. Ein Konzept-Dokument ist Lesestoff und Quelle.
- Jede `Datei:Zeile`, jeden Typ- und Methodennamen, der in den Plan soll, einmal nachschlagen. Eine
  falsche Zeilenangabe kostet die bauende Sitzung mehr, als sie spart.
- Verwender zählen (`git grep`), nicht schätzen, wo der Plan etwas ändert oder ersetzt.
- `doc/Glossar.md` für die Wörter des Plans.

## 2. Den Plan schreiben

`doc/plans/<Thema>-Plan.md`, deutsch, echte Umlaute, UTF-8 mit BOM. Aufbau nach `plan-step`
(*Aufbau eines Plans*), in dieser Reihenfolge:

- **Ziel** — was am Ende gilt, in zwei, drei Sätzen. Das Ergebnis, nicht der Weg.
- **Festlegungen** — gelten für alle Pakete. Je Festlegung: **was** gilt, **warum**, und was **nicht
  gewählt** wurde, mit Grund. Ohne das Warum schlägt die nächste Sitzung die Alternative erneut vor.
  Das ist der eigentliche Wert der Vorarbeit.
- **Bindungen an den Bestand** — verifizierte Fakten mit `Datei:Zeile`: Einstiegspunkte, Muster,
  denen das Vorhaben folgt, gemessene Zahlen, als tot bewiesener Code. Vermutungen stehen getrennt
  und heißen so („Vermutung: …, prüfen in Paket 2“).
- **Fallen** — was in der Vorarbeit schon einmal schiefging (Multi-Target, Kodierung, Build-Eigenheiten,
  Reihenfolge). Was schon in `CLAUDE.md` oder `doc/Development.md` steht, verlinken statt kopieren.
- **Offene Weichen** — Kennung `W1`, `W2` …, je: die Frage in einem Satz, die Möglichkeiten (höchstens
  drei), ein **Vorschlag mit Grund** und welches Paket an der Antwort hängt. Was eine
  Entscheidungsregel aus `plan-step` klärt, ist keine Weiche und kommt nicht hierher.
- **Pakete** `## 1 — <Titel>`, `## 2 — …` mit *Umfang*, *Bindungen*, *Soll*, *Fertig, wenn* nach
  `plan-step`.
- **N — Nachlese** — leer angelegt, nach dem letzten Bau-Paket, mit dem festen Fertig-Kriterium aus
  `plan-step` (*Das Paket N — Nachlese*); die Zeilen schreiben erst die Pakete beim Bauen.
- **Doku-Paket**, falls das Vorhaben Dokumente falsch macht oder neue braucht (`CLAUDE.md`,
  `doc/Features.md`, `doc/Errors.md`, Statusdokumente der Hosts): als letztes Paket nach N.

Kein Journal anlegen; das legt das erste Paket an (`plan-step`, *Ablage*).

### Pakete schneiden

- **Ein Paket = eine Sitzung = ein Commit.** Nach jedem Paket ist das Repo baubar und die Tests sind
  grün; kein Zwischenstand bleibt halb liegen.
- **Umfang nennt Dateien**, angelegt oder geändert, mit Pfad. Ein Paket mit „und“ im Titel oder zwei
  Fertig-Kriterien, die nichts miteinander zu tun haben, sind zwei Pakete. Zwei Pakete, die dieselben
  Zeilen oder denselben Beleg teilen, sind eins.
- **Bindungen** aussprechen, nicht nur meinen. Hängt ein Paket am **Ergebnis** einer Prüfung der
  Arten Korpus, VS oder VS Code, steht das als Bindung da.
- **Engine-first (R1):** Kern in `Nav.Language`, Host-Übersetzung danach; beide Hosts (VS-Extension
  und LSP/MCP) bedenken, auch wenn nur einer bestellt ist — dann steht der andere als bewusst
  ausgelassen in den Festlegungen.
- **Vom Ziel rückwärts** gegen die blinden Flecken prüfen, die `plan-review` (Achse A) aufzählt:
  Rückbau, Verwender, Registrierung, Codegen und Snapshots, Grammatik-Export, Tests auf beiden TFMs,
  Doku.

### Fertig-Kriterien

- Einzelne Aussagen über das **Ergebnis**, nicht über die Tätigkeit („`X` ist umgebaut“ ist keins).
- Jede mit ihrer **Abnahmeart** aus `plan-step` (*Repo*, *Snapshot*, *Smoke*, *Korpus*, *VS*,
  *VS Code*), und wo möglich maschinell belegbar: welcher Befehl, welches Ergebnis
  (`dotnet test … -f net10.0 --filter "FullyQualifiedName~X"` grün, `nav test` grün, `git grep X` leer).
- Was vom Verhalten im Editor spricht, ist *VS* oder *VS Code* und nennt, was zu öffnen, zu tippen und
  anzusehen ist. „Build grün“ belegt das nicht.
- Ändert sich erzeugter C#-Code, sagt das Kriterium, welcher Snapshot-Diff erwartet wird; ändert er
  sich nicht, steht „`RegressionTests` grün, kein Snapshot-Diff“ da.

## 3. Einhängen

- **`.slnx`:** Plan in `Nav.Language.Extensions.slnx`, Solution-Ordner `/doc/plans/`. Fehlt der
  Ordner, nach dem Muster der bestehenden `/doc/`-Einträge anlegen, direkt hinter `/doc/`:

  ```xml
  <Folder Name="/doc/plans/">
    <File Path="doc/plans/<Thema>-Plan.md" />
  </Folder>
  ```

- **Backlog:** in `doc/nav-backlog.md`, Abschnitt *Laufende/geplante Vorhaben*, eine Zeile mit
  Verweis: `- **<Vorhaben>** (<ein Halbsatz>) — [<Thema>-Plan.md](plans/<Thema>-Plan.md)`. Stand das
  Vorhaben dort schon mit einem Konzept-Dokument, die Zeile umbiegen statt eine zweite anzulegen.
- **Konzept-Dokument:** Wurde ein Dokument aus `doc/` in den Plan überführt, den Nutzer fragen, ob es
  per `git mv` nach `doc/archive/` wandert (samt `.slnx`-Eintrag im Ordner `/doc/archive/`) oder als
  Referenz bleibt. Diese Frage gehört zu den Fragen am Ende, sie hält den Ablauf nicht an.

## 4. Selbstprüfung

Den Plan mit den Augen einer Sitzung lesen, die **nichts** weiß:

- Kann Paket 1 beginnen, ohne eine Datei zu öffnen, die der Plan nicht nennt?
- Hat jede Festlegung ihr Warum und ihr Verworfenes?
- Steht ein Verweis da, der nur aus dem Gespräch auflösbar ist („wie besprochen“, „das Problem von
  vorhin“)? Auflösen.
- Sind Vermutungen als solche markiert?
- Hat jedes Paket *Umfang*, *Bindungen*, *Soll* und *Fertig, wenn* mit Abnahmeart?
- Verweist der Plan auf Code-Kommentare, die Pakete oder Steps nennen sollen? Das verbietet `CLAUDE.md`.

## 5. Review mit frischem Blick — ohne Rückfrage

Sobald Plan, `.slnx`- und Backlog-Eintrag geschrieben sind, startet die Sitzung **ohne Rückfrage**
einen Subagenten (`general-purpose`). Er kennt den Plan nur aus dem Repo; deshalb bekommt er keine
Zusammenfassung, keine Begründung und keine eigene Einschätzung mit, sondern nur den Auftrag:

```
Lies .claude/skills/plan-review/SKILL.md ganz und führe den Skill für doc/plans/<Thema>-Plan.md
im Modus „nur Prüfung“ aus: Bericht nach dem Abschnitt „Bericht im Modus nur Prüfung“, nichts
ändern, nichts committen. Repo: <Pfad>, Branch <Branch>; der Plan ist neu und noch nicht committet.
```

Danach arbeitet die Hauptsession den Bericht nach `plan-review` ein (*Sortieren*, *Einarbeiten*):
Geklärtes in den Plan, Vorschläge und Fragen sammeln. Das Review kann irren — jeden Befund am Code
nachschlagen, bevor er in den Plan geht. Beim Nutzer kommt nur an, was als Vorschlag oder Frage
übrig bleibt, zusammen mit den offenen Weichen `W…` des Plans.

## 6. Abschluss

Kein Memory-Eintrag: Projektwissen steht im Plan (`CLAUDE.md`, *Arbeitsweise*).

Bericht, knapp:

1. **Plan:** Pfad, Pakete in je einer Zeile, offene Weichen.
2. **Review eingearbeitet:** je Befund ein Satz mit Beleg; gegenstandslose mit Grund.
3. **Fragen** nach `plan-review` (*Fragen stellen*), nummeriert; dazu die Archiv-Frage eines
   überführten Konzept-Dokuments. Ab etwa acht Fragen anbieten, sie mit
   `/plan-checklist doc/plans/<Thema>-Plan.md fragen` als abhakbare Liste aufzubereiten.
4. **Urteil** nach `plan-review`: baubar und autorun-fähig, baubar mit `plan-step`, oder nicht baubar.
5. **Weiter:** sind Fragen offen, die Antworten mit Kennungen: `/plan-review doc/plans/<Thema>-Plan.md
   <Antworten>`. Sonst nach dem Commit `/plan-step doc/plans/<Thema>-Plan.md 1` in einer frischen
   Sitzung (`/clear`), oder `/plan-autorun doc/plans/<Thema>-Plan.md` in einem Worktree-Branch
   (`nav newbranch <name>`, nie auf `master`).
6. **Commit-Vorschlag** als letzter Block nach `CLAUDE.md` → Commit-Messages: Plan, `.slnx`
   und Backlog in einem Commit, z.B. `docs(plans): <Thema>-Plan angelegt`. Nicht selbst committen.

## Was nicht in den Plan gehört

Gesprächsverlauf, verworfene Zwischenstände ohne Lehre, Wiederholungen aus `CLAUDE.md` oder
`plan-step`, Review-Kennungen (`B1`, `L2`) und Einzelheiten, die eine Entscheidungsregel ohnehin
klärt — sie machen den Plan länger und geben dem nächsten Review neue Stellen zum Prüfen.
