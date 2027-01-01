# Inclusive Corporate Events — Editorial validation report

**Batch 2 | 1 January 2027 | Original editorial review and publication integration record, not event certification**

## 1. Scope and result

Three standalone Markdown deliverables were initially prepared for editorial review. The original results below describe that review stage; the publication integration adds the approved guidance and retrieval configuration via a PR. Primary snapshot: [repository commit](https://github.com/Double-FW/Inclusive-Corporate-Events/tree/0112d0f085f8d80b6a12f3fc8fce07f21830e729). The local reconstruction has a different commit identity because the files were downloaded and committed locally; the source blob manifest was compared against downloaded tracked files. The source revision, not the local reconstruction identifier, is used in guide links.

| Acceptance check | Result |
| --- | --- |
| Primary source coverage | Pass — 108 unique checklist IDs, exactly one dedicated guide section and traceability section per ID. Full canonical scope reproduced for every ID. |
| Structure | Pass — five parts, 28 numbered chapters, 28 explicit chapter anchors and 108 explicit requirement anchors. |
| Barrier and practical guidance | Pass — every requirement has separately written outcome, barrier, approach, trade-off, ownership and evidence, with two labelled illustrative scenarios. |
| Lifecycle | Pass — all seven stages, with exact source stage/role/mode/verification mapping retained per ID. |
| Evidence terminology | Pass — source status table and meanings retained, not the workspace codes. Scope, human authority and limitations included. |
| Evaluation | Pass — exact eight-question model and functional options retained, all questions optional; anonymity safeguards, accessible submission and broader evaluation described. |
| Test mapping | Pass — original checklist checks identified by source ID and direct pinned line link; no invented test IDs. No actual event assessment was run. |
| Source integrity | Pass with limitations — all source checklist checks and supporting scope retained, primary paths pinned. Supporting copies reviewed; not every remote revision or external link independently reverified. |
| Readability | Editorial review — plain British English and explanatory narrative; no participant or specialist usability study; owner review recommended. |
| Privacy and professional limits | Source-aligned editorial review; not legal determination, privacy impact assessment, catering approval or safety plan. |
| Completeness | All three requested files and mandatory sections present; unresolved source currency and actual delivery evidence disclosed. |

## 2. Coverage counts

| Checklist group | Checks |
| --- | --- |
| GOV | 10 |
| TKT | 9 |
| REQ | 7 |
| BLD | 9 |
| ORI | 8 |
| WC | 6 |
| CAT | 8 |
| ENV | 6 |
| DIG | 8 |
| CON | 12 |
| OPS | 15 |
| REV | 10 |
| Total | 108 |

| Lifecycle stage | Mapped checks (overlap expected) |
| --- | --- |
| LC-00 | 81 |
| LC-01 | 33 |
| LC-02 | 36 |
| LC-03 | 100 |
| LC-04 | 61 |
| LC-05 | 82 |
| LC-06 | 54 |

The guide contains approximately 54,052 whitespace-delimited words (including reference tables and source extracts). Exact source scope, guide and trace IDs, stage/role/mode/verification fields, explicit anchor uniqueness, examples/role/evidence/test labels, survey source text and status source text were checked programmatically in the local drafting process.

## 3. Repository validation actually run

On the retrieved primary snapshot, locally reconstructed at `e0d61a11e1205d28077fb6631e68c1b1b0111f99`:

- `python scripts/sync_huggingface.py --mode check --dataset-id GarethFW/Inclusive_Corporate_Events` — exit 0; 5 documents, 131 section records.
- `python scripts/sync_huggingface.py --mode build --dataset-id GarethFW/Inclusive_Corporate_Events --output ../events-export` — exit 0; 5 documents, 131 section records.
- Draft structural checks listed above — passed. The new draft files were **not** added to the repository export corpus and no GitHub workflow was run against the new documents.
- Real-world operational checks for any particular event — not performed, not claimed. The primary script does not validate substantive guidance or live participation.

## 4. Source verification and limitations

All tracked primary files were obtained from the pinned source; read the README, canonical lifecycle, detailed guide, checklist, AGENTS and export resources. Original mapping includes LC-00 as well as LC-01–06, despite one older source-register description referring to six stages. Source extract and direct links preserve original control scope, including the 14-day joining-instruction framework requirement, WCAG 2.2 AA registration baseline and exact survey. No technical/legal threshold has been added.

Companion documents reviewed as part of the four-guide project include the merged workplace guide and checklist, employee lifecycle, managers/HR, executive commitments, policy, employee-services runbook, email, maps, digital documents, film/video, chatbots, disability data ethics and Little Book principles. The guide includes direct links, specific topics and local copy fingerprints. These sources are supportive rather than independent event requirements. No private-source URL was copied.

The permitted external official EAA PDF, W3C forms/grouping references, Devon event checklist and GOV.UK online-events article were opened. ICO anonymisation retrieval failed; the primary guide records previous inspection. RNIB and ICO wearable references and closed-caption source are retained references, not independently reviewed for this draft. The original source registry includes further links not needed for new guidance. Review current regulator and specialist sources before use; no new legal applicability assessment was attempted.

## 5. Editorial perspective review

The draft was reviewed for the following readership perspectives as an editorial exercise, not evidence from real people:

- **Organiser:** lifecycle, commissioning, decision gates, named owners and supplier recovery are distinct.
- **HR:** requests, changes, coordination and privacy distinguish employer duties from event operations.
- **Venue manager:** actual configured routes, toilets and service availability, with competent assessment and limitations.
- **Deaf participant:** captioning, signed communication and listening support remain distinct; actual interaction and role access included.
- **Disabled participant:** varied access needs, control of assistance, accessible arrival and welfare, re-entry and departure.
- **Neurodivergent participant:** predictable information, queues, pacing, sensory options, rest and chosen participation.
- **Client:** mode and booking terms are clear, and informal participation matters.
- **Contractor:** role-specific journeys, contractual commitments, rehearsals, support and escalation are included.

The repeated requirement-section structure is intentionally consistent with Batch 1. Long source checks are retained in full to avoid scope loss; this is a comprehensive reference, not a short training handout. Review with actual readers and relevant specialists before establishing publication acceptance.

## 6. Cross-guide consistency and next steps

The four-guide collection covers event experience, physical workspace, employee lifecycle and manager/HR systems separately. Preserve original source IDs and status meanings. Coordination is not approval; evidence is not a decision; planned, confirmed and verified provision are distinct. Unknown does not pass. Do not simulate participant evidence or assume diagnosis.

Publication follows the owner’s approval to proceed: add the three documents, update README and AGENTS navigation and curated export configuration, exclude the traceability and editorial report from the retrieval corpus, and validate on the PR. Consider separate review of survey privacy and assistive technology references ahead of operational use.

**Remaining limitations:** not every supporting main-branch source or retained external link was freshly verified; no real event, individual arrangement, participant survey, test fixture for actual event journeys, accessibility conformance or expert legal/safety review has been completed. The work is ready for editorial review, not a final claim of universal accessibility.

## 7. Publication integration checks (1 January 2027)

The owner approved proceeding with the PR. The proposed publication adds the practitioner guide, traceability and editorial validation, README and AGENTS navigation and the curated export configuration. The canonical checklist, lifecycle and operational guide are unchanged. The export continues to use its existing schema and fixed dataset destination; the traceability and validation files remain repository-only.

Locally, on the committed proposed content:

- Export check and build passed: six full documents and 265 section records (131 existing sections plus 134 practitioner sections).
- All 108 individual requirement sections are represented once; the 26 additional chapter introductions/context sections do not duplicate full requirement sections. Chapters 25 and 27 remain in the full document, not the chunk index.
- All output records preserve exact source text and verified source line ranges and SHA-256 hashes; record IDs are unique.
- Regression probes reject a changed checklist ID or missing mandatory explanatory subsection.
- The traceability and editorial validation files are excluded from the dataset. The exporter validates the source mapping on each check/build; it does not assess live accessibility.
- GitHub Actions and Hugging Face publication require the actual PR and merge respectively; neither is claimed as complete here.
