In this section, the process for going from raw caller output files to CFF is detailed. 

The script located at `/MetaFusion/scripts/RUN_convert_fusion_results_to_cff.MetaFusion.sh` can be used to convert fusion result files to CFF (provided the format is supported in the script `/MetaFusion/scripts/convert_fusion_results_to_cff.py`.

If desired, any caller may be supported in script `convert_fusion_results_to_cff.py` , provided the user has some python background. Since new callers continue to be released, and each caller has its own unique output file format, it is beyond the scope of this tool to support all of them. Modest scripting experience is sufficient to convert most files to CFF. 