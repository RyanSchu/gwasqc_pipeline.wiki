Merge Hapmap performs multiple functions. As its name suggests it primary handles merging our sample data with a hapmap population for pca. Understandably then, it also runs pca but before these the merge script also creates the bfile set based on our relatedness threshold. This script has seven parts.

1. Create new bfiles based on whatever relatedness threshold you decided
2. An optional Liftover step, depending if your hapmap build is out of date or not.
3. Create an initial merge of hapmap, determining what snps are missing
4. create new hapmap bfiles without those snps that are missing
5. Merge again without the missing snps
6. Filter your merged files based on genotyping rate and minor allele frequency
7. Run PCA