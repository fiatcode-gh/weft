# weft

Bubble Tea TUI for a daily-journal-driven markdown knowledge base — browse,
search, and edit a local graph of `.md` pages and journals, laid out by
`.weft/config.toml` (default: the Logseq layout), linked by
`[[wiki-links]]`. Recency-sorted
picker (with page-creation), ripgrep-backed search, backlinks, TODO dashboard.
Within weft, graph files are written only through `internal/edit/`: the in-app
editor (`e`) saves the displayed
buffer on `Ctrl+S` (the save compares the disk to the content the editor opened
or last saved, by content; it three-way-merges non-overlapping changes using the
pure `internal/merge`, otherwise shows an overwrite/reload/keep-editing prompt;
linkify refuses to write a file that changed under it) and creates a page's file lazily on first save; `E` hands the
file to `$EDITOR`. File creation for a new page is deferred until save, so
opening then discarding never touches disk; a new journal's editor buffer starts from the `Journal Template` page. The editor edits an `internal/buffer/` `Buffer` (lines plus their own `\n`/`\r\n` terminators, so any file round-trips byte-for-byte; no size or content refusal) with undo/redo, selection, find/replace and the markdown structure ops. It is painted from source by `internal/render`'s source-row files in the colours of `render.Theme`, the one style definition the read view shares (so `WEFT_STYLE` and `NO_COLOR` apply to both), and shows the real terminal cursor. While editing, typing `[[` opens a
live fuzzy completion list of page names (`↑`/`↓` to choose, `Enter`/`Tab` to
insert `[[Page Name]]`, `Esc` to dismiss); an unmatched name offers a create row
that inserts a link to the not-yet-created page without writing to disk.
Typing `#` plus a letter at a tag start opens the same completion list, inserting `#name` (or `#[[Name]]`).
Enter continues a `- ` bullet at the same indent (empty bullet ends the list);
`Ctrl+T` cycles the current bullet's marker (any open marker → DONE → plain → TODO, keeping `[#A]`);
`Alt+S` / `Alt+E` set the scheduled / deadline date and `Alt+P` cycles the priority;
`Tab` / `Shift+Tab` indent / de-indent a bullet with its children; `Alt+↑/↓` move it.
The editor has two looks: live preview (default; `internal/views/editor_live.go`) and source, switched with `Ctrl+R`. The App owns the choice per run (`editorSource`). The editor opens with the cursor on the source line behind the read view's cursor row on the same screen row; `Esc` returns the same way.
An opt-in vim mode (`editor = "vim"` in the user config; `internal/views/editor_vim*.go`, state in `vimState`, nil when modeless) sits on the same buffer: vim keys call the buffer's pure motion and object functions, insert mode and the weft chords go through `editKey`, the same handler the modeless editor uses, and saving and leaving stay `EditorResult`. See `docs/decisions/vim-mode.md`.

Press `S` to sync the graph to git — commit local changes, `pull --rebase`,
then push — run asynchronously off the UI thread with the outcome in the status
bar (`⟳ syncing…` → `✓ synced`, or `✗ <stage> failed — see weft.log`, with the
status-bar hint showing the resolved absolute path under the user cache dir). A `●` in
the status bar flags an unsynced graph (uncommitted changes or unpushed
commits). `internal/sync/` is the project's second deliberate disk-mutating
surface, alongside `internal/edit/`; it shells out to the system `git` and bails
to the shell on conflicts rather than resolving them in the alt-screen.

weft polls the graph every 2 s for outside changes (`graph.ScanSignature`: the index walk's rules, stat only) and rebuilds through the normal async reindex. Polling is read-only.

## Commands

```bash
go build ./cmd/weft                                     # build binary at ./weft
go test ./...                                           # full test suite
go test ./internal/views -run TestPickerFiltersOnQuery  # single test
go test ./... -update                                   # regenerate teatest goldens
go vet ./...                                            # vet
go run ./cmd/weft --graph testdata/fixture-graph        # run against fixture
./weft -version                                         # print version and exit
```

Run `go vet ./... && go test ./...` before every commit — both must pass.

`teatest.RequireEqualOutput` compares against `internal/views/testdata/*.golden`. After
an intentional UI change, run with `-update` and visually diff the golden before staging.

## Layout

- `cmd/weft/` — entry point, flag/env wiring, ripgrep preflight, Bubble Tea boot.
  `programOptions` sets the colour profile (`render.ColorProfile`) and writes through
  `quietStdout`, which drops the terminal probes and keyboard-protocol switches Bubble
  Tea v2 sends on its own, so weft sends no queries and keeps the terminal's normal key
  encoding. It does pass the mouse mode switches (SGR 1002/1006), which are not queries.
  `resolveGraph` picks the graph: `--graph` > `$WEFT_GRAPH` > the user config's `graph`; it reads the config only when both of the others are empty, and `graphChoice` carries the source so errors name it. `weft doctor` is dispatched before resolution; `runDoctor` resolves its own graph (its flag, the global flag, env, then the config key) and never prompts. First run is `firstrun.go` (`pickGraph`, `firstRun`): the prompt runs only when no graph is set and stdin and stdout are terminals (`x/term`). `main` then loads the user config (`loadUserConfig`) after the layout and passes the editor choice to `App.SetVimEditor`.
  `crash.go` holds `reporter`: the consent check (`crash_reports` in the user config), muting during `weft doctor` and first run, `runUI` (runs the app under `crash.Guard`, sends after the terminal is restored) and `recoverMain` (a panic outside the UI, exits 2). `crashDSN` is empty by default and set only by the release ldflags; empty means no question and no report.
- `internal/layout/` — the one layout definition: config load and validation (`.weft/config.toml`), the journal filename pattern, and page placement (new pages and `RenameRel` for rename). Used by `graph`, `views`, `doctor` and `cmd/weft`. `Layout`'s zero value is invalid; use `layout.Default()` or `layout.Load`.
- `internal/userconfig/` — the user's own `$XDG_CONFIG_HOME/weft/config.toml` (`Path`, `Load`; three keys, `editor`, `graph` and `crash_reports`). Optional. `Load` returns the `edit.Snapshot` it parsed. `SaveFirstRun` is the one write: it appends the `graph` line and, in release builds, the `crash_reports` line, content-guarded through `internal/edit`, and only first run uses it. Read by `cmd/weft` (`weft doctor` only to find the graph); a bad file stops weft with exit 2.
- `internal/crash/` — the one network surface. `Capture` turns a recovered panic into a `Report`, `Guard` wraps the root Bubble Tea model so a panic in `Init`, `Update`, `View` or a command is recorded, and `Send` posts one Sentry envelope (2 s limit). Only release builds with `crash_reports = true` send. No SDK; the event fields are an allow-list (see `docs/decisions/crash-reports.md`).
- `internal/graph/` — recursive filesystem walk, page parsing (wiki links and tags; `tag.go` is the one tag definition every consumer uses), name resolution, index. `task.go`/`taskdate.go`/`agenda.go` are the one task grammar (markers, priorities, stamps, ownership, agenda) every consumer calls; `logbook.go` holds the LOGBOOK regexes and `QueryOrEmbedRe`; `heading.go` is the one heading definition (`Headings`, `HeadingKey`) and `ResolveLink` in `resolve.go` the one heading-link rule. `tree.go` (`PageTree`) groups non-journal pages by folder and namespace for the tree view. `signature.go` (`Signature`, `ScanSignature`) is the stat-only fingerprint of the index walk (`walkGraph`, the one walk definition) that live reload compares. `resolve.go` and `names.go` also hold name resolution (exact, case-folded, path), the clash winner, and each page's `Key`.
- `internal/render/` — Glamour-based page rendering (wiki-link styling, hanging-indent,
  workflow-marker colouring, `:LOGBOOK:` stripping). Has a `Warmup()` paid before the
  TUI takes the screen to avoid chroma init flicker. `theme.go` is the shared
  `Theme`; `source*.go` scan, wrap and paint raw source lines for the editor
  (`SourceLines`, `Scanner`, `Geometry`, `Painter`, `DrawRow`); `outline.go`
  (`Outline`) lists the foldable headings and list items; `preview.go`,
  `preview_chunk.go`, `preview_rows.go` render a page in chunks through the read
  view's pipeline (byte-identical to the full render) and attribute rows to source
  lines and reveal units (`Preview`); `rowstyle.go` highlights find matches on rendered
  rows (revealed rows are painted by the editor's source painter). `ColorProfile`
  (NO_COLOR → `Ascii`: colours dropped, attributes kept; `TERM=dumb` → `NoTTY`;
  any colour terminal → TrueColor); Glamour v2 hyperlinks are stripped.
- `internal/buffer/` — the editor's text model (lines + terminators, cursor,
  selection, undo/redo, find/replace, markdown structure ops). No UI imports.
- `internal/edit/` — one of two deliberate disk-mutating surfaces (with
  `internal/sync/`). Resolves
  `$VISUAL` / `$EDITOR` / `vi`, snapshots file mtime, and exposes
  `Resolve` / `EnsureFile` / `ReadSnapshot` / `WriteFileIfUnchanged` / `CheckRenameDest` / `RenameIfUnchanged` / `SnapshotMtime`.
  Every replacing write is content-guarded: `writeFile` is unexported. Invoked by the in-app editor (`e`, saves on `Ctrl+S`), by task done/undo in the todos and agenda overlays, by linkify in the backlinks panel, by capture (`c`, one guarded append to today's journal), by template journal creation (`.`, `E`, capture), by page rename (`F2`, guarded rewrites of linking files then one guarded rename), by the first-run user-config save (`userconfig.SaveFirstRun`), and by `App.editCurrent` for `$EDITOR` handoff (`E`).
- `internal/merge/` — pure git-style three-way line merge (adjacent changes
  conflict; both sides inserting at the same spot keeps mine then theirs) used by
  the editor save. No disk access.
- `internal/sync/` — git orchestration over `os/exec` (no `go-git`); the second
  deliberate disk-mutating surface. `Run` does commit → `pull --rebase` → push
  for the `S` keybind (async, reported via a status-bar hint, failure output
  appended to `weft.log` under the user cache dir, per `internal/views/logpath.go`);
  the read-only `Status` reports whether the work tree
  is dirty or ahead of upstream, driving the status-bar `●` indicator. Both run git
  through `newGitRunner` (`git.go`): per-call timeout that kills git's whole process
  group, `GIT_TERMINAL_PROMPT=0`, ssh `BatchMode=yes` unless the user set
  `GIT_SSH_COMMAND`/`GIT_SSH`/`core.sshCommand`, no controlling terminal on unix, and
  `--no-optional-locks` on status so the user's own git commands never hit `index.lock`. Never
  edits a conflicted tree — conflicts bail to the shell.
- `internal/views/` — Bubble Tea models: `app` (root), `page`, `picker`, `search`,
  `backlinks`, `todos`, `agenda`, `calendar`, `onthisday`, `tree`, `sidebar`, `capture`, `help`, `palette`, `editor` (in-app markdown editor). `sidebar.go` is the left sidebar (`1`-`5`, `|`): it hosts one instance of the tree, linked-only backlinks, todos, agenda and calendar panels, owns the page-width split (`pageWidth`), routes keys while focused (after overlays, before the action table), and refreshes its panels after every index change and page change through the `App.Update` wrapper (`syncSidebar`). `actions.go` is the read-view action table (`readActions`): each key's action, its help row and whether the palette (`palette.go`, `:`) lists it; a new read-view key is a table entry, never a case in `App.Update` (`TestReadViewKeysOnlyThroughTable`, `TestActionsHaveHelpRows` enforce it). Mouse messages are a case in `App.update` that only calls `mouse.go`; list panels take their window from `listBox.window`/`groupWindow`. Editor, prompt and panel keys stay in their own `Update` and the hand-written `editorHelp`/`findHelp` groups. `mouse.go` handles mouse messages: one funnel in key-routing order, every effect through the key's code path; list hit-testing goes through `rowMap` on `listBox`; keys reach list panels through `sendKey`, which drops a click's window anchor. `editor_mouse.go` is the editor's click and wheel. `reload.go` is live reload: the 2 s poll tick (`App.pollTick`, injected in tests), change detection against `diskSig`, and the editor refresh. The backlinks
  view (`b`) shows two sections: linked references (`[[…]]` links and tags) then unlinked
  references (bare-text mentions not yet wiki-linked); read-only, `enter` jumps to the
  mention's page and lands on the reference: linked backlinks focus the back-reference
  link (cursor + scroll), unlinked references highlight the mention and scroll it into view.
  `page.go` owns the row cursor and draws only the window rows; `fold.go` holds the session fold store (`foldStore` on `App`, keyed by page path, never written to disk) and the `Tab`/`z` handlers. `rename.go` is the page rename engine (plan, ordered guarded writes, history and fold remap) and `rename_view.go` its prompt and preview/stopped panel (`F2`). `tree.go` is the page tree (`F`); its expanded groups live in `treeOpen` on `App`, session-only like `foldStore`.

## External deps

- **ripgrep (`rg`)** must be on PATH. `cmd/weft/main.go` exits 2 if missing.
- Go 1.26+ (see `go.mod`).

## Testing

- Tests use the checked-in `testdata/fixture-graph/` (default layout) and `testdata/obsidian-vault/` (its own `.weft/config.toml`). **Never point tests at the
  real graph** (`~/Documents/fiat-codex`) — it's mutable and will make tests flaky.
- View tests use `teatest` (`github.com/charmbracelet/x/exp/teatest/v2`) for golden-ish frame
  assertions; golden files live under `internal/views/testdata/`.
- Lip Gloss v2 always emits ANSI. View tests read rendered output through
  `plain()`/`appText()` (`internal/views/helpers_test.go`); `quietTerm` sets
  `NO_COLOR=1` only so Glamour uses the `notty` layout the goldens were recorded
  with. Tests that assert styling read raw output.
- Tests that depend on the Glamour style re-exec in a fresh process
  (`inFreshProcess`): Glamour registers its chroma style once per process.
- Timing tests scale their limits with `raceFactor` (`-race` is slower), except `TestEditorSpeed10000`: its bounds are ratios to a reference timed in the same run (separate tables for race and non-race), so a slow machine stretches both.
- Tests in `cmd/weft` that re-exec the binary drop `WEFT_GRAPH` from the environment and use a temp `HOME` and `XDG_CONFIG_HOME`, so they never read the real user config or graph.
- Under `NO_COLOR` styling keeps attributes (`Ascii` profile), so a test that
  asserts "no styling" must convert with the `NoTTY` profile explicitly. Run the
  suite both with and without `NO_COLOR` set: `go test ./... -count=1` and
  `NO_COLOR=1 go test ./... -count=1`.
- The live-preview differential and sweep tests are exhaustive. Under `-race`, which
  slows each case by an order of magnitude, they sample their corpora instead
  (`sampleStride` 17 and `invalidateStride` 7 in `internal/render`; `sweepStride`
  16 in `internal/views`; without `-race` all three are 1, set in the
  `race_off_test.go` files, and `raceDetector` is in `internal/views/race_on_test.go`),
  so the race suite fits CI. The views suite also
  runs in source mode through a child process with `WEFT_TEST_EDITOR_SOURCE`
  set (`TestSuiteInSourceMode`); it is skipped under `-race` and CI runs it in the
  non-race `go test ./...` step.
- Crash tests in `cmd/weft` re-exec the test binary through `WEFT_TEST_CRASH` and send to a fake `httptest` endpoint. They never contact the real host; the DSN in tests is a local fake.
- `testdata/fake-editor.sh` is a POSIX shell script that stands in for a real
  editor in the App integration tests for the `E` key (`$EDITOR` handoff).

## Debugging the TUI

`WEFT_DEBUG=1 ./weft --graph …` mirrors Bubble Tea events to `weft.log` under
the user cache dir (`internal/views.DebugLogPath()`; falls back to `./weft.log`
only if the cache dir is unavailable). The alt-screen swallows panics; tail the
log to see what the model received.

Smoke-run the TUI under `env -i` (the agent harness sets `NO_COLOR`, `CI` and `TERM=dumb`); drive it with `tmux` (`new-session`, `send-keys`, `capture-pane -e -p -N`) against a copy of `testdata/fixture-graph`, never the real graph.

## Versioning

`main.Version` is `dev` by default. `-ldflags "-X main.Version=…"` overrides it;
otherwise `runtime/debug.BuildInfo` fills it in for `go install` users.

Pushing a `vX.Y.Z` tag runs `.github/workflows/release.yml`: it vets and tests,
then GoReleaser (`.goreleaser.yaml`) builds linux/darwin amd64/arm64 binaries
with `main.Version` set to the tag and `main.crashDSN` set from the `SENTRY_DSN` repository variable, and publishes a GitHub Release. Without the variable the value is empty and reporting is off. The release
notes are the tag's `## [X.Y.Z]` section of `CHANGELOG.md`; the workflow fails
before publishing when that section is missing, so rename `## [Unreleased]`
before tagging.
