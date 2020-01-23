This page shows an example run through of a data set presented in the corresponding paper **TODO LINK**; this page provides the data and scripts necessary to produce the following image. **TODO insert figure**. This data set is one field of view in a ninety nine field of view data set.

# 1 Getting the pipeline 

First ensure your system meets the requirements to run the ExSeq pipeline [here](https://github.com/dgoodwin208/ExSeqProcessing/wiki/System-Requirements) . You can acquire the pipeline using `git` in a terminal by doing:

`git clone https://github.com/dgoodwin208/ExSeqProcessing.git` 

Alternatively you can download a ZIP archive of the repository [here](https://github.com/dgoodwin208/ExSeqProcessing/archive/master.zip). If downloading via ZIP direct link it will need to be extracted with: `unzip master.zip`. 

Acquiring the in either manner code will create an `ExSeqProcessing` directory containing the pipeline and associate scripts necessary to run it. 

# 2 Acquiring the Data Set

## Download

The example data set is provided here **TODO ()[link]**. Alternatively a direct link is available at **TODO LINK**. This link can be used with command line utilities such as `wget` or `curl`

For example:
```
wget LINK
curl LINK visualCortexFOV37.tar.gz
```
## Extraction

The data was compressed using the common utilities `tar` and `gzip`. To extract do: `tar xvzf visualCortexFOV37.tar.gz`. This will create a `F037` directory containing images from the example field of  view. Also included in this directory is a parameter file pre-configured for this data set as well as some additional scripts specific to this data set for generating the above figure.

# 3 Run the pipeline

Before running the pipeline, it is necessary to copy the included `loadParameters.m` file to the `ExSeqProcessing` folder like so:

`cp /path/to/F037/loadParameters.m /path/to/ExSeqProcessing/`
 
Then the pipeline can be then be run from the  `ExSeqProcessing` folder by just specifying the data folder like so:

`./runPipeline.sh -I /path/to/F037/0_raw/ -O /path/to/F037/ -L /path/to/F037/logs/ -i /path/to/F037/logs/imgs/` 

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

Also provided in the data archive are the scripts that were used to generate the figure shown above. To run them, first copy the provided `.m` and `.sh` files from the data directory into `ExSeqProcessing` and then run:
`genFigureOnExampleDataSet.sh /path/to/exampleDataSet/`

This requires that the pipeline has already been run and all output files have been generated.  This will create 6 image files in the data set directory 5 for each gene in the output images as well as a maximum intensity projection of these. 

