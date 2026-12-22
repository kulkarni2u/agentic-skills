# agentic-skills

A Claude Code plugin marketplace with skills for product design, implementation,
code and functional review, and repository indexing.

## Installation

This repo is both a marketplace and the plugin it hosts. From within Claude Code:

```
/plugin marketplace add kulkarni2u/agentic-skills
/plugin install agentic-skills@agentic-skills
```

Once installed, every skill below is available, namespaced as
`/agentic-skills:<skill-name>` (e.g. `/agentic-skills:product-blueprint`).

## Product Blueprint suite

One master skill orchestrates nine sub-skills. Every sub-skill is also independently
user-invocable — run just the piece you need.

```mermaid
graph LR
    A[/product-blueprint/] --> B[/requirements-intake/]
    B --> C[/requirements-clarify/]
    C --> D[/tech-stack-advisor/]
    D --> DA1[/devils-advocate/]
    DA1 --> E[/prd-writer/]
    E --> F[/tech-design/]
    F --> DA2[/devils-advocate/]
    DA2 -. optional .-> G[/scaffold/]
    DA2 -. optional .-> H[/implement/]
    G -.-> H
    H --> I[/review/]
    I -. request changes .-> H
```

| Skill | What it does | Output |
|---|---|---|
| **`/agentic-skills:product-blueprint`** | Master pipeline: idea/doc in → PRD + technical design out | all of the below |
| `/agentic-skills:requirements-intake` | Ingests requirements from PDF, Word, markdown, text, or a plain prompt; classifies knowns, ambiguities, and gaps | `docs/blueprint/01-intake.md` |
| `/agentic-skills:requirements-clarify` | Interactive brainstorming loop — asks structured clarification questions in rounds until ≥ 90% confidence (scored on an 8-dimension rubric) | `docs/blueprint/02-clarified-requirements.md` |
| `/agentic-skills:tech-stack-advisor` | Recommends a tech stack via interactive questions (team skills, ops appetite, budget), layer by layer with trade-offs | `docs/blueprint/03-tech-stack.md` |
| `/agentic-skills:devils-advocate` | Runs after the stack and after the design: challenges each decision, fixes what it can in place, and gets your sign-off on risks it keeps ([details](#devils-advocate-skill)) | hardened artifact, `docs/blueprint/DEVILS-ADVOCATE-{stack,design}.md` |
| `/agentic-skills:prd-writer` | Writes a testable, prioritized Product Requirements Document | `docs/blueprint/PRD.md` |
| `/agentic-skills:tech-design` | Writes a Technical Design Document with Mermaid diagrams (architecture, sequences, ER, deployment) and FR/NFR traceability | `docs/blueprint/TECHNICAL-DESIGN.md` |
| `/agentic-skills:scaffold` | Generates a runnable project skeleton from the technical design — structure, tooling, model & API stubs, tests, CI — and verifies it installs, lints, and tests green | project directory |
| `/agentic-skills:implement` | Implements FRs / stories / specs test-first, choosing **TDD**, **BDD**, or **DDD** per requirement from a signal rubric (or the approach you name) | code + tests, `docs/blueprint/IMPLEMENTATION-LOG.md` |
| `/agentic-skills:review` | Functional review (requirement-by-requirement verification matrix against the PRD, with observed test runs) plus code review (delegates to `code-review`), ending in an Approve / Request changes verdict | `docs/blueprint/REVIEW.md` |

### Usage

```
/agentic-skills:product-blueprint requirements.pdf
/agentic-skills:product-blueprint "a mobile app that tracks my houseplants' watering schedules"
/agentic-skills:requirements-clarify docs/spec.md      # just run the clarification loop
/agentic-skills:tech-stack-advisor                     # just get stack advice
/agentic-skills:scaffold docs/blueprint/TECHNICAL-DESIGN.md ./my-app   # just scaffold the project
/agentic-skills:implement FR-3 FR-4                    # implement specific requirements (approach auto-chosen)
/agentic-skills:implement "BDD: password reset flow"   # force an approach
/agentic-skills:review main...HEAD                     # functional + code review of a branch
```

### Deterministic helpers

`implement` and `review` push everything that doesn't need judgment into dependency-free
Python scripts (stdlib only, JSON out), so the skill text stays short and the mechanics are
tested rather than re-derived each run:

```bash
python3 skills/implement/scripts/implement.py requirements --must    # FR/NFR rows + acceptance criteria from the PRD
python3 skills/implement/scripts/implement.py approach --id FR-2     # TDD/BDD/DDD signal scoring
python3 skills/implement/scripts/implement.py detect                 # repo rules + test/lint/typecheck commands
python3 skills/implement/scripts/implement.py check                  # run them, observed results
python3 skills/implement/scripts/implement.py log set FR-2 --status done ...   # traceability log + README tick
python3 skills/review/scripts/review.py scope main...HEAD > scope.json        # diff, claimed FRs, stubs, untraced files
python3 skills/review/scripts/review.py matrix --scope scope.json             # verification-matrix skeleton
python3 skills/review/scripts/review.py render bundle.json --date 2026-10-01  # computed verdict + REVIEW.md
```

`review.py` imports the implement helper and calls `code-review`'s script, so install the
three skills together. Coding standards shared by both live in
`skills/implement/references/coding-standards.md`.

## repo-index skill

`/agentic-skills:repo-index` indexes a repository's methods and constants into a searchable
SQLite database, similar to IDE indexing. Requires the bundled `repo_index` Python package
(`pip install -e .` from `skills/repo-index/scripts/` — see `skills/repo-index/SKILL.md` for
details).

Run `repo-index install-hooks /path/to/your-repo` once and the index rebuilds itself in the
background after every checkout, commit, merge/pull, rebase, and push — the other skills
below use it to look up existing code instead of grepping by hand, and a stale index would
silently give them wrong answers. `implement` and `review` also re-run the index themselves
when they finish, since the hooks don't see uncommitted code.

## code-review skill

`/agentic-skills:code-review` performs language-agnostic patch review through a
Jev-style decision layer: bounded triage, classification, severity scoring, and
deterministic policy gating. Its dependency-free Python utility slices unified
diffs and validates provider-neutral decision JSON without posting comments or
failing CI unless explicitly requested.

```bash
python3 skills/code-review/scripts/code_review.py slice change.diff
python3 skills/code-review/scripts/code_review.py gate decisions.json
```

## devils-advocate skill

`/agentic-skills:devils-advocate` stress-tests a proposed design, stack choice, plan,
requirements set, or decision, whether another skill, another LLM, or you wrote it. It pulls out
the proposal's decisions and assumptions and writes the strongest case for it first. Then it
asks pointed questions tied to specific decisions across up to 19 lenses: failure modes,
security, scale, data integrity, cost, reversibility, alternatives, hidden assumptions, and
more. Every challenge ends one of four ways: refuted with evidence, mitigated by a change to the
design, accepted with your sign-off, or put to you as a question. It then attacks the revised
proposal again, until a round turns up no new critical or high issue. The output is the hardened
proposal, a risk register, and tripwires: signals that show a risk is coming true, and what to
do then.

`product-blueprint` runs it after the tech-stack and technical-design phases. Claude also
runs it unprompted before handing over a non-trivial or hard-to-reverse design or
decision as final.

```
/agentic-skills:devils-advocate docs/blueprint/TECHNICAL-DESIGN.md
/agentic-skills:devils-advocate "Move auth to a third-party IdP and drop our user table"
/agentic-skills:devils-advocate                 # challenge the latest proposal in this conversation
```

A stdlib script handles the record keeping, so the exit rules are tested rather than
re-judged on every run:

```bash
python3 skills/devils-advocate/scripts/devils_advocate.py lenses --kind design
python3 skills/devils-advocate/scripts/devils_advocate.py init --subject "Auth" --kind decision > ledger.json
python3 skills/devils-advocate/scripts/devils_advocate.py gate ledger.json     # exits 1 while blockers remain
python3 skills/devils-advocate/scripts/devils_advocate.py render ledger.json --out docs/devils-advocate/auth.md
```

**Optional NCP integration:** none of these skills require NCP. When running inside an
[NCP v1.9.7+](https://github.com/kulkarni2u/neural-context-protocol) workspace, subagent
dispatches (such as `devils-advocate`'s independent critique) can opt in to the standard
turn loop — `ncp_get_context` at start, `ncp_write_memory` + `ncp_post_turn` (with
`ack_whisper_ids` and `retrieved_chunk_ids`) at end, and optional `ncp_record_outcome` /
`ncp_improvement_log`. See
[`skills/devils-advocate/SKILL.md`](skills/devils-advocate/SKILL.md) for the snippet.

## Portable Agent Plugin (any compliant client)

Not on Claude Code? [`agent-plugin/`](agent-plugin/) packages these same twelve skills to the
vendor-neutral [Agent Plugins 1.0.0](https://agent-plugins.org) standard (`plugin.json` +
`skills/`) instead of a client-specific format. See
[`agent-plugin/README.md`](agent-plugin/README.md) for setup and a list of known gaps.
