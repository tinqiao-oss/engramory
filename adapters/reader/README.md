# Sharing a memory store

Let a second agent **recall** from a store another agent owns and writes (most often
Claude Code's auto-memory): it reads the index, opens the notes it needs, and never
writes. Useful when you hand a review, a build or a sub-agent run to another agent
and want it grounded in the same project memory.

## Why read-only (the single-writer invariant)

The store has no locking: two agents writing the same index race and lose updates
(`SKILL.md` §8). So one writer curates (ideally one with a pre-write cap, such as
Claude Code or dsh), and any number of readers only read. Never attach a second
writer to the notes or index. For suggestions see [Memory inbox](#memory-inbox).

## Quick start

```sh
# Codex (dogfooded)
python tools/engramory_init.py codex-reader --project-root ~/.codex \
  --memory-root ~/.claude/projects/<project>/memory

# Claude Code reading the dsh plugin's global store (dogfooded); ~/.claude holds
# Claude Code's user-level CLAUDE.md, which every project loads
python tools/engramory_init.py claude-reader --project-root ~/.claude \
  --memory-root ~/.dsh/.engramory-memory

# any other host: same shape, different rules file
python tools/engramory_init.py cursor-reader --project-root /path/to/repo \
  --memory-root ~/.claude/projects/<project>/memory
```

- `--project-root` is where the host's rules file lives (`~/.codex` for a global Codex
  `AGENTS.md`, or a repo), and must be **outside** the store.
- `--memory-root` **must** already hold a `MEMORY.md`; the reader never creates a store.

Supported hosts and their verification status are in
[PORTING.md](../../PORTING.md#read-only-host-wiring); only `codex-reader`,
`claude-reader` and `dsh-reader` are verified on a real host.

**A reader keeps its own memory.** Wiring a reader does not turn off the host's own
memory: Claude Code reading a dsh store still writes what you tell it ("remember…") to
its own auto-memory, and dsh never sees it. Two agents can also keep separate
stores and read each other's notes.

The rules ([`reader-snippet.md`](reader-snippet.md)) tell the agent to read
`MEMORY.md` at the start of a task, open only relevant notes, treat recall as fallible,
and **never create, edit, or delete anything in the store**: a durable new fact goes to
the user instead.

## Memory inbox

For occasional suggestions from another agent, keep one owner and give that
agent the **Contributor** role. A **Reader** stays read-only. This is an
optional agreement between agents you trust. There is no watcher or automatic
import. See [the review protocol](../../SKILL.md#41-optional-memory-inbox).

Use the [owner and Contributor rules](../../AGENT-SETUP.md#memory-inbox-setup)
to set up and test both agents. The owner checks `inbox/` at each task start
even when a plugin supplies the index. The reminder belongs in always-loaded
rules. A link in `MEMORY.md` cannot schedule a check. The dsh plugin does
not check the inbox for you.

Each suggestion gets a new UTF-8 text file so pending items stay separate
from the Markdown notes that the doctor checks. For example, the file
`inbox/codex-20261221-a331e7bc09ad.txt` might read

```text
2026-12-21 · Codex
Use UTC in shared status reports.
The team works in three time zones. The user said “Use UTC for reports.”
END
```

The owner checks the claim and looks for an existing note. If the preference
is new and verified, the owner writes it as a normal note, updates the index,
checks both and removes the processed suggestion. Until then, the file stays
out of ordinary recall.

## Reliability & privacy notes

- **Read-only is an instruction, not a guard.** Nothing blocks a write. Where the host
  has one, run recall-only tasks in a read-only sandbox (e.g. `codex exec -s read-only`).
- **Data egress.** A reader sends what it reads to its model provider. Point only an
  agent you trust with it at a store holding sensitive detail.
- Index caps are the writer's concern; see the
  [reliability ladder](../../PORTING.md#4-enforce-the-size-cap--the-degradation-ladder-no-pretooluse-hook).
