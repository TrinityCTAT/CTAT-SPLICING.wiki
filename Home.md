# CTAT-Splicing Detection and Annotation of Aberrant Splicing Isoforms in Cancer

The CTAT-Splicing module is part of the [Trinity Cancer Transcriptome Analysis Toolkit](https://github.com/NCIP/Trinity_CTAT/wiki) and operates to identify candidate cancer splicing aberrations. 

Certain introns are more likely to be relevant to cancer biology, representing cancer-specific isoforms that may result from alternative splicing or stem from intra-gene genomic deletions.  For example, EGFR-vIII, EGFR-IVa, and EGFR-IVb are known oncogenic isoforms of the EGFR gene that are often found in glioblastomas and result from intra-gene deletion of exons that are observed as skipped in expressed isoforms. Another well-known example is a deletion of exon 19 in the MET gene, frequently found in lung cancers. 

Other splicing patterns that are relevant to cancer biology are evident from comparing large transcriptome data sets of tumor and normal tissues, such as from the TCGA and GTEx projects, respectively. In our initial analysis of these data, we've identified ~24k introns that are enriched for splicing in tumor tissues as compared to normal tissues. The current version of our CTAT splicing database is available [here](https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/CANCER_SPLICING_LIB_SUPPLEMENT/).

Our 'cancer introns' are currently defined as:

* enriched in TCGA samples as compared to GTEx samples (Fisher's Exact test, p < 0.05)
* found in fewer than 5 GTEx normal samples
* supported by at least 5 RNA-seq read alignments

Given an RNA-Seq data set and STAR genome alignments, the CTAT-Splicing module identifies and annotates the occurrence of any of these introns and builds an interactive IGV-based report for navigating the evidence. An igv-report example report highlighting the EGFRvIII oncogenic splicing variant is below:

<img src="images/ctat_splicing_igv_report_example.png" alt="igv_report_ctat_splicing_png" />

<a href="files/ctat-splicing.igv.html">Right-click and download this example ctat-splicing.igv.html report</a> to explore in your browser.


The CTAT-Splicing module is compatible and easily integrated with the CTAT-Mutations and CTAT-Fusions pipelines as part of the Trinity CTAT software ecosystem.


## Installing CTAT-Splicing

### Software Required

The CTAT-Splicing software can be obtained from the [CTAT-Splicing Releases area](https://github.com/NCIP/CTAT-SPLICING/releases).

Download and compile the software via running 'make' in the software base directory.

Alternatively, we have [Docker](https://hub.docker.com/r/trinityctat/ctat_splicing) and [Singularity](https://data.broadinstitute.org/Trinity/CTAT_SINGULARITY/CTAT-SPLICING/) images available.

### Data Resources Required

CTAT-Splicing is compatible with the CTAT genome libraries distributed for use with CTAT-Fusion and CTAT-Mutations modules.  Options are available here: <https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/>, so choose one, and below we refer to it as 'CTAT_resource_lib.tar.gz'.  The 'plug-n-play' libs are that... just download, unpack it (tar -zxvf filename.tar.gz)  If you need to use the source CTAT genome lib for some reason, [instructions on building the source genome lib are available](https://github.com/NCIP/ctat-genome-lib-builder/wiki), but its easier to just download and use the larger plug-n-play library.

Once you have the CTAT genome lib installed, you can integrate the [CTAT-splicing data resource supplement](https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/CANCER_SPLICING_LIB_SUPPLEMENT/).   Download either the GRCh37 or GRCh38 'cancer_introns.*.tsv.gz' file, whichever matches the corresponding CTAT genome library being used.

Install this 'cancer_introns.*.tsv.gz' file into your CTAT genome lib using the following script included with the CTAT-Splicing software:

```
% ${CTAT_SPLICING_BASEDIR}/prep_genome_lib/ctat-splicing-lib-integration.py \
            --cancer_introns_tsv cancer_introns.*.tsv.gz \
            --genome_lib_dir /path/to/your/CTAT_genome_lib_build_dir
```

Once the above completes, you will be ready to run CTAT-Splicing.








