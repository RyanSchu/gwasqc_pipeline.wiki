Merge Hapmap performs multiple functions. As its name suggests it primary handles merging our sample data with a hapmap population for pca. Understandably then, it also runs pca but before these the merge script also creates the bfile set based on our relatedness threshold. This script has seven parts as well as an optional prefiltering step. Step 0 is meant to provide flexibility on removing heterozygous outliers from your data set.

0. Optionally remove heterozygous outliers.
1. Create new bfiles based on whatever relatedness threshold you decided
2. An optional Liftover step, depending if your hapmap build is out of date or not.
3. Create an initial merge of hapmap, determining what snps are missing
4. create new hapmap bfiles without those snps that are missing
5. Merge again without the missing snps
6. Filter your merged files based on genotyping rate and minor allele frequency
7. Run PCA


```
      --affy
          Flag signaling that SNPs are labelled in Affymetrix ID format as opposed to rsID format. An annotation file must be provided with this argument containing the Affy-rsID translations. This file is dependent on which chip was used for generation of microarray data and is provided by Affeymetrix. For example, the chip used to generate the test data for this pipeline can be accessed [here](https://www.thermofisher.com/order/catalog/product/901150?SID=srch-srp-901150).
      -b or --bfile 
          Path to the directory containing bim/bed/fam files as well as their shared prefix for ex /path/to/directory/prefix covers will use prefix.bim, prefix.bed, and prefix.fam
      --bim 
          Full path to the bim file you wish to use, used when bim/bed/fam do not share their prefix. For ex /path/to/file.bim
      --bed 
          Full path to the bed file you wish to use, used when bim/bed/fam do not share their prefix. For ex /path/to/file.bed
      --fam 
          Full path to the bim file you wish to use, used when bim/bed/fam do not share their prefix. For ex /path/to/file.fam
      -g or --geno
          Genotyping call rate threshold used for filtering. By default uses a threshold of 0.01 in other words filters out snps that have a call rate <99%
      -h or --hapmap) 
          Full path to the directory containing hapmap bim/bed/fam files, assumes they are all in the same directory. Do not have to have to the same name
      --maf) 
          Minor allele frequency threshold, defines the minimum maf you'd like to filter by
      -o or --output 
          Directory where you'd like to send all your QC results. By Default ~/QC
      -r or  --remove
          When provided with a list of individuals, will remove these individuals and make new bfiles without them. In particular, this is used to optioanlly remove heterozygous outliers from the data set.
      -pca 
          Number of principle components you would like to calculate
```

## Defaults

By default the pipeline does not run Affymetrix translation of the SNP IDs to rsIDs. It also filters snps by call rate of 0.01 and maf of 0.05. By default it calculates 10 PCs

**Complete Defaults**
```
BfileDefault=~/QC/QCStep5/QCStep5d/QCStep5d
GenotypingThresholdDefault=0.01
HapMapDirDefault=/home/wheelerlab2/Data/HAPMAP3_hg18/
MafDefault=0.05
OutputDirDefault=~/QC
PCADefault=10
RunAffeyDefault=F
```