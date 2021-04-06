MetaFusion.clinical
=================================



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

**sample_type** (Tumor/Normal)






**fusion_IDs** Comma-separated list of unique fusion identifiers which
correspond to separate calls in the annotated CFF file