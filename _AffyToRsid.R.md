# Usage
This script is meant to help translate Affymetrix variant IDs to the rsID format used by the Hapmap files. This process requires an annotated SNP file provided by Affeymetrix [here](https://sec-assets.thermofisher.com/TFS-Assets/LSG/Support-Files/GenomeWideSNP_6-na35-annot-csv.zip) (Note that this file is specific to the affeymetrix genotyping chip 6.0). This translation will overwrite the bim file provided rather than producing a separate file.


## Flags 

```
      --bim
          Full path to the bim file containing the Affymetrix variant IDs to be translated
      --csv
          Full path to the annotated SNP csv file
```