in addition to the three main shell scripts of this pipeline there exists 6 additional R scripts used for a variety of plotting and data analysis. The main scripts of this pipeline call each of these scripts and have appropriate flags to use them, so there is no need to run any R script independently. However, if one wishes to do so these scripts are outlined here. 

# AffyToRsid.R

## Usage
This script is meant to help translate Affymetrix variant IDs to the rsID format used by the Hapmap files. This process requires an annotated SNP file provided by Affeymetrix [here](https://sec-assets.thermofisher.com/TFS-Assets/LSG/Support-Files/GenomeWideSNP_6-na35-annot-csv.zip) (Note that this file is specific to the affeymetrix genotyping chip 6.0). This translation will overwrite the bim file provided rather than producing a separate file.


### Flags 

```
      --bim
          Full path to the bim file containing the Affymetrix variant IDs to be translated
      --csv
          Full path to the annotated SNP csv file
```