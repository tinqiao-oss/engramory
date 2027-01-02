# Changelog

All notable changes to Engramory. Versions from 0.1.3 onward are git tags (0.1.0–
0.1.2 predate the 0.1.3 history consolidation). From 1.0.0 the repo and the dsh plugin
(`dsh-engramory` on npm) share one version number, and README's *Versioning* section
says what it promises; before that the plugin had its own (0.1.0–0.3.0). Off Claude
Code and dsh, expect rough edges (see SKILL.md §8 / §9).

## 2.3.0 — 2027-01-02

The dsh plugin's memory page now shows when each note was saved, sorts by it, and can delete
a note and restore it.

- **dsh: delete a note on the memory page** (#25). The bin at the right of a note, or of an
  archived one, asks first; the index line that only points to it goes too. A line that also
  links to something else stays, and the page says so.
- **dsh: deleted notes are kept under *Deleted*, below the archive.** *Restore* puts one back
  in its store and its line back in the index, and never overwrites a note; *Empty* deletes
  them all for good. They are in `.engramory-memory.deleted/` in dsh's home folder, which the
  plugin does not empty by itself.
- **dsh: each note shows the day it was saved, and *Newest first* sorts by it** (#26). The day
  is the one the note says (`created`, and `updated` if later); for a note that says none,
  the day its file last changed, marked as such.
- **dsh: the settings page says where the README is.** From dsh 0.4 the plugin's page opens on
  its settings, with the README under another tab.
- **dsh: 0.4.0-rc.2 is on the list of releases the plugin was run on.** It is npm's `latest`
  since 2026-12-29; DSH-Store installs a plugin only on the exact dsh releases it declares.
- Run end to end on dsh 0.2.1-rc.5, 0.2.2-rc.5, 0.3.0-rc.2 to rc.5, 0.4.0-rc.1 and 0.4.0-rc.2.

## 2.2.2 — 2026-12-27

The dsh plugin's reminder to save before a conversation is compacted now works in dsh's web
and desktop apps, where it never appeared, and the plugin fits dsh 0.4.

- **dsh: the reminder to save before a compaction now appears in the web and desktop apps.**
  Since it came in 1.0.7 it only worked headless: the apps keep a compaction engine of their
  own for each mode, which the plugin did not see. What a long conversation had not saved by
  then was left to dsh's summary.
- **dsh: on dsh 0.4 that reminder comes when dsh is about to compact, not long before.** 0.4
  compacts later, at 90% of the window by default. A model with a small window is reminded
  too: the plugin took it for one dsh would not compact, which was so while dsh kept the end
  of the conversation whole; 0.4 no longer does by default.
- **dsh: on dsh 0.4 the index goes back in after a request too long for the model.** dsh
  then compacts the conversation, which takes the index out, and sends the request again.
  The plugin puts the index back in before that, through a hook 0.4 renamed, so the request
  went without it. A reply cut short by a full window, which 0.4 also compacts for and asks
  for again, gets it back too.
- **dsh: on dsh 0.4 the memory page lists project stores again.** 0.4 keeps a workspace's
  folder in another place, and the page showed the global store alone. The stores
  themselves, and what the AI reads of them, were not affected.
- **dsh: a moved store that is not there is no longer shown as "no memory yet".** With its
  drive unplugged or its synced folder gone, the page now says where the store should be,
  and the AI is told not to start a new one there.
- **dsh: *Copy import instructions* on the memory page**, under *How to use it*: a prompt
  for the AI to bring in what you have in another AI or in your notes. It asks the AI to
  show you the list before it writes anything.
- **dsh: the memory page and the README now say that Chat mode and Minimal mode carry the
  index only with companion mode on.** They said every conversation did.
- **dsh: a project store beside the plugin is made by hand** — one file and one `.gitignore`
  line (plugin README, *Install*). `engramory_init.py dsh --project-root`, which the README
  named before, also writes an `AGENTS.md` block meant for dsh without the plugin, and the
  two disagree on where notes go. If you ran it, take the block out with
  `python tools/engramory_init.py dsh --project-root <project> --uninstall`; the store and
  its `.gitignore` line stay.
- **SKILL.md §4.1: an optional memory inbox.** Agents that only read a store can leave
  proposals in its `inbox/`, one text file each, for the one agent that writes it to check
  and merge. It is an agreement between agents, off unless you set it up.
- **SKILL.md: notes that still hold are not deleted to save index space.** The compaction
  procedure told the AI to delete archived notes it wrote no pointer file for; it now keeps
  them, or asks you.
- **Claude Code: two traps in the setup are spelled out.** A Windows path in the hook's JSON
  needs forward slashes or doubled backslashes (the guide said no escaping was needed), and a
  new project `CLAUDE.md` stops Claude Code from reading the project's `AGENTS.md`.
- Run end to end on dsh 0.2.1-rc.5, 0.2.2-rc.5, 0.3.0-rc.2 to rc.5 and 0.4.0-rc.1. The run
  now also drives a conversation through the real `dsh web`, where it looks for the index
  and the reminder, and has a request refused as too long.

## 2.2.1 — 2026-12-19

The dsh plugin is now declared for dsh 0.3.0-rc.4, npm's `latest` since 2026-12-17. The
plugin itself works as 2.2.0 does.

- **dsh: 0.3.0-rc.4 is on the list of releases the plugin was run on.** DSH-Store installs
  a plugin only on the exact dsh releases it declares, and 2.2.0 stopped at rc.3. 2.2.0
  runs on rc.4 as it is, so nobody who has it needs this update.
- Run end to end on dsh 0.2.1-rc.5, 0.2.2-rc.5 and 0.3.0-rc.2 to rc.4. 0.3.0-rc.1 is no
  longer declared: the list keeps the newest three and the last one of each older line.

## 2.2.0 — 2026-12-16

The dsh plugin now fits dsh 0.3: the index cap holds for `apply_patch`, which dsh turned on
by default, and for `~/…` paths, and the memory page opens notes again.

- **dsh: the index cap now judges `apply_patch`.** From dsh 0.2.3-alpha.2 this tool is on
  by default wherever `edit` is, and the cap did not look at it: on dsh 0.3.0-rc.3 a
  260-line index that `write` was refused went to disk through a patch. A patch that would
  put the index past a cap is now refused before any of its files is touched; one that
  shrinks it passes, as with the other tools. Only an index the AI had grown this way is
  affected: what is past the cap was never sent to the model, and the memory page says so.
- **dsh: an index named by a path from the home folder (`~/…`) is judged on its real size.**
  dsh reads a leading `~` as the user's home from 0.2.2; the cap took it for a folder of
  that name and found no file there, so an `edit` could take the index past the cap, and a
  `write` that compacted one over it was refused. `indexPath` can be set that way too.
- **dsh: clicking a note on the memory page opens it again on dsh 0.3.** dsh
  0.2.3-alpha.3 moved its file opener to another service, and the page said *This dsh
  cannot open files on its own computer*. Both places are asked now.
- Run end to end on dsh 0.2.1-rc.5, 0.2.2-rc.5 and 0.3.0-rc.1 to rc.3. dsh 0.3 itself needs
  Node.js 24.22.3 or a later 24, or 26.13.1 and up.

## 2.1.2 — 2026-12-08

On Windows, the dsh plugin now moves the store to a folder right under a drive root.

- **dsh: on Windows, moving the store to a folder right under a drive root failed.** A
  move to `D:\Memory` — typed, or `D:\Engramory` from choosing a drive that is not empty
  in the folder chooser — stopped with *Not moved: A file operation failed. (EPERM)* before
  anything was copied, the store staying where it was. The move makes sure the folder
  above the new place is there, and Node's recursive mkdir of a Windows drive root fails
  with EPERM though the root is there; a folder found there now counts as there. A move
  deeper down, such as to `D:\Sync\Memory`, was not affected.

## 2.1.1 — 2026-11-23

The dsh plugin's companion mode switch, atop the memory page, now just switches.

- **dsh: the companion mode switch atop the memory page is a plain switch.** It turns as
  it is clicked, and the line under it no longer says *Saving…*, *reloading* or *Saved*:
  only a save that fails is said, and the switch then shows the settings last read back. A
  click while a save is under way is saved after it, the last click winning, even if the
  page is left meanwhile — before, it was dropped while the switch sat greyed out until the
  plugin had reloaded. The settings page keeps its Save button.

## 2.1.0 — 2026-11-21

The dsh plugin's memory page no longer checks npm for a newer version: from dsh 0.2.2 the
desktop app's Plugins page updates the plugin itself, installed from npm under its name. The plugin now makes no request to
anywhere outside dsh.

- **dsh: "Check for updates" is removed from the memory page**, with the upgrade steps it
  listed and the plugin's version line in the page's footer (the banner still shows the
  version). On dsh 0.2.2 and later use *Update* on the Plugins page, for a plugin installed
  from npm as `dsh-engramory` (a linked copy has none); on 0.2.1, uninstall and
  install `dsh-engramory@<version>` (plugin README, *Install*).

## 2.0.0 — 2026-11-21

A trimmed release: features whose cost outran their use are gone, and moving the dsh
plugin's store no longer deletes anything. A major version because the Codex hooks and a
tool go, and `engramory_init.py` loses a host and three flags (README, *Versioning*).

**If you used one of these:**

- **dsh social mode** (`companion: true` with `audience: social`) is removed. A profile
  still set to it gets no memory in any conversation — no index, no rules, no reminder —
  until you save once on the plugin's settings page (or the memory page's *Restore
  memory*), which takes the setting out; both pages say so. The cap still holds. A
  character others talk to through a bridge needs a dsh home of its own (`DSH_HOME`), or
  no Engramory where it runs: every profile under one dsh home shares the global store.
- **The Codex lifecycle hooks** (`engramory_init.py codex --install-hooks`, `--mode`,
  `--hook-python`) are removed, with `tools/engramory_sync.py`; 2.0's `--uninstall` does
  not know them. Hooks you installed keep running from their copy in your project until
  you take them out: run the 1.5.7 installer's `codex --uninstall`, or by hand delete
  `engramory_codex_hook.py` and `engramory_sync.py` from `.codex/engramory/` (and the
  folder only if nothing else is in it — it may be where you keep a store), the Engramory
  handlers in `.codex/hooks.json`, and `.engramory-codex-state.json` / `.lock` in your
  store. Codex stays a host through its `AGENTS.md` block and the skill.
- **Kiro**: `adapters/kiro/` and the `kiro-reader` host are removed. Delete by hand what
  they put in place: `.kiro/steering/engramory-recall.md` (the reader), and the steering
  file copied from the adapter, `.kiro/steering/engramory.md` or
  `~/.kiro/steering/engramory.md`.
- **dsh 0.1** is no longer supported: `engines.dsh` is `>=0.2.1-alpha.5`.
- **A store move a 1.5 plugin left unfinished** is not taken up again: let 1.5.7 finish it
  (open dsh once) before upgrading. Whatever it had not settled stays on disk in its
  `.engramory-memory-old-<id>` folder; nothing of it is deleted.

**Changes:**

- **dsh: moving the global store copies it over and keeps the old one as a backup.** The
  memory page's move copies the store beside the new place, checks every file, renames the
  copy to the new place and switches to it; the old store is renamed
  `<name>.backup-<date-time>` beside where it was (or left where it is when something holds
  it open) for you to delete. The page says where. Failing before the switch, the copy
  goes and the store stays. Gone with the deleting: the move's journal, its cross-process
  lock, the resume after a restart, the undo, and the settle that kept a file changed in
  both places as `.old-`. Only this dsh's own writes are held off while it moves: what
  another dsh sharing the home writes to the old place meanwhile stays in the backup.
- **dsh: a move checks that the home's file will name both places before it copies** (a
  last name ending in a space, a home too deep), as the journal used to; and a moved store
  gone since it was checked (a drive pulled out) stops the move instead of switching to an
  empty place.
- **dsh: the memory page's update steps** say that from dsh 0.2.2 the desktop app's Plugins
  page has *Update* for this plugin.
- **dsh 0.2.1-rc.5 and 0.2.2-rc.3 to rc.5 are declared compatible**, the last of the 0.2.1
  line and the newest three, which DSH-Store reviews; others are no longer listed, and an
  unlisted release is unverified, not refused (tests/dsh_e2e/README.md).
- **The installer replaces or removes a skill copy an earlier release installed**, its
  `tools/engramory_sync.py` included, instead of taking that file for one of yours.
- **Tests:** in `tests/test_tools.py` and `tests/test_uninstall.py` the direct runner sat
  above some tests, which CI therefore never ran; it is at the end now, and they run.

## 1.5.7 — 2026-11-21

dsh's `apply_patch` (dsh 0.2.2-alpha.3 on, off by default) is held off a store in social
mode and while the store moves; the index cap does not judge it.

- **dsh: in social mode, a stranger's `apply_patch` could change the memory store.** The
  tool names its paths only inside the patch text, which the guard does not read, so a
  conversation that is not the owner's could add a note to a store, edit its index (a line
  there reaches the owner's next conversation with the index: a stored prompt injection)
  or delete a note. Each of its operations passes one of dsh's last hooks before a file changes
  (`fs/write-intent`, `fs/edit-intent`, `fs/delete-intent`) with the target dsh resolved;
  a stranger's change to a store is now refused there, as dsh's other file tools already
  were at the guard. Only where a profile turns `apply_patch` on.
- **dsh: `apply_patch`'s delete went past a store move.** A move, or a place the store moved
  from, held off its adds and edits but not its deletes: the plugin now listens to
  `fs/delete-intent` as well.
- **The index cap does not judge `apply_patch`** (SECURITY.md, the plugin README's known
  limits): like a shell, it can grow the index past the cap. Run `engramory_check.py`
  after editing the index, as for the other routes the cap does not see.
- **dsh 0.2.2-rc.4 and 0.2.2-rc.5 declared compatible**, after the end-to-end run passed
  on both, with the 16 releases declared before.

## 1.5.6 — 2026-11-19

Moving the dsh plugin's global store: a place whose last name ends in a space is refused,
instead of starting a move that cannot run.

- **dsh: on Linux and macOS, a place whose last name ends in a space started a move that
  failed at once.** A place typed as `/home/me/notes /` passed the check on the text as
  typed, but resolved it is `/home/me/notes `, which a move's journal may not name. The
  move was written down and reported as started, then failed with an error nothing
  caught, and held the home's lock for fifteen minutes, or until that dsh stopped; the
  next check after that, within a minute, set the journal it left aside, and the store
  stayed where it was. A journal is now checked as it will be read back before it is
  written, and such a place is refused like any other a move does not take. Windows
  already refused it by name.

## 1.5.5 — 2026-11-17

The dsh plugin now declares the dsh it needs, with a floor only.

- **`engines.dsh` is `>=0.1.0-rc.7`.** Plugin markets read this field, and without it
  they labelled the plugin "no host requirement declared". It has no upper bound, so a
  newer dsh does not refuse the install: dsh 0.2.1-alpha.4 and later check the range
  with prereleases included, and earlier releases do not check it at all. The releases actually
  run end to end are still the ones in `dsh.compatibility.dshReleases`. No code changed.

## 1.5.4 — 2026-11-15

Social mode keeps the owner's conversation after Continue generating, on dsh 0.2.2-rc.2
and later.

- **dsh: with social mode on, Continue generating made the owner's conversation an
  outsider's.** From dsh 0.2.2-rc.2, after a failed request the send button becomes
  *Continue generating*, which sends an empty prompt of a new kind, `retry`. The plugin
  did not know the kind, read it as someone else's message, and from then on gave that
  conversation no memory — refused, never leaked. dsh stamps it with the same marks as a
  typed prompt, and it is now judged by them: the owner's from the owner's own dsh
  window, anyone else's otherwise. A conversation already marked by one is judged again
  from its log once dsh loads this version.
- **dsh 0.2.2-rc.2 and 0.2.2-rc.3 declared compatible**, after the end-to-end run passed
  on them, as on the fourteen releases declared before. Their new `wait_agent` tool waits
  for the agent's own messages and touches no file.

## 1.5.3 — 2026-11-15

Moving the dsh plugin's global store: a save waiting for approval is held off too, and a
move that has switched no longer says it did not.

- **dsh: a save that waited for your approval could land in the store's old place.** When
  dsh's sandbox needs your approval for a file write (the write asks to widen it), dsh
  asks inside the tool call, after the plugin's guard has let the call through. A move
  started while that approval was pending did not hold the write off: approved after the
  move, the note was written to the old place, which the move had cleared, and the AI was
  told it was saved. dsh's write and edit are now judged again at the last step before
  they write, after any approval: during a move the write is refused with the usual
  "try again shortly", and after one it is refused with the new place named.
- **dsh: a move that had switched could say "Not moved".** When clearing the old place
  failed after the switch (a file there held open by another program, say), the memory
  page said *Not moved* and kept listing the old place, though the memory was already in
  the new one; acting on that, someone might have deleted the new folder. The page now
  says the memory has moved and the old place is not cleared yet, which dsh carries on
  with every minute, and lists the store where it is.
- **README.en no longer mentions an *Open the index* button** the memory page dropped in
  1.5.0.

## 1.5.2 — 2026-11-06

Social mode keeps telling the owner's conversations apart on dsh 0.2.2.

- **dsh: with social mode on, an action card's status made the owner's conversation an
  outsider's.** dsh 0.2.2-rc.1 adds a notice of its own, `action-cards`: when the
  personalized recommendations (an optional bundle, off unless switched on) are on, it
  tells the agent what became of the cards it proposed. The plugin did not know the kind,
  read it as someone else's message, and from then on gave that conversation no memory —
  refused, never leaked. That notice now counts as nobody's, as dsh's other notices do; any
  other form of the kind still counts as someone else's. A conversation already marked by
  one is judged again from its log once dsh loads this version.

## 1.5.1 — 2026-11-06

The dsh plugin's settings can be changed again on dsh 0.2.2.

- **dsh: companion mode, memory access and the index cap could not be changed on dsh
  0.2.2-alpha.3 and 0.2.2-rc.1.** The switches atop the memory page were greyed out with
  *Cannot be changed here*, and the plugin's page in the Plugins page said this dsh has no
  config editor. The plugin finds its own row in the profile by the row's fiber; from these
  releases dsh's loader (cordis-plugin-loader 1.0.7-alpha.2 / 1.1.0) keeps on the row the
  awaitable object cordis hands back for a fiber instead of the fiber itself, so the row
  was never found. It is now found either way, still by identity, never by name. Settings
  already saved, by hand or before, were never affected.
- **dsh 0.2.2-alpha.3 and 0.2.2-rc.1 declared compatible**, after the end-to-end run passed
  on them, as on the twelve releases declared before.

## 1.5.0 — 2026-11-03

The dsh plugin's global store can be moved to another folder, its memory with it.

- **dsh: move the global store from the memory page.** *Change location*, beside the global
  store, takes an empty folder (or one not there yet) — chosen in dsh's own folder chooser
  where it opens on this computer (a folder that holds something gets an `Engramory` folder
  inside), or typed — and moves the whole store there, notes, index and archive, then
  clears the old place. The store is copied and checked file by file before the switch; the
  old place is then renamed aside, compared with the new one and removed: what was written
  to it meanwhile is added to the new place, and a file changed in both places keeps the new
  place's version, with the old one's beside it as `<name>.old-<id>` and a line for it at the
  end of the index. Each step is written down first, so a move cut short is undone (before
  the switch) or finished (after) by the next dsh to open. For those few seconds dsh's file
  tools are held off the store; afterwards a save to the old place is refused with the new
  one named. The memory page's *Open the index* is gone; *Open the folder* shows it.
- **The place belongs to the dsh home, not a profile.** It is kept in
  `$DSH_HOME/.engramory-memory.json`, so the desktop app, the command line and `dsh web` on
  one computer all use the moved store. With no such file the store is at its default place,
  as before. A file that cannot be taken as written names no place: recall then shows no
  global index, the skill says not to save to it, and in social mode someone else's
  conversation gets no file tool at all.
- **dsh, social mode: the global store is closed to someone else's conversation wherever it
  is** — moved, reached through a link among its parent folders (a dangling one too), with a
  move's own folders beside it — and now also with `indexPath` pinned, as another profile of
  the same home may still use it.
- **dsh: a project store that is the global store under another name** (a checkout's link
  to it) is shown once, as the global store.

## 1.4.0 — 2026-11-03

The dsh plugin's memory page can check for a newer version. Nothing else changes.

- **dsh: *Check for updates* at the foot of the memory page**, beside the plugin's
  version. Only when clicked, the page asks npm for the package's latest version number
  (npmmirror, its mirror in China, when npm cannot be reached; 8 seconds each), with no
  cookie, no referrer and nothing from your memory. A newer version comes with the steps
  that install it, the version named — `dsh-engramory@X.Y.Z` on the desktop's Plugins page
  after uninstalling, or `dsh plugin --profile <name> add dsh-engramory@X.Y.Z` — and a link
  to its release notes. An answer from npmmirror is said to be one, as it can trail npm by
  a few minutes. This is the only time the plugin goes online. The version is also shown
  beside the memory page's title.
- **README: how to upgrade.** Name the version: by name alone, pnpm 11, the desktop app's
  included, by default installs only a version published at least 24 hours ago. dsh has no
  *Update* for a plugin outside its own catalog, so on the desktop it is uninstall, install,
  restart; your memory and settings stay.

## 1.3.1 — 2026-11-03

Fixes from a review of the whole dsh plugin. On dsh 0.2 with the defaults, how memory is
stored, recalled and guarded does not change.

- **dsh, social mode: someone else's conversation can no longer use dsh's session
  search** (an optional, experimental bundle), which reads any conversation opened in the
  same directory — the user's own, and the index in it, included. The filter also checks
  now the files a call lists (`files`, as dsh's `present` takes them — it told a stranger
  whether a file in a store existed) and where a session moves to (`cd`): any directory
  but a store's.
- **dsh 0.1, social mode: a `{{` in the index no longer fails every request.** dsh 0.1
  ignores `interpolate: false` on runtime context and fills in every `{{name}}` group —
  failing the request over a name it does not know, and putting a value in for one it
  does (`{{cwd}}`). Where dsh would fill them in, no two braces of the plugin's runtime
  context are left side by side (a zero-width space goes between them); on dsh 0.2 the
  text is exactly as written. Up to 1.2.0 every mode put the index there.
- **dsh 0.1: a session's directory is the one it was opened in**, as dsh 0.1's file tools
  take it, not the process's: for the cap, for the project store recall looks for, and
  for social mode's filter. A session opened in the process's own directory, as most are,
  saw no difference.
- **dsh: an index found but then not read no longer counts as gone at once.** One locked,
  refused or on a disk that hiccupped as it was read told the conversation no index
  applied any more, then sent it the whole index again once it could be read. Now, for a
  step, the conversation keeps the copy it holds and is sent nothing; still not read on
  the next step, it is told as before, so one store long unreadable holds back no other.
  Social mode, where the index is runtime context, is as before.
- **dsh: an index not named `.md` is shown in its folder by the memory page**, rather than
  opened in the desktop's own app, which runs what it opens when the name says program
  (`.cmd`, `.lnk`, `.url`…) — and a project's store is whatever its checkout put there.
  The page says it was shown, not opened.
- **dsh: names that could read as another show what they hide** on the memory page — a
  control character, a line or paragraph separator, a bidirectional mark or override, a
  zero-width space or word joiner, as `[U+202E]` — in note and archive names, store names
  and folders, and links to nothing. A click still opens the file by its own name, and the
  filter finds it by either.
- **dsh: an index read a few bytes at a time**, on a file system that answers so, goes into
  one buffer rather than one allocation kept per read.
- **README: dsh needs Node.js 22.12 or later**, not 18 as it said.
  By default the desktop app installs a version only once it has been published for 24
  hours, unless you ask for `dsh-engramory@1.3.1`.

## 1.3.0 — 2026-11-03

On dsh the index reaches the model as a message of its own, sent again only when it
changes, no longer in dsh's runtime context, which dsh sends whole again whenever any
part of it changes. What is recalled, how memory is stored and how the cap guards it do
not change.

- **dsh: the index is sent once, and again only when it changes** — a write to it, a
  session in another project, a compaction that took the last copy out of the
  conversation (after the compaction dsh 0.2.2 makes on a switch of model, from the next
  step), a change of language. Until now every `cd`, approval or sandbox switch,
  and the reminder before compaction coming on, sent the runtime context again, index
  and all, and every copy stayed in the conversation until it was compacted. Measured on
  dsh 0.2.1-rc.5 with a 20 KB index, a 13-step conversation with two `cd`s and two saves
  held six copies; it now holds three, one for each version of the index. dsh's chat
  shows the message as a folded context row. Outside companion mode a persona preset
  that turns optional runtime context off still gets no index; in companion mode it
  still does (on dsh 0.2). A conversation whose store has gone is told once that the
  earlier copies no longer apply. Social mode keeps the index in the runtime context, as
  before: there who is on the other end can change while a step is being prepared, and
  dsh judges only the runtime context again as it admits the step. A conversation under way when you upgrade is sent the index
  once more on its next step; the copies already in it stay until it is compacted.
- **dsh: the skill tells the AI it need not read the whole index again to add a line to
  it**: dsh asks only that the file was read once since the conversation was opened or
  resumed before an edit, and a few lines will do.
- **dsh 0.1: social mode no longer takes dsh's own messages for someone else's.** dsh 0.1
  marks the messages its own parts add (its clock, on every step, among them) in an older
  form, which social mode read as an outsider's, closing the store to the user's own
  conversation. The user's own conversations in social mode are now told where the store
  is whenever dsh delivers runtime context.
  By default the desktop app installs a version only once it has been published for 24
  hours, unless you ask for `dsh-engramory@1.3.0`.

## 1.2.0 — 2026-11-01

dsh's memory page is laid out anew: a banner, a tab for each note type, and a row for each
note. What it lists, and how memory is stored, recalled and guarded, do not change; the
page still reads no note's text.

- **dsh: a banner** in the project's navy and mint, on any theme: the project's name and
  mark; how many notes, stores and archived files are listed and when they were read,
  with a refresh beside the time; and the two switches (companion mode, and memory access
  once it is on) in a panel of their own. What the numbers leave out — a listing cut
  short, a store or a file that could not be read — is said under it.
- **dsh: a row for each note** — a mark for its type (a line icon in a muted colour of
  the type's own), its name, its type and size, and what stands out: a plan's day (date
  passed and outcome to confirm, today, so many days ahead, no date yet; with its year
  when not this one, and no longer repeated before its name), a note past 12 KB, a note
  the index leaves out, a note that could not be read. Archived files fold under their
  store's list.
- **dsh: tabs by note type** beside the name filter, each with its count; the two
  together keep what matches both.
- **dsh: what to tidy up, by store** — links to nothing, notes out of the index, untyped
  notes, notes past 12 KB and an index over its cap are listed together, with the
  store's *Copy tidy-up instructions* beside them; a clean check-up is one line. The
  overview and the plans board of 1.1.0 give way to the banner and the rows.
  By default the desktop app installs a version only once it has been published for 24
  hours, unless you ask for `dsh-engramory@1.2.0`.

## 1.1.0 — 2026-11-01

dsh's memory page counts what it lists, shows the plans, and copies tidy-up instructions
for the AI. How memory is stored, recalled and guarded does not change, and the page
still reads no note's text.

- **dsh: an overview of the memory as listed** — notes by type, archived files, plans by
  where they stand, and notes past 12 KB, with the day and time it was read. Where the
  listing was cut short, a store could not be read (the page is now told how many), or a
  file in one could not, it says so, rather than counting what was not read as nothing;
  with nothing listed for those reasons, it no longer says there is no memory yet.
- **dsh: plans by where they stand** — each `upcoming` note named with a real date is
  passed (its outcome is still to be asked about; the note is kept until then, as
  SKILL.md says), today, or ahead by so many days, by this computer's calendar; one with
  no date, or no real one, is undated. Nothing is called late, and nothing is archived.
- **dsh: an index's fill as a bar** — to the nearer of its two caps; by its bytes alone
  where its lines were not counted, and full and marked past either.
- **dsh: a filter by name** over the notes and archived files listed, saying how many
  match among those listed; while it filters, a store shows the names that match and
  leaves its check-up and size list for later.
- **dsh: tidy-up instructions** — each store copies a set for the user to paste into a
  conversation: fix links to nothing or remove them (a line only when no live link is
  left on it), index the notes recall needs rather than every one, give untyped notes a
  type, compact an index over its cap, split notes past 12 KB, keep plans whose date
  passed. Where there is no clipboard, they are shown to select. The plugin still
  writes nothing.
- **dsh: notes past 12 KB** are pointed out under their store, at the doctor's default
  warning size. The memory route now gives each note's size with its type, marks a note
  it could not read (counted with no type), and counts a project store it could not look
  into as unreadable rather than as none.
  By default the desktop app installs a version only once it has been published for 24
  hours, unless you ask for `dsh-engramory@1.1.0`.

## 1.0.8 — 2026-11-01

dsh's memory page says how to use it and where to send feedback. How memory is stored,
recalled and guarded does not change.

- **dsh: the memory page has a how-to** — a few lines: telling the AI what to remember,
  how it recalls, editing a note and having one forgotten, where the files are, and when
  to choose social mode (and that it is not a security boundary). It is open while the
  page finds no memory at all, folded once it does or cannot tell.
- **dsh: the memory page ends with where to send feedback** — a link to a new GitHub
  issue, its body pre-filled with the plugin's version and the OS family of the computer
  the page is open on (no path, no note), or the mailbox `engramory@agent.qq.com`, whose
  mail an AI assistant helps sort; a button copies the address (the desktop app opens
  web links in the system's browser, but not `mailto:`). The footer submits nothing by
  itself. By default the desktop app installs a version only once it has been published
  for 24 hours, unless you ask for `dsh-engramory@1.0.8`.

## 1.0.7 — 2026-10-31

dsh reminds the AI to save before it compacts a conversation. How memory is stored,
recalled and guarded does not change.

- **dsh: a reminder to save before compaction** — the plugin works out where dsh will
  compact a conversation into a summary, as dsh-compaction-basic does: its threshold
  ratio and headroom, the window, and the output the request reserves (on dsh 0.2 with
  DeepSeek's defaults, about 69% of the window rather than 80%; on dsh 0.1.5, the window
  times the ratio). At 85% of that point, by dsh's own measure of the conversation, the
  model is told to save what is worth keeping beyond it first; it goes below 70%, as
  after a compaction. The model is reminded, not the user; in social mode only the
  user's own conversations are. Where dsh would not compact — no compaction engine,
  automatic compaction off, no model routed yet — there is no reminder; a conversation
  that grows past the gap in one step goes unreminded. `compactionReminder: false`
  turns it off. By default the desktop app installs a version only once it has been published
  for 24 hours, unless you ask for `dsh-engramory@1.0.7`.

## 1.0.6 — 2026-10-31

dsh's memory page checks each store, and Claude Code joins Codex and dsh as a reader
verified on a real host. How memory is stored, recalled and guarded does not change.

- **dsh: the memory page has a check-up** — under each store, the index's links to
  files that are not there, the notes the index does not name (recall starts from the
  index, so the AI will not find them unless another note links to them), and the notes
  with no type. It goes by file names and the index's links, never through a symbolic
  link, and sends no note's text to the page; it is skipped while the index is over the
  cap, when there is too much to check, or when a file cannot be read.
  `engramory_doctor.py` still does the full check. By default the desktop app installs a
  version only once it has been published for 24 hours, unless you ask for
  `dsh-engramory@1.0.6`.
- **Readers: `claude-reader` is verified** — Claude Code read a dsh store's index, opened
  the right note and answered from it, and put a new fact in its own memory, not the
  store. The README shows the dsh plugin writing while Claude Code and Codex read, and
  that a reader keeps its own memory.
- **Readers: the read-only block says where a new fact may go** — not into the store,
  but to the user, or into the reader's own memory if its host has one; before, "do not
  persist it yourself" could be read as forbidding that too. It also no longer says the
  writer is "typically Claude Code", which read oddly to a Claude Code reader.

## 1.0.5 — 2026-10-31

dsh's sidebar entry and the memory page's title catch up with the new logo. How memory
is stored, recalled and guarded does not change.

- **dsh: the sidebar's Memory entry has the logo as its icon** — `[[ ]]` around a cursor
  in place of the book, drawn in the sidebar's own colour like dsh's own entries, so it
  follows the light and dark themes. The entry is still called 记忆 / *Memory*.
- **dsh: the memory page is titled with the plugin's name** — 「Engramory 记忆」 /
  *Engramory memory*, as on its card in the Plugins page.

## 1.0.4 — 2026-10-31

A logo and a new first line. How memory is stored, recalled and guarded does not change.
Most visible first.

- **dsh: the plugin has a new icon** — `[[ ]]` around a cursor, mint on navy, on its card,
  its page and its component row in dsh's Plugins page. An installed copy shows it after a
  reinstall; by default the desktop app installs a version only once it has been published
  for 24 hours, unless you ask for `dsh-engramory@1.0.4`.
- **README: a new tagline and an animated header** — *A general-purpose long-term memory
  layer for AI agents* (通用 Agent 长期记忆层), with the logo animation on top.
- **`brand/`: the logo kit** — the icon (SVG, PNG 16–1024, favicon), the mark and the
  `[[engramory]]` wordmark for dark and light grounds, a README banner, the GitHub social
  preview and the animations (GIF + MP4), with the scripts that draw them (`brand/src/`)
  and the rules for using them (`brand/README.md`).

## 1.0.3 — 2026-10-31

The rest of the 1.0.2 audit, and one change for chat bridges, each reviewed by GPT and
DeepSeek through Codex. Most costly first.

- **dsh social mode: the owner speaking in a group chat no longer gets the private
  memory.** A bridge may now add `chat` to its `speaker`: `'group'` (QQ bridge aurabot
  does from its 1.2.0), or any value but `'private'`, counts as someone else's message
  even when the owner wrote it and before anyone else in the group has spoken — the
  whole group reads the reply. Without `chat`, nothing changes. Sessions are re-judged
  from their logs, not from a checkpoint the old rule wrote.
- **dsh: a path on another machine no longer freezes dsh.** The guard and recall run on
  dsh's main thread, and a lookup on a share whose host does not answer waits about 21
  seconds. A write to `\\server\share\notes.md` made four such lookups although the file
  is not the index, and a session whose directory is on a share made three on every
  refresh of recall. A UNC path to another host is now compared as written
  (`\\?\UNC\host\` as `\\host\`) and not looked up unless it holds a `~` (a short name
  may be the index's), and recall does not look for a project store, or a pin that lands
  under such a session directory (the memory page already skipped it). A host that is
  this machine — `localhost`, a loopback or own address in any spelling, its name with or
  without a domain — and `\\?\C:\…` are looked up as before. Still read
  synchronously: a mapped drive letter or a local link to a share (their spelling does
  not tell), and a store you placed on a share by name (an absolute `indexPath`,
  `$DSH_HOME`). Not new, and not fixed: one share under two host names (or this machine
  as `\\localhost\c$\…` and as `C:\…`) is two files to the guard, since Windows
  resolves neither name to the other.
- **`cursor-reader` / `kiro-reader` no longer replace or delete a rule file they did not
  write.** The installer overwrote `.cursor/rules/engramory-recall.mdc` /
  `.kiro/steering/engramory-recall.md` whole even without `--force`, and `--uninstall`
  deleted it whenever it mentioned "Engramory". The file now carries a mark on its first
  line under the frontmatter, and only a marked file is rewritten or removed. One written
  by an earlier version has no mark and cannot be told from a user's edit of it: init
  keeps it unless `--force`, and `--uninstall` leaves it and says so.
- **`engramory_trace.py` no longer skips transcripts it should search.** It prefilters
  files on the needle's raw bytes, but a transcript stores `"` and `\` escaped, and its
  case-insensitive match folds `É` to `é` (and `k` to the Kelvin sign) where a byte
  compare does not: `print("hi")` or `ÉCOLE` found nothing. It now prefilters on the
  longest part of the needle that is stored byte for byte, or not at all — not at all
  with `--tools` for a needle that may lie in a number (`0.000001` is searched as
  `1e-06`). Text on both sides of a stripped reminder no longer runs together into a
  match, a tool call without input is no longer searched as `null`, and a needle with a
  lone surrogate no longer crashes it.
- Internal: two invisible BOM characters in source (one shipped in the dsh plugin since
  1.0.2, harmless) are written as escapes, and a test keeps BOMs, zero-width and bidi
  control characters out of the repository.

## 1.0.2 — 2026-10-31

Fixes from an audit of the whole repository (GPT and DeepSeek through Codex, each
finding checked against the code), most costly first.

- **dsh: a decoy argument could carry an edit past the cap.** dsh's `edit` applies
  `old_string` / `new_string` and ignores other fields, but the guard read `old_str` /
  `new_str` first: a call that also carried a decoy `old_str` matching nothing was
  predicted to change nothing and passed, while dsh wrote the real edit. dsh's `edit` is
  now judged on its own arguments alone, `str_replace_editor` on its own, and a tool
  whose schema is not known here on every reading (any one that grows past the cap
  refuses). The same held for the path: `str_replace_editor` writes `path`, and a
  decoy `file_path` beside it passed a write to the index as one to another file; every
  path a call names (`file_path`, `path`) is now judged. And
  `str_replace_editor` is now simulated as it matches, on the text as read: normalising
  line endings for it saw two matches in a file mixing CRLF and LF where it sees one.
- **Uninstall and `--install-skill --force` no longer delete a store kept inside the
  skill directory.** The overlap check knew only the store the current run names: a
  store another run had put inside the installed skill's `tools/` went with that
  directory on uninstall, and a `--force` reinstall removed the whole skill directory,
  a store kept at its root included. Both now remove only what the installer ships,
  decided from a fixed list of its files and of every template version it has
  shipped, so it holds when the installed copy itself runs the uninstall. A payload
  directory with anything else in it is kept whole and named, and `--force` refuses
  while one is.
- **AGENT-SETUP's guard check could replace a real index.** With
  `ENGRAMORY_INDEX_PATH` set it sent the agent to test on the real index, and a
  250-line whole-file write on an index already longer is a shrink, which the guard
  rightly allows. It now says to append to the real index with an edit, never to
  rewrite it; hooks/INSTALL.md says the same.
- **dsh: `insert` is simulated.** `str_replace_editor`'s `insert` (and a tool named
  `insert` taking the same arguments) counted as unmeasurable, so one large insert could
  carry an index from under the cap to far past it. `str_replace_editor` is dsh's own
  in some versions and presets.
- **dsh: the built-in skill states the caps and the index name you configured**, not
  always 200 lines / 25 KB and `MEMORY.md`, and asks for the added / updated /
  archived / skipped report after every memory write, as SKILL.md does.
- **dsh social mode: a global index that is a link** closes the folder it points to
  for others' conversations, as a pinned index's target already did.
- **Claude Code hook: a symlink or a Windows 8.3 short name of the index is the
  index.** Unpinned, the hook matched only the name a tool was called with, so a
  growing write through `idx.md -> MEMORY.md` or `MEMORY~1.MD` passed; it now matches
  the name of the file the path resolves to as well, as the dsh guard does (#20). A
  lone surrogate in the content (valid JSON, not UTF-8) no longer makes it fail open:
  it counts 3 bytes, as dsh counts it.
- Smaller: doctor reads `](note.MD)` pointers (a valid one read as an orphan, a broken
  one passed); re-running the installer keeps the indentation of the line after its
  rules block.
- Docs: the root README presents Engramory as memory for any agent, with the dsh
  plugin as one way in. The plugin README's links are absolute (relative ones broke
  inside the npm package), and it says that `registerSkill: false` keeps the index in
  context, that a `language` that is not a string counts as unset, that a custom
  `skill` reaches others' conversations in social mode, that `indexName` is
  case-insensitive for the cap only, and that a machine with no desktop shows no open
  buttons. SECURITY.md names the plugin's two owner-only routes instead of claiming no
  network surface.
- dsh-engramory **1.0.2**.

## 1.0.1 — 2026-10-31

Documentation and packaging. The plugin's runtime is unchanged; the one other code
change is the dsh guidance `engramory_init.py` writes (below).

- **The READMEs default to Chinese and start with dsh.** At the repo root and in
  `adapters/dsh/plugin/`, `README.md` is now Chinese and `README.en.md` English;
  `README.zh-CN.md` is gone, so links to it break, and a link to an English section
  (`README.md#versioning`) now needs `README.en.md`. The root README opens with the
  dsh plugin (what it does, a screenshot, the install command) and puts the other hosts
  after. The npm page and both manifests' descriptions are Chinese too, and both
  manifests' homepage is now `adapters/dsh/plugin`.
- **Shorter docs.** The four READMEs are about half their size; PORTING, hooks/INSTALL,
  the Codex, Kiro, OpenClaw and reader adapters, SECURITY, CONTRIBUTING and
  tests/dsh_e2e lose about 30%. The rules, limits and security caveats stay;
  implementation detail is left to the code and tests.
- **One dsh page.** `adapters/dsh/README.md` is removed; the plugin README covers the
  plugin and, under *Install*, Engramory on dsh without it. The block
  `engramory_init.py dsh` writes into `AGENTS.md` points there, and no longer says dsh
  cannot mount third-party plugins; re-run the installer to refresh it.
- **Storefront details.** The plugin README shows the settings page, the memory page
  and companion mode; `screenshots.json` points plugin directories at the same images,
  which stay out of the npm package. Both manifests name the author (`tinqiao-oss`).
- The plugin's test file is `index.test.js` (was `test.js`), which dsh-xray reads as
  test code: it had rated the plugin C3, "executes system commands", for the test's
  `child_process` import, though npm never shipped it. A test keeps every unshipped
  script in the plugin directory test-named.
- `index.js` changes only in a comment; recorded again end to end on the 12 dsh
  releases it declares.
- dsh-engramory **1.0.1**.

## 1.0.0 — 2026-10-30

- **One version number for the repo and the dsh plugin.** This release is Engramory
  1.0.0 and `dsh-engramory` 1.0.0 — the plugin jumps from 0.3.0 to join the repo's
  numbering — and every release from here is tagged `vX.Y.Z` and published to npm as
  the same `X.Y.Z`, even when only one side changed; its section here says which. The
  two numbers had drifted apart in practice: the root discovery manifest showed the
  plugin's version while the README showed the repo's, and plugin 0.2.4, bumped with
  0.10.1's protocol fix, never reached npm — users got that fix with 0.2.5, 24 days
  later.
- **What 1.0 promises** (README, *Versioning*). The store format, the scripts in
  `tools/` and where `engramory_init.py` puts a store, the Claude Code and Codex hooks,
  and the dsh plugin's index cap and its settings `indexName`, `maxLines`, `maxBytes`,
  `indexPath`, `registerSkill`, `injectIndex`, `language` and `skill` change
  incompatibly only in a major version. dsh's companion mode with the types `moment` /
  `upcoming` / `self`, social mode with its file refusals and the bridge `speaker`
  stamp, and the settings and memory pages are experimental and may change in a minor
  version. A security fix
  may change what an unsafe configuration does in any release, and says so here. The
  limits are what they were (SKILL.md §8): the guards cover the matched file tools
  only, and curation is model-followed.
- **The number is checked.** `tests/test_dsh_plugin.py` fails when the plugin's
  `package.json`, the root manifest, the newest heading here and either README's
  status line disagree.
- No change in behaviour: the plugin's code is 0.3.0's (same runtime digest), recorded
  again end to end on the 12 dsh releases it declares.
- dsh-engramory **1.0.0**.

## 0.13.0 — 2026-10-30

- **A store can be written in Chinese** (SKILL.md §1.1). Note names, the index's type
  headings (`## 用户` / `## 反馈` / `## 项目` / `## 参考`) and the reasoning labels
  (`**为什么：**` / `**怎么用：**`) change; frontmatter keys, `type:` values, dates and
  the index filename do not, so every host and tool reads the store whichever language
  wrote it, and a mixed store is valid. Naming rules for both languages: unique and
  specific (the store is one flat namespace), no characters a pointer or `[[link]]`
  cannot carry, about 40 characters at most; a type keeps one heading. On dsh, the
  skill, its trigger text and the injected index follow dsh's language — the one chosen in
  dsh's Settings → General, else that of the system dsh runs on — and are Chinese, rule for rule, when it is
  Chinese; `language` (`zh`, a regional form like `zh-CN`, or `en`) pins one. A Chinese
  system's existing English store gets its new notes in Chinese; a mixed store is valid.
- **The doctor reads Chinese stores.** It accepts the Chinese labels — anchored like
  the English ones, so a sentence that opens with 为什么 is not a label — names them in
  its errors only for a note written in Chinese, and compares filenames, pointers,
  wikilinks and names without case or Unicode form: macOS can return NFD where an
  editor wrote NFC, and two normalisations of one name are now a duplicate slug.
- **Three optional types for a companion's own life** (SKILL.md §2.2), for a companion
  character the user chats with — the community's 大肥鱼, or any persona. They are split
  by how each is kept, not by topic: `moment` (`## 经历` in a Chinese store), something
  that happened with the user, with its date — many expected, kept, folded by month into
  `archive/` when the index fills; `upcoming` (`## 约定`), something coming up in the
  user's life — asked about once its date passes, and rewritten as a `moment` once the
  user has said how it went, never with an invented outcome; `self` (`## 我自己`), a
  change in the character itself, such as a nickname — updated in place, never folded.
  A `moment` or `self` note is corrected in place and deleted only when the user asks
  to forget. None needs Why/How. Tie-breaks with the four: a lasting fact about the
  user (a birthday) stays `user`, and what the user asks of the character stays
  `feedback`. §4, §5, §6 and the report contract name the exceptions.
- **dsh companion mode (大肥鱼模式)**: `companion: true` adds the three types above to the
  skill, and companion rules after the injected index: when the agent plays a character,
  recall on any message, a greeting included; speak of memory in character; never claim
  a save that did not happen; never write ID numbers, card numbers or passwords.
- **dsh social mode**, a choice inside companion mode for a character other people can
  talk to as well — one wired to QQ, WeChat or Douyin through a bridge plugin. With
  companion mode on, `audience: social` turns it on (the default, `private`, gives every
  conversation the memory), and then only the user's own
  conversations get the memory: one the user has written in, in dsh's own window, and
  nobody else has. dsh stamps every user message
  with its source, and its browser client sends each prompt with a request id and the
  browser's time zone; a host-only session projection (`engramory:speakers`) folds who has
  written in each session. Everything else is someone else's — any kind dsh's own
  producers do not use (a bridge's `plugin:<name>`, or any other) or dsh's plain `user`
  kind, a program calling dsh web's API,
  `dsh headless`, an automation's conversation before the user writes in it, a caller dsh
  names as not the owner — and once anyone else has written, the conversation stays
  theirs; dsh's own producers decide nothing. A bridge marks the owner's own messages
  with `speaker: { role: 'owner' }` on their source, and its own notices with
  `role: 'none'` (the plugin README's standard for bridge authors). Anyone else's
  conversation gets no index, a note saying so, and file tools that may name files only: a
  directory is refused (grep, glob and directory views walk trees that may hold a
  store), and so is any path into a store, by path segment as written and as the OS
  resolves it — links, case, Unicode form, 8.3 short names, a store not created yet —
  and at the real location of a store relocated through a link or junction (the global
  one, those from the session's directory up, the pinned one). A subagent is the user's
  own while its live parent is, read afresh on every call, and nobody else has written to
  it directly; a fork is judged by its own history, the inherited part included. It fails
  closed — no session, a projection registration refused, a parent not live, a path over
  64 segments, a network path — and it is best-effort, not access control: a shell tool
  reads any file, and a program can imitate dsh's page (SECURITY.md). Answers to the
  agent's questions, scheduled prompts and the message a slash command adds carry no
  author and count as nobody's. A run on a real dsh
  (0.2.1-rc.5) found, before release, that dsh computes a step's runtime context before
  it commits the messages that step delivers: judged on commits, the user's first message
  got the note and an outsider's first message in the user's conversation got the memory.
  A message now counts from the moment it is queued (`agent/inbox/spliced`); checked
  again on that dsh with messages typed in its window, sent through its API with and
  without a time zone, and after a restart. Cross-review (GPT and DeepSeek) then found
  kinds no dsh producer uses taken for nobody's, a subagent's remembered parent role
  outliving an outsider's message to the parent, an outsider writing to a subagent
  directly, a refused projection registration read anyway, then a plugin's bare message to
  a subagent taken for its task, a subagent with no parent named, and the owner's own
  `/plan <text>` closing their conversation, then overlapping commands, a command whose
  end was never logged, a fork-backed subagent's inherited task, and checkpoints taken
  back without a coherence check. Who gets the memory was first a part of companion mode,
  built on persona presets and a list of the user's session ids; before release it became
  a setting of its own, since a companion the user alone talks to needs none of it (and
  its scheduled messages would lose the memory), a popular persona plugin applies its
  persona without a preset, and a list of ids cannot follow a bridge that opens a new
  session for every message.
- **A settings page on dsh** (the plugin's first browser half, `client.js`). On the
  Plugins page, Engramory's own page sets companion mode (a switch) and, while it is on,
  its memory access (private or social), and the index cap. It saves through dsh's own profile editor (validated, written
  to the profile's `cordis.patch.yml`, plugin reloaded, or the file left as it was),
  refuses a save made against settings changed elsewhere, and writes defaults as
  absence, and refuses a save when the profile it would rewrite holds a `!!js` value. Its
  route is reached only by the owner — a signed-in browser, or a program holding the
  owner's login: dsh answers 401 without it and 403 to a cross-site request, so an agent
  cannot switch social mode off. Plain script, no build, React from the page, host theme tokens,
  Chinese and English. The package now also exports display metadata (`locale/*.json`)
  and an icon. Cross-review (GPT and DeepSeek) and runs on a real dsh found, before
  release: a second row of the package claiming the route (or having the page save its
  config), fetches without a deadline (body included), default caps pinned into the
  profile, a `!!js` value taken for a default, and the row id read from the tree-scoped
  `entry.id` (`include:engramory`) instead of `options.id`.
- **A memory page on dsh.** A *Memory* entry in dsh's sidebar opens a read-only page
  listing the stores recall can use — the global store and each workspace's project store,
  found as recall finds one, or the pinned index's directory — with each index's size
  against the cap and its notes' names, by type, and its archive. A name opens the note
  in the desktop's default app through dsh's own opener (shown as text where dsh cannot
  open on its machine); no note's text reaches the page. Companion mode and its memory
  access sit at its top and save as they are switched. Its route answers the owner only,
  as the settings page's; it lists asynchronously, one listing at a time, within fixed
  bounds, never looks into a workspace on a network share path or one whose folder now
  leads elsewhere, never lists a note that is a link, and opens only a note or the index it
  finds again by name, directly in a store it finds again by id, its real path checked once
  more just before dsh's opener (checks on paths: a process changing the store's files at
  that very moment could still redirect what the desktop opens); *Open the folder* shows
  the index in the file manager rather than opening a folder. Cross-review (GPT and DeepSeek) of the
  design, before any code, found the synchronous store discovery recall uses unfit for a
  page that walks every workspace, workspaces whose folder had become a link, an archive
  note's address colliding with a store note's, and a relative `indexPath` that no page
  can resolve; of the code, a file or folder swapped for a link between the checks and the
  opener (a folder could then have been opened as a program), quick clicks queuing without
  bound, Windows 8.3 names judged unlike recall, a frontmatter ending at the head's last
  byte, an index past recall's read under a larger cap called over it, and settings that
  failed to load hiding the switches for good.
- **Companion and social mode's context is required.** On a real dsh, a persona preset
  that turns optional runtime context off (dsh-persona `includeRuntimeContext: false`, as
  the shipped `minimal` preset does) left the owner with no memory at all. With either
  mode on, the memory and its rules, and social mode's note, are a runtime context marked
  `required`; with both off, the index stays optional.
- **On dsh, the skill says where the store is.** With the plugin alone — as from dsh's
  plugin market — the store is the global one, `$DSH_HOME/.engramory-memory/`, named in
  the skill with its full path; the AI creates it on its first save. A project's own store
  (`.engramory-memory/` in its root) is created by the user only (the installer's
  `--project-root`); where one exists, what holds only in that project goes there, and
  what is about the user, the companion's own life, and anything unsure stay global. The
  skill also forbids writing an index anywhere else or searching the disk for memory; with
  `injectIndex: false` it says where a project's own store would be — between the working
  directory and the project's root, nearest first, never a link — and only there; it names
  the configured index, not `MEMORY.md`, throughout. In social mode it gives no full path
  (every conversation reads the skill): the user's own conversations are told the store's
  path in their runtime context whenever its index is not shown there, and the skill
  closes the store to any other. Before
  this, a plugin-only install never said where: on a real dsh, a model in a fresh
  workspace searched the user's home folder and read an old memory backup, then wrote its
  first index into the session's directory, where recall and the memory page never look.
- **SKILL.md §0 names the default store as the installer makes it:** `.engramory-memory/`
  at the root of the active project (it said `memory/`), noting that a host may default
  elsewhere — on dsh, one global store under `$DSH_HOME`.
- **dsh: the cap guards the index recall reads, in three cases where it did not.**
  A relative `indexPath` — and on Windows one rooted without a drive, `\notes\INDEX.md` —
  is now resolved against each session's working directory by the guard, as recall always
  resolved it; the guard keyed it once against dsh's own process directory, so the file
  each session recalled could grow past the cap while one nobody used was guarded. An
  `indexName` that is not a plain file name (a path separator, `:`, `.` or `..`) now falls
  back to `MEMORY.md`, as an empty one does: recall read the nested file it named while the
  guard compared base names. A profile that used one keeps its old index unread: move that
  index to `MEMORY.md` beside its notes, or pin it with an absolute `indexPath`. And on
  Windows a path is now resolved by the OS for the guard's identity, as for the stranger
  filter: Node's JS realpath kept an 8.3 short name (`PROGRA~1`, `AVERYV~1.MD`), so a
  write through one — to a pinned index, or to one matched by a long `indexName` — was
  not the guarded index (where the OS will not resolve a path, Node's walk is used, as
  before). All three date from dsh-engramory 0.2.x. With them, a pinned index's identity
  is found on every write rather than once at start, so a folder on its path that becomes
  a link later is still matched; and a project store's index is in its project only when
  both resolve, never by spelling alone.
- **Defaults are otherwise unchanged in English.** With companion mode off, private, and
  English (an English dsh or system, or `language: en`), the injected index and every
  guard verdict are byte-identical to 0.12.4 (34 outputs compared), and the skill differs
  from 0.12.4's only by the section on where the store is, the recall line pointing to
  it, and its first sentence ("Each store is canonical" for "One canonical store"); its
  description and trigger text are unchanged. Four rounds of cross-review (GPT and DeepSeek) found, before release, a
  stranger planting a store that did not exist yet, forks inheriting the owner's role,
  case / 8.3 / junction / dangling-link aliases past the filter, a tree search over
  another project's store, a
  stray argument standing in for a search root, subagents stranded after a restart, unbounded sync I/O on long paths, and the
  skill telling a companion conversation that a greeting gets no recall.
- dsh-engramory **0.3.0**.

## 0.12.4 — 2026-10-29

- **On dsh, the index is now in context without a read.** Recall used to depend on
  the `AGENTS.md` block telling the agent to read `MEMORY.md` at the start of a task —
  a step a model can skip, and one the memory plugins dsh users compare us with do not
  ask for. The plugin now puts the index into dsh's runtime context on every step
  (`ctx.systemPrompt.context()`, after dsh's own contexts): the project store — the
  nearest `.engramory-memory/` between the session's directory and its git root, found
  the way dsh finds a project's `AGENTS.md` — and the global one under `$DSH_HOME`,
  where `engramory_init.py dsh` puts them, or `indexPath` alone when it is set. It is
  re-read whenever it changes, so a write shows on the next request; framed as notes,
  not instructions, that may be stale; and passed through literally (`interpolate:
  false` — dsh's prompt interpolation throws on a malformed `{{`, which a note title
  can contain). It is cut at the cap — 200 lines / 25 KB by default, the BOM counted as
  the guard counts it — with a line telling the model the rest is left out of this
  snapshot and the index needs compacting: the cap now means on dsh what it was always
  meant to mean. `injectIndex: false` turns it off; a host whose prompt registry has no
  runtime context keeps the guard and the skill and goes without. The built-in skill
  says to use the injected index when it is there and to read the file when it is not.
- **Recall cannot be turned into a read of another file.** A cloned repo chooses its
  project store, but a store whose real path leaves the project root — a symlink out of
  the checkout, to a credentials file say — is not read, and the check is repeated
  whenever the file changes. The global store is the user's own and is not confined;
  `indexPath` opts any location in.
- **It costs about a stat per store per step.** dsh calls the context synchronously on
  every step, so the walk up to the project root is cached per directory for ten
  seconds, and an index is re-read only when its size or mtime changes — then only as
  far as the cap. `$DSH_HOME` is resolved as dsh resolves it (`~` expanded, made
  absolute), else `~/.dsh`. Cross-review (GPT and DeepSeek) found the containment gap,
  the unconditional "already in context" in the skill, the `$DSH_HOME` mismatch and the
  per-step reads before release.
- **The end-to-end check covers it.** `tests/dsh_e2e/run.py` seeds a project store
  in the session's directory and requires its marker line in the first model request
  on any release that renders runtime context — every one checked so far, 0.1.5 to
  0.2.2.
- dsh-engramory **0.2.8**.

## 0.12.3 — 2026-10-29

Both fixes answer reports by @LarryE135 (#20, #21, filed 2026-10-20 with reproducers,
for an independent plugin review). The relative-path half of #20 is the bug 0.12.2
fixed — reported nine days before we found it ourselves, in an issue we had not yet
read.

- **A symlink under another name wrote the index past the cap** (#20). dsh follows a
  symlink, so a write to `idx.md -> MEMORY.md` lands on the index; the guard decided
  on the name it was called by and let 300 lines through — pinned to `indexPath` or
  not, although the README promised a pinned index is "compared by identity". The
  guard now decides on the file the write lands on: pinned, by identity with no name
  check first; unpinned, by the name of the path or of the file it resolves to. The
  path resolution this costs is paid by write-type tools only. Cross-review found a
  second shape of the same bug: on Linux/macOS dsh walks `link/../idx.md` physically,
  to the parent of the link's target, while the guard collapsed the `..` lexically
  first (Node's `realpathSync` resolves before it walks) and named a different file —
  so a write could still slip through, and a pinned guard could refuse an unrelated
  one. Paths are now resolved with the OS's own realpath there.
- **A FIFO or a device under the index's name could hang or flood the host** (#21).
  Guards run synchronously on the host's main thread, and the guard read whatever
  answered to the name with an unbounded `readFileSync`: a FIFO blocked it forever, a
  symlink to `/dev/zero` grew the process past a gigabyte. Only a regular file is read
  now: a stat first, so a device is not even opened (some drivers block in open
  itself), then a non-blocking open (POSIX), a check on the open descriptor, and
  bounded chunked reads. Anything else counts as unreadable, which the guard already
  treated as "nothing to measure". Reads stop at 1 MiB (or 4× `maxBytes`, capped at
  16 MiB): an index past that is sized by the filesystem, so a whole-file write is
  still refused for growing it in bytes and always passes for shrinking it. Its line
  count is unknown and is not guessed — a low guess would refuse a shrinking rewrite —
  so past the read limit only bytes are capped. An edit of such an index cannot be
  simulated without the whole text and passes, as on any index the guard cannot read.
- **An edit is sized before it is built, and the guard can no longer throw.** The
  same allocation as #21, reached through an edit's arguments instead of the disk:
  `replace_all` multiplies `new_string` by every match, and the guard built the whole
  result just to measure it — a kilobyte index with each character replaced by 64 KB
  is 64 MB, by a megabyte a gigabyte, past V8's string limit, where the `RangeError`
  escaped the guard and broke the host's tool call (and a heap-exhausted host aborts,
  which no catch survives). The result is now sized from the match count first —
  `new_string` measured as it will be once CRLF is normalised, without normalising it,
  since that copy alone exhausted a small heap for a 4 MB argument of nothing but
  CRLF — and one too long to build is judged on lower bounds of its UTF-8 bytes and
  lines, by the same grow-past-the-cap rule (with a lone surrogate anywhere, the byte
  bound falls back to the length: two of them meeting at a seam are one 4-byte pair,
  so per-replacement sums could over-estimate and refuse falsely). Unexpected
  exceptions let the call through, as the Python guard does, and nothing builds an
  array of a text's lines any more. All found by cross-review.
- dsh-engramory **0.2.7**. Tests: symlink alias (pinned and not), `link/../`
  (pinned to the landing file, pinned elsewhere, unpinned), FIFO and `/dev/zero` in a
  child process with a deadline (a hang would otherwise hang the test runner too), an
  over-limit index, a directory under the index's name, `replace_all` and all-CRLF
  edits in a child whose 32 MB heap could not hold the result, an emoji edit under a
  20 MiB cap, lone surrogates meeting at a seam — 47 cases. On macOS all 47 pass, and
  the 0.2.6 code fails the seven that pin these fixes (the FIFO one by its deadline,
  the `/dev/zero` and `replace_all` ones by exhausting the child's heap); on Windows,
  which has no FIFOs and lets this user make no file symlinks, 43 pass and four are
  reported as skipped rather than counted as passes.

## 0.12.2 — 2026-10-29

- **On dsh 0.2, an edit through a relative path could grow the index past the cap.**
  dsh 0.2 gave every session its own working directory and a `working_directory`
  tool to move it, and its `write`/`edit` resolve a relative `file_path` against that
  directory. The guard kept resolving against the process's cwd, so after a cd an
  edit of a bare `MEMORY.md` found no current file to measure and went through: on
  dsh 0.2.1-rc.2 the published 0.2.5 let one grow the index to 253 lines, and dsh
  reported success. The same mismatch had the opposite effect on compaction — a
  shrinking rewrite of an over-cap index was measured against an empty file and
  refused. The guard now reads each session's directory from dsh's `workingDirectory`
  service and resolves paths the way dsh's local backend does. The service is picked
  up reactively, like the skill registry: `inject` is still `['tools']`, so the cap
  never waits for it, and every 0.1.x release — which has no such service — keeps
  resolving against the process's cwd as before. Nothing errored on the way in;
  the end-to-end run caught it only because `working_directory` was a tool nobody had
  classified, and working out what it did turned up the rest.
- **On a CRLF index, an LF `old_string` slipped every edit past the guard** — on
  every dsh release, not just 0.2. dsh's edit matches on LF-normalised text (file,
  `old_string` and `new_string` alike) and writes the result back in the file's own
  line endings; the guard matched the raw text. On a CRLF `MEMORY.md` — the usual
  shape on Windows — the `old_string` a model sends was "not found", the guard
  predicted no change, and dsh applied the edit. The simulation now normalises and
  restores line endings the same way, and drops a leading BOM as dsh's decoder does,
  so an edit is sized in the bytes dsh actually writes back. Found by cross-review of
  the fix above, then reproduced on the real host.
- **The end-to-end check covers both.** `tests/dsh_e2e/run.py` now writes a CRLF
  index and edits it with an LF `old_string` on every release, and on a release that
  offers `working_directory` it cds into the store and edits a bare `MEMORY.md`; each
  must come back refused with the disk unchanged. `working_directory` is classified
  in `REVIEWED_TOOLS`. Before the fix, the published 0.2.5 failed both on dsh
  0.2.1-rc.2 and the CRLF one on 0.1.7-rc.1 as well. 0.2.6 passed on eleven releases
  (Windows), each declared in `dsh.compatibility.dshReleases`: 0.1.5-rc.3,
  0.1.7-alpha.1, 0.1.7-alpha.2, 0.1.7-rc.1, 0.1.7-rc.2, 0.2.1-alpha.5, 0.2.1-rc.1,
  0.2.1-rc.2 (npm `latest`), 0.2.1-rc.3, 0.2.1-rc.4 (`next`) and 0.2.2-alpha.2
  (`alpha`).
- **The compatibility display range now reaches into 0.2** (`>=0.1.0-rc.7
  <0.3.0-0`). dsh never reads it — from 0.2, `dsh plugin add` refuses a plugin whose
  `engines.dsh` or `@deepseek-ai/dsh*` peers the running release does not satisfy,
  and the plugin declares neither, on purpose: a range there would turn "nobody has
  run it on this release yet" into a hard refusal.
- dsh-engramory **0.2.6**.

## 0.12.1 — 2026-09-24

- **"Installs and activates on current dsh builds" had last been checked on rc.7.**
  The sentence was true when it was written, in August, against dsh 0.1.0-rc.7. dsh
  then shipped nineteen releases — somewhere along the way its model traffic moved
  from OpenAI chat completions to the Anthropic Messages API — and nobody ran the
  plugin on any of them. It still works; the point is that nobody knew. The one
  directory that asks for proof acted on the gap: DSH-Store (dsh.store) delisted
  dsh-engramory on 2026-09-21 because no exact compatibility record covered any of
  dsh's three newest releases. Re-checked end to end on dsh 0.1.5-rc.3 (npm
  `latest`), 0.1.7-alpha.1, 0.1.7-alpha.2 and 0.1.7-rc.1 (Windows): installed with
  `dsh plugin add`, the `engramory` row present in the composed profile, the skill
  advertised to the model, a 260-line write and an edit past the cap refused by the
  guard through dsh's real tool pipeline with nothing reaching the disk, a 3-line
  write landing byte for byte, every tool dsh offers accounted for, and a clean
  `dsh plugin remove`.
- **The check is now a script, and a compatibility claim now needs it.**
  `tests/dsh_e2e/run.py` does all of the above for any list of dsh releases with no
  API key: dsh goes into a throwaway npm prefix and `$DSH_HOME`, and the model's side
  is `fake_llm.py`, a scripted stand-in for the DeepSeek API that speaks both wire
  formats. The disk is read after every step, so a host that printed the refusal and
  wrote anyway could not hide it behind the next write; a tool dsh adds that nobody
  has classified fails the run until someone decides whether it can write past the
  cap. `--record` writes the outcome to `tests/dsh_e2e/results.json` with a digest of
  what dsh loads (code, bundle patch, loading fields). The releases that passed are
  declared in the plugin's `package.json` under `dsh.compatibility.dshReleases` — the
  exact-record field DSH-Store reads — and `tests/test_dsh_plugin.py` refuses a
  `compatible` there unless a passing run of the same plugin version *and the same
  digest* is on record, and refuses an empty map: neither a version bump nor a quiet
  code change can carry the claim forward. What it cannot see is dsh shipping newer
  releases; the harness README says when to re-run. Not in CI: every release is an
  `npm install` of ~500 packages.
- **The peer dependency that only ever produced a warning is gone.** dsh-engramory
  declared `@deepseek-ai/dsh-tools >=0.0.1-rc.1` as a peer. Nothing imports it and no
  profile carries it as a direct dependency, so every `dsh plugin add` ended with
  pnpm's "Issues with peer dependencies found". The range directories display moved to
  `dsh.compatibility.dsh`, which DSH-Store reads before falling back to peers:
  `>=0.1.0-rc.7 <0.2.0-0`, a display range: its floor is the first build any 0.2.1+
  ever activated on, its ceiling keeps every 0.2 build — prereleases included — out
  until a run says otherwise, and only `dshReleases` is a claim that something was run. A test pins the
  plugin to `node:` imports and no dependency fields.
- dsh-engramory **0.2.5**. The guard and the skill are untouched: same caps, same
  refusal, same decision table.

## 0.12.0 — 2026-09-23

- **The store had a size rule for the index and none for anything else.** Found by
  compacting the author's own store: the index sat comfortably under its caps at
  126 lines / 18.9 KB, yet 34 of 172 notes were over 15 KB and the largest was
  57 KB — a `project` note that had grown into a PR-by-PR timeline, costing ~20k
  tokens on every recall while claiming to be "one fact". Nothing in the protocol
  or the tools could see that. Two of the four things that went wrong were pure
  discipline the rules already covered (retire completed work, merge before
  creating); the other two were measurement gaps, fixed here:
  - `engramory_doctor.py` now reports **bloated notes** — any note over
    `ENGRAMORY_NOTE_WARN_BYTES` (default 12 KB), summarised on one line largest
    first — and **leaky index lines**: an index line whose prose, once its
    `](path.md)` targets and `[[wikilinks]]` are stripped, exceeds
    `ENGRAMORY_LINE_WARN_BYTES` (default 200). Measuring prose rather than raw
    length is the point: a line of six pointers with one-word hooks is fine, one
    pointer followed by a paragraph is the leak that eats the byte cap while the
    line count still looks healthy. Both are INFO, exit code unchanged — they
    measure a symptom, and a store that was clean yesterday stays clean today.
  - The Claude Code hook adds the same per-line measure as a **nudge only**: when
    an edit *adds* a leaky line it says so in `additionalContext`, rides along
    with the existing WARN/OVER text when both apply, and stays silent for an
    edit that rewrites or removes already-leaky lines (so compaction is never
    nagged). It never denies for this; only the index caps deny.
- **A fourth compaction step: split conclusion from history.** SKILL.md §6 had
  pointer-ify / merge / archive, none of which helps a note that is legitimately
  live but has accreted its own timeline. Step 4 keeps the slug and rewrites it
  as the conclusion layer (invariants, decisions, pitfalls, how to resume) and
  moves the dated record, whole, to `archive/<slug>_history.md` — nothing is
  deleted, the index line does not change, and recall pays for the conclusion
  only. Applied to the author's five largest notes: 57 → 9 KB, 56 → 5 KB,
  51 → 11 KB, 46 → 5 KB, 45 → 16 KB. §6 also states the two budgets in words
  (one hook + link per index line; a note past ~12 KB is a timeline), and the
  same sentence reaches `rules-snippet.md` and the Kiro steering file.
- `engramory_check.py` refuses a directory argument with EX_USAGE instead of
  answering it. `os.path.getsize` on a directory returns the directory entry's
  own size (48 KB for a big one on NTFS), which sailed past the byte cap and
  printed a confident OVER about an index that was never read; a caller that
  passed `memory/` instead of `memory/MEMORY.md` acted on that fabricated verdict.
- 12 new tests (doctor: bloated note, threshold override, leaky line, pointer-heavy
  line not flagged, wikilinks count as pointers; hook: nudge within caps, never
  denies, silent on rewrite / removal / pointer-heavy line, rides along with WARN,
  env override). `hooks/INSTALL.md` documents the new variable.

## 0.11.0 — 2026-09-08

- **A store of conclusions had no way back to the evidence.** Engramory deliberately
  keeps curated facts rather than raw history: a note says *the retry wrapper must
  stay — it is a correctness fix*, not the session where that was worked out. That is
  the right trade for recall, but it leaves three questions unanswerable from the
  store alone — what was the reasoning behind this terse note, is this stale one still
  true, and what was discussed but never written down. New `tools/engramory_trace.py`
  searches the host's own transcripts for exactly those cases: `engramory_trace.py
  "streaming parser"` to find where a topic was argued, `--show <session-id>` to
  replay one session (which lands directly on the origin session where the host
  stamps one onto a note). Local and read-only — nothing is uploaded, indexed, or
  embedded, and the store itself is never touched.
- **Scoped as a convenience, not a protocol change.** `SKILL.md` does not mention it
  and does not need to: unlike `engramory_check.py` / `engramory_doctor.py`, which
  exist to *enforce* the index cap and the write rules, nothing in the discipline
  depends on this tool. It is also Claude Code only — it parses that host's JSONL
  layout — so putting it in a protocol that is otherwise host-agnostic would hand
  other hosts an instruction they cannot follow. Documented in `README.md` under the
  Claude Code install instead.
- Two behaviors worth naming, both learned the hard way against a real store. It
  searches **only what was said** by default (`--tools` opts tool calls and output
  back in): in a tool-heavy session the large majority of `user` records are tool
  results, and a host that re-injects standing context every turn means a term drawn
  *from* a memory otherwise matches dozens of copies of that memory's own history.
  And it prefilters with a **byte scan rather than shelling out to ripgrep** — `rg` is
  absent from many real PATHs (it often exists only inside a host's bundled
  environment), so that call silently degrades to parsing every transcript; worse, two
  matching engines means two case-folding rules, and anything the external filter
  drops the Python matcher never sees.

## 0.10.1 — 2026-08-31

- **"At the start of a task" had no lower bound, so a greeting was a task.** Every
  standing surface told the agent to recall at the start of a task and to run a
  completion checkpoint at the end of one, and nothing in the protocol said what is
  *not* a task. On a host with native auto-memory that costs nothing visible — the
  index is already in context — so the gap stayed invisible for as long as the
  project has had it: the recall clause dates to the first commit, not to 0.10.0's
  new checkpoint. Off such a host it is a real file-tool call, and behind a chat
  bridge that gives every incoming message its own session, a bare "hi" bought a cold
  start and a full tool chain before anyone got an answer. `SKILL.md` §4 now opens
  with **what counts as a task**: a turn, a message, or a session is not by itself
  one; a task is user-directed work whose handling could depend on what the store
  holds, read-only work (analysis, diagnosis, planning, review) included. §5 adds the
  mirror clause — the end of a turn is not task completion, and an empty checkpoint
  never justifies opening the store.

- **Two clauses keep the fix from becoming an escape hatch.** Neither is decoration:
  a first draft shipped without the second and cross-model review took it apart.
  *Length decides nothing* — a one-word reply that picks an option or carries on work
  underway inherits that task, so "1" answering "which of these three?" is the middle
  of a task, not small talk. *Material in hand decides nothing* — a diff pasted for
  review is a task even though every line needed to answer it is on screen; what the
  store holds is not the diff, it is how you are meant to review one. Without that
  second clause the exemption swallowed exactly the read-only work the paragraph
  above it had just called a task.

  One consequence is deliberate and worth stating plainly: **an isolated "1" with no
  visible context still recalls.** An ambiguous short input is resolved by what the
  conversation was already doing, and treated as a task when that is unclear — a
  needless recall costs a little context, a missed one costs the discipline. Making
  small talk cheap on a per-message bridge is the bridge's job, not the protocol's.
  A rule keyed on "no resolvable request and no visible task context" could exempt
  that "1" without ever measuring length; this one deliberately does not, because in a
  per-message session the previous turn is invisible by construction and guessing
  wrong there skips the discipline silently. A policy choice, not a logical necessity.

- **The bound reaches every surface an agent actually reads.** `rules-snippet.md`,
  the Kiro steering template, and the dsh plugin's registered skill body carry it;
  the read-only reader snippet gets the recall half only and stays free of a write
  side. It is also in `SKILL.md`'s frontmatter and the dsh skill metadata, because
  those descriptions drive implicit selection on a progressive-disclosure host — an
  unbounded trigger there invites the same over-firing the block exists to stop.
  `tests/test_protocol_sync.py` and `adapters/dsh/plugin/test.js` assert long whole
  phrases rather than keywords, and pin the inversions review turned up — a shorter
  version of these assertions passed a text reading "it is false that a turn is not by
  itself a task … infer it from length". They are still substring checks and the test
  now says so: they catch a rule deleted, reworded past recognition, or drifted on one
  surface, which is the failure that file exists for. They do not prove the prose
  around them agrees, and a snippet written to contradict itself is a review problem,
  not something an assertion settles.

- **The derived surfaces had quietly widened the rule.** The authority text says a
  task is work whose *correct* handling could depend on what the store holds; the
  snippets and the dsh body said "whose handling", which is a different set — "output
  OK verbatim" has a settled correct answer the store cannot change, yet an agent can
  always argue its *handling* might depend on a style preference. All five now match
  `SKILL.md`, and the wording is asserted, since a derived surface drifting from the
  authority is the exact failure `test_protocol_sync.py` was written for.

- **Codex adapter: what a chat bridge actually pays for.** A new section separates the
  two costs, because only one of them is this protocol's. Engramory decides whether a
  message is a task; the *bridge* decides whether a message starts a Codex session at
  all, and a session that has already begun cannot be made cheap by any wording in
  `AGENTS.md`. It also flags that the optional `UserPromptSubmit` hook has no matcher
  — on a per-message bridge its bookkeeping runs per message — and suggests leaving
  the hooks out of that kind of install. `README.md` and `README.zh-CN.md` point at it
  from the Codex install step.

- dsh-engramory **0.2.4** ships the same bound in its registered skill body and in the
  metadata a host matches on. The guard is untouched: same caps, same refusal, same
  decision table.

## 0.10.0 — 2026-08-20

- **A task-completion checkpoint (new protocol).** The spec had a transition sync —
  before a compact, a clear, a new thread — and the retirement rule inside the narrow
  live-note exception, but nothing that said what to do at the ordinary end of an
  ordinary task. `SKILL.md` §5 now names one: promote what the task settled, retire the
  transient state *that task's* live `project` note is carrying, and **write nothing**
  when nothing qualifies. It is a judgement, not a write, and an empty checkpoint is a
  complete checkpoint — the point is to make the decision, not to leave a trace. Two
  clauses exist because of how this fails in practice: never append a per-turn log **to
  the store**, and never touch a file just to mark it fresh. A store that records having
  been updated without recording anything worth updating is worse than one that stayed
  still. A host hook can prompt this; nothing can perform it (§8).

- **Write-side rules that had not reached the layer agents actually read.** The flat
  store layout was in `SKILL.md` and in no snippet at all; the narrow one-live-note
  exception had reached the Kiro steering template but neither `rules-snippet.md` — the
  one every installed write host renders from — nor the dsh plugin. The snippet is what
  an agent has in front of it on the turn it writes; the spec is a document it may never
  open. All three surfaces now carry both, alongside the new checkpoint. The read-only
  reader snippet gets the layout sentence only: a recalling agent needs to know where
  notes live and has no write side to govern. `README.md`, `README.zh-CN.md`,
  `PORTING.md`, and the Kiro and Codex adapter READMEs carry the same rules, so a human
  reading any install path sees what the agent was told.

  Wording that a first pass got wrong, and that the tests now pin:

  - **`at most one`, never `exactly one`.** The spec says a task *may* keep one live
    note. "Exactly one" would make a note mandatory for every unfinished task and
    contradict "when nothing is worth keeping, write nothing" three bullets later. It is
    a ceiling, not a quota — and `SKILL.md` §1/§2 now say `at most one` too, so the
    ceiling reads identically everywhere instead of being paraphrased per host.
  - **Flat, without disowning `archive/`.** "The store is one flat directory —
    `MEMORY.md` plus one file per note" is not true: `archive/` is part of the protocol,
    and the doctor treats an index pointer into it as legitimate. Read-only hosts were
    the acute risk — an agent told the store is flat could refuse a valid
    `archive/…` pointer as an escape. The claim is now scoped to the **active** store,
    with `archive/` named as its one reserved subdirectory.
  - **The per-turn-log ban is scoped to the store.** Unqualified, "never append a
    per-turn log" reads as a whole-project prohibition and contradicts the runbook, which
    explicitly allows a scratch coordination file as long as it is not wired into the
    store.

- **The completion checkpoint is also a load trigger.** A rule that only fires when a
  task ends is useless on a host that loads the skill by relevance unless the skill says
  so: `SKILL.md`'s frontmatter and the dsh plugin's `description` / `whenToUse` now name
  task completion, explicitly including the case that leaves nothing worth saving —
  that one still has a decision in it, and it is the case a "save durable facts" trigger
  never matches.

- **`AGENT-SETUP.md`: a fit check before the survey.** New Step 3b. Some of what people
  mean by "shared agent memory" is a per-turn coordination log or a concurrent team
  handoff channel — append-only, high-frequency, no judgement about what survives, and
  against the one-writer assumption. Naming which half Engramory covers costs a
  paragraph before the install and prevents a specific outcome: adopting it for
  turn-by-turn handoff, finding the discipline too heavy for that job, and concluding it
  is too heavy in general, having never used it for the job it does.

- **The missing-snippet failure, folded into Step 4 rather than given its own step.**
  Step 4 already owned this ground — the four states (`present` / `configured` /
  `active` / `verified`), the "half install looks like a working one" trap, and the rule
  that a deliberate deviation is asked about, never corrected. A parallel section
  restated all three in fresh words, which is how two sections drift apart. What was
  genuinely new now lives in that existing bullet: *why* this layer is the one that gets
  skipped (it is the only one that leaves no trace), that it is reported on its own line
  and never folded into "installed", and two runs of the failure — this project ran for
  weeks with the skill and hook installed and the snippet never pasted in, and a
  downstream team that deliberately dropped the snippet later reported agents "never
  maintained" the store and published a lighter rewrite of the protocol, diagnosing
  content they had removed from their agents' context. Stated carefully: where a host
  loads the skill by relevance the discipline can still reach a task, so a missing
  snippet means **no longer guaranteed**, not "never applies".

- **Regression net for the drift class itself.** 0.6.x shipped a protocol change that
  reached the spec and stopped there. `tests/test_protocol_sync.py` now asserts each
  rule across every markdown standing surface by whole phrase rather than by keyword —
  "flat" and "subdirectories" both appear in a sentence that says the opposite, so a
  keyword pair proves nothing — checks that `SKILL.md` remains the authority for every
  rule a snippet states, and fails when an `adapters/**` snippet or steering file exists
  that no list mentions. The dsh surface is asserted in `adapters/dsh/plugin/test.js`
  against the **registered** skill content, where a comment or dead code cannot satisfy
  it; a Python test keeps that coverage from quietly disappearing.

- `dsh-engramory` 0.2.3 — the registered skill body carries the rules above, and the
  skill's `description` / `whenToUse` now name task completion, so what the plugin
  serves a model has changed. The guard is untouched: same caps, same refusal, same
  decision table.

## 0.9.0 — 2026-08-19

- **`--uninstall`: the wiring can be taken back out.** Re-running any host with
  `--uninstall` reverses exactly what `init` wrote — its marked block in the rules
  file (or the dedicated file a Cursor/Kiro reader owns outright), the copied skill
  tree, and the managed Codex hooks — and `--dry-run` prints the plan first. THE
  MEMORY STORE IS NEVER TOUCHED, nor is its `.gitignore` entry: the notes are the one
  artefact here that cannot be regenerated from this repo. Where install and uninstall
  deliberately differ is the fallback: `_replace_block` may REPAIR a malformed marker
  file because it must end with a correct block present, while uninstall deletes from
  user-owned files and so leaves anything ambiguous byte-identical and says so. A block
  you must remove by hand is recoverable; content deleted on a guess is not.

- **`--uninstall` could delete the memory store, while reporting that it had not.**
  `.codex/engramory/` was removed with `rmtree`, and the only thing standing between
  that and a user's notes was an overlap check against the memory root resolved for
  the CURRENT run. Nothing persists where the store was installed, so the documented
  bare `python tools/engramory_init.py codex --uninstall` compared against the default
  path and deleted a store that had legitimately been created at
  `--memory-root .codex/engramory` (a plain `init` accepts that layout — the
  install-time overlap guard only fires for `--install-skill` / `--install-hooks`).
  The report then printed "Your notes ... are left exactly as they are". Uninstall now
  deletes the two managed scripts **by name** and `rmdir`s the directory only when
  nothing else is left, so it no longer needs to know where the store is; anything
  else in there is kept and named in the report. A shared filename is not ownership
  either, so each candidate is checked for the `Engramory` header both managed scripts
  carry: a user's own `engramory_sync.py` at that path survives. Every filesystem call
  in the delete path now degrades into the report rather than raising — by the time it
  runs the rules block and the skill are already gone, so an unhandled `OSError`
  (a locked file, a permission-denied listing, one of the names turning out to be a
  directory) would have left a half-uninstalled tree and a traceback in place of the
  summary. Containment is re-checked immediately before each `unlink`, matching the
  narrowing `_copy_skill` already does. The closing summary only claims the store is
  untouched when it can actually see it, and otherwise says so and points at
  `--memory-root`.

  The skill directory had the same hole through a different door. Its fingerprint
  check proves the directory **is** an Engramory skill install — it says nothing about
  what else has been put beside it — and `rmtree(skill_root)` then took a store kept
  at that same path (`--memory-root .agents/skills/engramory`, which a plain init
  accepts) along with the skill. It now removes its own payload entry by entry
  (`SKILL.md`, `rules-snippet.md`, `PORTING.md`, `AGENT-SETUP.md`, `LICENSE`,
  `templates/`, `tools/`, kept in one list shared with the installer) and `rmdir`s the
  directory only when nothing else remains, so a clean uninstall still leaves nothing
  behind while a store in there survives and is named in the report.

  Known limits, unchanged and deliberate: the containment re-checks narrow the
  symlink-swap window rather than closing it (Python has no `dir_fd` on Windows), and
  a file that cannot be read is treated as *not* ours — kept and reported, since
  keeping a file we did write costs a line of output while deleting one we did not is
  unrecoverable.

- **Uninstalling one write host deleted a skill another was still using.** `codex` and
  `openclaw` resolve the same `.agents/skills/engramory` and the same `AGENTS.md`, so
  removing either took the shared skill with it: the other host's block stayed in the
  rules file, the skill it refers to was gone, and nothing said so. The reader/writer
  form of this collision was already handled (a reader is refused `--install-skill`, so
  it never deletes one); this is its write-host twin. The skill is now kept, and named
  as still in use, while any other write host's block is still installed - and removed
  by the last one to leave.

- **The cap denied the one write that compacts an over-cap index.** When the index
  exists but cannot be read — a transient lock, a permission problem — the guard has
  no current size to compare against, so every over-cap write looked like growth,
  including the whole-file rewrite a user performs to shrink it. The `Edit`/`MultiEdit`
  path already refused to guess and reported "cap NOT verified" instead; `Write` fell
  through to the growth comparison and denied on that fiction, telling the user their
  compaction "would GROW the memory index". It now reports the same non-blocking
  warning, naming the size the write will produce (which, unlike an edit, is known).
  A within-caps write against an unreadable index stays silent.

- **dsh-engramory 0.2.1: the plugin could never activate — caught by the first field
  install (issue #8).** Two bugs, both invisible to the plain-object test mock and both
  latent while the rc.6 preview blocked third-party installs upstream. The `inject`
  declaration used the older-Cordis `{ required: [...], optional: [...] }` shape, which
  the Cordis dsh vendors resolves as waiting for services literally named
  `required`/`optional` — never provided, so the plugin sat pending forever. And once
  past that, `apply()` dereferenced `ctx.skills` bare, which Cordis' reflective context
  forbids for undeclared services (`cannot get property "skills" without inject`). Now:
  `inject = ['tools']` (every declared service is a hard wait, and the cap must mount on
  profiles with no skill registry), and the skill registered through a reactive
  `ctx.inject(['skills'], …)` child — adversarial review of the first cut caught that a
  one-shot `ctx.get('skills')` probe silently skipped registration whenever the
  registry's fiber activated later than the plugin's; the reactive form picks the
  registry up whenever it arrives and ties the registration's disposal to its lifetime.
  The test mock is replaced by a Proxy that enforces the reflective access rules (a
  regression to a bare read fails every case in the file; a late-activating registry is
  pinned by its own case), and the fix verified twice over: the activation matrix —
  with, without, and with a late-mounted skill registry — against the vendored
  `@deepseek-ai/cordis` resolver, and end to end on a live dsh 0.1.0-rc.7 web profile,
  where 0.2.0 reproduces the reported boot failure byte for byte and 0.2.1 boots and
  serves. Docs that still said "not installable
  upstream" were swept in the same pass: installs work on current dsh builds, which is
  exactly how the bug surfaced. (adapters/dsh/plugin/, published as `dsh-engramory`
  0.2.1)

- **dsh-engramory 0.2.2: an unrelated `MEMORY.md` in any other project was refused,
  with no way out.** The guard matched on basename alone, so a legitimate write to
  some other repo's `MEMORY.md` (or, on Linux, a lowercase `memory.md`) got a real
  refusal telling the user to compact a file that is not a memory index — and
  retargeting `indexName` to dodge it would have left the real index unguarded. The
  Claude Code hook has had `ENGRAMORY_INDEX_PATH` for this; the plugin now has its
  counterpart, `indexPath`, which pins the guard to exactly one file (compared by
  identity: symlinks and `..` resolved, case-folded on Windows only, with a path that
  does not exist yet still guarded on its first write). Basename matching is unchanged
  when it is unset, and an unpinned refusal now carries the way out in its own text.

  Identity is resolved through the deepest ancestor that exists rather than through a
  plain `resolve()` fallback: pinning an index that does not exist yet, under a
  symlinked ancestor, otherwise keyed it by its alias at config time and by the link's
  target on every later call — the two never matched again and the guard silently
  stopped gating its own index once the file was created. The pinned-path check also
  runs only after the tool has been classified as one that can be refused, so a `read`
  or an unknown tool still costs nothing but two string compares, and a refusal names
  the pinned file rather than an `indexName` that is being ignored.

- **Root discovery manifest.** Registry crawlers (plugin.dshdesk.com and the
  `awesome-dsh-plugin` review bar before it) verify a `dsh.bundle` object in the
  repo-ROOT `package.json` — the ecosystem's de-facto convention, and this repo kept
  failing it because the real manifest lives in `adapters/dsh/plugin/`. The root now
  carries a `private: true` manifest pointing at the same bundle patch the plugin
  ships (never published from the root; npm publishing stays in the plugin dir), and
  a test pins root and plugin name/version/patch in step so the duplicate cannot
  drift. Repo also gained the `dsh-plugin` GitHub topic the crawlers key on.

- **A second `init` changed the rules file for no reason.** Replacing the managed block
  appended a blank-line separator even when the block ended the file, so the first
  re-run added one blank line and every later run preserved it — a one-line diff
  appearing out of nowhere in a file people keep in git. Both paths now end a
  file-final block the same way.

- The dsh plugin now ships a Chinese README. The community directories render the
  README of the directory their entry points at (`adapters/dsh/plugin`) and look for a
  translation **only in that same directory**, so the repo-root `README.zh-CN.md` was
  never going to be found — the listing correctly reported the plugin as English-only
  while most of its readers are Chinese-speaking. Two tests keep the pair honest: the
  config tables must document the same field names, and the translation must survive
  the directories' own language sniff (CJK ratio > 3%) in both directions.

- Docs: the install note now says which interpreter to use where (`python3` on
  macOS/Linux, `python` on Windows where `python3` is often a Store stub) instead of
  parenthesising it, since every command below it is written as `python`.

## 0.8.0 — 2026-08-16

- **Index guard: read stdin as raw UTF-8 bytes (P0).** The Claude Code guard read its
  payload through the locale TEXT stream. On a cp936/cp1252 Windows host a real CJK
  payload either raised `UnicodeDecodeError` — falling open through the blanket
  handler, hard cap silently OFF — or "decoded" as mojibake whose re-encoded size ran
  ~1.5× the truth (false denies of compliant writes). The Codex hook had carried the
  correct pattern all along (`_configure_console`); the flagship guard never got it,
  and the suite could not see the hole because `json.dumps` defaults to
  `ensure_ascii=True` — every test payload was pure ASCII. Now: `sys.stdin.buffer` +
  explicit UTF-8 decode, plus two raw-bytes CJK regression tests.
  (hooks/engramory_index_guard.py)

- **dsh-engramory 0.2.0: the guard's decision table now matches the protocol.** All
  latent (the plugin is not yet installable upstream), all real: a shrinking rewrite
  of an over-cap index was refused (210 → 205 blocked — incremental compaction, the
  documented escape, was impossible); every tool naming the index was treated as a
  partial write, so `read` of an over-cap index was refused — recall died exactly when
  compaction was needed; `str_replace_editor` (arguments `path`/`file_text`) bypassed
  the guard entirely; the basename compare was case-sensitive; `indexName: ""`
  silently disabled the guard; a sub-1 cap floored to zero. The guard now mirrors the
  Python hook's rule — deny only a result that is over a cap AND grew — simulates
  `old_str`/`new_str` edits, gates only known mutating tools, and validates its
  config. 21 `node --test` cases pin the new table. (adapters/dsh/plugin/)

- **dsh installer: three installed-but-inert paths.** `$DSH_HOME` was ignored (config
  written to a `~/.dsh` dsh never read when the env var was set); a `--project-root`
  skill install landed in `<project>/skills/`, which dsh does not scan (the scanned
  project roots are `.dsh/skills` / `.agents/skills`); and the user-global block
  rendered RELATIVE store/checker paths, which dsh's file tools resolve against the
  session cwd — pointing into whatever repo the session ran in. Global blocks now
  render absolute paths. (tools/engramory_init.py)

- **CI now runs all seven suites.** `test_codex_hooks`, `test_codex_init`,
  `test_protocol_sync` and `test_dsh_plugin` were never wired into the workflow — and
  the dsh READMEs claimed its suite ran in CI while `python tests/test_dsh_plugin.py`
  exited 0 having run NOTHING (pytest-only import, no script entry; `test_codex_init`
  had the same silent-zero shape). Both gained zero-dependency script runners; the dsh
  suite shells to `node --test` and skips gracefully without node.
  (.github/workflows/test.yml)

- **Generated blocks stopped carrying the human install header.** Every snippet opens
  with instructions for the PERSON pasting it; the installer rendered that into the
  block the AGENT reads each session — on a non-Claude host directing the model at a
  `CLAUDE.md` its host never reads (a captured dsh request confirmed it reached the
  model). (Recorded late — the fix shipped as d23de74.)

- **Three tool P1s from the audit.** The doctor now reports a directory it cannot
  enumerate instead of silently skipping it (a permissions-locked subdir hid its notes
  from every check and the store reported clean); the reader installer refuses a
  `MEMORY.md` symlink that resolves outside the store, so root confinement holds on
  the read-only path too (`is_file()` follows symlinks and accepted it); and the
  Codex-hook state's dropped-session counter coerces an int-valued string/float back
  instead of zeroing it — its docstring said "never silently reset" while the code
  did exactly that on the next persist.

- **Doc sync after the cross-model audit.** Known-limitations in both READMEs no
  longer claim there is "no `scope`" (the optional field shipped); PORTING.md and
  hooks/INSTALL.md now list the dsh adapter, helper and dsh-reader; the Chinese README
  gained the dsh section it was missing; the knowledge-README template no longer
  references a topic "list below" it deliberately does not keep; the doctor's no-scope
  INFO now says "label the ones you KNOW" instead of urging a guess; optional `scope`
  reached the condensed rules-snippet and Kiro steering frontmatter lists.

- **`dsh-engramory` — the cap, as an actual plugin.** The AGENTS.md adapter makes the
  discipline visible inside dsh; what it cannot do is make the index cap *real*.
  `ctx.tools.guard()` can: a synchronous, **monotonic** refusal — once a guard returns a
  reason, no later listener can turn it back into an allow. `adapters/dsh/plugin/` is that
  guard, plus `ctx.skills.register()` so the protocol arrives with the plugin instead of
  depending on a skill root being spelled right. Zero-dependency ESM, no build step; the
  `node --test` suite pins the decision table (including the trailing-newline off-by-one
  that would refuse a legitimate at-cap index).

  Outside Claude Code, dsh is the first host with the cap shim actually written —
  enforced once the plugin is installed and running (Kiro / Hermes / Cursor expose
  equivalent pre-write seams, but no shim exists for them yet).
  It is **not yet installable**, and that is upstream: `dsh plugin`
  shells out to a `pnpm` it does not bundle, and a direct `pnpm add` then dies on
  `ERR_PNPM_FETCH_404` for `@deepseek-ai/dsh-type-meta` — a package the published tree
  depends on but the registry does not carry. Preview packaging, not a plugin defect.
  Published to npm as 0.1.0/0.1.1 (0.1.0 shipped without the `dsh.bundle` manifest and
  installed inert; 0.1.1 fixed that); the 0.2.0 guard overhaul went to npm on
  2026-08-16, just after the 0.8.0 stamp. (adapters/dsh/plugin/README.md)

- **DeepSeek Harness (dsh) adapter.** dsh opened as a developer preview on 2026-08-13 with
  the two rails this protocol needs and no memory system of its own: `agent-instructions`
  loads a hardcoded `["AGENTS.md", "CLAUDE.md"]` candidate list every session, and
  `dsh-skill-filesystem` scans five skill roots. `engramory_init.py dsh` wires both, and
  `dsh-reader` joins the read-only hosts.

  Dogfooding it turned up what reading alone had missed: dsh's *user* skill root is
  `<DSH_HOME>/skills`, not `.agents/skills` beneath it — and installing into the wrong one
  fails **silently**, because the copy lands and the host simply never lists the skill. The
  installer's skill path is no longer hardcoded (`skill_dir`, per host). An earlier claim
  that dsh "cannot auto-discover skills" came from a package-name search that missed
  `dsh-skill-filesystem`; it was wrong, and it is gone.

  Verified against `@deepseek-ai/dsh@0.1.0-rc.6` by pointing `DEEPSEEK_BASE_URL` at a local
  recording endpoint and reading the payload dsh actually sent — no provider key involved:
  the block arrives as a `<system-reminder>` sourced `Instructions from: $DSH_HOME/AGENTS.md`,
  a project-level `AGENTS.md` loads after it, and `engramory` appears in the session's
  advertised skill catalog.

  Then against the real API (`deepseek-v4-flash`): asked a question answerable only from a
  stored note — with no mention of memory in the prompt — the model opened that note and
  answered from it; told one durable fact, it wrote a conforming `feedback` note, added the
  pointer line, ran the checkers, and reported the sync. `engramory_doctor.py` re-run
  independently agreed. It even set `scope: global`, which the always-on block never
  mentions, so it had read the full protocol through the installed skill. Two runs are not
  a reliability claim, but the protocol is not Claude-only. (adapters/dsh/README.md)

- **`scope: global | repo`, optional.** `type` said what kind of memory a note is;
  nothing said how far it reaches. The two are orthogonal, and conflating them is what
  makes `feedback`/`project` the most misfiled pair in the protocol — with asymmetric
  costs: a repo-only rule left global leaks into other projects, where it is simply
  wrong and keeps applying until someone notices; a genuinely global rule filed as
  repo-local state is archived when that project wraps and is then lost for good.
  Absence is never an ISSUE — the field postdates existing stores, and an unlabelled
  reach beats a guessed one — but an invalid value is, because a typo claims a reach
  nothing enforces. `feedback`/`project` with no scope get an INFO nudge; `user` and
  `reference` get none, or every pre-existing store drowns in noise. Deliberately kept
  out of `MEMORY.md`: it governs curation, not recall, and index lines are under a hard
  budget. (SKILL.md §2.1)

- `AGENT-SETUP.md` Hard rule 4 now bounds *reading*, not just repeating. It forbade
  echoing note bodies but said nothing about how much to open, so a run that behaved
  correctly still `cat`-ed every note to establish how many there were — private notes
  read for no gain. Counting, structure and cap questions are answered by the index and
  by frontmatter. (Found by a Claude Code agent walking the runbook, which flagged its
  own excess.)

## 0.7.0 — 2026-07-27

`AGENT-SETUP.md`: a runbook for the agent being asked to install this.

Every existing document assumes a human reader, or an agent that is already set up —
`SKILL.md` is the protocol you follow *after* installation. But the common case is a
user telling an agent "install this for me", and that agent then has to work out, on its
own, which host it is on, what that host can actually enforce, whether a store already
exists, and what may not be touched. Nothing carried that procedure, so it was improvised
every time — and the improvisation went wrong in consistent, predictable ways.

The content is drawn from watching a non-Claude agent actually attempt it, repeatedly.
Each rule below is there because a real run got it wrong first:

- **Two gates, deliberately asymmetric.** Gate 1 (survey) is a *disclosure*: state the
  scope and proceed. Gate 2 (write) is a hard stop. Making both blocking looked safer and
  was strictly worse — whenever nobody answers, a batch run, a CI job, a user who walked
  away, the entire procedure returned **nothing**. An agent cannot detect that case
  either: from the inside, an unattended run is indistinguishable from a conversation.
- **Do not edit existing notes — "not in bulk" was not enough.** Told only that, agents
  reasoned that one note was not a bulk edit and offered to fix it. The rule now covers a
  single note, and forbids the framing too: a store with legacy notes is *working*, and
  calling it "unhealthy" or "90% correct" pressures a non-technical user into authorizing
  edits to their own history — which the agent cannot do correctly anyway, because file
  mtime is not when the fact was last true.
- **The doctor's `fix …:` hints are advice for a human, not a task list.** Agents read
  them as a backlog and offered to burn it down.
- **Find an existing store before proposing a new one.** Offered as equal options, an
  agent suggests whatever directory it happens to be running in — and a user who already
  has a store ends up with two, the old one orphaned. Quiet, and worse than not
  installing.
- **Report to a human, not a diagnostic dump.** Rungs, four-state tables and
  `97 lines / 19.6 KB` mean nothing to the person who asked. Lead with the verdict, use
  their units, and only raise what changes what they do. Also: answer what you can answer
  — a cheap non-destructive check belongs in your report, not in a list of open questions
  for them to resolve.
- **Verify before reporting.** "Configured" and "fires" are different claims; only the
  second is worth anything.
- **Say when you cannot see their machine.** From a sandbox, every "not installed" is a
  false negative that sends the user to reinstall what they already have.

Also
- The runbook ships with `--install-skill`, and each host's standing-rules block now
  points at it — an agent asked to check or repair an install needs it exactly then, when
  the original checkout is usually long gone. Without that pointer it was read in 1 of 3
  runs, purely by chance.

## 0.6.4 — 2026-07-27

The deferred P2 tier from the 0.6.1–0.6.3 audits, cleared. A cross-model review of
the proposed fixes then refuted most of them and surfaced four defects that were
not on the list — including two that destroy data — so this release is larger than
the backlog it set out to close. Every defect below is reproduced by a new test,
except the two hardening items with no deterministic repro: the narrowed TOCTOU
window and the atomic index create.

Correctness
- **An `archive/` index pointer could hide a real orphan.** Files under `archive/`
  and `templates/` are outside the note graph, but a pointer into them was resolved
  through a BASENAME map: with both `foo.md` and `archive/foo.md` present, the
  archive pointer marked the live `foo.md` as indexed, and the doctor reported a
  clean store while a genuinely unreferenced note sat in it. Such a pointer is now
  reported as INFO and credited to nothing. It stays INFO because the protocol
  *requires* the folded-archive index line to remain a pointer (SKILL.md §5). The
  exclusion is case-folded on BOTH sides (pointer and directory walk): on macOS
  `realpath` keeps the caller's spelling, so a pointer written `Archive/foo.md`
  would otherwise have slipped past it and resurrected the same hidden orphan.
- **The installer deleted user content around a block marker.** Markers were matched
  as raw substrings, which conflated two very different files. A genuinely duplicated
  `BEGIN` made the splice run from the FIRST begin to the END, silently dropping
  every line in between; and a file where the user merely *quotes* the marker in
  prose ("wrap it in `<!-- BEGIN … -->`") was treated as malformed — skipping the
  real replacement AND deleting that user line. A marker now counts only as a whole
  line, which is how the installer writes it.
- **A dangling `MEMORY.md` symlink was written through.** `exists()` is False for a
  broken link, so the symlink refusal was skipped and `copy2` created the template
  at the link's target, outside the store. The check is now unconditional and runs
  first.
- **A miscased `[[wikilink]]` was reported as broken.** Index pointers already
  case-folded when the filesystem said the file existed; wikilinks matched exactly,
  so on Windows/macOS `[[Foo]]` → `foo.md` was reported as a dangling link *and*
  `foo.md` as an orphan — a clean store exiting 1. Both paths now resolve the same
  way, by probing the link's own spelling and letting the filesystem decide.
  `[[note.MD]]` also no longer becomes `note.MD.md`.
- **An unquoted frontmatter value lost a trailing quote.** The parser ran
  `.strip('"').strip("'")` over every value, so `description: he said "hi"` became
  `he said "hi` — and `created: 2026-01-01"` was quietly repaired into a valid date.
  Quotes are now stripped only from an actually-quoted value, one pair at a time.
  A malformed pair (`"foo""`) is reported instead of silently accepted; a
  backslash-escaped inner quote stays valid, because real stores contain them.
- **`mailto:` pointers were treated as local paths.** It is the one allowlisted
  scheme with no `//` authority, so folding it into the `://` alternation dropped
  it — contradicting the documented allowlist.

Concurrency
- **The Codex state lock could be taken from a live writer.** It declared a lock
  stale once its mtime was 30 s old and simply unlinked it — true of a dead owner,
  but also of one that merely paused on a slow disk, a suspended laptop, or a
  breakpoint. Both processes then ran the same read/modify/write and the later
  clobbered the earlier; worse, release unlinked by PATH unconditionally, so the
  displaced writer deleted the *new* owner's lock on its way out. Exclusion is now
  a kernel lock on an open descriptor (POSIX `flock` / Windows `msvcrt`), which
  cannot be taken from a live holder and is released by the OS if that process
  dies — so crash recovery, the one real problem the stale-takeover solved,
  still works. The (now empty) lock file is deliberately left on disk.

Hardening
- **The emitted recovery command could not run.** A session id beginning with `-`
  was parsed as an option by the receiving `argparse`, so the single command the
  hook hands out on a blocked manual compaction failed with "expected one
  argument". It now uses `--session-id=<id>` and `--` before the positional.
- **`SessionStart.source` is stored as an enum**, not 64 characters of whatever the
  event carried. It arrives in an untrusted event and `status --json` prints
  session records straight back into a model's context.
- **Symlink-escape checks are re-run immediately before each write, delete, and
  copy**, instead of only in the run's preflight. This narrows the TOCTOU window
  rather than closing it, and `SECURITY.md` now says so plainly.
- **`MEMORY.md` is created atomically.** An interrupted `copy2` left a truncated
  index, which every later run then adopted as "kept existing" — permanent, silent
  damage.
- **A failed install now reports what landed.** Nothing is rolled back (several
  targets are user-owned files), so the run prints the completed steps and names
  the two that a re-run will NOT repair on its own: a truncated index is kept, and
  a half-copied skill dir is kept without `--force`.

Tests
- **CI was running fewer tests than it appeared to.** `tests/test_tools.py` doubles
  as a dependency-free script, and its `if __name__ == "__main__"` block sat in the
  MIDDLE of the file — `_main()` collects `test_*` from `globals()` at call time, so
  the 14 tests defined below that block (including everything added in 0.6.1) were
  silently skipped in CI while passing locally under pytest. The runner now sits at
  the end of the file, with a comment saying why it must stay there; the script and
  pytest paths both collect 108. One new test also had to drop its `monkeypatch` /
  `capsys` fixtures, which the script runner cannot supply.
- `tests/test_state_lock.py` is new and wired into the CI matrix: lock semantics
  differ per platform (POSIX `flock` vs Windows `msvcrt`), so it has to run on all
  three, and it uses a real second process — the two-writers-at-once failure has no
  single-process repro.
- **The test harness dropped stderr.** `_run` returned stdout only, but every
  installer refusal is a `raise SystemExit`, which prints to stderr — so any test
  asserting on a refusal was vacuous *exactly where the refusal fired*. Two symlink
  tests would have started failing the moment the runner fix above let CI reach them
  on a platform where `os.symlink` succeeds. Both streams are returned now.

Upgrading
- **Do not run 0.6.3 and 0.6.4 against the same store at the same time.** The two
  lock schemes cannot see each other: 0.6.3 takes the lock by CREATING the file,
  0.6.4 by locking an already-open one, so each would happily enter a critical
  section the other holds. There is no fix that keeps interoperability without
  reintroducing the displacement bug (0.6.3 unlinks any lock file older than 30 s,
  including 0.6.4's). `.codex/engramory/engramory_sync.py` is a COPY made at install
  time, so after upgrading, re-run `engramory_init.py codex --install-hooks --force`
  to replace it — then re-trust the hooks in Codex's `/hooks`.

Docs
- `templates/MEMORY.md` reopened the settled `user`/`feedback` split by listing
  "durable preferences" under `user` without SKILL.md §2's disambiguation — a
  reply-style preference is `feedback`. The template now carries it.
- SKILL.md documents the restricted grammar's quoting rule; the doctor docstring,
  `SECURITY.md`, and the Codex adapter README are updated to match the new lock,
  `source`, and installer behavior.

## 0.6.3 — 2026-07-26

A documentation-drift sweep after three fast releases: every doc and module
docstring re-checked against the code it describes. Two items turned out to be
code bugs rather than wording, and were fixed as such.

Code
- The doctor truncated every echoed frontmatter fragment **except** an invalid
  `created`/`updated` value, so a multi-megabyte bad date could still be echoed
  near-whole. It now goes through the same bounded quoting.
- The Codex hook fenced the untrusted state diagnostic in `additionalContext` but
  repeated it **unfenced in `systemMessage`** — fencing one copy and not the other
  defeats the purpose. Both are fenced now.
- Removing the `.codex/hooks.json` ignore rule now checks provenance: only a rule
  carrying this installer's comment marker is removed. A rule the user wrote
  themselves is left alone (and said so), instead of being silently un-ignored.

Docs corrected to match the code
- The index guard's docstring still described the pre-0.6.2 behavior it lost
  ("an unreadable index is treated as empty … a growing write still stays gated"),
  which is exactly the claim 0.6.2 fixed. `CONTRIBUTING.md` likewise still said the
  guard "fails open silently" in all cases.
- The doctor's docstring omitted the non-remote-URL check and the bounded reads,
  and named a narrower remote-scheme set than `_is_remote_url` accepts.
- `engramory_check`'s docstring claimed the hook "enforces the cap on every edit";
  it enforces it for the tools it matches, not for shell/MCP/external writes.
- `engramory_sync`'s docstring said the cap evicts the oldest unsynced records;
  it evicts CLEAN records first and only drops unsynced ones when those alone
  exceed the cap.
- `PORTING.md` claimed `tools/` are all read-only validators — `init` and `sync`
  both write.
- `hooks/INSTALL.md` still gave the unscoped "reuse the host's native memory
  directory" advice that 0.6.1 scoped everywhere else.
- The three recall snippets (`rules-snippet`, Kiro steering, reader snippet) never
  got the root-confinement rule added to `SKILL.md` §4.
- The Kiro steering file's sync omitted durable references, doctor, the cold-start
  test, and the reporting details, while its README claimed parity with `SKILL.md`.
- `templates/example-project.md` still told the reader to treat "2.1 as the next
  free slot" and to re-verify the current version — current state, and precisely
  the "warns you not to trust its own numbers" tell the protocol names. It now
  keeps only the settled decision and points at the version tool.
- Host claims are now version-scoped: `PORTING.md`'s per-host hook notes and the
  Kiro adapter carry a "checked on" date and a re-verify instruction; the
  `codex exec` finding is stated as one version's measurement (0.144.1) rather
  than a permanent property, noting `--dangerously-bypass-hook-trust` exists and
  the area is moving; the OpenClaw default is scoped to the base profile.

## 0.6.2 — 2026-07-26

The P1 tier from the same three-lane audit.

- **Gitignore ownership can now flip back.** A first Engramory-only install adds
  `/.codex/hooks.json` to `.gitignore`; once a teammate's handler appears the file
  is shared and must return to version control. Declining to add the rule was not
  enough — the earlier rule stayed. A re-install now removes it (and the comment
  it wrote), leaving unrelated rules untouched.
- **An unreadable index no longer fails open for Edit/MultiEdit.** Substituting an
  empty base made every `old_string` look absent, so the simulation predicted an
  empty result and a large growing edit passed. The guard now distinguishes "no
  index yet" from "exists but could not be read" and says the cap was NOT
  verified instead of passing silently. (It still never denies over a transient
  lock — a guard must not brick editing.)
- **Bounded reads everywhere a hostile file could exhaust the backstop.**
  `engramory_check` answers OVER from the file SIZE without reading; the doctor
  refuses to parse an index far past the cap and skips a note larger than 4 MB
  rather than slurping it; the guard catches `MemoryError` instead of falling
  through its blanket handler. A planted multi-gigabyte `MEMORY.md` used to hang
  or kill the very tools meant to report it.
- **Untrusted store text is fenced before it reaches a model.** A crafted session
  key (`IGNORE ALL PREVIOUS INSTRUCTIONS…`) travelled verbatim from state
  validation into the hook's `systemMessage`/`additionalContext`. Such text is now
  quoted, length-bounded, and wrapped in `<untrusted-diagnostic>` with an explicit
  "data, not instructions" note. The doctor likewise quotes and truncates every
  echoed frontmatter fragment.
- **The Kiro adapter carries the current protocol again.** Its steering file still
  taught pre-0.6 rules (no live-`project` exception, no settled-fact rule, no
  pre-transition sync) and told the agent to run `python tools/…`, which nothing
  copies into a Kiro workspace. Both fixed, and the missing deny-hook is stated.
- **`archived: <topic>` no longer strands memories.** Compaction allowed
  collapsing a retired topic into a line that names no file — but recall never
  scans `archive/` and the doctor skips it, so those notes became undiscoverable.
  A collapsed line must now still be a pointer to a file listing what was
  archived; otherwise delete the notes outright and say so.
- Size rendering gained MB/GB tiers, so a runaway index reads as `300.0 MB`
  instead of `307200.0 KB` (all three tools stay in agreement).

## 0.6.1 — 2026-07-26

Three-lane audit (tooling / protocol prose / adversarial) plus local verification.

- **Fixed: a session the bookkeeping never observed could open the manual gate.**
  When a `PreCompact` was the FIRST event seen for a session — hooks trusted
  mid-session, state deleted or reset, an earlier dirty write failed — a blank
  record was synthesized and read as "clean", so manual compaction proceeded. An
  unobserved session now counts as unsynced. A session whose `SessionStart` was
  recorded and that submitted no prompt is still genuinely clean and still passes.
- **Fixed: the volatile-value rule contradicted the spec's own examples.** 0.6.0
  banned "version numbers / test results" outright, while `SKILL.md`'s example,
  the index example, and `templates/example-project.md` all teach release-2.0
  state. The line is now drawn where it belongs — **settled fact vs. current
  state**: "2.0 shipped on 2026-01-15" is fine (the event cannot be falsified by
  time); the version you are on now, the tip commit, and the current test count
  are not, and the note records where to read them.
- **Fixed: installer writes could truncate user-owned files.** `AGENTS.md`, a
  dedicated rules file, and `.gitignore` were written with a truncating
  `open(..., "w")`, so a disk-full/I/O error/kill in between left the user's file
  empty or half-written. All install writes now stage and `os.replace`.
- **Fixed: three holes in read-side store confinement.** `init` adopted an
  existing `MEMORY.md` on `exists()` alone, so a symlinked index was "kept" and
  every later recall read the target; doctor skipped any pointer containing
  `://`, making `file:///…/x.md` an "external URL" that reported clean; and the
  recall protocol never told the agent to confine pointers to `<MEMORY_ROOT>`.
  All three are closed — a non-remote scheme is now an issue, genuine
  `http(s)` links still pass, and §4 states the containment rule.
- **Fixed: "use the host's memory directory" was over-generalized.** It is right
  for a host whose memory is plain files you control (Claude Code) and wrong for
  one that manages its own (Codex Memories, OpenClaw, Hermes) — where it invites
  exactly the two-writer conflict `PORTING.md` warns about. `SKILL.md` §0/§7 and
  both READMEs now scope it.

## 0.6.0 — 2026-07-26

Protocol/docs
- **One canonical store for memory and task continuity.** Engramory does not add
  a `handoff` type or parallel handoff folder. A live `project` note may carry an
  unfinished task's goal, status, decisions, constraints, blockers, and next
  step; `feedback` remains limited to corrections/workflows reusable across
  tasks.
- **Unified continuity sync before deliberate compact/clear/new-thread
  transitions.** The documented pass is scan → dedup/update → project → reusable
  feedback → durable references → retire stale/completed transient state →
  check+doctor → cold-start sufficiency.
- **The anti-drift negative scope stays hard.** Continuity does NOT loosen the
  rule that memory never restates code/git. A `project` note may keep only
  *stable* pointers (branch name, issue/PR number, file path), always re-verified
  on recall; *volatile* values (commit hashes, version numbers, test results,
  timings) are never stored — the note records where to read them instead.
- **Write reporting is explicit.** After a memory write/sync, the agent reports
  added, updated, archived, and skipped items (with reasons; deletions are named
  under archived), plus index line/byte size and the check result.
- **Codex lifecycle-hook contract documented without overstating automation.**
  `SessionStart` may remind recall, `UserPromptSubmit` may mark dirty, and a
  manual `PreCompact` may gate for explicit sync. Automatic compaction must fail
  open with a warning/`needs_reconcile` to avoid a deadlock. Hooks assist timing;
  they do not classify notes or generate a guaranteed semantic summary.
  Project-scoped hooks must be reviewed/trusted and verified with `/hooks`.
  The optional installer path is `--install-hooks --mode explicit|assisted`;
  assisted adds proactive milestone reminders but still requires the agent-run
  semantic sync and explicit `mark-synced`.

Codex adapter
- **Optional lifecycle runtime shipped.**
  `hooks/codex/engramory_codex_hook.py` implements bounded `SessionStart`
  navigation, prompt-free dirty bookkeeping on `UserPromptSubmit`, and a
  `PreCompact` gate that blocks only a known manual trigger. Automatic, missing,
  and future/unknown triggers fail open visibly and retain `needs_reconcile`.
- **Auditable sync acknowledgement shipped.** `tools/engramory_sync.py` keeps
  bounded per-session bookkeeping in `.engramory-codex-state.json`.
  `mark-synced` is idempotent, checks the index path and hard caps, and never
  generates or edits semantic memory.
- **Installer support.** `engramory_init.py codex` now accepts
  `--install-hooks` and `--mode explicit|assisted`, conservatively merges
  unrelated `.codex/hooks.json` handlers, installs managed scripts under
  `.codex/engramory/`, preserves existing memory stores, and tells the user to
  inspect/trust the project hooks with `/hooks`.
- **Fixed: the session cap could strand the current session.** Once every slot
  held unsynced work, bookkeeping raised instead of pruning, so an arriving
  session was never recorded. The hook then blocked manual compaction while
  naming that unrecorded id, and the `mark-synced` command it printed could only
  answer `unknown session id` — the emitted recovery was impossible to follow.
  The cap now evicts the OLDEST unsynced records, keeps the current session, and
  carries a `dropped_unsynced_sessions` count (surfaced by `status`) so dropped
  unsynced work is never silently forgotten.
- **Fixed: an unprovable state record could open the manual gate.** A session
  record with a missing/non-boolean `dirty`, or generations contradicting a clean
  flag (`synced_generation` behind `dirty_generation`), was read as clean and let
  a manual compaction through. Such a record is now treated as unsynced —
  fail-closed — while an honest, self-consistent clean record still passes.
- **Fixed: unreadable state produced a dead-end instruction.** When state or the
  sync runtime cannot be loaded, the blocked-compaction message now points at
  `status` (which lists real session ids) or at the broken runtime path, instead
  of a `mark-synced` command that cannot resolve.
- **Honest limits documented, not papered over.** Two structural limits are now
  stated in `adapters/codex/README.md` instead of being discovered in use:
  installing a project hook does **not** enable it (Codex disables project hooks
  until the project is trusted, and the per-handler trust is content-hashed, so
  re-running the installer invalidates it); and non-interactive `codex exec` does
  **not** fire these lifecycle hooks — measured on 0.144.1 with a valid,
  successfully-parsed config. The per-prompt cost (~1.2–1.4 s, synchronous
  because Codex has no async hooks) is documented too, along with why the
  PowerShell `-EncodedCommand` layer must not be "optimised" away: `cmd.exe /C`
  strips the outer quotes of a command line beginning with a quote, and a
  space-bearing interpreter path must be quoted.
- **Machine-local config is treated as such.** Codex 0.144.1 has no project-dir
  variable for hook commands, so every generated path is absolute and
  unshareable. The installer now gitignores `.codex/hooks.json` when Engramory is
  its only owner — and deliberately does not when the file also carries someone
  else's handler, since that file is a normal shared Codex surface. New
  `--hook-python` picks the interpreter that gets baked in; the default is
  whatever Python ran the installer, which silently breaks every hook if it was a
  throwaway virtualenv. The install summary now names the interpreter and states
  that the hooks are inactive until trusted.
- **P0 regression coverage.** Script-level black-box and installer tests cover
  fresh-session navigation, dirty manual compact → sync → retry, fail-open
  auto/unknown compaction, prompt non-persistence, idempotent acknowledgement,
  hard-cap/symlink validation, mode guidance, hook failure visibility,
  conservative install and upgrade behavior, generated Windows launch commands,
  and the continuity protocol contract. Real-host discovery and trust remain a
  `/hooks` verification step.

## 0.5.1 — 2026-07-24

Hardening + honesty pass from a two-model deep audit (Claude × Codex at max reasoning
effort), verdicts grounded in the current Claude Code hooks schema/docs and a live-hook
experiment — on Claude Code 2.1.218 a user-settings `PreToolUse` hook fired for a
*subagent's* over-cap `Write` too (both the main loop's and the subagent's writes were
denied), so "subagent edits bypass the guard" did not reproduce there. No behavior
changes for a correctly-installed hook; the code fixes are init/validator hardening.

Fixed
- **init refuses a `--memory-root` overlapping the skill install dir.**
  `--memory-root .agents/skills/engramory --install-skill --force` would `rmtree`
  the very directory holding the memory store (data loss); either direction of
  containment is now refused up front. Without `--install-skill` nothing touches
  the skill dir, so that layout stays allowed.
- **init refuses writing through a symlink that escapes `--project-root`** —
  `AGENTS.md` / `.gitignore` / a dedicated rule file / the skill dir that *resolves*
  outside the project root would rewrite an unrelated external file (the same
  boundary doctor enforces on the store). All written paths are preflighted
  **before any side effect**, so a refusal never leaves a partial init behind
  (the preflight ordering itself was caught by the codex re-review of the first
  version of this fix). A deliberate out-of-tree layout should point
  `--project-root` at the real location.
- **doctor reports duplicate frontmatter keys as an ISSUE.** Last-value-wins let a
  second `type:` silently reclassify a feedback note as `reference` and dodge the
  Why/How requirement. Zero false positives on a real 142-note Claude Code store
  (top-level and `metadata:`-nested keys are disjoint there).
- **check renders custom byte caps correctly.** `ENGRAMORY_HARD_BYTES=1000` printed
  a contradictory `cap … / 0 KB` (integer division); now uses the shared `_kb`
  formatter (exit codes were always right).

Docs
- **Absolute claims scoped to what the hook actually gates.** "the index never
  enters an over-cap state" (README en/zh, this changelog's unreleased note),
  "the *deterministic backstop* the model cannot skip" (hooks/INSTALL.md) and
  "runs on every edit — deterministic" (PORTING.md) contradicted the repo's own
  §8 disclosure; all now read "for the matched edit tools (`Edit|Write|MultiEdit`)"
  with a pointer to SKILL.md §8.
- **Bypass disclosure names today's real channels**: shell tools are Bash,
  PowerShell and a background Monitor command (README en/zh, SKILL.md §8,
  SECURITY.md) — not just a "Bash redirect".
- **Install-time fail-open warning + self-test** (hooks/INSTALL.md +
  settings.snippet.json): if the configured interpreter cannot be spawned
  (`python3` on stock Windows), Claude Code treats it as a *non-blocking* hook
  error and the edit proceeds — the guard silently never fires. Added a quick
  post-install check: a 250-line `Write` to a scratch `MEMORY.md` must be denied.
- README (en/zh), bounded-index section (was Unreleased): Claude Code's native
  follow-ups — v2.1.186 (2026-06-22) nudges the agent to compact a near-cap index,
  v2.1.210 (2026-07-14) makes an over-cap write an explicit error instead of a
  silent truncation. Both fire *after* the write lands; the hook's niche stays the
  *pre-write* deny, for the matched edit tools.

Verified
- +5 tests (89 tool + 29 hook = 118), green; doctor re-run clean (structure) on a
  real 142-note store with zero new dup-key false positives.

## 0.5.0 — 2026-07-04

Generalize the read-only reader (0.4.0's `codex-reader`) to **any host** — one writer, N
readers. Additive and backward-compatible: `codex-reader` keeps working unchanged; the write
hosts, `rules-snippet.md`, the tools, and the Claude Code hook are untouched.

Added
- **Reader host family `<host>-reader`** in `engramory_init.py`: `codex-reader`, `claude-reader`,
  `openclaw-reader`, `hermes-reader`, `cline-reader`, `windsurf-reader`, `cursor-reader`,
  `kiro-reader`. Each wires that host to RECALL (read-only) from a store another agent owns and
  writes, landing the recall block in **that host's own always-loaded rules file** — a marked
  block in a shared file (`AGENTS.md` / `CLAUDE.md` / `.clinerules` / `.windsurfrules`), or a
  dedicated rule file with the required frontmatter (Cursor `.mdc` `alwaysApply: true`, Kiro
  steering `inclusion: always`). All keep the 0.4.0 read-only guarantees (no store, no write
  tools, refuses `--install-skill` and an in-store `--project-root`).
- **Honesty flag.** Only `codex-reader` is dogfooded end-to-end here; the others are wired from
  each host's *documented* rules-file format and the tool prints an "unverified — confirm your
  host loads it" note on init (and the adapter README table marks which is tested).

Changed
- `adapters/codex-reader/` → **`adapters/reader/`** (`README.md` + host-neutral
  `reader-snippet.md`), covering the whole family; README/INSTALL links updated. The
  `codex-reader` marker and behavior are unchanged.

Hardened (from a codex + multi-agent review)
- The read-only "don't touch the store" guard now checks the actual **target rules file**, not
  just `--project-root` — so a nested rules file (e.g. Cursor `.cursor/rules/*.mdc`) can't land
  inside a store like `<root>/.cursor`.
- A freshly created marker-mode rules file is titled with its own name (`# CLAUDE.md`), not a
  hardcoded `# AGENTS.md`.
- Cline/Windsurf use the single-file form (`.clinerules` / `.windsurfrules`, still read by
  current versions); the adapter README notes the newer rules-directory alternative.
- `engramory_init` is now ascii/OEM-console crash-safe (reconfigures stdout like the doctor/check
  tools) and its `--help` is ASCII-only — a Unicode ellipsis had made `--help` raise
  `UnicodeEncodeError` on a strict ascii console (caught by a final codex re-review of the fixes).

Verified
- All four injection shapes smoke-tested (AGENTS.md / CLAUDE.md marker; Cursor `.mdc` + Kiro
  steering frontmatter). +9 tests (84 tool + 29 hook). Green on Windows + a real Mac (py3.9).

## 0.4.0 — 2026-07-04

New **read-only Codex reader** adapter — additive and backward-compatible; the existing
adapters (codex, openclaw, kiro) and the Claude Code hook/skill deployment are untouched.

Added
- **`codex-reader` host in `engramory_init.py`.** Wires Codex to *recall* from a store that
  another agent (typically Claude Code's native auto-memory) **owns and writes** — for the
  pattern where Claude Code is the curator and you delegate a task/sub-agent run to Codex and
  want it grounded in the same memory. It is **read-only**: creates no store, touches no
  `.gitignore`, installs no write tools, and uses a recall-only snippet (no write protocol).
  `--memory-root` MUST point at an existing store (it refuses otherwise — it never creates
  one). Its `AGENTS.md` marker is distinct, so it coexists with a write `codex` block. The
  read-only guarantee is enforced up front: it refuses `--install-skill` (which would copy the
  write tools) and refuses a `--project-root` inside the store (which would write into it).
- **`adapters/codex-reader/`** — `README.md` (why read-only = the single-writer invariant,
  data-egress caveat, setup) + `recall-snippet.md` (the read-only recall rules: read the index,
  open only relevant notes, verify before acting, **never write** — surface durable facts to
  the user instead).

Verified
- End-to-end: a Codex run wired only with the reader block read `MEMORY.md`, opened the one
  relevant note, and returned the fact — under `codex exec -s read-only` (physically no write).
- +6 tests (read-only points at an existing store / refuses a missing one with no partial write
  / coexists with the write `codex` block / no write tooling in the block / refuses
  `--install-skill` / refuses `--project-root` inside the store). 75 tool + 29 hook tests pass.

Unchanged
- The write `codex`/`openclaw`/`kiro` adapters, `rules-snippet.md`, the doctor/check tools,
  and the Claude Code `PreToolUse` hook are all byte-for-byte unchanged; new behavior is gated
  behind per-host config that defaults to the existing path.

## 0.3.3 — 2026-07-04

Correctness, portability, and a security-boundary fix surfaced by a cross-model
(GPT-5.5 codex) review. Backward-compatible; the doctor now reports two additional
defect classes (escaping symlink notes, case-only slug collisions).

Security
- **doctor no longer follows a symlink out of the store root.** A *note* file that
  resolves (via symlink) outside `MEMORY_ROOT` is flagged and skipped, not read (new
  `escaped-note` triage bucket); a `MEMORY.md` *index* that is itself an escaping symlink
  is refused before it is read. Both close a path where a planted symlink could make
  doctor open an arbitrary file and echo a fragment of it (a malformed-frontmatter line,
  or a `.md`-looking link target) into its report. This mirrors the escape check already
  enforced on index pointers; the store is attacker-influenceable input (SECURITY.md).
  The containment test was also hardened (correct at a drive / filesystem root) and shared
  across notes, index, and pointers. Regression tests run on Linux/macOS CI (symlink-
  privilege gated on Windows).

Fixed
- **Hook install snippet uses the exec form.** `hooks/settings.snippet.json` now sets
  `"command": "python3"` + `"args": [<abs path>]` (no shell), so the script path is passed
  literally (no backslash/quoting pitfalls) and `python3` — the interpreter that actually
  exists on most macOS/Linux — is the default. The old shell-form `python "..."` snippet
  could fail *silently* where a bare `python` is absent (common on macOS). `hooks/INSTALL.md`
  and the hook's own wire-up docstring updated to match.
- **doctor duplicate-slug check is case-insensitive.** `foo.md` and `FOO.md` (which coexist
  on a case-sensitive FS but collide on macOS/Windows) are now reported as a portability
  defect, not silently accepted.
- **doctor resolves wikilink aliases and anchors.** `[[slug|Alias]]` and `[[slug#Heading]]`
  now resolve on the slug (no more false "no target file" info); a path-carrying
  `[[dir/slug]]` is reported as unresolvable rather than basename-collapsed (which could
  wrongly rescue an unrelated same-named note from orphan status).
- **Hook docstring matches behavior.** Clarified that a non-UTF-8 index is decoded lossily
  (sized by raw bytes) while only an *unreadable* index is treated as empty — both still
  gate a growing write.
- **doctor no longer reports a false orphan for a miscased index pointer on macOS.**
  `os.path.realpath` canonicalises filename case only on *Windows*, not macOS, so a
  miscased-but-existing pointer kept its miscased basename, missed the real note, and was
  reported as an orphan. doctor now case-folds a resolved, existing pointer back to the
  real note key (verified on a real Mac; caught by the new macOS CI job — exactly the
  class of bug it was added to find).

Changed
- **CI matrix adds macOS.** `macos-latest` joins the os matrix (the project has
  `python`-name, path, and symlink platform-sensitive points, and many users are on macOS).
- **rules-snippet notes the 150-line / 20 KB soft warning** (not just the 200 / 25 KB hard
  cap) and that a native auto-memory host (Claude Code) already loads `MEMORY.md`, so
  re-reading it at task start is redundant there.

## 0.3.2 — 2026-06-24

Third host adapter (Kiro) — docs-only, backward-compatible. Motivated by a real report
of Engramory overflowing the context window on Kiro: the cause is Kiro's default
`inclusion: always` on steering files, so notes dropped into `.kiro/steering/` load into
every request.

Added
- **Kiro adapter (`adapters/kiro/`).** A `README.md` plus a ready-to-copy
  `steering-engramory.md` template (`inclusion: always`) that carries the discipline and
  injects the live index via `#[[file:.engramory-memory/MEMORY.md]]` — the Kiro-native
  equivalent of Claude Code auto-loading `MEMORY.md`. Notes live in a **non-steering**
  `.engramory-memory/` folder, opened on demand.
- **Context-overflow footgun documented.** README (EN + zh), PORTING.md, and the adapter
  README all warn: do **not** put detail notes in `.kiro/steering/` (default
  `inclusion: always` → every note in every request → overflow); only the index belongs
  in always-loaded steering. `.gitignore` the store, commit the steering pointer, and do
  not add the store to `.kiroignore`.
- **PORTING.md** gains a Kiro row in the host table and a Kiro rung-1 entry: a CLI
  `PreToolUse` hook with `matcher: fs_write` + `exit 2` is the same shape as the Claude
  Code guard, so a deterministic cap is possible — but the IDE may pass empty `toolArgs`
  (issue #7375, CLI-only deny) and the CLI hook is reported broken on Windows 11 (issue
  #8264). No shim is shipped/tested yet, so the Kiro cap is rules + `engramory_check.py`
  (best-effort), per Engramory's honesty rule.

## 0.3.1 — 2026-06-20

Docs patch — corrected and sharpened the Hermes (Nous) porting facts after verifying
against Hermes's own docs/source. Docs-only, backward-compatible.

Changed
- **Hermes always-loaded rules channel is `AGENTS.md` / `.hermes.md`, not `SOUL.md`.**
  `SOUL.md` is real and always-loaded, but it is Hermes's *identity/persona* slot
  (#1 in the system prompt), reserved for tone — standing operational rules belong in
  the project context files (`AGENTS.md` is Hermes's own recommended place, which also
  matches the Codex/OpenClaw adapters).
- **Don't take over Hermes's native memory.** Its `memory` tool writes a frozen-snapshot
  `MEMORY.md` + `USER.md` that are **already hard-capped in code** (2,200 / 1,375 chars
  ≈ 1,300 tokens) with error back-pressure + exact-duplicate rejection — so Engramory's
  index cap is redundant there and its atomic-files-plus-index recall model doesn't fit a
  single always-injected file. Run Engramory as a **separate plain-file store** (like the
  Codex adapter) instead; its value-add on Hermes is the ontology + Why/How + negative-scope,
  which the native store lacks.
- **Hook scope + caveat.** The `pre_tool_call` matcher `write_file|patch` guards an
  Engramory *separate-store* index (the agent's file writes); it does not — and need not —
  intercept the code-capped native `memory` tool. Noted the reported `pre_tool_call`
  non-firing bug in some worker/dispatch contexts (issue #25204): verify before relying.

## 0.3.0 — 2026-06-15

Second host adapter (OpenClaw) + accurate cross-host porting facts. Minor bump,
backward-compatible.

Added
- **OpenClaw init adapter.** `tools/engramory_init.py openclaw` bootstraps an OpenClaw
  workspace (default `~/.openclaw/workspace`): a marked block in `AGENTS.md` (loaded
  every session), the protocol under `.agents/skills/engramory` (OpenClaw auto-discovers
  it), and a separate `.engramory-memory/` store. The `init` tool now takes a host
  argument (`codex` | `openclaw`) over a shared, idempotent core; the two adapters use
  distinct markers and coexist in one `AGENTS.md`.
- **OpenClaw adapter docs** — `adapters/openclaw/README.md`. Honest reliability model:
  the index cap is rules + `engramory_check.py`. OpenClaw's deterministic deny path is a
  `before_tool_call` *plugin* (TypeScript), **not** Engramory's Python shell hook, so the
  guard does not drop in — a hard cap there means writing that plugin (not shipped here).

Changed (docs)
- **PORTING.md** host table corrected and extended (Cursor → `alwaysApply` + auto
  `.agents/skills`; added OpenClaw and Trae). The cap degradation ladder now lists the
  real, non-interchangeable per-host deny mechanisms — Hermes `pre_tool_call`, Cursor
  `preToolUse` (new/flaky), OpenClaw `before_tool_call` plugin, Trae none — each
  cross-checked against the host's 2026 docs. Only the Claude Code hook is tested here.

Tests
- +2 (91 total): OpenClaw bootstrap, and Codex + OpenClaw coexisting with distinct
  markers (re-running either leaves the other intact).

## 0.2.0 — 2026-06-15

First host adapter beyond Claude Code. Minor bump: new functionality, fully
backward-compatible (existing Claude Code setups are untouched).

Added
- **Codex init adapter.** `tools/engramory_init.py codex` bootstraps a Codex project:
  creates a conservative memory store, adds a marked Engramory block to `AGENTS.md`,
  optionally installs the full protocol under `.agents/skills/engramory` (Codex
  auto-discovers Agent Skills there), and adds a `.gitignore` entry when the store
  lives inside the project. Re-running is idempotent.
- **Codex adapter docs.** `adapters/codex/README.md` documents the recommended
  `AGENTS.md + .agents/skills + separate plain memory folder` wiring, and is explicit
  that the index cap on Codex is rules + `engramory_check.py`, **not** a deterministic
  deny hook (the `PreToolUse` hook is Claude-Code-only).

Hardened (init)
- `AGENTS.md` block editing tolerates malformed markers from a hand-edit: a reversed
  (`END` before `BEGIN`) or dangling single marker no longer crashes, and never
  deletes the surrounding user content (stray marker lines are dropped, a fresh block
  appended).
- Fails fast with a clear message if the source tree is incomplete (instead of a raw
  `FileNotFoundError` mid-copy); `--force` help now states it recreates the whole
  `.agents/skills/engramory` directory.

Tests
- Init coverage for Codex bootstrap, idempotence, external/kept memory roots, the
  malformed-marker no-data-loss guarantee, and `--force` replace-vs-keep (+5; 89 total).

## 0.1.13 — 2026-06-15

Pre-public-release hardening (the repo goes public at this version). A multi-agent
pre-publish audit — adversarially verified, every finding reproduced — turned up one
red-CI blocker and two real robustness gaps. All fixed; no change to the protocol or
to what the doctor/hook consider valid.

Fixed (CI / tests)
- **Green CI on Linux.** `test_doctor_miscased_pointer_is_not_false_orphan` baked in a
  case-insensitive-filesystem assumption and failed on case-sensitive Linux — yet the
  tool was *correct*: a miscased pointer to a path that doesn't exist there is a
  genuine "missing file" + a genuine (not false) orphan. The test is now
  filesystem-aware (probes case-folding, asserts "clean" on Win/mac and "missing file"
  on Linux), so CI is green on every OS in the matrix.

Fixed (tools)
- **CLI tools no longer crash on a strict ascii / OEM console.** `engramory_doctor`
  and `engramory_check` print an em-dash / `§` in their normal verdict text, which a
  Windows cp437/cp850 console or a POSIX `C`/ascii locale cannot encode — it raised
  `UnicodeEncodeError` instead of printing the report. Both now reconfigure stdout to
  `backslashreplace`, so the report always prints. (The hook was never affected — it
  emits ascii-safe JSON.)
- **`-h` / `--help`** on both tools now prints usage and exits 0 (previously `--help`
  ran a scan of `.` on the doctor, or read as an unreadable path on check).

Changed (docs)
- **README.md** install step now matches README.zh-CN word-for-word in intent: only
  the Claude Code cap adapter is written and tested; on every other host you write and
  verify the thin I/O shim yourself.

Tests: +4 (84 total).

## 0.1.12 — 2026-06-14

A self-directed multi-agent deep audit (then adversarially verified, each finding
reproduced on a real sample). ~21 raw findings deduped to ~8 distinct, cross-platform
robustness ones; two suggestions were declined as over-engineering (see end).

Fixed (doctor)
- **UTF-8 BOM** no longer makes a valid note read as "no frontmatter block" — notes
  decode with `utf-8-sig` (Windows editors / PowerShell write a BOM by default).
- **No more false "orphan" on case-insensitive filesystems (Windows/macOS).** A
  pointer whose case differs from the file (`feedback_git_workflow.md` → file
  `feedback_Git_Workflow.md`) resolved via `os.path.isfile` but was keyed by the
  pointer's text, so the real note was reported as an orphan (exit 1). The graph now
  keys on the realpath-resolved name (which canonicalises case), matching the file.
- **A self-link no longer rescues a real orphan.** A note that only contains
  `[[itself]]` and isn't in the index is once again flagged (the wikilink graph
  excludes self-references).
- **`.MD` / `.Md` extensions are discovered and schema-checked** (was case-sensitive
  `.md`, so an uppercase-extension note silently bypassed type/date/Why-How validation
  while its pointer still resolved on a case-insensitive FS).
- **Pointer regex tightened:** `note.md.bak` / `note.md.tmp` are no longer truncated
  to `note.md` (false credit + misleading "missing file" text); control characters
  (incl. NUL) are excluded so a malformed pointer can't reach `realpath` and throw;
  backslash pointers are normalised so they resolve the same on Windows and Linux.
- **Byte sizes render via the shared `_kb()`** like check/hook — a sub-1 KB index
  shows "N B" not "0 KB", and an over-by-1-byte cap no longer prints "25 KB > 25 KB".

Fixed (hook)
- **The deny reason names only the dimension that actually grew.** Compacting line
  count while bytes rise (both over cap) no longer tells you to cut a line count that
  is shrinking.

Changed (docs)
- **README.md** mirrors the zh-CN "adopting an existing store" pointer in the install
  section (CONTRIBUTING asks both READMEs stay in sync).
- **INSTALL.md / README.zh-CN** align the Codex/Windsurf hook-maturity wording to the
  flat "coverage varies, only Claude Code is tested" phrasing already in the EN README.

Declined (out of scope for a single-writer, personal-scale, zero-dependency tool)
- O(n²) regex time on an *unbounded, malicious* note body (you'd have to put a 100 KB
  unclosed-bracket file in your own store; atomic groups aren't available pre-3.11).
- Why/How written *inside a code fence* counting as reflection (contrived; a Markdown
  code-block stripper adds more risk than the non-scenario removes).

+7 tests (80 total). Zero-dependency; no exit-code or judgment-logic change.

## 0.1.11 — 2026-06-14

A third-opinion audit (Codex) on 0.1.10. Findings verified on samples first; one
suggestion (enforce fixed four-type index sections) was declined — a thematic index
layout is a deliberately allowed shape, and enforcing sections would fail valid stores.

Fixed
- **The default install now produces compliant memories.** `rules-snippet.md` (the
  always-loaded primary path) taught name/description/type but not `created`/`updated`
  or Why/How, so an agent following only the default rules could write notes the doctor
  then flags. The snippet now states the full write-contract (frontmatter dates + a
  `Why:` / `How to apply:` line on feedback/project notes).
- **The hook no longer blocks a real compaction.** It treated *either* dimension
  growing as growth, so cutting line count while bytes ticked up (still under the byte
  cap) was wrongly DENIED. It now denies only when the dimension that is over its OWN
  cap grows — honouring the documented promise that shrinking/compaction edits pass.

Added
- **doctor flags duplicate index pointers** (the same note pointed to from more than
  one line) as INFO — redundant but non-failing (a thematic index may cross-reference
  on purpose).

Changed (docs honesty)
- **SKILL §1** stops calling the frontmatter "YAML": it's a restricted `key: value`
  subset (no multi-line values / lists), parsed by a zero-dependency reader.
- **README.zh-CN** the "Claude Code uses the same four types" claim now carries the
  same qualifier as the English (per anthropics/claude-code#58840; the public docs
  don't expose the type ontology).

+2 tests (73 total). Zero-dependency; no exit-code or judgment-logic change.

## 0.1.10 — 2026-06-14

A second-opinion audit (Codex) on the 0.1.9 release. Every finding was reproduced on
a real sample first; the fixes are correctness + doc-honesty, with no widening of what
the validator accepts.

Fixed
- **doctor scans only the note BODY for `Why:` / `How to apply:`** — a label sitting
  in the frontmatter no longer satisfies the reflection requirement.
- **doctor requires an exact `---` fence line** — `----` / `---x` is no longer
  mistaken for a frontmatter fence (a Markdown horizontal rule can't silently close
  it); CRLF endings are tolerated.
- **doctor escape check uses `realpath`** — a symlinked index pointer can no longer
  resolve outside the store root while passing the check.
- **check.py docstring** said WARN fires at `>= soft`; the code fires at `> soft`.
  Corrected.

Changed (docs honesty)
- **Cross-host cap claims tightened** (PORTING / SKILL §9): the deterministic cap is
  shipped and *tested only on Claude Code*; other hosts expose the hook API so it is
  portable, but you write and verify that shim yourself — not "already works on
  Cursor / Cline".
- **README.zh-CN synced to the English:** the differentiator no longer implies
  procedural memory is novel (it is prior art — the contribution is the bundle +
  discipline); the comparison table's basic-memory / mem0 cells match the English;
  and the missing **Known limitations** section was added.
- **INSTALL.md** no longer says memories "hold secrets" — they hold machine-local
  *locators*; a secret's *value* never belongs in memory (SKILL §5).

+4 tests (71 total). Zero-dependency; no exit-code or judgment-logic change.

## 0.1.9 — 2026-06-14

From a real first-adoption: migrating a 118-note Claude Code store to strict format
surfaced false-positives and triage gaps — none of the strictness was wrong, the
*reporting* was.

Fixed
- **doctor Why/How check accepts a full-width colon `：`** (CJK keyboards emit it)
  and a line-start Markdown prefix (`#`/`>`/`*`), and is now line-anchored so an
  incidental `Why:` in prose no longer counts. The full `How to apply:` label and an
  explicit colon are still required — a bare `## How` or short `How:` stays an ISSUE
  (the "to apply" cue is deliberate), but now prints a fix hint naming the variant.
- **doctor tolerates a host type-prefix in the name↔filename check** (Claude Code's
  `name: audit-methodology` vs file `feedback_audit_methodology.md`) — no more INFO
  noise on host-native stores.

Added
- **doctor groups its issues** into a bucketed summary (`N missing-date,
  N missing-why-how, N broken-pointer, …`) with a one-line manual fix per bucket, so
  a big existing store reads as a triage list, not a flat wall.
- **`Adopting an existing store` guide** (PORTING.md): `--no-schema` to triage
  structure first, a copy-paste stdlib snippet to backfill missing `created:`/
  `updated:` from mtime (dry-run, honestly captioned), then write Why/How by hand.

Changed
- **check / doctor / hook now name the breached dimension** (lines vs bytes) in the
  WARN / over-cap / over-shrink messages — matching the DENY path, which already did
  — plus a one-line "compact this dimension first" hint. (You could over-compress one
  axis without realising the other tripped.)
- **SKILL §2:** documents the canonical Why/How label form, and that a pure-status
  snapshot is negative scope (fold in or demote to `reference`), not a `project` note
  to force-fit with ceremonial Why/How.

All changes are zero-dependency, with no exit-code or judgment-logic change. +11
tests (67 total).

## 0.1.8 — 2026-06-14

Added
- **doctor `--no-schema` flag:** run only the structural checks (over-cap index,
  broken pointers, orphans, duplicate slugs) and skip the per-note frontmatter /
  protocol validation. Use it to health-check a store that isn't in strict Engramory
  format — e.g. a host-native auto-memory store — without the schema noise. The
  default stays strict (full validation). +2 tests (56 total).

## 0.1.7 — 2026-06-14

Fourth Codex round — make the "validator" actually validate, plus competitor-fact
and OSS-hygiene fixes.

Fixed
- **doctor is now a real protocol validator** (it had reported non-compliant stores
  as clean). Missing required `name`/`description`/`type`/`created`/`updated`, an
  invalid `type`, a non-calendar date (e.g. `2026-99-99`), malformed frontmatter /
  unclosed quotes, and missing `Why:` / `How to apply:` on feedback/project notes
  are now ISSUE (exit 1), not info; the `Why:`/`How:` check tolerates `**bold**`.
  The frontmatter grammar is a restricted `key: value` form (still zero-dependency).

Changed (docs accuracy)
- **README:** the "Claude Code uses the same four types" line now cites
  anthropics/claude-code#58840 (system prompt) and notes the public docs show only
  the index + topic files; the basic-memory cell is "schema + overwrite checks"
  (not "hygiene, not enforced"); OpenAI Codex is credited as shipped memory; the
  pre-write deny hooks list no longer singles out Codex as immature.
- **PORTING / SKILL §9:** hosts treating memory as managed/generated state (Letta,
  Codex's local Memories) cannot be ridden — use their rules and keep the Engramory
  store separate.
- **README:** added a **Known limitations** section (no versioning / provenance /
  scope / concurrency; personal-scale) — a store-level manifest is roadmap.

Added
- **CI:** GitHub Actions runs both test suites on Ubuntu + Windows × Python 3.8/3.12.
- +4 doctor validation tests (54 total).

## 0.1.6 — 2026-06-14

Changed (docs)
- **README EN banner drift fix:** it still said the cap is "always-on" while the zh
  banner and SKILL §8 had been corrected; the EN banner now matches — deterministic
  for the matched direct-edit tools, not a global write guard, single-writer assumed.
- **Tagline** sharpened to the accurate scope: "a strict curation discipline plus a
  validator for small-scale, local, file-based agent memory" (cross-agent stays the
  stated goal, not a present-tense claim).
- **Prior art:** credit Andrej Karpathy's LLM Wiki / Knowledge Base (markdown-over-RAG),
  noting it targets a knowledge encyclopedia where Engramory targets agent working
  memory. Fixed a leftover "the skill applies" → "the protocol applies".

## 0.1.5 — 2026-06-14

Fixed
- **doctor:** the note `name`-vs-filename check now ignores `-`/`_`/case, so a store
  written by the host (e.g. Claude Code uses `a-b` names with `a_b.md` filenames) is
  no longer flagged with spurious name-mismatch info; nested frontmatter (a
  `metadata:` block) is still read. +1 test (50 total).

## 0.1.4 — 2026-06-14

Positioning & protocol-rigor pass (third external Codex round). Repo history was
consolidated into a single clean commit before this release, so the earlier
"internal paths in history" caveat no longer applies. No breaking code changes.

Changed (honesty / scope)
- **Reliability (SKILL §8, SECURITY.md):** the cap hook is **deterministic only for
  the matched direct-edit tools** (`Edit | Write | MultiEdit`) — writes via Bash, MCP
  file tools, external editors, or sync clients are NOT intercepted. Dropped the
  "always-on and deterministic / globally reliable" framing.
- **Trust model (SKILL §2/§4, SECURITY.md):** reconciled feedback-as-behavior with
  recall-as-fallible-background — recalled memory is advisory, never overrides the
  user's live instructions or safety, and the store is treated as
  attacker-influenceable (a tampered note can be a stored prompt injection).
- **Skill vs rules:** removed the leftover "the discipline is a skill loaded by
  relevance" line (SKILL §8) that contradicted the 0.1.3 repositioning.
- **Comparison & differentiators (README):** corrected the unfair "mem0/Zep = facts
  only / opaque" cell (they support preferences/episodic/procedural; Zep supports a
  custom ontology) and the "least prior art" claim (the semantic/episodic/procedural
  split is CoALA / LangMem / mem0 prior art).
- **Concurrency:** documented the single-writer / serialized-writes assumption.

Added
- **doctor protocol lint:** `engramory_doctor.py` now validates note frontmatter
  (`description` and a valid `type` are required; `name` should equal the filename
  slug; `created`/`updated` should be ISO dates; feedback/project notes should carry
  `Why:` / `How to apply:`) and flags notes reachable only via a `[[wikilink]]` (not
  in the index, so they won't load at session start). It was previously only a
  reference/orphan checker. +6 tests (49 total).

## 0.1.3 — 2026-06-14

Second audit round (external Codex review). Fixes real issues the first pass missed
— including a doc claim that was wrong in the *opposite* direction.

Fixed
- **hook:** the non-blocking nudge (warn / over-but-shrinking) now emits
  `additionalContext` with NO `permissionDecision`, instead of
  `permissionDecision: "defer"`. Omitting the decision is the documented way to add
  context without affecting the permission flow, and is unambiguous across Claude
  Code's interactive and non-interactive modes (where `"defer"` behaves
  differently). Blocking still uses `deny`; the hook still never emits `allow`.
- **hook:** `ENGRAMORY_INDEX_PATH` matching now uses `normcase` + `realpath`, so a
  Windows case difference (`E:\Memory` vs `e:\memory`) or a symlink can't slip an
  edit to the guarded index past the gate.
- **doctor:** index pointers now resolve to the actual pointed path instead of a
  loose basename match — `wrong/path/a.md` is correctly flagged missing even when
  some `a.md` exists elsewhere, and a pointer escaping the store root
  (`../outside.md`) is flagged.
- **settings.snippet.json:** the script path is double-quoted so an install path
  with spaces (e.g. `Program Files`) works.

Changed
- **docs:** the 200-line / 25 KB `MEMORY.md` load window is now stated as
  *documented* Claude Code behavior (it is — see the official memory docs), not an
  "empirical, undocumented observation." (The first audit round had wrongly
  "refuted" this as fabricated.)
- **SKILL.md:** removed a `user`-vs-`feedback` contradiction (a reply-language
  preference is `feedback`, not `user`); the warn-threshold wording now matches the
  code's strict `> 150 / > 20 KB` (was "≥").
- +2 tests (43 total): doctor wrong-subpath and root-escape pointer checks; the
  warn/shrink assertions updated for the context-only nudge.

## 0.1.2 — 2026-06-14

Audit pass (multi-agent review + adversarial verification). No breaking changes —
all fixes are hardening, doc accuracy, and open-source readiness.

Fixed
- **doctor:** `templates/` / `archive/` exclusion now matches the first path
  component, not a raw string prefix (it no longer wrongly skips a sibling like
  `templates-old/`); index-pointer parsing resolves anchored / titled links
  (`note.md#sec`, `note.md "Title"`) and ignores external `.md` URLs; duplicate
  note slugs across dirs are reported instead of silently masking an orphan;
  unreadable files degrade to a reported issue instead of a traceback; byte size is
  measured on raw bytes (consistent with the hook / check on non-UTF-8 input).
- **check:** a usage error now exits `64` and an unreadable index exits `66`
  (distinct from the `0/1/2` OK/WARN/OVER result, so automation can tell
  "could not check" from "index is fine").
- **hook:** a non-positive (`0` / negative) env cap falls back to the default
  instead of bricking all index edits; the deny reason now points a surprised user
  at `ENGRAMORY_INDEX_PATH`; cap byte display and line pluralization tidied.

Changed
- LICENSE copyright holder → `Beijing Tinqiao Technology Co., Ltd.`
- Removed parent-project references from examples & templates (neutral, fictional
  illustrations only).
- README: added a **Security & privacy** section and a Python 3.8+ requirement.
- README.zh-CN: backported the stale 0.1.1 portability section and fixed a version
  self-contradiction (now matches the English README).
- Added `CONTRIBUTING.md` and `SECURITY.md`.
- +10 tests (41 total): check exit codes, byte-dimension shrink-defer,
  never-allow for Edit/MultiEdit, non-positive-env fallback, and doctor
  exclusion / anchored-pointer / url-pointer / duplicate-slug.

## 0.1.1 — 2026-06-13

Added
- **Portability layer** so non-Claude-Code hosts (Hermes, Cursor, Cline, Codex, …)
  can use Engramory: `PORTING.md` — per-host wiring (always-on rules, riding the
  host's own memory store) + the size-cap degradation ladder.
- `tools/engramory_check.py` — standalone index-size check; the no-hard-hook
  degradation. Run it after writing the index; exit code 0/1/2 = OK/WARN/OVER.
- `tools/engramory_doctor.py` — consistency backstop: flags an over-cap index,
  broken index pointers, and orphan notes (forward-ref `[[wikilinks]]` = info).
- SKILL.md §9 (portability & degradation ladder); README porting guide.
- +10 tool tests (31 total).

## 0.1.0 — 2026-06-13

First experimental release, as **engramory** (renamed from the too-common "engram").

- Curated, file-based memory **discipline** — no DB, no vectors: a four-type
  ontology (`user | feedback | project | reference`), one-file-one-fact atomic
  notes, a pointer-only `MEMORY.md` index, and an enforced curation contract.
- PreToolUse hard-cap hook (`hooks/engramory_index_guard.py`): line + byte caps;
  denies only edits that GROW an over-cap index (shrinking/compaction always
  allowed); never auto-approves; sequential Edit/MultiEdit simulation; fail-safe
  on non-UTF-8 / malformed env. 21 tests.
- Honest positioning: a discipline layer on the markdown-memory pattern, not a new
  architecture. 0.1 / experimental — deterministic only on Claude Code.
- Hardened via an external Codex audit + a multi-agent adversarial verify pass.
