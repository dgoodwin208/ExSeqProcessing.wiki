This page shows an example run through of a data set presented in the corresponding paper **TODO LINK**; this page provides the data and scripts necessary to produce the following image. 

<p align="center">
[[images/ExampleDataSetResult.png]]
</p>

This data set is one field of view in a ninety nine field of view data set.

# 1 Getting the pipeline 

First ensure your system meets the requirements to run the ExSeq pipeline [here](https://github.com/dgoodwin208/ExSeqProcessing/wiki/System-Requirements). Beyond these requirements, you will also need approximately 200GB of storage space; the data set archive is 11.4GB which, extracted uses 31GB and, after running the pipeline, it will grow to 160GB. You can acquire the pipeline using `git` in a terminal by doing:

`git clone https://github.com/dgoodwin208/ExSeqProcessing.git` 

Alternatively you can download a ZIP archive of the repository [here](https://github.com/dgoodwin208/ExSeqProcessing/archive/master.zip). If downloading via ZIP direct link it will need to be extracted with: `unzip master.zip`. 

Acquiring the in either manner code will create an `ExSeqProcessing` directory containing the pipeline and associated scripts necessary to run it. **TODO palnning on merging to master need to remove this after** Currently, the latest code is in the `fixstars-dev` branch. To get this branch `cd` into the `ExSeqProcessing` directory and run `git checkout fixstars-dev`.

# 2 Acquiring the Data Set

## Download

The example data set is provided on Google Drive [here](https://drive.google.com/uc?id=1-vnxKfEnQ-TeqQiaQFsWwWEEQsdS68Ky). If you need to download this file via the command line it is easy to do so using the Python tool [gdown](https://pypi.org/project/gdown/). Assuming Python is available on your system you can run:

```
pip install gdown
gdown https://drive.google.com/uc?id=1-vnxKfEnQ-TeqQiaQFsWwWEEQsdS68Ky
```

Additionally a pre-configured parameters file for this dataset is available here **TODO link**. Download this file and place it in the `ExSeqProcessing` folder created in the previous step. 

## Extraction

The data was compressed using the common utilities `tar` and `gzip`. To extract do: `tar xvzf exampleDataSetVisualCortex.tar.gz`. This will create a `F037` directory containing images from the example field of  view. 

# 3 Run the pipeline

The pipeline can be then be run from the  `ExSeqProcessing` folder. Parameters to the pipeline are loaded from a [parameters](https://github.com/dgoodwin208/ExSeqProcessing/wiki/Parameters) file in the directory. Provided in the repository is a template parameters file `loadParameters.m.template` with parameters pre-configured for this data set. First copy the template file to be the one used by the pipeline like so: `cp loadParameters.m.template loadParameters.m`. This file has everything set except the the path to the data set specific to your system so the pipeline must be run with extra parameters like so: 

```
./runPipeline.sh  -I /mp/nas2/robert/F037/0_raw -O /mp/nas2/robert/F037 -b exseqvc1rep1-F037 -L /mp/nas2/robert/F037/logs -i /mp/nas2/robert/F037/logs/imgs` 
```
Replace the path `/mp/nas2/robert/` above with the location of the folder containing the extracted data set `F037`.
 
This will cause the pipeline to output a similar message to:

```
#########################################################################
Parameters
  Running on host        :  mackerel
  # of rounds            :  5
  file basename          :  exseqvc1rep1-F037
  reference round        :  5
  channels               :  'ch00','ch01','ch02','ch03'
  use GPU_CUDA           :  false
  input image ext        :  h5

Stages
                         :  setup-cluster
                         :  color-correction
                         :  normalization
                         :  registration
                         :  puncta-extraction
                         :  base-calling

Directories
  input images           :  /mp/nas2/robert/F037/0_raw/
  deconvolution images   :  /mp/nas2/robert/F037/1_deconvolution
  color correction images:  /mp/nas2/robert/F037/2_color-correction
  normalization images   :  /mp/nas2/robert/F037/3_normalization
  registration images    :  /mp/nas2/robert/F037/4_registration
  puncta                 :  /mp/nas2/robert/F037/5_puncta-extraction
  base calling           :  /mp/nas2/robert/F037/6_base-calling

  Temporal storage       :  

  Reporting              :  /mp/nas2/robert/F037/logs/imgs
  Log                    :  /mp/nas2/robert/F037/logs

Additional parameter changes

#########################################################################
OK? (y/n)
```

Confirm that the paths are correct and then respond with `y` to run the pipeline. Processing time varies depending on the hardware used but, if you have one or more NVIDIA GPUs available you can enable GPU processing using the option `-A GPU_CUDA`. If you use this option you must also specify `-T /tmp/dir` as a location to store temporary files. This lowers computation time but is not necessary to complete running the pipeline. As the processing proceeds, what stage is currently processing and other stage output information will be displayed. It is important to note that the script can be stopped and on subsequent runs will not redo completed stages if the output files for that stage exist. Also, any error and more detailed logs will be stored in `/path/to/F037/logs`. If the run finished without errors, a message similar to the following will be displayed at the end of the output:

```
=========================================================================
Stage summary
-------------
setup-cluster        : DONE     (hh:mm:ss)
color-correction     : DONE     (hh:mm:ss)
normalization        : DONE     (hh:mm:ss)
registration         : DONE     (hh:mm:ss)
puncta-extraction    : DONE     (hh:mm:ss)
base-calling         : DONE     (hh:mm:ss)
------------------------------------------
total                : SUCCESS  (hh:mm:ss)

=========================================================================
Pipeline finished
```

This output shows the status as well as the time taken by each stage.  If the pipeline successfully finished a `6_base-calling/exseqvc1rep1-F037_results.mat` file will be generated in the data set directory. 

# 4 Figure Creation

Additionally scripts that were used to generate the figure shown above specific to this dataset are available here **TODO Link**. To run them, first copy the provided `.m` and `.sh` into `ExSeqProcessing` and then run:
`genFigureOnExampleDataSet.sh /path/to/F037/`

This requires that the pipeline has already been run and all output files have been generated.  This will create 6 image files in the data set directory 5 for each gene in the output images as well as a maximum intensity projection of these. 

