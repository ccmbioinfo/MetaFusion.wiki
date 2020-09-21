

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