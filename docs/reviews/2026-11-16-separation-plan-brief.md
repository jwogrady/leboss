# leboss-review brief (John, 2026-11-16)

Repo: ~/src/leboss (LEBOSS standards + Slidev portal). Read its CLAUDE.md first.

## Task
1. **Read the spec.** Start with standards/leboss-standard.md (authoritative), then
   standards/leboss-normative-rules.md, conformance.md, the protocol/model/objects docs,
   glossary/terms.md, charter/mission.md, governance/, STATUS.md, RELEASES.md,
   IMPLEMENTATIONS.md, CONTRIBUTING.md, README.md, proposals/ (skim), presentations/.
2. **Plan to separate** the material into three bodies:
   - **Spec**: normative standard, rule register, conformance, protocols, glossary.
   - **Committee**: governance, committee roles, proposals history, versioning, release/status process.
   - **Training**: presentations (Slidev decks, archive), explainers, onboarding/teaching material.

## Deliverable
Write `plan.md` in this directory (~/.local/state/crew/leboss-review/plan.md):
- Inventory: every file/dir → Spec / Committee / Training / Shared, with one-line reason.
- Mixed content: places where one file mixes categories (e.g. normative text inside
  governance, training prose inside the standard), with section refs.
- Target layout options (e.g. top-level dirs in one repo vs separate repos), with a
  recommendation and trade-offs (Netlify base path, cross-links, rule-count sync, history).
- Migration steps as an ordered list of focused PRs (one concern each).
- Open questions for John, marked TODO.

## Rules
- **Read-only.** Do not edit, commit, branch or push in ~/src/leboss. Plan only.
- Never use "Cosmic"/"Cosmos" in reader-facing prose you propose.
- Do not invent facts; mark unverifiable items TODO.
- Update crew-status at start, when blocked, and when done. When plan.md is ready, report by mail:
  `tuios send-agent-message -s go-iam-review -w 08b2cfee --from "$TUIOS_PANE_ID" --subject 'leboss plan ready' 'TEXT'`.
