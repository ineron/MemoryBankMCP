---
description: Save current session state to the memory bank MCP server
---
# Save Session State

Update the memory bank to preserve current session state. Resolve the
project slug from `.claude/settings.json` first; all calls below use it.

1. **Active context** — call `memory_active(project)` to get the existing
   current-focus node (if any), then `memory_upsert(project, kind="active",
   title="Current focus", body=<focus/blockers/next-step>, id=<existing id
   or omit>)`. This updates the *same* node in place rather than piling up a
   new one each session — there should only ever be one live `active` node
   per project. **Always pass the existing `id`** — omitting it creates a
   second `active` node instead of updating the first, and `/start` only
   ever reads the most-recently-updated one, so the older one silently
   stops being seen (but keeps costing a row). If `memory_active` returns
   more than one candidate or you're ever unsure whether one already
   exists, check before writing rather than assuming there is none.

   **Keep it short — a handful of bullet lines, not a session narrative.**
   `/start` reads this node's *full* body on every single session start,
   for as long as it stays current, so anything written here is a
   recurring tax on every future `/start`, not a one-time cost. Target
   "what the next session needs to know before it can pick a task" only:
   current focus, open blocker, next step, maybe one line per carried-over
   open item. Implementation detail, repro steps, what-was-tried-and-why,
   commit hashes, and validation notes all belong in the progress node
   below instead — that one is written once and read on demand
   (`memory_search`/`memory_get`), never force-fed to every future
   `/start`. If you find yourself writing more than ~15-20 lines into
   `active`, that detail almost certainly belongs in the progress node or
   in the relevant task node's own `body`, not here.

   **Multi-session task continuation (optional, opt-in):** if this
   session's work is one stage of a larger task that will keep going in a
   fresh session next time, prepend a `RESUME_TASK: #<task_seq>` line as
   the *very first line* of `body`, before the usual focus/blocker/
   next-step bullets. This is what lets the next `/start` skip the whole
   task table and jump straight to resuming that task with this body as
   the restored state — see `/start`'s "resume marker" step. Only set this
   when you actually want that shortcut; it is a deliberate signal, not
   something to add just because a task happens to be open. Ask the user
   if it's not obvious from context whether this session is "paused,
   continuing next time" vs. "done for now, let the next session pick
   freely." Drop the line (write `body` without it) once that task is
   actually finished, or once you want the next `/start` to show the full
   list again instead of auto-resuming.
2. **Progress log** — `memory_upsert(project, kind="progress", title="Progress
   <YYYY-MM-DD>", body=<what was completed today>)`. Each session gets its
   own progress node; unlike a growing `progress.md`, these never need
   trimming or archiving — they simply aren't read at session start
   (`/start` only reads `memory_active` + `memory_tasks` + `message_inbox`),
   and surface later only if `memory_search` finds them relevant to
   something. This is where the full narrative goes — the detail that
   would bloat `active` if it lived there instead.

3. **Changelog** — only if the project root has a `CHANGELOG.md` (not
   every project sharing this command package keeps one — skip silently
   if there isn't one; this is not a convention to impose on a project
   that hasn't opted in). Look at this session's commits (`git log`
   covering what's new since the changelog was last touched — `git log
   -- CHANGELOG.md` for its last update, then commits after that) and add
   `Added`/`Changed`/`Fixed`/`Removed` bullets under today's dated section,
   matching the file's existing style. If today's section already exists
   (a second `/save` the same day), append to it instead of duplicating
   the heading. Skip this step entirely if no commits were made this
   session — a changelog entry records what shipped, not what was
   discussed.

4. **Code graph refresh** — only if the `codegraph_*` tools are available
   (the optional plugin is installed) **and** this session changed source
   files (`git status` / `git diff --stat` / this session's commits touch
   code, not just docs or memory nodes). Call
   `codegraph_build(project=<slug>, root=<absolute path to this project's
   source root>)` so the next session's `/workflow:understand` and
   `/workflow:plan` read a current graph. It is incremental — only files
   whose content changed are reparsed — so it's cheap. Skip silently if the
   tools aren't registered, the project has never been scanned (run
   `/scan-code` once first to pick the source root), or no code changed.
   Report the build's file/entity counts in one line; don't print the map.
   A build failure must not block the rest of `/save` — note it and move on.

Be brief and factual in `active`. Focus on what the next session needs to
know to continue immediately; put everything else in `progress` or in the
task's own `body` — see above.

## Task Upkeep

Task nodes (`kind="task"`) are what `/start`'s `memory_tasks` call reads —
keep them current every time this command runs, not just during
`/workflow:update-memory`:

- **Task closed this session** — `memory_archive(node_id, status="archived")`.
  Never delete it: archived tasks are excluded from `/start` and default
  `memory_search`, but stay fully retrievable (`memory_get`, or
  `memory_search(include_archived=True)`) — nothing gets silently lost the
  way a trimmed markdown row used to.
- **New task surfaced** — `memory_upsert(project, kind="task", title=...,
  priority=<1-9>, importance=<1-5>, topic=[...], depends_note=<optional
  one-line pointer>)`. Grade it right away: Priority 🔴9-7 (act soon) / 🟡6-4
  (medium-term) / 🟢3-1 (backlog); Importance ⭐ (cosmetic) through ⭐⭐⭐⭐⭐ (real
  risk to data/money/security). Don't leave it ungraded for a later pass.
  The returned `task_seq` is its permanent, per-project task number —
  Postgres never reuses it, so there's nothing to track manually the way a
  hand-maintained `#` column required. **Show `task_seq` to the user, not
  `id`** — `id` is a single sequence shared by every project in the DB and
  jumps unpredictably whenever other projects insert nodes.
- **New dependency found** (blocks, blocked by, bundle-with, soft
  prerequisite) — set a short pointer in `depends_note` (e.g. `blocked by
  #57`) AND create the real relationship with `memory_link(src_id, dst_id,
  rel="depends_on"|"blocks"|"relates_to")`. The edge *is* the durable
  record of the dependency and its direction — there is no separate
  `taskDependencies.md` to maintain; `/workflow:understand` (or anyone) can
  pull the full dependency graph for a task via `memory_get(node_id,
  hops=1)` when it's actually picked up.

If none of the above changed this session, don't touch task nodes just to
touch them.
