# Security Document Reviews

[![License](https://img.shields.io/github/license/amarti65/security-document-reviews)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/amarti65/security-document-reviews)](https://github.com/amarti65/security-document-reviews/commits/main)
[![Covers: RAND, SL5, RAISE Act](https://img.shields.io/badge/covers-RAND%20%C2%B7%20SL5%20%C2%B7%20RAISE%20Act-orange)](#reviews)
[![Method: consistency review](https://img.shields.io/badge/method-consistency%20review-informational)](#method)

Independent, unsolicited technical reviews of published security and AI governance documents: standards, control catalogs, threat models and legislation.

Each review reads a document closely and records where it disagrees with itself or with the sources it builds on: a category that changes name between sections, a count that differs between the text and a table, a requirement that cannot be assessed as written, a reference that does not resolve. Findings cover internal consistency, normative references, terminology and control-to-threat traceability.

The aim is to be useful to the authors and to the people who have to implement these documents. Each review is scoped to a specific published version. Findings are observations on that version, not judgments of the work as a whole.

## Reviews

| Document | Version | Scope | Status |
|---|---|---|---|
| [RAND, *Securing AI Model Weights*](rand-rr-a2849-1/) | [RR-A2849-1](https://www.rand.org/t/RRA2849-1) (Nevo et al., 2024) | Security-measure category labels, NIST CSF tag consistency, attack-vector counts | Checks completed December 2026; owner notification pending |
| [RAND, *Achieving AI Model Weight Security Level 3 (SL3)*](rand-rr-a4704-1/) | [RR-A4704-1](https://www.rand.org/t/RRA4704-1) and [data release](https://github.com/RANDCorporation/achieving-ai-model-weight-sl3) (Aguirre et al., 2026) | Control-family labels, control ID formats, control-to-threat mapping conventions | Checks completed December 2026; owner notification pending |
| [*SL5 Standard for AI Security*](sl5-v0.1.4/) | [OSCAL profile v0.1.4](https://standard.sl5.org/) (December 2026) and its base control catalogs | Parameter completeness, profile resolution, control title and ID integrity, placement of facility requirements | Checks completed December 2026; owner notification pending |
| [RAISE Act 2.0](raise-act-2.0/) | To be confirmed | To be confirmed | Presented to the AI Safety Governance Club (funded by BlueDot), November 2026 ([recording](https://www.youtube.com/watch?v=tStQNihA9OI)); write-up planned |
| NIST, *Super Intelligence Risk Management Framework (SI RMF 2.0)* | [Initial Public Draft](https://www.nist.gov/news-events/news/2026/12/nist-drafts-updated-super-intelligence-risk-management-framework-seeks) (December 9, 2026) | Internal consistency, changes from AI RMF 1.0, security and resilience subcategories, traceability to NIST SP 800-53 | Planned; comments to be submitted to NIST before the February 8, 2027 deadline and posted here on submission |

Findings are shared with each document's owners first and posted here afterwards.

The first three reviews grew out of an LLM mapping of SL5 controls to RAND attack vectors: [sl5-rand-attack-vector-llm-control-mapping](https://github.com/amarti65/sl5-rand-attack-vector-llm-control-mapping).

## Method

- **Primary sources.** Reviews work from the primary published files, with the version and date recorded.
- **Reproducibility.** Each finding cites the page, section or file and the exact passage, and states what it conflicts with, so anyone can check it.
- **Verified versus inferred.** What was verified directly is kept separate from what is inferred.
- **One format.** Every finding is recorded with the same fields; see the [finding template](TEMPLATE.md).
- **Classification.** Each finding is classed as *editorial* (labeling, cross-reference, versioning) or *substantive* (affects how a control or threat would be interpreted or applied). Severity is not assigned: these are document findings, not vulnerability reports.
- **Coordinated disclosure.** Findings are sent to the document owners first, with a 30-day response window. The review is published after that window together with the owners' response, or a note that none was received.
- **Public comment.** Public comment drafts are submitted through the owner's official comment process and posted here once submitted.

## Reviewer

Anthony Martini, CISSP, CEH. Former CISA assessment team lead (NIST SP 800-53 assessments); M.S. Computer Science; [AI Security Bootcamp (AISB)](https://aisb.dev/) 2026.

## License

Text in this repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
