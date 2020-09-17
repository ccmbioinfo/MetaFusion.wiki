MetaFusion Docker tutorial
==========================

Run MetaFusion on test data inside Docker container
---------------------------------------------------

### Step 1: Download the code:
The code for MetaFusion is located here: `https://github.com/ccmbioinfo/MetaFusion`

This can be copied onto your machine in the following way:

`git clone https://github.com/ccmbioinfo/MetaFusion`

This will create a folder named `MetaFusion` in the directory where the above command was executed.

Alternatively, the code for MetaFusion can be downloaded as a zip file from  https://github.com/ccmbioinfo/MetaFusion. Once it is downloaded, and unzip it and ensure the folder is named  `MetaFusion` on your local machine (i.e. rename the unzipped folder `MetaFusion-master` to `MetaFusion`)

### Step 2: Download dependencies

Docker will need to be installed on one’s machine, and preferably the machine will have at least 10-12G of RAM, since MetaFusion requires 7G. 

Alternatively, individual dependencies can be installed as outlined on the wiki page [Installing without Docker](Installation-without-Docker), although using the Docker image is strongly recommended.

The docker image, which contains all of MetaFusion\'s dependencies, can
be pulled as follows:

`docker pull mapostolides/metafusion`

Since MetaFusion requires \~7G of RAM and Docker assigns 2G of RAM to running containers by default, this needs to be changed to 8G in
Docker settings. If 8G of RAM is not specified, **the MetaFusion run will fail**. In particular, the `reann_cff_fusion.py` script will be killed, and subsequent steps will not work.

### Step 3: Download reference annotation files and place at correct file path

Two sets of reference files are needed to run MetaFusion:

1) [MetaFusion reference files](https://figshare.com/articles/dataset/Metafusion_reference_files/12855080) - **Mandatory**\
`12855080.zip` must be unzipped, renamed to `reference_files` and placed at `/path/to/MetaFusion/reference_files`
2) [FusionAnnotator reference files](https://figshare.com/articles/dataset/FusionAnnotator_required_files/12915455) - **Optional**, only required if using the `--fusion_annotator` flag\
`12915455.zip` must be unzipped, renamed to `ctat_genome_lib_build_dir` and placed at `/path/to/MetaFusion/reference_files/ctat_genome_lib_build_dir`

### Step 4: Run MetaFusion on test data

To ensure that MetaFusion has been properly downloaded and installed, MetaFusion should be run on the `DREAM` test data, which can be done as follows:

You will need to change the \"date\" variable at the top of the `MetaFusion/scripts/RUN_MetaFusion.Docker.sh` file to today\'s date, along with any desired tags 

Note this `RUN_MetaFusion.Docker.sh` file must be edited on your local machine, as text editors are not available inside the running container.

To start the Docker container which contains all of MetaFusion\'s
installed dependencies, run the following command:

    $ docker run -it --entrypoint /bin/bash -v /absolute/path/to/MetaFusion:/MetaFusion mapostolides/metafusion:latest

The above command starts an interactive session inside the container,
and mounts the volume `/absolute/path/to/MetaFusion` on your local
machine to the directory `/MetaFusion` inside the running container

You will now see the bash shell open inside the Docker container.
Go to the MetaFusion scripts directory:

`cd MetaFusion/scripts`

You can now run MetaFusion on the test dataset \"sim45_sim52\". 

Run the script as follows:

    bash RUN_MetaFusion.Docker.sh

Note that if the **Optional** FusionAnnotator files were not downloaded, the MetaFusion command must be modified to remove the `--fusion_annotator` flag, since those files are required to run FusionAnnotator

### Step 5: Check result files

Running MetaFusion on this test data should take a few minutes. You should now have a result file and a benchmarking counts file for the
dataset \"sim45_sim52\" in the \"MetaFusion/RUNS\" directory on your local machine.

1\) Result file:

    /path/to/MetaFusion/RUNS/SIM45.SIM52.benchmark.DATE/final.n2.cluster

2\) benchmarking counts file:

    /path/to/MetaFusion/RUNS/SIM45.SIM52.benchmark.DATE/final.n2.cluster.TP_FP_counts

If MetaFusion ran correctly, the counts file will have the following
exact contents:

    TP  FP  FN
    57  12  4

This shows that MetaFusion detects 57/61 true positive, and has 12 false
positives on the DREAM dataset, outperforming each of its individual
constituent callers.

If you want to run more of the test datasets, you can turn on the
datasets you want to run by removing the \"\#\" comment characters in
\"RUN_MetaFusion.Docker.sh\".For example, if you want to run only the
\"brca_4\" dataset, your \#DATASETS section would look as follows:

    #DATASETS
    #sim45_sim52=1
    brca_4=1
    #beers_neg=1
    #sim_50=1
    #sim101=1

Structure of MetaFusion command
-------------------------------

The calls to the MetaFusion.sh script from the top-level script
`RUN_MetaFusion.Docker.sh` can be used as a template to generate run
scripts for your own data. Examples of how the below variables are
defined can be found in the script \"RUN_MetaFusion.Docker.sh\"


    bash MetaFusion.sh --outdir $outdir \
                     --cff $cff  \
                     --gene_bed $gene_bed \
                     --fusion_annotator \
                     --genome_fasta $genome_fasta \
                     --gene_info $gene_info \
                     --truth_set $truth_fusions \
                     --num_tools=2  \
                     --recurrent_bedpe $recurrent_bedpe \
                     --scripts $fusiontools

Below is an overview of MetaFusion\'s different flags:

**\--outdir** : Output directory for a given dataset. Should have the
format \"\$runs_dir/sample_name.\$date\"

**\--cff**: CFF file for the dataset

**\--gene_bed**: The MetaFusion-specific annotation file

**\--fusion_annotator (Optional)** : This flag can be used to turn
FusionAnnotator on. This should only be done if the required
\"\~/Metafusion/reference_files/ctat_genome_lib_build_dir\" directory
exists, and contains the following two files: \"blast_pairs.idx\" and
\"fusion_annot_lib.idx\".

**\--genome_fasta (Optional)**: Human Genome reference .fasta

**\--gene_info**: NCBI gene info file

**\--truth_set(Optional)** : Truth set in .dat format for input to
benchmarking toolkit. If not provided, benchmarking step is skipped

**\--num_tools**: Callerfilter N. Value can be set to any integer in the
range (1, num_callers)

**\--recurrent_bedpe**: File containing recurrent breakpoints from
arriba\'s blacklist file. Used in blocklist step

**\--scripts**: Path to scripts used by MetaFusion

Flags labelled \"Optional\" can be removed and MetaFusion will still
work. The locations of files are specified in the test data run script
\"RUN_MetaFusion.Docker.sh\".

