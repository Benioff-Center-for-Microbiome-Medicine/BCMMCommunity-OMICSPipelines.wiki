# 16S Pipelines

This page contains information about available 16S rRNA gene amplicon sequencing data processing and analysis pipelines developed by BCMM community (Lab specific).



# Lynch Lab
Author: Kathryn Mccauley

* **16S sequencing data processing (From Sequencer to ASV feature table)**

     <sub>**Link:** https://lynchlab-ucsf.github.io/docs/16s_processing_pipeline_v2.0.html<sub>

     <sub>**Short Info:** This pipeline takes sequencer generated raw 16S sequencing data as input and demultiplexed into sample-specific fastq files applying either a) QIIME-based mapping file `(version-1)` or b) Illumina-formatted Sample Sheet `(Version-2)` followed by data processing utilizing DADA2 pipeline to generate final phyloseq object for downstream analysis.<sub>

     <sub>**Last update:** December 2021<sub>

* **Tutorial on 16S microbiome data analysis**

     <sub>**Link:** https://lynchlab-ucsf.github.io/docs/16s_analysis_pipeline_v2.0.html<sub>

     <sub>**Short Info:** This section provides hands on tutorial on basic microbiome data analysis such as alpha-diversity, beta-diversiy, taxonomic composition and differential taxon abundance analysis employing phyloseq object obtained from DADA2 pipeline.<sub>

    <sub>**Last update:** December 2021<sub>



# Turnbaugh Lab
Author: Jordan Bisanz 

* **AmpliconSeq**

     <sub>**Link:** https://github.com/turnbaughlab/AmpliconSeq<sub>

     <sub>**Short Info:** AmpliconSeq is a  complete 16S amplicon sequencing processing pipeline that includes wet-lab protocols to computational analysis workflow. The computational workflow includes demultiplexing of sequencing data to taxonomic assignment with `Silva database (v138)` followed by phylogenetic tree construction utilizing QIIME2 pipeline. Additionally, this workflow includes prediction of metagenome functions employing PICRUST2 tool.<sub>

     <sub>**Last update:** April 2021<sub>




