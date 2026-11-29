# Mexican classification phrase library

**Status: draft for regulatory review — not approved for automated classification.**

This separate Mexico library contains 148 English internal classification rationale phrases (137 from the GHS Revision 5 library and 11 additional additive-assessment phrases). It is not an official Spanish H/P statement library.

## Files

- [PhraseLibrary_MX.xlsx](PhraseLibrary_MX.xlsx): 148 phrases in column A of the `PhraseLibrary` worksheet, starting at A2; ready to use with the existing VBA picker.
- [Classification_Phrases.md](Classification_Phrases.md): complete wording organised by hazard, with references and review notes.

## Regulatory basis

- [NOM-018-STPS-2015](https://sidof.segob.gob.mx/notas/docFuente/5411121), Sections 16 and Appendix A.3.
- [UN GHS Revision 5 (2013)](https://unece.org/ghs-rev5-2013), ST/SG/AC.10/30/Rev.5, selected as the technical baseline.
- [NMX-R-019-SCFI-2011](https://platiica.economia.gob.mx/normalizacion/nmx-r-019-scfi-2011/), supporting Mexican standard.

Appendix A.3 permits qualifying alternative GHS editions. Mexican requirements take precedence. Environmental classification is identified separately as a supplementary assessment.

## Use and limitations

- Save the Excel file locally and select it as your phrase library in the existing picker. Do not replace the original library unless intended.
- The individual ingredient relevance cut-offs are conditional. Check evidence at lower concentrations, specific limits, additivity, pH and non-additive criteria, and M-factors where relevant.
- GHS Revision 5 does not prescribe the fixed 1% ingredient exclusion for STOT SE Category 3 or aspiration hazard; use the applicable assessment method instead.
- Distinguish ingredient relevance from the final mixture classification and from SDS Section 3 disclosure. A negative mixture classification phrase requires the complete assessment to support it.
- Validate applicable GHS alternative concentration limits and any Mexican or sector-specific requirements before use. This library is not a substitute for a compliant Spanish SDS or label.
- No classification engine, VBA code or original phrase library has been modified.
