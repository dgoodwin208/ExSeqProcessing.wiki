The `runPipeline.sh` script can also be wrapped by another driver script to allow for batching multiple datasets or different fields of view (FOVs) to run consecutively. In this example there are multiple FOVs to be processed and want to be able to run the pipeline multiple times without user interaction. The FOVs are stored in separate folders each containing the sub directories described on the [Image Data Preparation](https://github.com/dgoodwin208/ExSeqProcessing/wiki/Input-Data-Preparation) page. These folders have a capital F followed by 3 digits representing the FOV number; this number is also appended to the base filename of the input files. The following shows an example Python script that reads a starting FOV, the number of FOVs to be processed, a base file name, and finally the parent directory. The main functionality of this script is formatting input parameters to be used by the run pipeline script. 
```python
#!/usr/bin/env python
import sys
import subprocess
import os
from pprint import pprint
from time import gmtime, strftime

if __name__ == '__main__':

    if len(sys.argv) != 5:
        print(                 \
         "Error expecting: " + \
         "starting_fov "     + \
         "num_fovs "         + \
         "base_dir "         + \
         "base_filename "    + \
         "as parameters"       \
        )
        exit(1)
    # read command line parameters converting where necessary
    starting_fov  =             int(sys.argv[1])
    num_fovs      =             int(sys.argv[2])
    base_dir      = os.path.abspath(sys.argv[3])
    base_filename =                 sys.argv[4]
    # Loop over the specified FOVs
    for fov in range(starting_fov,starting_fov+num_fovs):
        # Create FOV string for directory and base name
        # e.g i fov=1 then fov_name = "F001"
        fov_name = f"F{fov:03d}"
        # parent directory of FOV containing the ExSeq directories
        # (1_deconvolution, 2_color-correction, ...)
        output_dir = os.path.join(base_dir  , fov_name)
        # images are stored in each FOV folder in a 0_raw folder
        input_dir  = os.path.join(output_dir, "0_raw")
        # get current time and use that for a sub directory in the log directory
        # this makes it so there is a log folders per run of the pipeline
        # (reusing a log folder would overwrite old logs)
        logDirWithDateAppended = strftime("%Y-%m-%d_%H:%M:%S", gmtime())
        log_dir    = os.path.join(output_dir, "logs", logDirWithDateAppended)
        report_dir = os.path.join(log_dir   , "imgs")

        # In this case want to store and create a log and
        # reporting directory per FOV
        os.makedirs(log_dir   )
        os.makedirs(report_dir)

        # A convention we use is to also append the FOV to experiment
        # base name (experiment-F001 etc.)
        final_base = base_filename + "-" + fov_name

        # Create the exact string that would run the pipeline
        # specifying the appropriate folders and importantly
        # forcing yes to all interactive prompts.
        # The last line here redirects all output (standard and error)
        # to a file as well as to the screen.
        runPipelineLogFile = os.path.join(log_dir, "runPipeline.log")
        commandStr = "./runPipeline.sh " + \
                     " -I " + input_dir  + \
                     " -O " + output_dir + \
                     " -b " + final_base + \
                     " -L " + log_dir    + \
                     " -i " + report_dir + \
                     " -y "              + \
                     " 2>&1 | tee " + runPipelineLogFile

        # Run the pipeline waiting for return
        # and piping output through
        print("=========== Processing " + fov_name + " ===========")
        subprocess.run(                        \
          commandStr, shell=True, check=True,  \
          stderr=sys.stderr, stdout=sys.stdout \
        )

```
Scripts like this would change depending on the format chosen for the target database. In our case, the naming scheme of the FOVs is used across multiple datasets allowing the script to be reused. Placing the above in a wrapper.py script it could be used like:

`./wrapper 0 100 /path/to/dataset/ baseNameOfDataSet`

with `/path/to/dataset` containing folders from `F000` to `F100`. A lot of what this script does is formatting parameters specific to the naming conventions used by a particular data set.