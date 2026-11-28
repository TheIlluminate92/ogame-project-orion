# Make the Orion research workbook rebuild reproducible

Tracks #14.

The tracked [XLSX](https://github.com/TheIlluminate92/ogame-project-orion/blob/c74ecf5f20327dd44bd8fccb562c566088e85198/downloads/orion-mission-research.xlsx) and source samples can be restored from the checked-in tree. The [generator](https://github.com/TheIlluminate92/ogame-project-orion/blob/c74ecf5f20327dd44bd8fccb562c566088e85198/scripts/build-mission-workbook.mjs#L1-L13) resolves its spreadsheet tooling from a preview-output directory, with no versioned dependency or installation contract in the root. The site validator checks that the generator exists. It does not establish rebuild reproducibility.

Record the supported Node and generator dependency versions, exact environment or supported locked install, and one documented build command. Confirm the workbook opens and contains the intended sheets, columns and the same 148-entry research baseline from authoritative JSON. Separate semantically identical workbook output from byte-for-byte identity if the format embeds variable timestamps. No workbook was regenerated during review.
