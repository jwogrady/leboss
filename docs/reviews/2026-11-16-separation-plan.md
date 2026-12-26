# LEBOSS separation plan (Spec / Committee / Training)

**Author:** review-agent (`leboss-review`, tuios session `leboss-review`)  
**Date:** 2026-11-16 (repo state observed in `~/src/leboss`, read-only)  
**Scope:** Separation planning only. No files in `~/src/leboss` were modified, committed, branched, or pushed.

## 0. Sources read (brief)

Per `~/.local/state/crew/leboss-review/brief.md` and `CLAUDE.md`: `standards/leboss-standard.md` (authoritative), `standards/leboss-normative-rules.md`, `standards/conformance.md`, protocol/model/objects docs under `standards/`, `glossary/terms.md`, `charter/mission.md`, `governance/`, `STATUS.md`, `RELEASES.md`, `IMPLEMENTATIONS.md`, `CONTRIBUTING.md`, `README.md`, `proposals/` (skimmed 0.0.1, 0.0.29, directory inventory), `presentations/` (structure + `slidev/overview.md`, `slidev/architecture.md`, `slidev/governance.md` intros + deck files inventory), plus `docs/`, `CHANGELOG.md`, `ROADMAP.md`, `AGENTS.md`, `.review-notes/`, `examples/`, `scripts/`, `.github/`, `netlify.toml`, `LICENSE`, `CITATION.cff`, `.nvmrc`, `.gitignore`.

## 1. Inventory: every file/dir → category

Categories: **Spec** = normative standard/rule register/conformance/protocols/objects/resource model/glossary terms as normative vocabulary; **Committee** = governance, roles, proposals history, versioning/release/status process and decision records; **Training** = presentations, explainers, onboarding/teaching/outreach material; **Shared** = cross-cutting infra, meta, or assets legitimately needed by more than one body (must be duplicated, vendored, or referenced explicitly in target layout). Reason is one line each.

> Note: `.git/` contents are repository/version-control internals (objects, refs including tuios checkpoints, hooks samples, packed refs). Treated here as a single directory entry; individual git-internal files are **Shared (repo infrastructure)**, not content to separate except via history-preserving migration choices in §4.

| Path | Category | Reason |
|---|---|---|
| `.git/` | Shared | Git history/refs/config; required to preserve proposal and commit history during any split. |
| `.github/` | Shared | Repo automation/config namespace (currently CI workflow). |
| `.github/dependabot.yml` | Shared | Dependency update automation config; applies to whatever repo(s) keep package manifests. |
| `.github/workflows/` | Shared | CI workflow container. |
| `.github/workflows/ci.yml` | Shared (leans Spec+Training) | Runs `scripts/check-spec-integrity.sh` (spec integrity) and builds presentation decks (training build); couples bodies in one pipeline today. |
| `.gitignore` | Shared | Repo ignore rules (e.g. `.bolt/`, build artifacts) relevant to working copies. |
| `.nvmrc` | Shared (leans Training) | Pins Node 22 for Slidev portal build; training/build concern if portal moves. |
| `.review-notes/` | Training (internal review artifacts) | Non-normative review/analysis notes (`00-project-map.md`–`08-final-report.md`); explanatory/audit working material, not spec or governance record. |
| `.review-notes/00-project-map.md` | Training | Project mapping/review note. |
| `.review-notes/01-documentation.md` | Training | Documentation review note. |
| `.review-notes/02-architecture.md` | Training | Architecture review note. |
| `.review-notes/03-code-quality.md` | Training | Code-quality review note. |
| `.review-notes/04-testing-reliability.md` | Training | Testing/reliability review note. |
| `.review-notes/05-security-config.md` | Training | Security/config review note. |
| `.review-notes/06-product-readiness.md` | Training | Product-readiness review note. |
| `.review-notes/08-final-report.md` | Training | Consolidated review report (note: numbering skips 07 in inventory). |
| `AGENTS.md` | Shared | Tool-agnostic agent working rules/contract for contributors in this repo. |
| `CHANGELOG.md` | Committee (mixed) | Running release/change log and version-scheme explanation tied to proposal history and tags. |
| `CITATION.cff` | Shared | Citation metadata for the project/spec as a citable artifact. |
| `CLAUDE.md` | Shared | Repo context and agent rules (Claude-oriented companion to AGENTS), includes structure/build/terminology guidance. |
| `CONTRIBUTING.md` | Committee (mixed) | Defines proposal/PR workflow, commit convention, nomination, preview deploys; also contributor how-to guidance. |
| `IMPLEMENTATIONS.md` | Committee/Shared | Registry of implementations and self-declared conformance reporting process (status/participation record). |
| `LICENSE` | Shared | CC BY 4.0 license for specification and materials. |
| `README.md` | Shared (mixed) | Portal/entrypoint combining problem framing, model overview, getting-started (read/run/implement), governance lifecycle, trust/maturity, repo map. |
| `RELEASES.md` | Committee | Versioning policy and release/proposal/tag history (authoritative per-version record narrative). |
| `ROADMAP.md` | Committee (informational) | Planned direction toward committee vote/publication and future work; explicitly non-normative planning. |
| `STATUS.md` | Committee (mixed) | Current spec status, stability/rule counts, coverage summary, proposal-history table, repo structure and release-model summary. |
| `charter/` | Shared (leans Committee/Training foundation) | Mission/philosophical foundation referenced by spec-facing and outreach contexts. |
| `charter/mission.md` | Shared | States beliefs, mission, audiences, and governance intent; foundational context, not a normative rule document. |
| `docs/` | Training | Tutorials, how-to, reference/explanation pages oriented to learning and applying the standard. |
| `docs/PHILOSOPHY.md` | Training | Philosophical foundation/explanation for readers (teaching context). |
| `docs/README.md` | Training | Documentation index/map by Diátaxis mode. |
| `docs/explanation/` | Training | Explanatory material. |
| `docs/explanation/why-the-orbital-model.md` | Training | Rationale/explanation of the reference model (non-normative). |
| `docs/how-to/` | Training | Task-oriented guides. |
| `docs/how-to/check-conformance.md` | Training | Procedural guidance for evaluating conformance claims (points to normative sources). |
| `docs/how-to/map-a-satellite-conformantly.md` | Training | Procedural guidance for Satellite/integration mapping. |
| `docs/reference/` | Training (derived reference) | Lookup/reference pages for learners/implementers. |
| `docs/reference/normative-structure.md` | Training | Quick index of rule groups/elements/tiers/conditions; derived from spec/register (not authoritative). |
| `docs/tutorials/` | Training | Learning-by-doing tutorials. |
| `docs/tutorials/model-your-first-business.md` | Training | Guided tutorial mapping a business onto the reference model. |
| `examples/` | Training | Reusable outreach/example copy. |
| `examples/launch-copy.md` | Training | Launch/outreach text (thread, posts, pitch) summarizing project status/claims. |
| `glossary/` | Spec | Canonical terminology definitions used by the standard/protocols. |
| `glossary/terms.md` | Spec | Defined terms (e.g. Access Grant, Audit Record, Governing Entity, conformance tiers) referenced normatively/informatively across spec; vocabulary authority. |
| `governance/` | Committee | Governance model and committee roles/process. |
| `governance/governance.md` | Committee | Proposal/Draft/Committee Vote/Published workflow, version numbering, amendment/conflict/transparency rules. |
| `governance/committee.md` | Committee | Committee roles, appointment, COI policy, current committee/bootstrap review seats. |
| `netlify.toml` | Training/Shared (deployment) | Netlify build config (`base = presentations/slidev`, `npm run build:all`, publish `dist`) for portal deployment. |
| `presentations/` | Training | Presentation system, decks, archive, and per-deck READMEs. |
| `presentations/architecture/` | Training | Architecture presentation materials/entry context (directory). |
| `presentations/architecture/README.md` | Training | README for architecture presentation area. |
| `presentations/archive/` | Training (historical artifact) | Read-only historical/original deck material (`CLAUDE.md` states read-only historical artifact). |
| `presentations/archive/README.md` | Training | Archive description. |
| `presentations/archive/bun.lock` | Training | Archived deck lockfile. |
| `presentations/archive/components/` | Training | Archived deck components. |
| `presentations/archive/components/Counter.vue` | Training | Archived Vue component. |
| `presentations/archive/package-lock.json` | Training | Archived npm lockfile. |
| `presentations/archive/package.json` | Training | Archived deck package manifest. |
| `presentations/archive/slides.md` | Training | Archived original slide source. |
| `presentations/governance/` | Training | Governance presentation materials/entry context (directory). |
| `presentations/governance/README.md` | Training | README for governance presentation area. |
| `presentations/leboss-overview.md` | Training | Overview presentation source/material at presentations root. |
| `presentations/overview/` | Training | Overview presentation materials/entry context (directory). |
| `presentations/overview/README.md` | Training | README for overview presentation area. |
| `presentations/slidev/` | Training | Active Slidev portal (Overview/Architecture/Governance decks), components, assets, build config. |
| `presentations/slidev/_redirects` | Training | Netlify SPA fallback redirects per deck (copied into dist by build). |
| `presentations/slidev/architecture.md` | Training | Architecture deck source (Slidev). |
| `presentations/slidev/components/` | Training | Vue components for decks. |
| `presentations/slidev/components/cosmic/` | Training | Orbital/diagram components (internal `cosmic` identifiers per CLAUDE/AGENTS exception). |
| `presentations/slidev/components/cosmic/CosmicDivider.vue` | Training | Deck component. |
| `presentations/slidev/components/cosmic/CosmicNode.vue` | Training | Deck component. |
| `presentations/slidev/components/cosmic/CosmicSystem.vue` | Training | Deck component. |
| `presentations/slidev/components/cosmic/GalaxyNode.vue` | Training | Deck component. |
| `presentations/slidev/components/cosmic/MoonNode.vue` | Training | Deck component. |
| `presentations/slidev/components/cosmic/OrbitRing.vue` | Training | Deck component. |
| `presentations/slidev/components/cosmic/PlanetNode.vue` | Training | Deck component. |
| `presentations/slidev/components/cosmic/SatelliteNode.vue` | Training | Deck component. |
| `presentations/slidev/components/cosmic/StarNode.vue` | Training | Deck component. |
| `presentations/slidev/components/cosmic/UniverseNode.vue` | Training | Deck component. |
| `presentations/slidev/components/cosmic/cosmicLayouts.js` | Training | Layout/helper logic for cosmic diagram components. |
| `presentations/slidev/governance.md` | Training | Governance deck source (Slidev). |
| `presentations/slidev/overview.md` | Training | Overview deck source (Slidev). |
| `presentations/slidev/package-lock.json` | Training | Portal dependency lockfile. |
| `presentations/slidev/package.json` | Training | Portal scripts/deps/engines (Node 22, `build:all` with `--base` paths). |
| `presentations/slidev/public/` | Training | Public/static assets for decks. |
| `presentations/slidev/public/social-preview.svg` | Training | Social/preview image asset. |
| `presentations/slidev/style.css` | Training | Deck styling. |
| `proposals/` | Committee | Proposal history/change log (one dir per draft 0.0.1–0.0.29). |
| `proposals/0.0.1/` … `proposals/0.0.29/` | Committee | Per-version proposal records preserving rationale and change history. |
| `proposals/0.0.1/proposal.md` … `proposals/0.0.29/proposal.md` | Committee | Individual proposal documents (scope, motivation, changes, gaps/feedback as applicable). |
| `scripts/` | Shared (leans Spec) | Repo scripts; currently spec-integrity checking. |
| `scripts/check-spec-integrity.sh` | Spec/Shared tooling | Mechanical checks for rule/group counts, group declarations, conformance rule refs, STATUS alignment (guards normative corpus). |
| `standards/` | Spec | Normative specification corpus and related protocol/model/object definitions. |
| `standards/conformance.md` | Spec | Conformance tiers, minimum requirements, non-conformance conditions, implementation freedom/certification scope. |
| `standards/leboss-access-grant-protocol.md` | Spec | Access Grant lifecycle/behavioral protocol (normative rules incorporated per PROT). |
| `standards/leboss-audit-protocol.md` | Spec | Audit Record Collection Protocol (normative). |
| `standards/leboss-data-portability-protocol.md` | Spec | Data Portability Protocol (normative). |
| `standards/leboss-governance-objects.md` | Spec | Governance object model overview and lifecycle concepts (defines required primitives). |
| `standards/leboss-integration-protocol.md` | Spec | Integration Descriptor Protocol (normative). |
| `standards/leboss-normative-rules.md` | Spec | Flat normative rule register (LEBOSS-{GROUP}-{n}), summary counts, gap register; derived but normative reference per repo practice. |
| `standards/leboss-resource-model.md` | Spec | Resource model (identity/type/ownership/namespace) and related normative rules. |
| `standards/leboss-standard.md` | Spec | Authoritative living standard (reference model, doctrine, responsibilities, conformance, incorporated protocol/model sections). |
| `standards/leboss-standard-0.0.1.md` | Spec (historical snapshot) | Versioned snapshot of 0.0.1 standard; historical normative artifact preserved for traceability. |
| `standards/objects/` | Spec | Individual governance object definitions. |
| `standards/objects/access-grant.md` | Spec | Access Grant object definition. |
| `standards/objects/audit-record.md` | Spec | Audit Record object definition. |
| `standards/objects/integration-descriptor.md` | Spec | Integration Descriptor object definition. |

## 2. Mixed content (one file mixes categories)

| File | Mixed categories | Evidence / section refs | Separation note |
|---|---|---|---|
| `standards/leboss-standard.md` | Spec + Committee | Header/status block: `**Status:** v0.1.0-rc`, `**Target Release:** v0.1.0`, `**Updated Through:** proposal/0.0.29`, `**Supersedes:**` (lines 4–7); `## Status of This Document` (line 12) describes release-candidate/committee-vote intent and proposal process; `§10. Versioning` (line 556) defines draft/committee-vote/published semantics and path to publication; proposal history reference in line 19/26. | Keep normative §§1–9,11–25 and definitions as Spec; extract or mirror status/versioning/release-candidate narrative to Committee release/status artifacts with clear source-of-truth (TODO: decide canonical home). |
| `standards/leboss-normative-rules.md` | Spec + Committee | Header has `Status`, `Target Release`, `Updated Through` (lines 4–7); `## Gaps Identified` (line 614) includes resolution/deferred status and proposal references (e.g. GAP-1..5). | Rule text/register/counts are Spec; lifecycle/status of gaps and proposal linkage may belong in Committee tracking or be explicitly marked informative. |
| `standards/conformance.md` | Spec + Committee | Header/status/updated-through (lines 3–5); `§6. Certification Scope` (line 262) states self-declared baseline now and possible future certification (process/roadmap-adjacent). | Conformance requirements/non-conformance conditions are Spec; certification/program evolution notes are Committee/planning-adjacent. |
| `README.md` | Spec + Training + Committee | Explains problem/model/principles and links to spec (Spec-facing); `## Getting Started` run decks/implement guidance (Training); `## Governance Lifecycle`, `## Trust & Maturity` gaps, tags/CI notes (Committee/status). Mermaid/reference-model summary duplicates spec concepts. | Split into per-body entrypoints: spec overview (Spec), learning/portal onboarding (Training), governance/status dashboard (Committee), with a thin root index linking all. |
| `STATUS.md` | Committee + Spec-summary | Tracks stability, proposal history, and participation; also states coverage (115 rules/19 groups, domains covered/not covered) and repo structure pointing into standards. | Primarily Committee status; spec-coverage summary can be generated/duplicated as a spec-side "status" excerpt if needed. |
| `RELEASES.md` | Committee + Training-adjacent notes | Versioning policy, release tables, tagging convention and current tag state; informs implementers (teaching) but is process history/policy. | Committee canonical; provide implementer-facing release guidance link from Spec/Training. |
| `CHANGELOG.md` | Committee + Training | Narrative of 0.0.1→0.0.29 journey and "what this means for implementers" guidance (Training tone) alongside release log. | Committee log canonical; move implementer guidance to Training/onboarding or spec README. |
| `CONTRIBUTING.md` | Committee + Training | Governance PR/proposal lifecycle, commit rules, nominations (Committee); how to engage, PR shape template, preview deployments (Training/how-to). | Separate "how to propose changes to the standard" (Committee) from "how to run/build/review decks and contribute generally" (Training/Shared dev docs). |
| `ROADMAP.md` | Committee + Spec-planning | Explicitly informational planning (toward votes/publication, schemas/test vectors/import deferred) — future spec work governed by proposals. | Keep in Committee/planning; cross-link from Spec as "deferred/future" pointers if desired. |
| `IMPLEMENTATIONS.md` | Committee + Spec-adjacent | Registry/process for self-declared alignment/compliance (governance/participation) referencing conformance tiers/rules. | Committee/community registry; spec side should only define conformance, not host mutable registry (or mirror by reference). |
| `governance/governance.md` | Committee + Spec-adjacent | Defines lifecycle and version-numbering semantics also summarized in `standards/leboss-standard.md §10`. | Committee canonical for process; spec should reference it to avoid drift. |
| `proposals/*/proposal.md` | Committee + Spec rationale | Primary governance/change records; contain specification change rationale, gap analysis, and sometimes rule-level discussion (e.g. 0.0.21 stress test, 0.0.29). | Keep as Committee history; treat as non-normative rationale except where text was merged into `standards/` (spec is authoritative). |
| `charter/mission.md` | Shared (Committee foundation + Training/philosophy) | Mission, audiences, relationship to movements/AI era; informs governance purpose and reader understanding, not normative rules. | Can live as shared foundational doc referenced by Committee and Training portals. |
| `docs/how-to/check-conformance.md` | Training + Spec procedure pointer | Teaching procedure that operationalizes spec/conformance checks; must track conformance rules/tiers. | Training-owned, but include explicit "generated from / validated against spec version" linkage to avoid drift. |
| `docs/reference/normative-structure.md` | Training + Spec-derived | Lookup of rule groups/counts/tiers mirroring normative corpus ("115 rules / 19 groups / 25 non-conformance conditions"). | Derived artifact; should be generated or CI-checked against `standards/leboss-normative-rules.md` and `standards/conformance.md`. |
| `presentations/slidev/governance.md` | Training + Committee content | Deck teaches/explains proposal lifecycle, versioning, committee, conformance (governance subject matter) for audience consumption. | Training artifact; must be reviewed/synced when Committee process changes (cross-body dependency). |
| `presentations/slidev/architecture.md` | Training + Spec content | Deck explains reference model/governance objects/protocol flow derived from standards. | Training artifact dependent on Spec. |
| `presentations/slidev/overview.md` | Training + Spec/Committee summary | High-level problem, model, principles, why-it-matters drawn from spec and project framing. | Training artifact dependent on Spec/mission. |
| `.github/workflows/ci.yml` | Shared infra + Spec + Training coupling | Single workflow runs spec-integrity script and Slidev `build:all`; failure domain spans bodies. | Split into spec CI and training/portal CI per repo once separated (or reusable workflows). |
| `scripts/check-spec-integrity.sh` | Spec validation + Shared tool | Enforces invariants over `standards/*`, `conformance.md`, `STATUS.md` (crosses Spec/Committee status file). | Move with Spec (or shared tooling) and parameterize status/location inputs if STATUS becomes Committee-owned elsewhere. |

## 3. Target layout options

### Option A — One monorepo, top-level separation by body (recommended)

Proposed shape (illustrative):

```text
/
├─ spec/                  # normative corpus (was standards/ + glossary/ terms needed by spec)
│  ├─ leboss-standard.md
│  ├─ leboss-normative-rules.md
│  ├─ conformance.md
│  ├─ leboss-*-protocol.md
│  ├─ leboss-resource-model.md
│  ├─ leboss-governance-objects.md
│  ├─ objects/
│  └─ glossary/terms.md (or spec/glossary.md)  # TODO: confirm glossary ownership
├─ committee/             # governance, proposals, status/releases/registry
│  ├─ governance.md
│  ├─ committee.md
│  ├─ proposals/
│  ├─ STATUS.md
│  ├─ RELEASES.md
│  ├─ CHANGELOG.md
│  ├─ ROADMAP.md
│  └─ IMPLEMENTATIONS.md
├─ training/              # portal, docs, decks, examples, archive
│  ├─ docs/
│  ├─ presentations/ (slidev + archive + READMEs)
│  ├─ examples/
│  └─ netlify.toml (or portal config)
├─ shared/                # or root: LICENSE, CITATION.cff, charter, AGENTS/CLAUDE, .github, scripts
└─ README.md              # thin index linking spec/committee/training
```

**Pros**
- Preserves a single git history and PR/issue context initially; easiest path for atomic, reviewable PRs.
- Cross-links remain relative and easy to validate in CI; `scripts/check-spec-integrity.sh` can evolve in place.
- Netlify can stay pointed at the portal subdir by updating `netlify.toml` `base` (e.g. `training/presentations/slidev`) without splitting deployment infra.
- Rule-count/status sync is simpler if one CI job can read both Spec outputs and Committee status files (or generated mirrors).

**Cons / risks**
- Boundaries can erode unless enforced (ownership, CI path checks, CODEOWNERS later — TODO if desired).
- Contributors still clone everything (acceptable at current size).

**Trade-offs**
- **Netlify base path:** must update `netlify.toml` (`base`, publish, build command path) and Slidev `--base` assumptions remain inside portal; redirects/_redirects handling unchanged if build layout preserved.
- **Cross-links:** many inbound/outbound links (README, docs, decks, spec cross-references, proposals citing standards paths) will break; requires systematic rewrite + link-check step.
- **Rule-count sync:** keep `scripts/check-spec-integrity.sh` authoritative over Spec files; if `STATUS.md` moves to `committee/`, update script inputs and/or generate STATUS counts from register.
- **History:** fully preserved; `git mv` in focused PRs keeps blame reasonably trackable.

### Option B — Separate repos (spec, committee, training)

Example: `leboss-spec`, `leboss-committee` (or governance), `leboss-training`/portal.

**Pros**
- Strong ownership and release cadence separation; consumers can depend on spec-only repo.
- Independent CI, issue trackers, and permissions (e.g. committee records vs portal UX).

**Cons / risks**
- History split is costly: proposals and spec evolved together (0.0.1–0.0.29); preserving coherent blame/context requires careful `git filter-repo`/subtree strategy or accepting fractured history.
- Cross-repo linking/version pinning becomes mandatory (which spec version a deck/docs/status refers to); drift risk increases.
- Duplicated shared assets (LICENSE, charter, glossary?) or a fourth shared/meta repo needed.
- Netlify deploy wiring, preview URLs, and contributor workflow (CONTRIBUTING, PR templates) must be recreated per repo.

**Trade-offs**
- **Netlify base path:** simplest inside a dedicated training repo (`base` = portal dir), but portal must pin/reference spec version explicitly.
- **Cross-links:** replace relative repo links with canonical URLs or versioned references; higher maintenance.
- **Rule-count sync:** spec CI owns integrity; committee/training must consume released spec artifacts or run checks against pinned revisions.
- **History:** hardest dimension; proposals are a permanent change log tightly coupled to spec edits.

### Option C — Hybrid: monorepo now, extract later (staged)

Do Option A first (clear directories + contracts), then extract `spec/` (and/or `training/`) to separate repos once boundaries, generated artifacts, and versioning interfaces stabilize.

**Pros**
- Captures most clarity benefits early with low migration risk; defers irreversible history-splitting decisions.
- Allows time to design sync mechanisms (generated counts/status snippets, version manifest, link checker).

**Cons / risks**
- Temporary state may last; requires discipline to avoid re-coupling.

**Recommendation:** **Option A (monorepo, top-level separation)** as the immediate target, executed as **Option C-staged** if later repo extraction is desired. Rationale: the spec, proposals, status/release records, and teaching materials are currently highly interlinked and version-synchronized (v0.1.0-rc / 0.0.29, 115/19/25 invariants, shared CI). Monorepo separation minimizes history/link/sync breakage while making ownership explicit; extraction can be reconsidered after boundaries and automation are stable.

## 4. Migration steps as ordered, focused PRs

Each PR should be one concern, keep `scripts/check-spec-integrity.sh` and (where applicable) `npm run build:all` passing, and avoid mixing content rewrites with moves except minimal path fixes. (All proposed; execution requires human/committee action in-repo.)

1. **PR: Introduce separation map and ownership contract (docs-only).**
   - Add `SEPARATION.md` (or ADR) declaring Spec/Committee/Training/Shared targets, canonical homes for version/status/count truth, and link policy. No file moves.
   - **Verify:** prose/lint checks only (TODO: existing checks).

2. **PR: Parameterize and harden integrity/CI for future paths (tooling-only).**
   - Make `scripts/check-spec-integrity.sh` accept/configure paths for register/conformance/status/protocols (or document fixed future paths) without changing semantics; update `.github/workflows/ci.yml` to call it explicitly. Keep current locations working.
   - **Verify:** `bash scripts/check-spec-integrity.sh`; CI green.

3. **PR: Create top-level directories and move Spec corpus (mechanical moves + link fixes).**
   - `git mv standards/ spec/standards/` or flatten to `spec/` per agreed shape (TODO: exact layout); `git mv glossary/ spec/glossary/` if glossary is Spec-owned. Update all in-repo references in spec files.
   - **Verify:** `check-spec-integrity.sh` (updated paths), grep for old `standards/` links.

4. **PR: Move Committee corpus (mechanical moves + link fixes).**
   - `git mv governance/ committee/governance/` (or `committee/`), `git mv proposals/ committee/proposals/`; move `STATUS.md`, `RELEASES.md`, `CHANGELOG.md`, `ROADMAP.md`, `IMPLEMENTATIONS.md` to `committee/` if chosen. Update references (README, CONTRIBUTING, spec status lines policy handled separately).
   - **Verify:** integrity script still finds authoritative sources; link consistency.

5. **PR: Move Training/portal corpus (mechanical moves + deployment config).**
   - `git mv docs/ training/docs/`, `git mv presentations/ training/presentations/`, `git mv examples/ training/examples/` as agreed. Update `netlify.toml` `base`/paths and any workflow paths to `training/presentations/slidev`.
   - **Verify:** from portal dir `npm ci && npm run build:all` (Node 22), asset/redirect correctness.

6. **PR: Split mixed root/meta documents into scoped entrypoints.**
   - Refactor `README.md` into thin root index + `spec/README.md`, `committee/README.md`, `training/README.md` (or equivalents). Split `CONTRIBUTING.md` into committee proposal process vs dev/build/training contribution guide as needed. Reconcile duplicated versioning/status narrative (single canonical source + links).
   - **Verify:** link check; no normative text changes.

7. **PR: Resolve mixed content inside authoritative docs (spec-governance boundary).**
   - In `standards/leboss-standard.md` and register/conformance headers, reduce duplicated committee process narrative in favor of references to `committee/governance.md` / release records **only if** consistent with "standard governs" and proposal workflow (TODO: committee decision). Keep normative meaning unchanged.
   - **Verify:** `check-spec-integrity.sh`, careful diff review for accidental normative edits.

8. **PR: Derived-content sync for Training artifacts.**
   - Mark/generate `docs/reference/normative-structure.md` and add CI/check to ensure counts/tiers/groups match Spec; add review checklist for decks (`overview/architecture/governance.md`) against current spec/committee state. Optionally script extraction of counts.
   - **Verify:** integrity + docs-sync check; portal build.

9. **PR: Split CI workflows by concern.**
   - Separate `spec-integrity` and `build-decks` (and future link checks) into distinct workflows or clearly scoped jobs triggered by relevant paths; keep required checks explicit.
   - **Verify:** workflows run on PR paths as intended.

10. **PR (optional, later): Package/release interfaces for extraction readiness.**
    - Add version manifest (e.g. `spec/VERSION`, machine-readable rule-count export), stable URLs/tags policy alignment, and guidance for pinning training/committee to spec releases. Enables Option C extraction.
    - **Verify:** schema/manifest validation (TODO: define).

## 5. Open questions for John (TODO)

- **TODO (canonical homes):** Should `glossary/terms.md` be **Spec-owned** (normative vocabulary) or **Shared**? (Currently under spec-adjacent content but used everywhere.)
- **TODO (canonical homes):** Should `charter/mission.md` live in **Shared**, **Committee** (governance foundation), or **Training** (philosophy/onboarding)? 
- **TODO (source of truth):** Which file is canonical for "current version / updated through / rule counts / non-conformance condition count" — `spec` artifacts, `STATUS.md` (committee), or a generated manifest consumed by both? (`scripts/check-spec-integrity.sh` currently couples register↔conformance↔STATUS.)
- **TODO (spec purity):** Is it acceptable to keep release-candidate/status/versioning prose in `leboss-standard.md` §10 and headers, or should process state move to Committee records with the standard referencing governance docs only?
- **TODO (historical snapshot):** Should `standards/leboss-standard-0.0.1.md` remain in **Spec** as a versioned snapshot, move to **Committee/proposals history** context, or be archived? (Superseded but cited.)
- **TODO (training internals):** Are `.review-notes/` and `examples/launch-copy.md` intended to remain in the public Training body, move to internal/private notes, or be archived elsewhere?
- **TODO (presentations layout):** `presentations/architecture/`, `presentations/governance/`, `presentations/overview/` contain READMEs alongside `presentations/slidev/*.md` and `presentations/leboss-overview.md` — what is the intended canonical deck source structure after separation (consolidate vs keep duplicates)?
- **TODO (deployment):** After move, should Netlify continue deploying from this monorepo path, or is portal deployment expected to move with a future Training repo extraction?
- **TODO (history/extraction):** Is future multi-repo extraction (Option B/C step 10+) a real goal? If so, preferred history strategy (`git subtree`, `filter-repo`, fresh repos with imported tags) and tag backfill policy for 0.0.12–0.0.29 (RELEASES notes tags exist only through v0.0.11).
- **TODO (terminology exception):** `presentations/slidev/components/cosmic/*` keep `cosmic` identifiers by existing exception; confirm this remains acceptable in Training-only repo/layout (no reader-facing prose impact observed in code IDs).
- **TODO (unverified):** Whether any external systems (Netlify site settings, GitHub branch protections, required checks, issue templates beyond PR template referenced in CONTRIBUTING) depend on current paths — not verifiable from repo contents alone; review before PRs 3–5/9.
- **TODO (unverified):** Whether `STATUS.md` proposal table/history must remain byte-for-byte consistent with `RELEASES.md`/`CHANGELOG.md`/`proposals/` after moves, or can be partially generated — confirm desired workflow to prevent drift.

## 6. Verification notes (for plan execution later)

- **Spec invariants:** keep 115 normative rules / 19 rule groups / 25 non-conformance conditions aligned across `leboss-normative-rules.md`, `leboss-standard.md`, `conformance.md`, and status surfaces (`scripts/check-spec-integrity.sh` is the guard today).
- **Portal build:** `cd presentations/slidev && npm run build:all` (Node 22) must remain valid; preserve `--base` paths for `/`, `/architecture/`, `/governance/` and `_redirects` copy.
- **No normative invention:** any file move/refactor PR must not add/change MUST/MUST NOT/MAY requirements except through the governance proposal process.
- **Reader-facing naming:** do not introduce "Cosmic"/"Cosmos" in prose proposed during separation (code identifiers in `components/cosmic/` excepted per repo rules).

*End of plan.*
