MetaFusion.clinical
=================================

# Singularity and Docker images

Singularity image can be downloaded from the following link:
<insert_link>

Docker image can be downloaded as follows:

```
docker pull mapostolides/metafusion:readxl_writexl
```



MetaFusion.clinical output file column descriptions
--------------

**gene1** Head gene.

**gene2** Tail gene

**num_tools** The number of tools which call this event

**max_split_cnt** junction crossing reads (maximum value among all
callers)

**max_span_cnt** junction flanking reads (maximum value among all
callers)

**frame** The combined frame information from callers which provide it, comma-delimeted

**cancer_db_hits** Database hits extracted from FusionAnnotator output

**samples** The sample ID
 
**chr1** Head gene chromosome

**breakpoint_1** Head gene breakpoint

**chr2** Tail gene chromosome

**breakpoint_2** Tail gene breakpoint

**inferred_fusion_type** Category assigned by MetaFusion

**disease** Disease assigned to this sample by user in the CFF file

**tools** Comma-separated list of fusion caller names

**rna_type1** The type of RNA of the head gene (e.g. mRNA, lincRNA, etc.)

**rna_type2** The type of RNA of the tail gene

**strand1** The strand of the head gene

**strand2** The strand of the tail gene

**clinical_samples** Previous samples in which this fusion is found, from the *clinical_fusions* database table

**num_clinical_samples** The number of previous samples in which this fusion is found, from the *clinical_fusions* database table

**prev_samples** Previous samples in which this fusion is found, from the *historical_fusions* database table

**num_prev_samples** The number of previous samples in which this fusion is found, from the *historical_fusions* database table

**junction_sequence** The junction sequence surrounding the breakpoint, extracted from reference using MetaFusion's breakpoints

**domains_kept_gene1** PFAM protein domains upstream of the breakpoint of gene1, which are kept in the chimeric RNA

**domains_removed_gene1** PFAM protein domains downstream of the breakpoint of gene1, which are not present in the chimeric RNA

**domains_kept_gene2** PFAM protein domains downstream of the breakpoint of gene2, which are kept in the chimeric RNA

**domains_removed_gene2** PFAM protein domains upstream of the breakpoint of gene2, which are not present in the chimeric RNA

**gene1_on_bnd** Specifies whether the breakpoint of gene1 is exactly on an exon-intron boundary

**gene1_close_to_bnd** Specifies whether the breakpoint of gene1 is close to an exon-intron boundary

**gene2_on_bnd** Specifies whether the breakpoint of gene2 is exactly on an exon-intron boundary

**gene2_close_to_bnd** Specifies whether the breakpoint of gene2 is close to an exon-intron boundary

**exon1** The IGV coordinates of the exon immediately upstream of breakpoint_1, or which the breakpoint is within

**exon2** The IGV coordinates of the exon immediately downstream of breakpoint_2, or which the breakpoint is within

**sample_type** (Tumor/Normal)

**fusion_IDs** Comma-separated list of unique fusion identifiers which
correspond to separate calls in the annotated CFF file




