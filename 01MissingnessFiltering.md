# Missingness Filtering

Missingness filtering is considering the first step of the pipeline. It consists of 5 additional substeps with an optional 0th step. Missingness Filtering follows the following route:

0. Optional prefiltering step for sample selection and for autosomal filtering 
1. Determination of initial missingness benchmark
2. Create new bfiles based on missingness threshold
3. Determine new missingness status after filtering
4. Plot generation and validation of call rate distribution
5. Calculate and plot Hardy-Weinberg Equilibrium statistics


## Options
Most if not all options used in this pipeline are shared by plink and their function can be expected to stay the same between them.
```
      -a or --autosome 
          Flag for initial filtering by autosome. By default will not run.
      -b or --bfile 
          Path to the directory containing bim/bed/fam files as well as their shared prefix for ex /path/to/directory/prefix covers will use prefix.bim, prefix.bed, and prefix.fam
      --bim 
          Full path to the bim file you wish to use, used when bim/bed/fam do not share their prefix. For ex /path/to/file.bim
      --bed 
          Full path to the bed file you wish to use, used when bim/bed/fam do not share their prefix. For ex /path/to/file.bed
      --fam 
          Full path to the bim file you wish to use, used when bim/bed/fam do not share their prefix. For ex /path/to/file.fam
      -k or --keep 
          Flag used for prefiltering. List of individuals you would like to keep. mutually exclusive with remove flag.
      -gt or --genothreshold 
          Genotyping call rate threshold used for filtering. By default uses a threshold of 0.01 in other words filters out snps that have a call rate <99%
      -o or --output 
          directory where you'd like to send all your QC results. Bey Default ~/QC
      -r or --remove
          Flag used for prefiltering. List of individuals you would like to remove. Mutually exclusive to keep flag.
```