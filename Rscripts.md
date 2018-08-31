In addition to the three main shell scripts of this pipeline there exists 6 additional R scripts used for a variety of plotting and data analysis. The main scripts of this pipeline call each of these scripts and have appropriate flags to use them, so there is no need to run any R script independently. However, if one wishes to do so these scripts are outlined here. 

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
# CallRateDistribution.R

## Usage
The purpose of this script is to generate call rate distribution histograms for validation of missingness filtering. The script produces a single pdf containing histograms comparing the call rate before and after missingness filtering. This script relies on built ins to the main shell script 01Missingness filtering so it has minimal utility outside of the pipeline.

### Flags
```
      -t or --threshold
          The call rate threshold that you have filtered by
      --QCdir
          The directory containing QC files
```
# heterozygosity.R
## Usage
The purpose of this script is to generate a list of outliers for heterozygosity to be removed by later steps.
### Flags
```
      -r or --relatednesss
          Threshold of relatedness used for filtering
      --QCdir
          The directory containing QC files
```
# hwe.R
## Usage
The purpose of this script is to generate hardy-weinburg equilibrium statistics. This includes a visual representation as will as a stats file
### Flags
```
      --hwe
          Full path to the plink .hwe file to be analyzed
      -t or --tag
          label for this particular analysis
      -o or --outputdir
          The directory containing QC files
```
# ibd.R
## Usage
The purpose of this script is to generate a list of individuals who demonstrate a high degree of relatedess
### Flags
```
      --genome or -g
          The .genome file produced by PLINK containing the IBD calculations
      --outputdir or -o
          The directory where you would like to write your output to
      --pihat or -p
          Inbreeding coefficient to filter by

```
# PCA.R
Uses the eigenvector and eigenvalue files produced by plink pca to create skree and pca plots for the data
## Usage
### Flags
```
      --fam
          full path to the fam file youd like to use
      --hapmapdir or -h
          directory where all the hapmap files are written
      --outputdir or -o
          directory where you would like to output your plots
      --val
          full path to eigenvalue file
      --vec
          full path to eigenvector file
```