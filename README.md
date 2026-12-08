# Security Document Reviews

Independent, unsolicited technical reviews of published security standards, control catalogs and threat models. Findings cover internal consistency, normative references, terminology and control-to-threat traceability.

Each review is scoped to a specific published version. Findings are observations on that version, not an assessment of the work as a whole.

## Process

- **Coordinated disclosure.** Findings are sent to the document owners first, with a 30-day response window. The review is published after that window together with the owners' response, or a note that none was received.
- **Classification.** Each finding is classed as *editorial* (labeling, cross-reference, versioning) or *substantive* (affects how a control or threat would be interpreted or applied). Severity is not assigned: these are document findings, not vulnerability reports.
- **Reproducibility.** Each finding cites the page or section and the exact passage, and states what it conflicts with. Reviews work from the primary published files, with version and date recorded, and separate what was verified directly from what is inferred.

## Reviews

| Document | Version | Scope | Status |
|---|---|---|---|
| RAND, *Securing AI Model Weights* | RR-A2849-1 (Nevo et al., 2024) | Security-measure category labels, NIST CSF tag consistency, attack-vector counts | Findings logged; owner notification pending |
| RAND, *Achieving AI Model Weight Security Level 3 (SL3)* | RR-A4704-1 and data release (Aguirre et al., 2026) | Control-family labels, control ID formats, control-to-threat mapping conventions | Findings logged; owner notification pending |
| *SL5 Standard for AI Security* | OSCAL profile v0.1.4 (December 2026) and its base control catalogs | Parameter completeness, profile resolution, control title and ID integrity, placement of facility requirements | Findings logged; owner notification pending |
| RAISE Act 2.0 | To be confirmed | To be confirmed | In progress |

## Related work

The first three reviews grew out of an LLM mapping of SL5 controls to RAND attack vectors: [sl5-rand-attack-vector-llm-control-mapping](https://github.com/amarti65/sl5-rand-attack-vector-llm-control-mapping).

## Reviewer

Anthony Martini. Former CISA assessment lead (NIST SP 800-53); AISB 2026.

## License

Text in this repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
