---
name: icm-builder-rig
description: "Scaffold and reason about ICM workspaces with the carloswecare/icm-builder method - the Map, the Rooms and the Tools, plus the mandatory post-change dependency check. Use when asked to 'set up an ICM workspace', 'design CONTEXT.md stage contracts', 'organise an AI project into numbered stages with review gates', 'write a CLAUDE.md routing file', 'add REFERENCES.md to a workspace', 'run the dependency check', or 'what would this change break'. RIG layer over carloswecare/icm-builder; adds the estate gates and the tool-family routing."
---

# ICM Builder (RIG layer over carloswecare/icm-builder)

ICM replaces code-based agent orchestration (LangChain, CrewAI, and the rest) with plain
filesystem structure: numbered folders and markdown files tell a single orchestrating
agent exactly what to read and do at each step. The goal is a **glass box** — every
intermediate output is an editable plain-text file, context loads per stage instead of
in one bloated prompt, and the system is observable and deterministic.

Upstream already ships as a skill. This layer adds RIG's gates, the estate's tool-family
routing, and the traps upstream states but a run can still miss.

Upstream's skill and templates are untouched. Only `rig/` is RIG-owned.

- Fork: `https://github.com/mrodgersjs-web/icm-builder` (fork of `carloswecare/icm-builder`, MIT)
- Upstream pinned: `12bbb94` (2026-06-20)
- Upstream skill: `SKILL.md` at the repo root
- Upstream templates: `references/templates.md` (232 lines) — `CLAUDE.md` and `CONTEXT.md`
  skeletons, a `REFERENCES.md` template, a Layer 3 config stub, an `_dependencies.md`
  template, plus three full project-tree examples

## The three layers

Upstream teaches ICM as **three layers** and treats a fuller research treatment as the
five-layer form. Lead with the three; reach for the five only when precision demands it.

- **Layer 1 — The Map** = `CLAUDE.md` at the project root. "Where am I?" and "Where do I
  go?" Identity, folder structure, naming conventions, and a **Routing Table**. It is a
  *router*, not a brief: under ~50 lines, one screen.
- **Layer 2 — The Rooms** = a `CONTEXT.md` inside each workspace or stage folder. "What
  do I do?" via an explicit **Inputs / Process / Outputs** contract. Optionally paired
  with a `REFERENCES.md`.
- **Layer 3 — The Tools** = the pluggable resources a workspace draws on. **Two valid
  flavours, and a project can use either or both:**
  - **Skills and tools wired per workspace.** Skills, MCP servers and tools referenced
    only in the workspaces that need them, surfaced through an optional **Skills** column
    in the routing table.
  - **Stable reference files ("the factory").** Configured-once rules — brand voice,
    style guides, design systems — in a shared `_config/` folder, pointed to from
    `CONTEXT.md` inputs.

## Workspace vs stage

A **workspace** is a top-level folder for a distinct *mental mode* of work. Aim for 2-4
total. Do not create a new workspace for tasks that share a mental mode: drafting and
editing belong together.

A **stage** is a numbered subfolder inside a workspace representing one step of a
pipeline (`01_research`, `02_script`, `03_edit`). Each stage is isolated and governed by
its own `CONTEXT.md` contract.

## The build sequence

Start small. Build one workspace, test it, then iterate. Never scaffold six workspaces
before producing a single output.

1. **Identify mental modes.** Ask the user what 2-4 areas of work require different
   modes. Each becomes a workspace. If they only need one to start, build only one.
2. **Write the root `CLAUDE.md` (the Map).** Identity, workspaces, naming conventions,
   Routing Table. Under 50 lines. Use `references/templates.md`.
3. **Create `_config/`** for Layer 3 reference files if there are stable rules (voice,
   style, design). Stub them; the user fills them in.
4. **Scaffold workspaces and numbered stages.** Each stage folder gets a `CONTEXT.md` and
   an empty `output/`.
5. **Write each `CONTEXT.md` (the Rooms).** Explicit Inputs / Process / Outputs. Spend
   ~80% of the file on the actual work and constraints, <=20% on agent persona. Add a
   `REFERENCES.md` alongside it if the workspace has substantial passive background.
   Include a "Last updated: YYYY-MM-DD" line at the top — it makes staleness visible at
   a glance. **Name every referenced file explicitly** (`../../_config/voice.md`, not
   just `_config/`). Explicit names are what make grep your dependency graph.
6. **Wire Layer 3 where needed.** Add a fourth **Skills** column to the routing table if
   skills/tools are wired in; point to stable reference files from `CONTEXT.md` inputs
   otherwise. A project can do both.
7. **Test, fail, and update the factory.** When the agent errs, trace the error to the
   source file and fix it there. **After every change**, run the post-change dependency
   check.

## The post-change dependency check

This is upstream's strongest contribution and the one most often skipped.

An ICM project is a graph of files that reference each other. **Any change to one file
can silently stale everything that points at it.** Edit a rule, rename a convention,
restructure a stage's outputs — and every file built on the old assumption is now wrong
while still reading as correct. The agent keeps following the instruction faithfully;
the instruction is just out of date.

Because every reference is named explicitly, the dependency graph is greppable. **grep is
your dependency tracker.**

```bash
grep -r "[changed-name]" . --include="*.md"
```

Every result is a file that may depend on what you changed. Review each one.

**The protocol, mandatory after every change, on every project regardless of size:**

1. Identify what you changed (a reference file, a `CONTEXT.md`, a naming rule, a stage's
   outputs).
2. Run the grep to find everything that references it.
3. Open each dependent and check: do its instructions still hold given the change?
4. Fix any embedded assumptions that are now stale; update the "Last updated" line in
   anything you revise.
5. If a fix introduces its own change, repeat from step 1 until the graph is consistent.

**What you are hunting for:** instructions that embed an assumption from the changed
file; examples that are now inconsistent; constraints citing an old version of a rule.
References that just say "read X" pick up changes automatically — it is the *embedded*
assumptions that rot.

**`_dependencies.md` makes the graph explicit.** A reverse map at the project root: each
frequently-referenced file listed with what depends on it and when it last changed. grep
finds dependents *after* you change something; `_dependencies.md` shows the blast radius
*before* you touch it. Keep it on every project — a small project just means a short
file. Upstream ships the template in `references/templates.md`.

## Key conventions

- **Naming replaces a database.** No RAG/SQL needed; naming rules route information.
  With clear conventions, "pull my demo v2 and build a spec" tells the agent exactly
  where to look.
- **The Routing Table is mandatory.** Without it the agent guesses and burns tokens.
  Three columns: `Task | Go to | Read`. Add a fourth `Skills` column only if Layer 3
  skills/tools are wired in.
- **Outputs are edit surfaces.** Every stage writes plain-text files to its `output/`.
  That is what makes the system a glass box, and it enables the U-shaped intervention
  pattern: humans edit heavily at the first stage to set direction and the last stage
  to polish; middle stages run constrained by reference files.

## RIG gates (binding)

- **Gate-D.** Writing a workspace on disk is internal and needs no gate. Anything that
  publishes, deploys, sends, pushes or spends stays `DRAFT_ONLY_AWAITING_MIKE` with
  `send_executed=false`. Source: `~/.aside/u/0/doctrine/outward-actions.md`.
- **Jev before done.** Run the hosted `rig-s1gate` check on the artifact before calling
  work finished. A classifier that cannot be reached means DEFERRED, never
  self-certified. Source: `~/.aside/u/0/doctrine/jev-and-verification.md`.
- **No secrets in the workspace.** Keychain names only; never print or store raw keys.
  Source: `~/.aside/u/0/doctrine/models-and-secrets.md`.
- **Proof-or-it-didn't-happen.** A done-claim is bound to the read-back of the actual
  files, taken through a different path than the one that wrote them. Source:
  `~/.aside/u/0/AGENTS.md`, "Done is proven by output/path/read-back".

## RIG traps

- **The dependency check is not optional.** Upstream says it and then says "don't wait
  for the agent to surface the problem". A run that scaffolds files and stops is half
  a job on this estate.
- **`CLAUDE.md` is a router, not a brief.** Under 50 lines. The moment it becomes a
  project document, every session pays for it.
- **2-4 workspaces, not 6.** Splitting on a genuine mental-mode shift only. Too many
  workspaces is a listed common mistake.
- **One flat folder of many files.** Once a folder holds more than ~8-10 files at one
  level, use subfolders or stages so the agent does not read everything.
- **`REFERENCES.md` is for passive background, `CONTEXT.md` is for acting instructions.**
  Mixing them bloats the contract.
- **Name every referenced file explicitly.** `../../_config/voice.md`, not `_config/`.
  The explicit name is what makes the grep-based dependency check work at all.
- **Ship one workspace first.** Building the whole system before testing is a listed
  common mistake.
- **Build it, do not describe it.** When scaffolding, create the actual files and
  folders, then show the resulting tree and what to fill in next.

## Which ICM tool

This estate has several. Pick by what you need, not by habit:

| Need | Tool |
|------|------|
| Should ICM be used at all? Decide first | `/icm-field-guide` |
| Scaffold a workspace, with a script-backed checker, plan/apply/rollback | `/icm-scaffold`, `/icm-retrofit` (momentrix-icm-kap) |
| This three-layer method, the Map / Rooms / Tools framing | `/icm-builder-rig` (this skill) |
| A full project instance with requirements register and validation briefs | `/icm-project` (NathanForster/ICM) |
| Design a workspace and mirror it to the Zephium Work Canvas | `/agentarchitect` (RinDig/icm-architect) |
| A lighter context layer with the Karpathy compilation archetype | `/icm-layers` (ktnCodes/icm-template) |

## Files

| Path | What it is |
|------|------------|
| `SKILL.md` | Upstream's skill. Read it first |
| `references/templates.md` | `CLAUDE.md`, `CONTEXT.md`, `REFERENCES.md`, Layer 3 stub and `_dependencies.md` templates, plus three project-tree examples |
| `CONTRIBUTING.md` | Upstream contribution notes |
| `rig/SKILL.md` | This layer |

## Terms

- **ICM** — Interpretable Context Methodology. Folder structure as agent architecture.
- **The Map** — the root `CLAUDE.md`. Layer 1. "Where am I?"
- **The Rooms** — a `CONTEXT.md` per workspace or stage. Layer 2. "What do I do?"
- **The Tools** — Layer 3. Skills, MCP servers, or stable reference files.
- **Glass box** — every intermediate output is an editable plain-text file.
- **Routing Table** — the mandatory `Task | Go to | Read` table in the Map.
- **Edit surface** — an output a human reviews and changes before work continues.
- **Mental mode** — a distinct kind of work that justifies its own workspace.
- **`_dependencies.md`** — the explicit reverse map of what depends on what.
- **U-shaped intervention** — heavy human editing at the first and last stages,
  constrained automation in the middle.

## Limits

- The three-layer teaching is upstream's choice. The fuller five-layer research form is
  referenced but not developed here.
- `references/templates.md` is three worked examples, not a catalogue of designs.
  Adapt them to the user's domain rather than copying one wholesale.
- The dependency check needs the references to be named explicitly. A workspace built
  with vague references cannot be checked this way.
- The skill builds workspaces on disk. It does not run the work the workspace
  describes.
- This layer documents and installs the skill. It does not host it; the fork is the
  source of truth for file contents.

## Sources

Every claim above traces to a file in the fork.

- `SKILL.md` — the core mental model (the Map, the Rooms, the Tools, and the two Layer 3
  flavours), the `REFERENCES.md` companion rule, workspace vs stage, the seven-step build
  sequence, the naming and routing-table conventions, the post-change dependency check
  and its five-step protocol, the `_dependencies.md` reverse map, the common-mistakes
  list, and the output format
- `references/templates.md` — the five templates (Map, Room, References companion, Layer 3
  config stub, dependency map) and the three project-tree examples
- `README.md` — the three-layer summary, the install forms, the "great for / probably not
  the right fit" scope
- `LICENSE` — MIT, Copyright (c) 2026 Carlos WeCare
- RIG gates | `~/.aside/u/0/doctrine/outward-actions.md`;
  `~/.aside/u/0/doctrine/jev-and-verification.md`;
  `~/.aside/u/0/doctrine/models-and-secrets.md`; `~/.aside/u/0/AGENTS.md`
- Fork provenance | <https://github.com/mrodgersjs-web/icm-builder> at `12bbb94`;
  upstream <https://github.com/carloswecare/icm-builder> at `12bbb94`; both MIT
