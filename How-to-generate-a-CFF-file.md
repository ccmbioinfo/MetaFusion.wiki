In this section, the process for going from raw caller output files to CFF is detailed. 

Two scripts are referenced in this section:  
1) `/MetaFusion/scripts/convert_fusion_results_to_cff.py`: a python script which contains the code to generate CFF files from caller output files
2) `/MetaFusion/scripts/RUN_convert_fusion_results_to_cff.MetaFusion.sh`: Wrapper script which runs script `convert_fusion_results_to_cff.py` for an entire dataset and set of callers

Instructions on the required input data is provided in the script `RUN_convert_fusion_results_to_cff.MetaFusion.sh`, where users can specify values and directory paths. The same MetaFusion docker image or installation can be used to run `RUN_convert_fusion_results_to_cff.MetaFusion.sh`

One important note is that the directory structure of the caller output files must be exactly correct. Since naming and directory depth of output files can vary between callers due to input parameters specified by the user, it is not sufficient to simply provide the caller output directory. Instead, an exactly correct directory structure must be used.

### BRCA dataset example
If the dataset we are converting is called "BRCA", and we are converting the results of `star_fusion` and `star_seqr` from samples `BT474` and `KPL4`, our directory structure would look as follows:
```
               |----------BRCA----------------------|
       |--star_fusion--|                       |-star_seqr-|
    |--BT474           KPL4--|           |--BT474         KPL4--|    
 output.tsv             output.tsv     output.tsv           output.tsv
```
An example directory structure which can be used as a test run to get the script working can be found here:
`/MetaFusion/test_data/caller_output_files/BRCA`

If desired, any caller may be supported in script `convert_fusion_results_to_cff.py` , provided the user has some python background. Alternatively, the user may write their own script or use an Excel spreadsheet to generate [CFF file format](metafusion-file-formats) correctly. Since new callers continue to be released, and each caller has its own unique output file format, it is beyond the scope of this tool to support all of them. Modest experience with spreadsheet software or python/R string manipulation is sufficient to convert most files to CFF. 

### Example of mapping raw output file to CFF
![](https://github.com/ccmbioinfo/MetaFusion/blob/master/wiki_images/arriba-to-cff-coloured.V2.png)