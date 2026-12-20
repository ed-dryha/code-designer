# Code Designer

Code Designer adds a design stage to the superpowers brainstorm then plan workflow, as native plugins for Claude Code and Codex. Before a feature is planned it analyzes the existing codebase and designs the change with GoF patterns and SOLID/KISS/DRY, citing code evidence, so a later change does not break something unrelated.

## What you get

AI coding agents tend to plan a feature straight from the request. Code Designer makes the agent look at the code first:

1. It maps the codebase with tree-sitter (classes, methods, interfaces, fields) for many languages, and falls back to reading the code where no grammar exists.
2. It triages each planned edit: no design needed, a light check of what else the edit can break, or a full design.
3. A full design records every decision with the code that justifies it, the options it rejected, and what the change means for later changes. A gate script checks the citations against the real files, so a pattern without evidence is refused.

A decision record from the test fixtures, for a payment service that switches on the provider name:

```yaml
id: DR-01
decision: How to select the payment provider
evidence:
  - file: pay/service.py
    startLine: 3
    endLine: 8
    symbol: pay/service.py#PaymentService.charge
    quote: |
      if provider == "stripe":
          return stripe_charge(amount)
candidate: pattern-strategy
smell: smell-type-switch
alternatives:
  - option: do-nothing
    cost: keep the if chain; each provider edits two methods
  - option: pattern-strategy
    cost: one interface plus one class per provider
verdict: adopt
reason: "Same provider switch repeats in charge and refund with 3 branches."
change_safety: "Adding a provider touches one new class only."
```

The same design doc lists the blast radius (every place the change can reach, from the structure model and grep) and the spec lines each decision covers.

## Install

The marketplace manifests are generated into the repository root by `scripts/build.py`. The repository reference below is read from `marketplace.config.json`.

### Claude Code

From the GitHub repository:

```
claude plugin marketplace add ed-dryha/code-designer
claude plugin install code-designer@code-designer
```

Inside a session the equivalents are `/plugin marketplace add ed-dryha/code-designer` and `/plugin install code-designer@code-designer`.

From a local clone (no GitHub identity needed), run from the clone root:

```
claude plugin marketplace add ./
claude plugin install code-designer@code-designer
```

### Codex

From the GitHub repository:

```
codex plugin marketplace add ed-dryha/code-designer
codex plugin add code-designer@code-designer
```

From a local clone, run `codex plugin marketplace add ./` from the clone root, then the same `codex plugin add` line. The command form matches `codex plugin --help` (`codex plugin add PLUGIN@MARKETPLACE`). Codex caches installed plugins under `~/.codex/plugins/cache`.

## Quickstart

1. Run the extract-structure skill once in your repository. It writes `.code-designer/structure-model.json`.
2. Brainstorm the feature with superpowers and approve the spec.
3. The design skill runs next. It writes a gated design doc to `docs/design/<date>-<slug>-design.md`.
4. Hand that design doc to `superpowers:writing-plans` as the Spec.
5. Run the futures skill to create `docs/design/future-plans.md` (see below).
6. Run the assessment skill to create `docs/design/backlog.md`.

Claude Code invokes skills as `/code-designer:<skill>`; Codex invokes them as `$<skill>`.

## Trigger setup

Brainstorming names writing-plans as the next step and does not know about the design stage, so the trigger is opt-in:

- Run the `trigger-setup` skill. After you confirm, it appends an instruction snippet to `CLAUDE.md` (Claude Code) or `AGENTS.md` (Codex). The snippet text lives in `src/skills/design/NUDGE-SNIPPET.md`.
- Claude Code only: a session-start hook adds the same instruction when `CODE_DESIGNER_NUDGE=1` is set, either exported in your shell or in the `env` block of `settings.json`. It is silent otherwise.
- Codex has no hook nudge. It relies on the AGENTS.md snippet plus the design skill description.

## Skills

- `design`: evidence-gated feature design with decision records, blast radius and pattern justification; runs between brainstorming and writing-plans. It starts with a triage step (`cd_triage.py`) where the agent declares each planned edit with `--edit`; the verdict is defined by triggers (a pattern trigger gives `full`, only a blast-radius trigger gives `light`, neither gives `skip`). A skip is an auditable stub the gate accepts, light writes the blast radius and no decision records, full is the whole flow. Every verdict gets spec coverage and availability rows. When no touched file has extractor coverage a pattern trigger is capped at light. The gate recomputes the triage at the recorded base commit, so re-gating after implementation passes. The developer can force a verdict by phrase ("force full", "skip design") and the override is recorded. For languages without a grammar the blast step adds a grep checklist (single-instance accessors, resource lookups, kind switches). Added fields need an availability row (when populated, when readable) and each spec behavior needs a spec coverage row.
- `assessment`: finds design smells in existing code and records them in `docs/design/backlog.md`.
- `futures`: captures what is likely to change next in `docs/design/future-plans.md` after a diff and your approval; pass `--interview` to force the interview even when confirmed plans exist.
- `extract-structure`: tree-sitter structure extractor with an agent-read fallback.
- `trigger-setup`: installs the design trigger snippet.

## The future-plans file

`docs/design/future-plans.md` is committed and human-editable. Each plan has an id, title, status, confidence, sources, affected paths and notes. Statuses are `inferred`, `confirmed`, `done` and `dropped`. Only `confirmed` plans count as evidence in a design; a design doc cites one as `plan: <id>` next to a verified file citation. A confirmed plan is stale when commits have touched its affected areas since it was confirmed, and the design stage then asks whether to confirm, update, drop or skip it. Re-runs merge by id and always show a diff first.

## Requirements

- `uv` 0.9 or newer (it provides Python and the pinned tree-sitter grammar pack).
- `git` (commit sources and stale detection).
- superpowers is recommended, not required. Without it the design doc is complete but there is no Spec handoff. Code Designer never patches superpowers.

## Known limits

- On Codex the first `uv run --script` can fail in the sandbox with a uv cache write error (`Operation not permitted` under the uv cache). Retrying after allowing uv cache writes worked. Without uv, the extract-structure skill bootstraps a pinned venv with `cd_setup.py --bootstrap-venv`.
- Languages without a tree-sitter grammar use the agent-read fallback; its results are marked `inferred`.
- The Codex trigger depends on the skill description plus the AGENTS.md snippet and is not guaranteed.
- Stale detection needs git history; outside git no plan is reported stale.
- Swift tree-sitter grammar support is not included yet (deferred); Swift files use the agent-read fallback and the grep checklist.
- The checklist is grep heuristics, not analysis. The switch-site grep under-reports `.kind` switches on languages without a grammar.
- Triage thresholds (>= 4 non-test callers, add-case site count) are starting values from an internal calibration run, not tuned per project.
- The agent still chooses the `--edit` declarations, but the gate recomputes reach and verdicts, and the audit subcommand compares declarations with a diff. `signalsSha` alone only detects after-the-fact edits of the Triage block.

## License

MIT, see [LICENSE](LICENSE).
