The obvious first step of this pipeline is to convert your data to a format supported by plink. Genotype data comes in many forms. While there are a variety of tools available both publicly and privately (your own lab mates may have several custom scripts), it is not trivial to make a tool capable of converting between every format. While several scripts are provided in this pipeline to carry out this process, it is very unlikely that these will be all-encompassing. I will walk through a few specific examples and provide scripts to carry out this conversion, but I suggest that users browse their resources including the plink documentation on [supported formats](https://www.cog-genomics.org/plink2/formats) and forums such as biostars.

### Example: Illumina format to lgen/map to ped/map to bed/bim/fam
When this pipeline was first instantiated, one of the first data sets it encountered was an illumina format. In the `Rscripts` folder of this pipeline I have included a basic illumina converter. This creates the plink supported lgen and map files which can be further transformed using plinks `--make-bed` and `--lfile` options. A basic description of how to run these is below, with a more complete description of `illumina_to_lgen.R` in the Rscripts section of this wiki.

**Example Run**

```
#convert illumina to lgen
Rscript illumina_to_lgen.R --illumina FinalReport.txt --out example_out_prefix --skip 9
#convert lgen to ped
plink --lfile example_out_prefix --out new_example_out --recode
#convert ped and map to bed/bim/fam
plink --file new_example_out --make-bed --out final_example_out
```

### Example: Dosage format to bed/bim/fam
Dosage format as in the input of predixcan. Requires [plink2](https://www.cog-genomics.org/plink/2.0/input#PLINK%201%20dosage). You must also specify a sample information file with --fam/--psam, which can be easily spoofed.

```
awk -F'\t' '{print $1,$2,0,0,0,0}' samples.txt > spoofed.fam
plink --import-dosage example.dosage.txt.gz skip0=1 skip1=1 chr-col-num=1 pos-col-num=3 noheader format=1 --make-bed --out example_prefix_out --psam spoofed.fam
```

## Converting From plink format
It is not uncommon to need to convert plink format items into other formats such as vcf. There are many such scripts already available to this end and plink itself has many built ins that accomplish this. This wiki will not go over all examples extensively but will provide a few useful examples.


### Bed/Bim/Fam to dosage
for this example please use the script provided by the Im lab's PredictDb Pipeline ([x](https://github.com/hakyimlab/PrediXcan/blob/master/Software/convert_plink_to_dosage.py)). It only needs three inputs: the full path and prefix to your binary files, the full path to the plink install, and the full path and prefix to the file output.
```
python convert_plink_to_dosage.py --bfile prefix1 --plink --plink-binary /usr/local/bin/plink --out prefix2
```
### Convert plink to vcf
Plink processes files relatively quickly. I have found that it is often easiest to place files in plink format and then use plink to create vcf files. To make a vcf out of plink files simply use the following:
```
plink --bfile example --recode vcf --out example_out
```
Please be aware of the exceptions and handling of vcf files under plink and check the [plink --recode documentation](https://www.cog-genomics.org/plink/1.9/data). For example you may wish to use --recode vcf-iid or vcf-fid rather than --recode vcf.
