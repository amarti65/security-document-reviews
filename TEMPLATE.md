# Finding template

Every finding in this repository is recorded with the same fields.

| Field | Content |
|---|---|
| ID | Review prefix and number, for example `SL5-003` |
| Document and version | Title, report or release number, publication date, and the file checked |
| Location | Page, section, table, or file path and line |
| Passage | The exact text or value at that location |
| Conflicts with | The other passage, table, source document or definition it disagrees with, with its location |
| Class | *Editorial* (labeling, cross-reference, versioning) or *substantive* (affects how a control or threat would be interpreted or applied) |
| Basis | *Verified* (checked directly in the primary file) or *inferred* (reasoned from other evidence, with the reasoning stated) |
| Suggested resolution | Optional. The smallest change that would remove the conflict |
| Owner response | The document owner's reply, or "none received" after the response window |

Severity is not assigned: these are document findings, not vulnerability reports.
