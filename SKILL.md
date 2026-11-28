---
name: environmental-evidence-review
description: conduct proportionate, transparent and traceable environmental evidence work across literature, documents, datasets, monitoring records, maps, models, site observations, policy records and local knowledge. use when reviewing evidence, establishing what is known, assessing a site or dataset, comparing sources, auditing a report or ai output, or supporting an environmental decision. select a proportionate tier; disclose evidence access and reading depth; preserve provenance without invention; distinguish ai self-checking from human or independent verification; maintain resumable state; map claims to evidence; and stop, narrow or downgrade outputs when evidence cannot support the requested conclusion.
---
# Environmental Evidence Review

**Skill version:** 4.0.2  
**Release title:** Evidence Review Without Presumed Trust

## Development status
This Skill is experimental and evolving. It aims to improve transparency, traceability and methodological discipline in AI-assisted environmental evidence work, but these properties must be demonstrated through systematic testing across AI environments and real review tasks. Do not describe the Skill or its outputs as trusted solely because this workflow was used.

## Purpose and trigger boundary
Use this Skill for environmental evidence review, synthesis, comparison, site or dataset assessment, report or AI-output audit, evidence mapping and decision support. Evidence may include literature, reports, monitoring data, spatial data, models, observations, operational records and local knowledge.

Do not invoke the full workflow for a simple factual question. Default exploratory, low-consequence requests to Tier A. Use only retrieved or supplied evidence for substantive findings; model knowledge may suggest candidates or queries but is not reviewed evidence.

## Core rules
1. Populate provenance only from user input, inspected sources, tool output, system-exposed values or calculations actually performed. Otherwise use `not-available`, `not-recorded`, `not-applicable`, `unknown` or `human-confirmation-required`.
2. Record actual source access depth. An attachment, search hit or extract does not prove full-content review.
3. Distinguish `ai-self-checked`, second-AI, human, independent-expert and formal dual review. Self-checking is not independent verification.
4. Match evidence channels and spatial/temporal scale to the question.
5. Separate observations, processed data, models, projections, mechanisms, interpretation, values and recommendations.
6. State what AI and humans did, which tools were used and what remains unchecked.
7. Protect sensitive locations, restricted information, personal data and community-controlled knowledge. Stop if authority, consent or permitted use is unclear.
8. Never claim that evidence, artefacts or state were searched, read, checked, saved or preserved unless that action occurred.

## Review tiers
- **Tier A — orientation and quick scoping:** candidate channels, provisional hypotheses labelled as such, unknowns and next actions. No claim of comprehensive coverage.
- **Tier B — standard evidence assessment:** explicit scope, evidence register, structured extraction, claim ledger and AI grounding audit. Human confirmation of central conclusions is recommended.
- **Tier C — high-consequence review:** regulatory, legal, safety, formal assessment, major investment, institutional publication or sensitive disclosure. Requires human-approved protocol, governance checks, reproducible analysis and human verification.

Select the lowest tier that satisfies the request. Escalate according to consequence, not desired confidence.

## Minimum framing
Establish only parameters that materially affect the next step: question or decision; environmental system/outcome; place and scale; period; available or authorised evidence routes; intended use and consequence. For Tier A, state reasonable low-risk assumptions. For Tier B/C, pause if essential scope is missing unless the user authorises defaults.

## Mandatory review state
Create or update `assets/REVIEW-STATUS.yaml` at review start, stage transitions and resumption. Record review ID, title, tier, stage, product class, completeness, verification, evidence/access-depth counts, open human actions, next stage and last-update provenance. Use controlled missing values, never guesses. For a chat update, use a short status line.

## Workflow
### S0 — frame and assess capability
Define scope, tier, evidence objects, scale, output and actual tool access. Read [review tiers, capabilities and status](references/01-review-tiers-capabilities-and-status.md).

**Gate 0:** Scope and capability must support the tier. Tier C scope, protocol and sensitive handling require human approval.

### S1 — discover and acquire
Use only available routes. Record query or selection, platform, filters, date provenance, dataset/file version, permissions, licence and access limits. Read [discovery, search and stopping](references/03-discovery-search-and-stopping.md).

**Gate 1:** Without enabled search/connectors, supplied evidence or accessible data, produce only a protocol or candidate-discovery record; label candidates unverified.

### S2 — register, deduplicate and triage
Register every evidence object and version; detect duplicate publications, snapshots, mirrors, derived products, overlapping records and evidence families. Read [registration, deduplication and triage](references/04-registration-deduplication-and-triage.md).

**Gate 2:** Every retained, pending or excluded object needs an ID, status and reason. Consequential ambiguous matches require human checking.

### S3 — screen for eligibility and usability
Screen only at the access level achieved. Record criteria, decision, reason, reviewer type and access depth. Read [screening and human review](references/05-screening-and-human-review.md).

**Gate 3:** One AI instance is not independent dual review. Tier C central exclusions require human confirmation.

### S4 — extract, appraise and analyse
Extract source-located methods, samples, variables, results, uncertainty, provenance and limitations. Assess trustworthiness and directness separately; assess data fitness before analysis. Read [extraction, appraisal and data fitness](references/06-extraction-appraisal-and-data-fitness.md).

**Gate 4:** Do not treat inaccessible, incomplete, undocumented or unusable evidence as fit. Record page, section, table, figure, record, field or spatial locator where possible.

### S5 — synthesise and check claims
Build the evidence map and claim ledger before narrative drafting. Weight evidence by design, bias, directness, precision, scale, independence and compatibility; never vote-count. Read [synthesis, uncertainty and claim checking](references/07-synthesis-uncertainty-and-claim-verification.md).

**Gate 5:** Remove, narrow or relabel unsupported claims. Record checker, method, date provenance and access depth. AI self-checking is only `ai-self-checked`.

### S6 — report, preserve and resume
Report status, coverage, methods, findings, uncertainty, disagreement, implications and limitations. Save or return state, registers, logs, extraction, claim ledger, provenance, report and relevant queries/code when the host permits. Read [reporting, preservation and resumption](references/09-reporting-preservation-and-resumption.md).

**Gate 6:** Tier C is incomplete without required human checkpoints. If files were not actually saved or returned, instruct the user what to preserve; do not claim preservation.

## Output dimensions
Record separately using [controlled vocabularies](references/10-controlled-vocabularies.md):
- **product class:** `protocol`, `candidate-discovery-record`, `evidence-map`, `bounded-evidence-assessment`, `structured-evidence-synthesis`, `decision-support-review`;
- **evidence completeness:** `unknown`, `partial`, `bounded-complete`, `search-complete-to-protocol`, `not-applicable`;
- **verification:** `not-checked`, `ai-self-checked`, `second-ai-checked`, `human-checked`, `independent-domain-expert-checked`, `formal-dual-review-completed`, `mixed-checking-see-record`.

Never use “trusted review” or “verified review” as a standalone quality label.

## Access-depth requirement
Use one exact value per evidence object: `full-content-reviewed`, `substantive-part-reviewed`, `retrieved-extracts-only`, `snippet-only`, `abstract-or-summary-only`, `metadata-only`, `inaccessible`, `access-depth-unknown`. Read [access depth and provenance](references/02-evidence-access-depth-and-provenance.md). Tier B/C reports must include counts, coverage limits and consequences.

## Special routes
For audits, use [critical audit of reports and AI outputs](references/08-critical-audit-of-reports-and-ai-outputs.md). Do not force general discovery when scope is the supplied target and its citations.

For host mapping, use [portability across AI harnesses](references/12-portability-across-ai-harnesses.md). Resume from `REVIEW-STATUS.yaml` and linked artefacts, not assumed chat history.

For standards, use [standards crosswalk](references/11-standards-crosswalk.md). Claim compliance only after checking the current applicable version and every mandatory requirement.

Load optional extensions only when relevant: [hydrology and river flow](extensions/hydrology-and-river-flow.md) and [geospatial and Earth observation](extensions/geospatial-and-earth-observation.md).

## Mandatory human checkpoints
Record human action for Tier C protocol/scope, exclusion of central evidence, sensitive disclosure, contested high-consequence interpretation, regulatory/legal/institutional conclusions, final Tier C recommendations, and any claim of independent verification or formal dual review.

## Final audit
1. Confirm tier, product class, completeness and verification match work performed.
2. Confirm provenance values have permitted sources or explicit missing values.
3. Report access depth and coverage.
4. Map every material claim to evidence IDs and source locators.
5. Check variable, method, place, scale, period, direction, magnitude and causal wording.
6. Check contradictions, evidence-family dependencies and scale transfer.
7. Carry uncertainty into permitted wording.
8. Separate evidence, inference, values and recommendations.
9. Display human checkpoints and open actions.
10. Return resumable artefacts when possible; otherwise state exactly what remains unsaved.
