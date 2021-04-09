# RVBLR

<p align="justify">
RVBLR is a reimplementation of the original RVboost code. RVboost is used for RNS-seq variant specific prioritization using boosting algorithms. RVboost has been reimplemented in order to update RVboost’s integrated tools to their newest versions. 
</p>

<p align="justify">
RVboost relies on GATK3’s UnifiedGenotyper to identify variants in RNA-seq data. This method has since been deprecated in the newest version of GATK, GATK4, and replaced with the more favorable HaplotypeCaller. Currently RVBLR does not run HaplotypeCaller, but instead takes a VCF file as input, allowing the user freedom to run their own HaplotypeCaller with the GATK best practice or RVboost’s recommended parameters. 
RVboost’s ED annotation is created using BLAT for read realignment. In RVBLR, BLAT has been replaced with PBLAT. PBALT is a parallelized version of BLAT, allowing for the use of multiple cpu threads, increasing the RVBLR’s overall speed. 
Some of the original RVboost scripts were reconfigured and converted from Perl and Bash to Python. This conversion greatly improves code readability. 
</p>


## Proof
<p align="justify">
The following is a precision-recall plot of RVboost and RVBLR variant identification on the gold standard NA12878 dataset from Genome in a Bottle consortium (Zook et al., 2014; Zook et al., 2019). This analysis was ran using GATK3’s UnifiedGenotyper. This plot ensures that the RVBLR output does not differ from the original RVboost. 
</p>

<img src="https://github.com/broadinstitute/RVBLR/wiki/images/RVBLR_Precision_recall_method.png" />

## References 

<ul>
Wang C, Davila JI, Baheti S, Bhagwate AV, Wang X, Kocher JP, Slager SL, Feldman AL, Novak AJ, Cerhan JR, Thompson EA, Asmann YW. RVboost: RNA-seq variants prioritization using a boosting method. Bioinformatics. 2014 Dec 1;30(23):3414-6. doi: 10.1093/bioinformatics/btu577. Epub 2014 Aug 27. PMID: 25170027; PMCID: PMC4296157.
</ul>
