# Running MetaFusion using Singularity image

For those using an hpc environment which does not support Docker, the singularity image can be downloaded from the following link:
https://figshare.com/articles/software/Singularity_image/12985949

Once downloaded, the MetaFusion test data can be run in the following way:

```
singularity exec -B /home -B /absolute/path/to/MetaFusion -B /tmp -B /localhd/tmp  /absolute/path/to/MetaFusion.simg bash RUN_MetaFusion.Singularity.sh
```

An example of a script which can be used to submit a job to a PBS cluster is as follows:

```
#!/bin/bash
#PBS -N MetaFusion.Singularity
#PBS -l nodes=1:ppn=1
#PBS -l mem=10g
#PBS -l vmem=10g
#PBS -l walltime=24:00:00
#PBS -o /absolute/path/to/MetaFusion/out.log 
#PBS -e /absolute/path/to/MetaFusion/out.err

module load Singularity
cd /absolute/path/to/MetaFusion/MetaFusion/scripts
singularity exec -B /home -B /absolute/path/to/MetaFusion -B /tmp -B /localhd/tmp  ../MetaFusion.simg bash RUN_MetaFusion.Singularity.sh

```