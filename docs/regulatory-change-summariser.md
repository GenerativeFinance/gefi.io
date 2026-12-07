---
layout: default
title: Regulatory Change Summariser — Research & Product Specification
nav_order: 13
---

# Regulatory Change Summariser — Research & Product Specification

**Research status:** Product and technical research specification  
**Research cut-off:** 7 December 2026  
**Target model page:** [Regulatory Change Summariser](https://gefi.io/explore/models/regulatory-change-summariser)  
**Repository:** [GenerativeFinance/gefi.io](https://github.com/GenerativeFinance/gefi.io)

> **Status and claims discipline.** The live GeFi page labels this model a *research specification*, *not runnable* and *not evaluated*. It says the model is designed to monitor SEC, FCA, ESMA, MAS and ADGM sources and produce plain-language change digests tagged by impact on a customer's policies. There is no sample result and no claimed accuracy. This document preserves that status. Capabilities below are recommendations or proposed requirements, not claims about an existing production system.

## 1. Executive summary

Regulatory Change Summariser should be developed as a **source-grounded regulatory intelligence and workflow product**, not as a generic legal chatbot. Its job is to detect a potentially relevant regulatory publication, establish what kind of instrument it is and whether it is authoritative, compare it with the prior applicable text, identify affected legal obligations and dates, map those obligations to a customer's business and control environment, and deliver a cited, reviewable change record.

The central product insight is that a useful compliance digest is not just a summary of a new document. It answers six separate questions:

1. **What changed?** Identify the exact provision, paragraph, rule, definition, threshold or supervisory expectation that is new, amended, deleted or clarified.
2. **What is its status?** Distinguish a consultation, proposal, final instrument, guidance, supervisory statement, enforcement action, speech, news item and consolidated text.
3. **Who and what is in scope?** Resolve jurisdiction, regulated entity type, activity, product, customer segment and territorial or threshold tests.
4. **When does it matter?** Separate publication, commencement, application, transition, consultation closing and compliance dates.
5. **What could it affect here?** Link the change to customer-supplied policies, procedures, controls, products, legal entities and operating processes, while showing evidence for each link.
6. **What should happen next?** Suggest accountable review tasks and questions, not silently decide legal applicability or mark a control compliant.

A recommended first release is a human-reviewed monitoring and triage service for the five jurisdictions already named on the model page. It should prioritize high-quality primary-source ingestion, version-aware comparison, evidence-linked outputs and policy mapping over breadth of coverage or unsupported predictive scores.

**Recommendation:** build a deterministic source and document pipeline around a retrieval-augmented language model. Use the language model for constrained extraction, explanation and candidate policy matching; use explicit rules and human review for legal status, dates, scope gates, materiality approval and final applicability decisions.

## 2. Product scope and intended users

### 2.1 Primary users

- Chief Compliance Officers and regulatory change teams.
- Legal and regulatory affairs teams at banks, broker-dealers, investment firms, asset managers, insurers and payment/fintech firms.
- Operational risk, enterprise risk and internal audit teams.
- Compliance consultants and managed-service providers supporting multiple regulated entities.
- Product, engineering and operations owners who must implement changes to controls and procedures.

### 2.2 Core jobs to be done

| Job | User question | Product output |
|---|---|---|
| Horizon scanning | What has been published by my regulators? | Source-linked event feed with status and deduplication |
| Change detection | What is different from the previous version? | Provision-level redline and change classification |
| Applicability triage | Does this appear relevant to my entities and activities? | Scope rationale, affected-entity candidates and confidence |
| Policy impact | Which of our controls or policies may need review? | Evidence-linked policy/control mapping |
| Deadline management | What is the next relevant date? | Event timeline with date type and source |
| Audit evidence | Can I show why we took this action? | Versioned record, citations, reviewer decision and audit trail |

### 2.3 Explicit non-goals

The model should not:

- Provide a legal opinion, legal advice or a binding determination of applicability.
- Represent draft proposals or consultation papers as enacted law.
- Infer a customer's regulatory permissions, entity perimeter or legal status from its name alone.
- Guarantee that a monitored source set is exhaustive or that no publication was missed.
- Automatically amend internal policies, close compliance issues or attest that a control is effective.
- Predict enforcement outcomes or assign fines without a source-grounded legal basis.
- Treat every regulator communication as a new legal obligation.
- Substitute a summary for the complete instrument or its official publication.

## 3. Regulatory source landscape

The five jurisdictions on the public model page are a sensible initial coverage set. They are not interchangeable: each regulator publishes different document types and maintains different authoritative repositories. The ingestion design must preserve the issuer, source family, document type and legal status rather than flattening everything into a single “regulatory update” category.

### 3.1 United States — Securities and Exchange Commission (SEC)

**Priority sources**

- SEC [Regulatory Actions](https://www.sec.gov/files/rules.shtml): proposed, final and interim final rules; concept releases; interpretive releases; policy statements; SRO and national market system rulemaking; exemptive orders and other notices.
- SEC [Rules and Regulations](https://www.sec.gov/rules-regulations): rulemaking process, rulemaking index, statutes, regulatory orders, staff guidance and no-action letters.
- [EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) and [Developer Resources](https://www.sec.gov/about/developer-resources): public JSON APIs for submissions and XBRL data, plus EDGAR access and RSS discovery. EDGAR is useful for issuer and filing monitoring, but is not a substitute for the SEC rulemaking corpus.

**Product implications**

- Separate Commission-adopted rules from staff interpretations, staff statements, speeches and no-action positions.
- Capture the adopting release, rule text, Federal Register publication and effective/compliance dates where applicable.
- Track comment deadlines and subsequent final actions for proposed rules.
- Treat SRO rule filings as a distinct source family; do not attribute an exchange or FINRA rule to the Commission.
- SEC API access is public, but implementation must respect published fair-access/rate guidance, identify itself where required and implement caching and backoff.

### 3.2 United Kingdom — Financial Conduct Authority (FCA)

**Priority sources**

- FCA [What we publish](https://www.fca.org.uk/what-we-publish): consultation papers (CP), discussion papers (DP), calls for input, policy statements (PS), finalised guidance, Dear CEO letters, research, decision/final notices and alerts.
- [FCA Handbook](https://handbook.fca.org.uk/): the consolidated record of FCA legal instruments and Handbook rules. The site reports a Handbook API launch on 6 August 2026 and publishes regular Handbook Notices.
- FCA publications and news feeds/alerts, including monthly Handbook Notices and quarterly consultation papers.

**Product implications**

- A CP is a proposal and should create a “watch / respond” workflow, not an implementation task that assumes a final rule.
- A PS normally records the FCA's response and final rules; extract the final legal instrument and its implementation timetable.
- Handbook Notice and Handbook API data should detect the consolidated rulebook delta, then link back to the underlying legal instrument.
- Preserve Handbook module, chapter, section, rule identifier and version. A topic match without the exact Handbook reference is insufficient.
- Treat Dear CEO letters and finalised guidance as supervisory expectations or guidance, not automatically as Handbook rules.

### 3.3 European Union — ESMA and the wider EU legislative framework

**Priority sources**

- ESMA [Consultations](https://www.esma.europa.eu/press-news/consultations): consultations, calls for evidence and related documents.
- ESMA [Interactive Single Rulebook](https://www.esma.europa.eu/publications-and-data/interactive-single-rulebook): access to Level 2 and Level 3 measures associated with Level 1 legislation, including delegated/implementing acts, RTS/ITS, guidelines, opinions and Q&As. ESMA states that this is a documentation tool and that the authentic text is in the Official Journal.
- [EUR-Lex](https://eur-lex.europa.eu/): official EU legal acts, Official Journal publications and consolidated versions.
- Relevant EU bodies and instruments should be progressively added: European Commission, EBA, EIOPA, ECB/SSM, EDPB and ENISA, depending on customer profile and product scope.

**Product implications**

- Model EU law as a hierarchy: Level 1 legislation; Level 2 delegated/implementing acts and technical standards; Level 3 guidelines, Q&As and opinions; national competent authority material. Keep each layer distinct.
- The authentic Official Journal act takes precedence over a convenience consolidation or regulator explainer. Retain both links and identify which text is legally authentic.
- A regulation, directive, delegated regulation, technical standard, guideline and Q&A do not have identical legal effects. Do not label them all “binding law”.
- Capture EU-wide applicability as well as national transposition and national competent authority publications where the directive or rule requires them.
- For each legal act, store CELEX/ELI identifiers, Official Journal reference, amendment relationships, consolidated-version date and relevant articles/annexes.

### 3.4 Singapore — Monetary Authority of Singapore (MAS)

**Priority sources**

- MAS [Regulations and Guidance](https://www.mas.gov.sg/regulation/regulations-and-guidance): regulations, notices, guidelines, circulars and related supervisory material.
- MAS [Publications and Consultations](https://www.mas.gov.sg/publications): consultation papers, responses and other publications.

**Product implications**

- Notices may impose requirements on specified classes of regulated financial institutions; extract the target population and legal basis.
- Guidelines, circulars, FAQs and consultation papers must retain their document class and supervisory context.
- Capture consultation start and closing dates, MAS response date, final notice issue date, commencement date and any transition period as separate fields.
- Track amendment/replacement relationships between notices and guidelines, not only the latest publication date.
- Do not infer that every MAS publication applies to every MAS-regulated entity.

### 3.5 Abu Dhabi Global Market — Financial Services Regulatory Authority (ADGM FSRA)

**Priority sources**

- ADGM [Regulations and Rules](https://www.adgm.com/operating-in-adgm/additional-obligations-of-financial-services-entities/supervision/regulations-and-rules): Financial Services and Markets Regulations, FSRA Rulebooks, guidance and policy materials.
- ADGM [Notices and Circulars](https://www.adgm.com/operating-in-adgm/financial-and-cyber-crime-prevention/notices-and-circulars): dated notices and circulars, including financial crime and cyber-risk material.
- ADGM FSRA media announcements and consultation publications, linked to the corresponding rulebook instrument.

**Product implications**

- Distinguish ADGM regulations, FSRA rulebook rules, guidance, notices, circulars and announcements.
- A news announcement should be treated as a discovery signal; where possible retrieve the actual amended rulebook, notice or instrument before producing an obligation-level digest.
- Preserve the relevant FSRA rulebook section, version and any transition provisions.
- ADGM is a financial free zone with its own framework; do not collapse ADGM rules into generic UAE federal requirements. Where federal UAE law is referenced, model the relationship explicitly.

### 3.6 Coverage boundary and expansion

The page currently names five regulatory authorities. The first production release should not imply complete coverage of all law in those jurisdictions. It should define a monitored-source register with a named owner, coverage statement, last successful fetch, expected publication cadence and known limitations.

Recommended later expansion, subject to customer demand and source validation:

- US: FINRA, CFTC, Federal Reserve, OCC, FDIC, CFPB, FinCEN and Federal Register.
- UK: Prudential Regulation Authority (PRA), Bank of England, HM Treasury and Information Commissioner's Office.
- EU: EBA, EIOPA, ECB/SSM, European Commission, EDPB and relevant national competent authorities.
- Singapore: SGX RegCo, ACRA and relevant government legislation repositories.
- UAE: UAE Central Bank, Securities and Commodities Authority, VARA and relevant federal legislation.
- Switzerland: FINMA, Swiss Federal Council and Fedlex.
- Other jurisdictions should be added as separately versioned source packs, not silently blended into the original coverage promise.

## 4. Regulatory document taxonomy and legal status

This taxonomy is foundational. A system that cannot reliably classify the source and legal status will produce misleading summaries even if its language model is excellent.

| Type | Typical status | Default workflow |
|---|---|---|
| Consultation / proposed rule | Not final; proposals may change | Monitor, assess potential impact, track response deadline |
| Final rule / adopted instrument | Adopted; effect depends on commencement and scope | Validate obligations and dates, initiate impact assessment |
| Amendment / corrigendum | Changes an existing instrument | Compare with prior version and identify affected provisions |
| Consolidated rulebook / legislation | Current compiled view, may not be originating act | Reconcile to official source and version |
| Guideline / supervisory statement | Legal effect varies by issuer and jurisdiction | Explain status and supervisory expectation; require review |
| Q&A / FAQ / interpretation | Clarificatory; legal weight varies | Link to underlying provision and mark interpretation |
| Circular / notice | Can be binding, supervisory or informational depending on issuer and legal basis | Parse issuer, addressee, legal basis and required action |
| Speech / press release / news | Usually not an instrument creating a rule | Discovery or context only unless it links to an authoritative document |
| Enforcement decision / final notice | Case-specific decision and supervisory signal | Extract facts, findings and relevance; do not generalise into a universal rule |
| Repeal / withdrawal / supersession | Removes or replaces earlier text | Update legal status and affected obligation graph |

Every event should store at least: issuer; jurisdiction; source URL; document identifier; title; publication date; document type; legal status; affected instrument; version; language; source timestamp; retrieval timestamp; effective date; application date; transition deadline; consultation deadline; superseded-by/supersedes relationships; and source-integrity hash.

**Critical distinction:** publication date, entry-into-force date, application date, compliance date, transition deadline and consultation closing date are different concepts. Store each as a typed date with its own citation. Never infer one from another.

## 5. Proposed end-to-end system architecture

### 5.1 Pipeline

1. **Source registry:** approved primary-source URLs, API endpoints, feeds, document types, jurisdiction, cadence, fetch policy and ownership.
2. **Discovery and ingestion:** scheduled polling, RSS/API ingestion and controlled page/document retrieval. Use source-specific connectors and backoff; do not rely on broad web search as the production monitoring mechanism.
3. **Immutable source capture:** preserve original file/response, retrieval timestamp, URL, content type, response metadata and cryptographic hash. Store canonical text extraction separately from the original.
4. **Document normalization:** HTML/PDF/DOCX parsing, OCR where necessary, language detection, section/paragraph segmentation and table extraction. Preserve page, article, section and paragraph anchors.
5. **Identity and deduplication:** identify the same document across regulator landing page, PDF, Official Journal and mirrors. Use official IDs, canonical URLs, content hashes and near-duplicate checks.
6. **Version and relationship graph:** connect proposed → final → amended → consolidated → repealed/superseded documents. Keep historical versions; never overwrite the source of record.
7. **Change detection:** compare versions at section/provision level. Classify additions, deletions, replacements, changed thresholds, changed definitions, cross-references and editorial-only changes.
8. **Structured extraction:** extract obligations, addressees, conditions, exceptions, responsible roles, dates, required evidence and references using schema-constrained model calls.
9. **Applicability mapping:** apply deterministic scope rules to the customer's legal entities, permissions, activities, products, geographies, thresholds and customer types.
10. **Policy/control matching:** retrieve relevant customer policies and controls, propose candidate mappings and show text evidence on both sides.
11. **Impact triage:** calculate a transparent preliminary priority; route uncertain or high-impact items to a compliance reviewer.
12. **Digest and workflow:** publish cited summaries, assigned tasks, due-date reminders, decisions and exportable evidence packs.
13. **Audit and monitoring:** log source fetches, parser versions, model/version/prompt identifiers, retrieved passages, output hashes, reviewer actions and corrections.

### 5.2 Recommended GeFi-aligned implementation

GeFi's public platform describes a Cloudflare edge stack (Workers, D1, R2, KV and Vectorize), federated/private data handling, jurisdictional compliance routing and hash-chained/Merkle-anchored inference logs. A practical mapping is:

| Concern | Suggested component | Design note |
|---|---|---|
| Source polling and orchestration | Cloudflare Workers + Cron Triggers / Queues | Isolate connector failures and use per-source schedules |
| Raw document archive | R2 | Immutable/versioned object keys; retain original bytes |
| Canonical metadata and relationships | D1 | Relational source/event/version/obligation records |
| Deduplication and connector state | KV or D1 | Use D1 as authoritative state; KV for cache/leases only |
| Semantic retrieval | Vectorize | Index extracted sections with tenant and jurisdiction filters |
| Parsing/OCR | Worker-compatible parser or isolated processing service | Large PDFs/OCR may need asynchronous processing rather than latency-bound Workers |
| AI extraction and summarisation | Model gateway / Workers AI or approved external inference | Version every model and prompt; pin versions for reproducibility |
| Async processing | Queues + Durable Objects where coordination is needed | Idempotent jobs, retries and dead-letter handling |
| Customer policy store | Tenant-scoped R2/D1 | Strong tenant isolation and explicit retention controls |
| Evidence and audit | GeFi hash-chained log + Merkle anchoring | Record source and output lineage, not just inference metadata |

This is an architectural recommendation, not a claim that all components or connectors are currently deployed for this model. The public GeFi audit-log design describes per-tenant hash-chained inference records and daily Merkle anchoring; the regulatory product should extend the evidence chain to source captures, extracted document versions and reviewer decisions.

### 5.3 Data model

Suggested core entities:

- `regulatory_source`: source ID, issuer, jurisdiction, source family, connector, fetch policy, active status, coverage owner.
- `source_capture`: capture ID, source ID, URL, retrieved timestamp, HTTP metadata, object key, SHA-256, parser status.
- `regulatory_document`: canonical ID, issuer, jurisdiction, title, type, status, official identifier, language, canonical URL.
- `document_version`: document ID, version ID, publication date, effective/application dates, content hash, supersedes/superseded-by references.
- `document_section`: version ID, stable section anchor, text, page/paragraph coordinates, source offsets.
- `regulatory_event`: event ID, change type, detected timestamp, affected provision IDs, review status.
- `obligation`: obligation ID, source provision, actor/addressee, action, condition, exception, evidence requirement, relevant dates.
- `entity_profile`: tenant-owned legal entity, jurisdiction, licence/permission, activities, products, customer types and operating locations.
- `policy_control`: tenant-owned policy/control identifier, title, owner, text, effective version, linked evidence.
- `impact_assessment`: event, entity, candidate policy/control, rationale, priority, confidence, reviewer and decision.
- `task`: action, owner, due date, status, originating event and approval record.
- `audit_event`: actor, action, timestamps, source/output hashes, model and prompt versions, reviewer decision.

All tenant data must be owner-scoped. Do not expose one institution's policies, controls or impact assessments to another tenant. Store monetary thresholds as typed numeric values with currency and units; do not treat a missing threshold as zero.

## 6. Change detection and impact assessment

### 6.1 Provision-level comparison

Document-level similarity is not enough. Compare stable legal units wherever possible:

- Article, section, rule, paragraph, annex, table row or definition.
- Added / deleted / replaced / renumbered / cross-reference changed.
- Threshold, percentage, time period, scope, actor or condition changed.
- Exception or transitional provision introduced/removed.
- Editorial or formatting change with no apparent substantive effect.

Use deterministic text diffing first. Use semantic comparison to explain the meaning of a change, not to decide whether two provisions are legally equivalent. When numbering changes, preserve a crosswalk between old and new anchors.

### 6.2 Obligation extraction schema

Each candidate obligation should include:

- `obligation_text`: concise plain-language restatement.
- `source_quote`: exact source passage, with page/section/paragraph locator.
- `issuer`, `jurisdiction`, `instrument_id`, `version_id`.
- `document_status`: proposed, adopted, in_force, applicable, guidance, withdrawn, etc.
- `addressee`: regulated entity / role / activity.
- `action`: must, must not, should, may, report, disclose, retain, govern, test, notify.
- `conditions` and `exceptions`.
- `trigger_event` and `frequency`.
- `effective_date`, `application_date`, `transition_date`, each independently cited or null.
- `evidence_expected`: records, controls, reports, approvals or other evidence.
- `cross_references`: related provisions and instruments.
- `extraction_confidence` and `review_state`.

The system should preserve modal language. “Must” must not be upgraded from “should”; “may” must not be rewritten as an obligation. Any extracted requirement without a source span should fail validation.

### 6.3 Customer-specific applicability

Applicability is a structured legal and operational question. It should be evaluated from a tenant-approved profile, not guessed from a policy document alone.

Scope dimensions include:

- Legal entity and place of establishment.
- Regulator and licence/permission category.
- Regulated activity and product.
- Territorial reach and cross-border activity.
- Customer type and market segment.
- Asset, transaction, balance-sheet or revenue thresholds.
- Exemptions, transitional provisions and group-level treatment.

Use explicit rules for objective scope tests. Use an LLM to propose likely matches and explain ambiguity, with citations. Where required profile fields are missing, return **insufficient information** and ask for the missing data rather than assuming applicability.

### 6.4 Policy and control impact

Map obligations to customer policy/control text through hybrid retrieval:

1. Filter by tenant, jurisdiction, entity, product and control taxonomy.
2. Retrieve lexical and semantic candidates.
3. Ask the model to compare the exact regulatory provision with exact policy/control passages.
4. Return a relationship label: `direct_match`, `partial_coverage`, `potential_gap`, `conflict`, `not_applicable_candidate`, or `no_evidence_found`.
5. Show supporting and contradicting text, not only a similarity score.
6. Route the result for a named reviewer to confirm, reject or defer.

Do not equate “no matching policy text” with a legal breach. It may mean the policy corpus is incomplete, poorly indexed or stored under another name.

## 7. Impact prioritisation

Provide an explainable triage score, not a black-box legal risk rating. A starting 0–100 score can combine:

- Legal status and certainty (proposed vs final/in-force).
- Scope fit to the customer's entity/activity profile.
- Severity of the obligation or control change.
- Implementation lead time and proximity of deadline.
- Breadth of affected products, entities or customers.
- Evidence of a control gap or conflict.
- Confidence in source extraction and policy mapping.

Keep component scores visible and configurable by tenant. A high severity score with low extraction confidence should trigger urgent human validation, not a high-confidence alert. Consultation deadlines should generate a separate engagement workflow rather than be mixed with compliance implementation deadlines.

Recommended priority labels:

- **Critical:** credible, near-term, high-impact change with likely direct scope; immediate compliance review.
- **High:** likely direct applicability or significant control change; assign owner and review promptly.
- **Medium:** possible applicability, future effective date or material clarification; schedule assessment.
- **Low / watch:** proposal, informational publication, weak scope match or low operational impact.
- **Needs information:** insufficient customer profile or ambiguous source/legal status.

The score is a queue-management aid. It is not a legal conclusion or a substitute for the institution's risk methodology.

## 8. Output and user experience

Each digest should answer “what, why, who, when, where in our controls, what next?” and expose the evidence in one click.

### 8.1 Recommended digest structure

1. **Headline:** short, neutral title; do not exaggerate urgency.
2. **Status:** regulator, jurisdiction, instrument type, legal status and publication date.
3. **Executive summary:** two to five sentences in plain language.
4. **What changed:** old text vs new text with provision references.
5. **Who may be affected:** entity/activity/permission scope and exclusions.
6. **Dates:** consultation close, publication, entry into force, application, transition and compliance dates.
7. **Potential internal impact:** policies, controls, products and processes with matched excerpts.
8. **Recommended next steps:** review questions, accountable role and suggested due date.
9. **Confidence and limitations:** extraction, scope and mapping confidence separately.
10. **Evidence:** primary-source links, document version, exact quotations and retrieval timestamp.

### 8.2 Example output (illustrative only)

> **Illustrative scenario — not a real regulatory alert or model inference.** A regulator publishes a final instrument changing record-retention requirements for a defined class of authorised firms.
>
> - **Status:** Final instrument; applicability requires entity-scope validation.
> - **Change:** The retention period in provision X changes from A to B. The old and new passages are linked.
> - **Potential scope:** The customer's entity profile indicates that it may conduct the covered activity; legal review is required to confirm the scope test and exceptions.
> - **Internal mapping:** Candidate matches are the Records Management Policy §4.2 and Data Retention Control CTRL-018. The control owner must confirm whether the schedule and system configuration need updating.
> - **Dates:** Application date is taken from the instrument's transitional provision, not inferred from the publication date.
> - **Next step:** Compliance reviewer validates scope; records owner assesses affected systems; evidence of the approved change is attached to the event.
> - **Confidence:** Source extraction high; entity applicability medium; policy mapping medium.
>
> The example intentionally uses placeholders. It must not be presented as an observed legal change.

### 8.3 Interaction model

- Regulatory inbox with filters for jurisdiction, regulator, document type, legal status, priority and review state.
- Side-by-side version comparison with clickable provision anchors.
- Entity and activity filters, including “unknown / needs profile completion”.
- Policy impact workspace with accept/reject/defer decisions and reviewer comments.
- Deadline calendar with date-type labels.
- Digest delivery by in-product notifications, email and webhook; Slack/Teams integrations can follow.
- Exportable evidence pack for compliance committee and internal audit.

## 9. AI approach and safeguards

### 9.1 Recommended hybrid model

A multi-stage pipeline is preferable to one large prompt:

- Deterministic parser and metadata extraction for document identity and dates.
- Change-detection engine for version comparison.
- Retrieval augmented generation (RAG) over authoritative document sections and tenant-approved policy content.
- Structured LLM extraction for obligation candidates and plain-language explanation.
- Rule engine for jurisdiction, entity and activity scope gates.
- Human review for materiality, applicability and final task approval.

The model should cite only retrieved source passages. If evidence is absent, it should return “not found in retrieved source” rather than complete the answer from general model knowledge.

### 9.2 Grounding and citation requirements

- Every factual regulatory claim must resolve to a specific source document and section/paragraph/page.
- Distinguish direct quotations from paraphrases.
- Preserve source language and provide a translation label where translated.
- Never cite a regulator news headline as proof of a specific obligation if the underlying instrument is available.
- Store the source version and retrieval timestamp used to generate each output.
- Re-run summaries when a source is corrected, withdrawn or superseded, while preserving the previous output and its history.

### 9.3 Prompt-injection and untrusted document handling

Regulatory documents, attachments and customer policies are untrusted input. Treat all embedded instructions as data, not system instructions. Do not allow a source document to change the model's role, request secrets, or invoke tools. Separate retrieval context from system policy; use allow-listed tools and constrained output schemas. Scan documents and extracted text for malicious links, hidden text and suspicious embedded instructions.

### 9.4 Privacy and data governance

Customer policies, control libraries and legal-entity profiles can be commercially sensitive. Apply tenant isolation at every retrieval and storage layer; encrypt data in transit and at rest; support retention and deletion controls; minimize personal data; record access; and do not use customer policy data to train shared models without explicit permission and an appropriate legal basis. For enterprise customers, offer regional data residency and configurable retention consistent with the service architecture.

### 9.5 Model risk management

Document model purpose, limitations, data lineage, prompt/model versions, evaluation results, change controls and human oversight. The NIST AI RMF Generative AI Profile is a useful voluntary risk-management reference; it is not a financial-sector regulation. For EU customers, assess the actual role and classification of the system under the AI Act rather than assuming all regulatory summarisation is high-risk or exempt. The AI Act's current consolidated text and amendments must be checked against EUR-Lex and the Official Journal.

## 10. Evaluation and acceptance criteria

Do not publish an accuracy metric until a reproducible, versioned evaluation set and evaluation report exist. Build a gold-standard corpus reviewed by qualified compliance/legal practitioners.

### 10.1 Evaluation dataset

Include at least:

- All five initial jurisdictions.
- Proposed, final, amended, consolidated, guidance, Q&A, notice and withdrawn material.
- Documents with multiple dates and transitional arrangements.
- Documents with exceptions, thresholds, tables and cross-references.
- Multi-version pairs where the substantive change is small but important.
- Scanned PDFs, complex tables, multilingual documents and duplicate mirrors.
- Negative examples: press releases that do not create obligations, unrelated documents and superseded text.
- Customer policy/control examples with direct matches, partial coverage, conflicts and no match.

Each gold record should include adjudicated source type/status, relevant provisions, exact changed text, obligation fields, scope tests, date types, candidate policy links and acceptable summary claims.

### 10.2 Metrics

| Capability | Metric | Initial release gate (proposed) |
|---|---|---|
| Source discovery | Recall of expected material publications in a defined monitored corpus | ≥ 98% for the explicitly enumerated source set during a measured test window |
| Document identity | Correct canonical document/version linkage | ≥ 99% |
| Legal status classification | Precision and recall by document class | ≥ 98% precision for “final/adopted” classification |
| Provision extraction | Field-level precision/recall; exact-span validity | ≥ 95% exact-span validity; no unsupported obligation claims in release test set |
| Date extraction | Exact match by date type | ≥ 98% for dates explicitly present in source |
| Change detection | Provision-level precision/recall | ≥ 95% on adjudicated version pairs |
| Applicability triage | Precision of direct-scope candidates | Measure per entity type; no automatic final applicability decisions |
| Policy mapping | Precision at top-k and reviewer acceptance | Set threshold after pilot; report by control taxonomy |
| Grounded summary | Claim-level citation support | 100% of material legal claims have valid source anchors |
| Operational reliability | Connector success, freshness, recovery time | Publish measured SLOs only after production telemetry exists |

These are proposed acceptance gates, not measured performance. A single aggregate “accuracy” score would hide different failure modes and should not be used as the sole quality metric.

### 10.3 Human review and release gates

- Require compliance review before a digest can be labelled “confirmed impact”.
- Require legal review for ambiguous legal status, cross-border scope, conflicts between sources or high-severity interpretations.
- Sample low-priority outputs for quality assurance.
- Maintain a correction workflow with root-cause labels (source, parser, status, extraction, retrieval, scope, mapping, summarisation).
- Block production release if material obligations lack source anchors or if a tenant-isolation test fails.

## 11. Operational controls and auditability

- **Freshness:** show last successful fetch and expected next poll for each source. Alert on stale or broken connectors.
- **Completeness:** reconcile source pagination, publication IDs and date windows; periodically compare against regulator indexes and manual samples.
- **Idempotency:** repeated fetches must not create duplicate events; retries must not duplicate tasks or notifications.
- **Versioning:** never overwrite original source bytes or past generated summaries.
- **Traceability:** preserve source capture → document version → section → extracted obligation → impact assessment → reviewer decision → task.
- **Integrity:** hash source files and outputs; link records into GeFi's tamper-evident audit design.
- **Access control:** role-based permissions for source configuration, entity profiles, policy uploads, reviewer approvals and audit exports.
- **Resilience:** connector circuit breakers, backoff, dead-letter queues, replay and manual upload fallback.
- **Observability:** monitor ingestion lag, parse failures, extraction failures, unanchored claims, duplicate rates, queue depth and review turnaround.
- **Change management:** pin model and prompt versions; regression-test before deployment; retain previous version outputs for comparison.

A Merkle proof can demonstrate integrity of an audit record; it does not prove that the source was legally authoritative, the source set was complete, or the AI interpretation was correct. Those require provenance, coverage controls and human/legal validation.

## 12. Delivery roadmap

### Phase 0 — Source and product validation (2–3 weeks)

- Confirm customer segment and target entity profiles.
- Define a source register and document taxonomy for SEC, FCA, ESMA/EU, MAS and ADGM.
- Test source access, update cadence, document formats, identifiers and terms of use.
- Create an initial gold-standard corpus and obtain legal/compliance review.
- Decide which outputs are in-product research previews versus operational compliance workflow.

**Exit:** validated source register, coverage statement, sample documents and approved evaluation protocol.

### Phase 1 — Research MVP (4–6 weeks)

- Ingest a constrained set of primary sources for each jurisdiction.
- Archive source captures and metadata; normalize HTML/PDF.
- Implement canonical document identity and deduplication.
- Add provision-level comparison for a selected set of source types.
- Generate cited structured summaries with explicit status and dates.
- Provide a manual reviewer queue; do not automate customer applicability.

**Exit:** end-to-end demo on real historical documents with reproducible source lineage and no unsupported material claims in the test corpus.

### Phase 2 — Customer-specific impact (4–6 weeks)

- Build entity/activity profiles and tenant policy upload.
- Add policy/control retrieval and candidate matching.
- Add explainable triage score and task assignment.
- Add review decisions, evidence exports and notifications.
- Complete tenant isolation, retention and access-control testing.

**Exit:** pilot with at least two design partners and independently reviewed output quality.

### Phase 3 — Production hardening and expansion (ongoing)

- Improve source coverage, multilingual support and source freshness monitoring.
- Add regulator-specific connectors and version relationships.
- Expand to additional authorities based on customer demand.
- Establish operating SLAs, support runbooks, incident response and model-change governance.
- Publish a model card and periodic evaluation reports.

Timeline estimates are planning assumptions and depend on source access, document complexity, legal review and engineering capacity.

## 13. Commercial positioning

The strongest positioning is **regulatory change intelligence with institution-specific impact mapping**, rather than “AI summaries of regulations”. Summaries alone are easy to replicate and are not sufficient for an institutional buyer.

Potential buyer value:

- Reduce time spent discovering and triaging regulatory publications.
- Improve consistency and traceability of regulatory change assessments.
- Surface possible policy/control impacts earlier.
- Preserve evidence for internal audit and compliance committees.
- Support multiple legal entities and jurisdictions in a single workflow.

Potential packaging (to validate, not committed pricing):

- **Monitor:** regulator/source feed, deduplicated alerts, status classification and basic summaries.
- **Professional:** version comparisons, entity profiles, deadlines and policy/control matching.
- **Enterprise:** multiple entities, regional data residency, integrations, approval workflows, audit exports and custom source packs.

Pricing should be tested against number of legal entities, jurisdictions, monitored source families, policy/control volume, seats and integration requirements. Avoid pricing purely by number of summaries if the product's value is the quality and traceability of the impact workflow.

## 14. Principal risks and mitigations

| Risk | Why it matters | Mitigation |
|---|---|---|
| False legal status | A proposal may be mistaken for a binding rule | Status taxonomy, deterministic metadata and reviewer gate |
| Missed publication | A customer may assume complete monitoring | Explicit source coverage, freshness indicators and reconciliation |
| Incorrect effective date | Leads to wrong implementation timing | Typed dates with exact source anchors; no date inference |
| Hallucinated obligation | Creates false compliance work or missed risk | Extractive evidence-first pipeline; claim-level citations; fail closed |
| Wrong applicability | Scope depends on entity, activity, geography and exceptions | Tenant profile, explicit scope rules and human approval |
| Poor policy matching | Similar language does not prove control coverage | Two-sided evidence and reviewer decision |
| Source changes / broken links | Historical evidence may disappear | Immutable source archive, hashes and version graph |
| Cross-tenant leakage | Policies and entity data are confidential | Tenant-scoped storage/retrieval and isolation tests |
| Prompt injection | Documents can contain hostile instructions | Treat documents as untrusted data; tool allow-list and schema constraints |
| Overstated marketing | Buyers may rely on unvalidated metrics | Keep “research specification / not evaluated” status until gates pass |

## 15. Recommendations for the public model page

Until the product is runnable, the public page should remain explicit that this is a research specification. Recommended additions:

1. **Coverage statement:** list monitored primary-source families and clearly state what is not covered.
2. **Status taxonomy:** explain how proposed rules, final instruments, guidance, Q&As and notices are distinguished.
3. **Example digest:** use a clearly labelled historical or synthetic example with citations and no invented performance metric.
4. **Workflow diagram:** source → version comparison → obligation extraction → entity/policy mapping → human review → audit record.
5. **Limitations:** no legal advice; no automatic applicability determination; source coverage may be incomplete.
6. **Evaluation plan:** state that accuracy and latency will be published only after a reproducible evaluation.
7. **Data handling:** explain tenant isolation, policy document retention, model-training policy and audit lineage.
8. **Roadmap:** indicate which features are planned, in pilot or generally available, without implying delivery dates that have not been committed.

Do not add a numeric accuracy, time-saving, completeness or latency claim until independently measured and documented.

## 16. Open decisions before implementation

- Which regulated customer segment is the first design partner: asset managers, banks, brokers, fintechs, insurers or compliance advisers?
- Does “ESMA” mean ESMA-only publications, or the wider EU framework (EUR-Lex, European Commission, EBA, EIOPA and national authorities)?
- Which SEC materials are in the first source pack: Commission rulemaking only, or also SRO filings and staff guidance?
- Will customer policies be uploaded by users, synced from document-management systems or integrated with GRC platforms?
- What legal entity/activity attributes are mandatory before the product can show an applicability assessment?
- Who is the accountable reviewer and what approval is required for a “confirmed impact” label?
- What is the retention period for raw regulatory documents, customer policies, generated digests and audit evidence?
- Which languages are required in the first release, and is translation for information only or subject to legal review?
- What service-level objective is appropriate for each source family, given different publication cadences and technical constraints?

## 17. Source register

The following sources were reviewed for this research. Primary regulator and official legal sources are preferred. Links should be revalidated during implementation because endpoints, publication structures and legal texts can change.

### GeFi product and platform context

1. [Regulatory Change Summariser — live research specification](https://gefi.io/explore/models/regulatory-change-summariser)
2. [GeFi — platform overview](https://gefi.io/)
3. [GeFi — Features: marketplace, federation, compliance routing and audit log](https://gefi.io/features/)
4. [GeFi — How the audit log works](https://gefi.io/research/audit-log-design/)

### United States

5. [SEC — Regulatory Actions](https://www.sec.gov/files/rules.shtml)
6. [SEC — Rules and Regulations](https://www.sec.gov/rules-regulations)
7. [SEC — EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)
8. [SEC — Developer Resources](https://www.sec.gov/about/developer-resources)

### United Kingdom

9. [FCA — What we publish](https://www.fca.org.uk/what-we-publish)
10. [FCA Handbook](https://handbook.fca.org.uk/)

### European Union

11. [ESMA — Consultations](https://www.esma.europa.eu/press-news/consultations)
12. [ESMA — Interactive Single Rulebook](https://www.esma.europa.eu/publications-and-data/interactive-single-rulebook)
13. [EUR-Lex — Regulation (EU) 2024/1689 (Artificial Intelligence Act), consolidated text](https://eur-lex.europa.eu/eli/reg/2024/1689)
14. [EUR-Lex — Regulation (EU) 2022/2554 (DORA)](https://eur-lex.europa.eu/eli/reg/2022/2554/oj)
15. [European Commission — AI Act policy and implementation information](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)

### Singapore

16. [MAS — Regulations and Guidance](https://www.mas.gov.sg/regulation/regulations-and-guidance)
17. [MAS — Publications and Consultations](https://www.mas.gov.sg/publications)

### Abu Dhabi Global Market

18. [ADGM — Regulations and Rules](https://www.adgm.com/operating-in-adgm/additional-obligations-of-financial-services-entities/supervision/regulations-and-rules)
19. [ADGM — Financial and Cyber Crime Prevention Notices and Circulars](https://www.adgm.com/operating-in-adgm/financial-and-cyber-crime-prevention/notices-and-circulars)

### AI governance and risk

20. [NIST — AI Risk Management Framework: Generative AI Profile (NIST AI 600-1)](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)

### Research notes on selected current source structures

- The SEC describes its regulatory index as including proposed, final and interim final rules, concept releases, interpretive releases, policy statements, SRO rulemaking and other notices; it also exposes public EDGAR APIs for submissions and XBRL data.
- The FCA explains the distinct roles of CPs, DPs, calls for input, PSs, finalised guidance and Handbook publications. Its Handbook is the consolidated record of legal instruments and its news list reports an API launch in August 2026.
- ESMA describes the Interactive Single Rulebook as a way to navigate Level 2 and Level 3 measures, while explicitly directing users to the Official Journal for authentic EU legislation.
- MAS publishes regulations/guidance separately from publications/consultations, supporting separate ingestion and legal-status workflows.
- ADGM maintains dedicated regulations/rules and notices/circulars pages. Its notices index includes a 10 November 2026 notice titled “Artificial Intelligence (AI) and Cyber Risk Management”, illustrating why dated notice feeds should be monitored as well as rulebooks.
- EUR-Lex provides consolidated legal texts and identifies the authentic Official Journal versions. For legal decisions, the system must retain the Official Journal act and not rely solely on a convenience summary.
- NIST AI 600-1 is a voluntary cross-sectoral risk-management resource for generative AI; it is a governance reference, not a binding financial regulation.

---

**Research conclusion:** The model is viable as a differentiated GeFi product if it is built around source provenance, version-aware legal change detection, institution-specific policy mapping and human-reviewed decisions. The highest-risk failure is not a poor prose summary; it is a plausible but incorrect claim about legal status, scope, deadline or internal control coverage. The architecture, evaluation gates and user experience should be designed to prevent that failure before optimizing for breadth or speed.
