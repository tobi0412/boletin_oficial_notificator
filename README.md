# Judicial notices from the Buenos Aires Province Official Gazette

This script checks the latest edition of the provincial *Boletín Oficial* and emails a digest of judicial appointments and resignations found in its decrees. If the edition is unchanged, subscribers receive a status email. If a new edition has no matching decrees, the digest says so.

```mermaid
flowchart TD
    Gazette["Latest official section"] --> Check{"Has the section ID changed?"}
    Check -->|Yes| PDF["Download the PDF and extract decrees"]
    Check -->|No| Status["Email an unchanged-edition notice"]
    PDF --> Digest["Email the findings"]
```

[script.py](script.py) looks up the edition, extracts text with pdfplumber, and sends email over SMTP. [last_processed_id.txt](last_processed_id.txt) stores the section ID between runs.
