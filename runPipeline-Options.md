The following are the list of command line options that can be passed to the runPipeline.sh script. Parameters not set via command line options will be read from a loadParameters.m file in the same directory. This list is also available via the -h option of runPipeline.sh . The possible options are:

| Parameter&nbsp;&nbsp;&nbsp;| Description |
| :------------- | :-----|
| --configure    | This allows for parameters to be set interactively either by a GUI or if there is not an available display, parameters will be set via a command line interface. This option requires python. |
| --auto-config  | Attempts to automatically set the basename and number of rounds based on the fils in the input path.
-I | Sets the input data directory where the initial images are read from.
-O | Sets the output directory; the parent directory containing the directories for each stage.
-N | The number of rounds in the input data.
-b | The base filename of the input data.
-B | Round number to use as the reference round for registration.
-i | Reporting directory to store images in produced by some of the additional analysis scripts.
-T | Temporary directory to store extra information needed by the color correction and normalization stages.
-L | Log directory which stores any logging information produced including Matlab logs.
-A | Acceleration to use can be either CPU or GPU_CUDA.
-F | File format intermediate images will be stored in can be either tiff or hdf5.
-J | This option allows any parameter other parameter to be set in a comma separated list i.e  A=1,B=2,C=\'c\' .
-P | Profile performance during execution. This option requires more details and has a dedicated wiki page [here](https://github.com/dgoodwin208/ExSeqProcessing/wiki/Performance-Profile).
-e | List of specific stages to be run rather than the full pipeline. The list of possible stages are: setup-cluster,color-correction,normalization,registration,puncta-extraction,base-calling. Multiple stages can be specified with this option. It is important to note that with this option the pipeline will still check if output files exist and not re-run processing if they do. 
-s | List of stages to skip; all stages apart from the ones listed in this option. Uses same stages as the above -e option.
-y | Automatically answers all interactive prompts with yes. Without this option the pipeline will present what options it is using and will ask the user to confirm. This is useful running the runPipeline.sh script form another wrapper script.
-h | Print a help message showing a quick list of options and what they do.