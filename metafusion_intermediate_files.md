Summary of MetaFusion files
===========================

The files listed here are output and intermediate files produced by
MetaFusion. Most of them will not be of interest to the user, but are
made available in case the user has a particular question or interest in
more detailed filters or annotations.

\- The \"NO_SEQ\" suffix is replaced with \"WITH_SEQ\" if the reference
genome is provided when running MetaFusion using the `--genome_fasta`
flag. The sequence added is the sequence upstream and downstream of the
breakpoints, for the head and tail genes, respectively\
- The \"CANCER_FUSIONS\" suffix is included only if FusionAnnotator is
used via the `--fusion_annotator` flag

Description of important output files
-------------------------------------

**final.cluster**: Final output of MetaFusion. This is the main file of
interest to the user. This file is the one used for all benchmarking in
the paper

**final.cluster.CANCER_FUSIONS**: Identical to final.cluster except the
\"cancer_db_hits\" column now contains a comma-separated list of
databases containing this fusion (extracted from FusionAnnotator output)

**cis-sage.cluster**: Alternate output file containing cis-SAGe (cis
spliced adjacent genes)

**\<dataset_name\>.cff.reformat.renamed.reann.NO_SEQ.cluster.ReadThrough**:
A file containing ReadThrough fusions according to MetaFusion\'s
categorization algorithm

**final.cluster.CANCER_FUSIONS.TP**: Subset of
final.cluster.CANCER_FUSIONS corresponding to TP calls from benchmarking

**final.cluster.CANCER_FUSIONS.FP**: Subset of
final.cluster.CANCER_FUSIONS corresponding to FP calls from benchmarking

**final.cluster.CANCER_FUSIONS.TP_FP_counts**: Count file for TP and FP
calls. Note that these numbers may not exactly match the number of lines
in the above TP and FP files.

Table of all files
------------------

  File name                                                                                                      Produced by                 Input into                            File format
  -------------------------------------------------------------------------------------------------------------- --------------------------- ------------------------------------- -------------
  \<dataset_name\>.cff.reformat                                                                                  Rename genes                Rename genes                          CFF
  \<dataset_name\>.cff.reformat.renamed                                                                          Rename genes                Reannotate and categorize             CFF
  \<dataset_name\>.cff.reformat.renamed.reann.NO_SEQ                                                             Reannotate and categorize   Merge entries                         CFF
  \<dataset_name\>.cff.reformat.renamed.reann.NO_SEQ.cluster                                                     Merge entries               Custom filters, cis-SAGe filter       cluster
  cis-sage.cluster                                                                                               cis-SAGe filter             NA                                    cluster
  \<dataset_name\>.cff.reformat.renamed.reann.NO_SEQ.cluster.RT_filter.callerfilter.2                            Custom filters              Custom filters                        cluster
  \<dataset_name\>.cff.reformat.renamed.reann.NO_SEQ.cluster.RT_filter.callerfilter.2.2.blck_filter              Custom filters              Custom filters                        cluster
  \<dataset_name\>.cff.reformat.renamed.reann.NO_SEQ.cluster.RT_filter.callerfilter.2.2.blck_filter.ANC_filter   Custom filters              Custom filters                        cluster
  final.cluster                                                                                                  Custom filters              FusionAnnotator, FusionBenchmarking   cluster
  final.cluster.CANCER_FUSIONS                                                                                   FusionAnnotator             NA                                    cluster
  final.cluster.CANCER_FUSIONS.TP, final.cluster.CANCER_FUSIONS.FP                                               FusionBenchmarking          NA                                    cluster
  final.cluster.CANCER_FUSIONS.TP_FP_counts                                                                      FusionBenchmarking          NA                                    counts

[MetaFusion main page](metafusion)\
