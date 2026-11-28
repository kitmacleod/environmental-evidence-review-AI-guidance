# Environmental Evidence Review

Reusable AI Skill and supporting artefacts for **proportionate, transparent and traceable environmental evidence review** across literature, environmental data, monitoring records, models, spatial evidence, site observations and other sources.

- **Current version:** 4.0.2
- **Release:** Evidence Review Without Presumed Trust
- **Status:** Experimental and developing

## Development status
This Skill aims to improve transparency, traceability and methodological discipline, but it should not be described as trusted merely because it has been used. Those qualities need to be demonstrated through systematic testing across AI environments and real review tasks.

It supports expert human work; it does not replace accountable researchers, domain specialists, reviewers or decision-makers.

## Why this exists
AI assistants can produce plausible evidence narratives while having only partial source access, relying on model knowledge, double-counting related evidence, extrapolating across scales or describing self-checking as verification. This Skill makes such limitations visible through explicit evidence gates, access-depth records, claim-to-evidence mapping and human checkpoints.

Central principle:

> **Evidence before synthesis. Do not draft a confident narrative and then search retrospectively for support.**

## Evidence covered
Evidence objects may include publications, reports, monitoring time series, datasets, maps, remote sensing, model outputs, regulatory records, field and laboratory observations, photographs, citizen science, expert or practitioner knowledge, local or community knowledge, and reports or AI outputs requiring audit.

## Workflow
| Stage | Purpose |
|---|---|
| S0 | Frame the question and assess evidence/tool capability |
| S1 | Discover or acquire evidence through available routes |
| S2 | Register, deduplicate and triage evidence objects |
| S3 | Screen for relevance, eligibility and usability |
| S4 | Extract, appraise and analyse evidence |
| S5 | Map claims, synthesise and check support |
| S6 | Report, preserve state and support resumption |

## Review tiers
- **Tier A:** orientation and quick scoping for exploratory, low-consequence questions.
- **Tier B:** standard evidence assessment with structured registration, extraction and claim mapping.
- **Tier C:** high-consequence work requiring human-approved protocols, governance and human verification.

## Access depth
Each evidence object is labelled as one of:

```text
full-content-reviewed
substantive-part-reviewed
retrieved-extracts-only
snippet-only
abstract-or-summary-only
metadata-only
inaccessible
access-depth-unknown
```

This prevents an uploaded file, search result or retrieved extract from being silently treated as a fully reviewed source.

## Separate output dimensions
The Skill records separately:

- **product class**, such as `evidence-map` or `structured-evidence-synthesis`;
- **evidence completeness**, such as `partial` or `search-complete-to-protocol`;
- **verification status**, such as `ai-self-checked`, `human-checked` or `formal-dual-review-completed`.

It does not use “trusted review” or “verified review” as an unsupported quality label.

## Traceability
```text
evidence acquisition
       ↓
evidence register
       ↓
screening and eligibility
       ↓
structured extraction
       ↓
appraisal and data fitness
       ↓
claim ledger
       ↓
synthesis and reporting
```

Material claims should link to evidence IDs and, where possible, page, table, figure, field, record or spatial locators.

## Human and AI roles
AI may assist with searches where tools exist, metadata normalisation, deduplication, screening support, extraction, analysis, appraisal, evidence mapping and drafting. It must not claim unavailable search, complete reading, independent dual review, field validation, saved artefacts or human verification.

One AI instance is not two independent reviewers.

## Provenance honesty
Provenance fields are populated only from user input, inspected sources, tool/system output or calculations actually performed. Otherwise they use controlled missing values such as `unknown`, `not-available` or `not-recorded`. Missing provenance is preferable to false provenance.

## Repository structure
```text
environmental-evidence-review/
├── README.md
├── SKILL.md
├── VERSION.md
├── CHANGELOG.md
├── PACKAGE.md
├── agents/
├── references/
├── extensions/
└── assets/
```

- `SKILL.md` is the runtime operating contract.
- `references/` contains stage-level methods and vocabularies.
- `extensions/` contains optional domain guidance.
- `assets/` contains portable review-state, evidence and provenance templates.
- `PACKAGE.md` documents package structure and release checks.

## Portability
The Skill uses generic concepts such as host, workspace, evidence collection, uploaded file and connected source. It is intended to be adaptable to Microsoft Copilot, Claude and other knowledge-work harnesses, but actual capabilities vary. The assistant must establish what the current host really exposes.

## Resuming work
Preserve at least:

```text
REVIEW-STATUS.yaml
evidence-register.csv
acquisition-log.csv
screening-log.csv
extraction-and-appraisal.csv
claim-ledger.csv
provenance-record.yaml
coverage-statement.yaml
```

A later session should load and validate these files rather than relying on chat history.

## Standards
The Skill can record whether work is `informed-by`, `mapped-to` or `compliant-after-check` with relevant frameworks. It does not claim default compliance with Collaboration for Environmental Evidence guidance, CEESAT, ROSES, PRISMA, GRADE/GRADE-CERQual, FAIR, CARE or other standards.

## Limitations and testing
This is an experimental framework, not a validated review method. It needs adversarial and real-world testing for partial document access, contradictory evidence, invented-reference traps, false dual-review claims, place-scale mismatch, dataset versioning, sensitive information and cross-platform behaviour.

## Versioning
The project uses Semantic Versioning:
- **MAJOR:** incompatible workflow or output-contract changes;
- **MINOR:** backwards-compatible capabilities, references, extensions or templates;
- **PATCH:** corrections and wording changes that preserve the workflow contract.

See [CHANGELOG.md](CHANGELOG.md) and [VERSION.md](VERSION.md).

## Contributing
Contributions are welcome, particularly worked examples, adversarial tests, domain extensions, vocabulary improvements, standards mappings and cross-platform results. Distinguish changes to the core contract from methodological references, domain extensions and host-specific adaptations.

## Licence and citation
No licence is assumed. Add a deliberate `LICENSE` before wider publication. For stable research use, consider GitHub releases, `CITATION.cff` and archival releases through Zenodo or an equivalent repository.
