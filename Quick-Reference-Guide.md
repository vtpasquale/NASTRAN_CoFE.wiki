This _Quick Reference Guide_ documents CoFE input file entries. CoFE uses Nastran-format input data, so commercial preprocessing tools (e.g. Femap or PATRAN) can be used to create CoFE input files. Not all commercial-Nastran features are supported (e.g., shell offsets); limitations are documented in this guide.

CoFE ignores unrecognized executive control and case control entries. Unrecognized bulk data entries result in a fatal error at runtime.

## Executive Control Entries
* [[SOL|SOL]]

## Case Control Entries
**Abbreviated case control entries will be unrecognized and ignored.** For example, entering DISP rather than DISPLACEMENT, or SPCFORCE rather than SPCFORCES will result in the request being ignored.

* [[ANALYSIS|ANALYSIS]]
* [[DISPLACEMENT|DISPLACEMENT]]
* [[EKE|EKE]]
* [[ESE|ESE]]
* [[FORCE|FORCE (Case Control)]]
* [[LABEL|LABEL]]
* [[LOAD|LOAD (Case Control)]]
* [[METHOD|METHOD]]
* [[SET|SET]]
* [[SPC|SPC (Case Control)]]
* [[SPCFORCES|SPCFORCES]]
* [[STRAIN|STRAIN]]
* [[STRESS|STRESS]]
* [[SUBCASE|SUBCASE]]
* [[SUBTITLE|SUBTITLE]]
* [[TITLE|TITLE]]

## Bulk Data Entries
* [[CBAR|CBAR]]
* [[CBEAM|CBEAM]]
* [[CMASS1|CMASS1]]
* [[CORD2C|CORD2C]]
* [[CORD2R|CORD2R]]
* [[CORD2S|CORD2S]]
* [[CQUAD4|CQUAD4]]
* [[CROD|CROD]]
* [[CTRIA3|CTRIA3]]
* [[EIGRL|EIGRL]]
* [[FORCE|FORCE (Bulk Data)]]
* [[GRAV|GRAV]]
* [[GRDSET|GRDSET]]
* [[GRID|GRID]]
* [[LOAD|LOAD (Bulk Data)]]
* [[MAT1|MAT1]]
* [[MDLPRM|MDLPRM]]
* [[MOMENT|MOMENT]]
* [[PARAM|PARAM]]
* [[PBAR|PBAR]]
* [[PBEAM|PBEAM]]
* [[PBEAML|PBEAML]]
* [[PLOAD4|PLOAD4]]
* [[PMASS|PMASS]]
* [[PROD|PROD]]
* [[PSHELL|PSHELL]]
* [[RBE2|RBE2]]
* [[SPC1|SPC1]]
* [[SPC|SPC]]
* [[SPCD|SPCD]]
* [[SPOINT|SPOINT]]