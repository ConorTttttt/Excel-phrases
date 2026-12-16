# South Korean classification phrase library

**Status: draft for regulatory review — not approved for automated classification.**

This library contains 147 English internal classification rationale phrases (KR-001 to KR-147), aligned with the EU CLP phrase wording while retaining Korean-specific criteria and references. It is not an official Korean H/P statement library.

## Files

- [PhraseLibrary_KR.xlsx](PhraseLibrary_KR.xlsx): latest CLP-style workbook, including the original `KR Phrases` and `Read me` worksheets. Export phrases are in column G (G2:G148); phrase IDs are in column A. This is the full reference workbook, not a column-A picker-ready workbook.
- [Classification_Phrases.tsv](Classification_Phrases.tsv): exact tab-separated source for import (UTF-8 BOM).
- [Classification_Phrases.md](Classification_Phrases.md): all 147 phrases organised by group and hazard, including references and review notes.

## Regulatory basis

- MOEL Notice No. 2026-26, Standards for Classification and Labelling of Chemical Substances and Safety Data Sheets (24 April 2026), particularly Annexes 1, 2 and 6 and Articles 4, 11 and 12.
- South Korean Occupational Safety and Health Act, Articles 104 and 110–115.

## Use and limitations

- The library covers acute toxicity, remaining health hazards, environmental hazards, SDS information and general assessments. Physical hazard classifications are outside the current scope.
- Do not apply EU CLP cut-offs, EUH codes or classification rules automatically. Use the Korean criteria and documented assessment.
- Distinguish mixture classification, ingredient-level assessment and SDS information disclosure. Insufficient evidence is not a negative classification.
- If using a picker that reads only column A, import the export-phrase column into a separate picker-compatible sheet before use.
- This is the latest 147-phrase wording revision; the proposed gap-analysis additions have not yet been incorporated.
- No original CLP or Mexico files, VBA code or classification engine are modified.
