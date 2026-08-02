# Plugin Research — Claude Plugin Catalog

**Date:** 2026-08-02
**Scope:** Automated sweep of the plugin catalog reachable from this account, with a fit
assessment against the workloads this account actually runs.

## Method

The catalog was probed with keyword searches across ~30 topic areas (research, legal,
medical/clinical, documents, PDF, CRM, operations, engineering, marketing, support, data,
knowledge management, scheduling, billing, and others). Every plugin returned came from a
single marketplace: **`knowledge-work-plugins`**.

Two caveats worth recording:

- Catalog search is keyword-ranked and returns a capped result set per query, so the
  inventory below is "everything surfaced across the queries run", not a guaranteed-complete
  listing of the marketplace.
- The catalog API returned `null` for the `description`, `commands`, and `skills` fields on
  every plugin. Capability notes below are therefore derived from each plugin's
  **suggested prompts**, which do expose real command and skill names. Plugins whose
  suggested-prompt metadata was also empty are marked *(no metadata exposed)* rather than
  guessed at.

## Inventory

### Currently enabled (10)

| Plugin | What its metadata exposes |
| --- | --- |
| `cowork-plugin-management` | Force-enabled. Skill `cowork-plugin-customizer` — adapts plugin templates to an org's tools, discovers team tooling, configures MCP servers, replaces plugin placeholders. |
| `legal` | Commands `/legal:review-contract`, `/legal:triage-nda`, `/legal:brief`, `/legal:vendor-check`; skill `legal-risk-assessment` (risk severity classification + escalation). |
| `bio-research` | Skills `single-cell-rna-qc`, `scvi-tools`, `nextflow-development`, `instrument-data-to-allotrope`. Wet-lab/bioinformatics oriented. |
| `data` | Commands `/data:explore-data`, `/data:build-dashboard`, `/data:write-query`; skills `data-context-extractor`, `statistical-analysis`. |
| `sales` | Commands `/sales:call-summary`, `/sales:pipeline-review`, `/sales:forecast`; skills `call-prep`, `account-research`, `draft-outreach`. |
| `design` | Commands `/design:critique`, `/design:handoff`, `/design:accessibility`, `/design:ux-copy`, `/design:research-synthesis`. |
| `pdf-viewer` | *(no metadata exposed)* |
| `zoom-plugin` | *(no metadata exposed)* |
| `productivity` | *(no metadata exposed)* |
| `finance` | *(no metadata exposed)* |

### Available but not enabled (11)

| Plugin | What its metadata exposes |
| --- | --- |
| `enterprise-search` | Commands `/enterprise-search:search`, `/enterprise-search:digest` — unified search and activity digests across Slack, email, docs, and project trackers. |
| `operations` | Commands `/operations:process-doc` (SOPs), `/operations:vendor-review`, `/operations:change-request`, `/operations:status-report`, `/operations:capacity-plan`. |
| `customer-support` | Commands `/customer-support:triage`, `/draft-response`, `/escalate`, `/kb-article`; skill `customer-research`. |
| `product-management` | Commands `/write-spec`, `/stakeholder-update`, `/roadmap-update`, `/metrics-review`; skill `user-research-synthesis`. |
| `engineering` | Commands `/engineering:standup`, `/review`, `/architecture`, `/incident`; skill `tech-debt`. |
| `marketing` | Commands `/marketing:draft-content`, `/campaign-plan`, `/brand-review`, `/seo-audit`; skills `competitive-analysis`, `performance-analytics`. |
| `monday-crm` | *(no metadata exposed)* — Monday.com CRM integration. |
| `carta-crm` | *(no metadata exposed)* — Carta integration; cap-table / equity domain. |
| `searchfit-seo` | *(no metadata exposed)* — SEO tooling. |
| `lseg` | *(no metadata exposed)* — London Stock Exchange Group market data. |
| `signoz` | *(no metadata exposed)* — SigNoz observability. Most recently updated entry in the catalog (2026-07-31). |

## Fit assessment

The account's installed skills and connected MCP servers describe the real workload:
medical-legal expert reports (`laudo-pericial-previdenciario`), an Obsidian vault
(`faxina-vault-evidentiamed`), a commercial lead funnel (`leads-evidentiamed`), sourced
technical opinions (`notebooklm-fundamentacao`), plus PubMed and ICD-10 MCP servers. That is
a solo/small-practice professional-services operation, not a software or enterprise team.

**Worth enabling:**

- **`operations`** — the strongest fit of the unenabled set. `/operations:process-doc` turns
  the recurring workflows (report intake → analysis → drafting → delivery) into written SOPs,
  and `/operations:status-report` fits the existing fortnightly-review habit that
  `faxina-vault-evidentiamed` already encodes. No external tool dependency required.
- **`enterprise-search`** — `/enterprise-search:digest` overlaps usefully with the existing
  `resumo-diario-emails` skill, and unified search would span the connected Gmail, Drive,
  Dropbox, and Zoom surfaces. Value here is entirely dependent on those connectors staying
  authorized; it is thin otherwise.

**Probably not worth it:**

- `engineering`, `product-management`, `signoz` — software-team workflows with no counterpart
  in this account's work.
- `marketing` and `searchfit-seo` — only relevant if EvidentiaMed starts running content
  acquisition. `marketing`'s analytics skills assume HubSpot/Amplitude/Klaviyo, none of which
  are connected.
- `monday-crm` and `carta-crm` — lead tracking is already handled in the Obsidian vault via
  `leads-evidentiamed`; adopting either means migrating that off the vault. `carta-crm` is
  cap-table tooling and unrelated regardless.
- `lseg` — market data, no overlap.
- `customer-support` — ticket-queue shaped; a per-case practice does not have that queue.

**Already enabled, but check whether they earn their place:**

- `bio-research` is wet-lab bioinformatics (scRNA-seq, Nextflow, Allotrope), not clinical
  medicine. Despite the name it does not serve medical-legal report work.
- `sales` assumes an external CRM; `leads-evidentiamed` covers the same ground natively in the
  vault. Overlapping guidance in two places is a real risk of drift.
- `design` and `finance` have no evident tie to current workloads.

## Gap

Nothing in the catalog addresses the account's core work — Brazilian social-security medical
expert reports. That gap is already filled locally by the `laudo-pericial-previdenciario`,
`leads-evidentiamed`, and `faxina-vault-evidentiamed` skills. If those should become
installable and versioned rather than loose skills, `cowork-plugin-management`'s
`cowork-plugin-customizer` skill (already force-enabled) is the supported path for packaging
them into a private plugin.

## Recommendation

Enable `operations`. Treat `enterprise-search` as conditional on the Gmail/Drive/Dropbox
connectors remaining authorized. Leave everything else. The higher-leverage move is not
adding catalog plugins at all — it is packaging the three EvidentiaMed skills into a private
plugin so they version and install as a unit.
