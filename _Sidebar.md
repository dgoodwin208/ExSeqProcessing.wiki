
### [Home](https://github.com/dgoodwin208/ExSeqProcessing/wiki)
Page for describing in general terms what the pipeline does, features, links to literature etc.
## Documentation
### Quick Start (link to page)
Very terse page showing a simple example. Just show setting directories, file base name, input type and then running the pipeline. 
### System Requirements (link to page)
Could estimate requirements based off of input data size perhaps + linux, bash, Matlab, python
### Input Data Preparation (link to page)
Page describing the directory structure requirements, how the files should be named, customising channel strings, morphology round etc.
### Stages
Pages for each stage describing input / output and what the stage does and why. 
(link to page for each; alternatively 1 page linked on Stages with below being links to sections on that page)
* 1 Setup Cluster 
* 2 Color Correction
* 3 Normalisation
* 4 Registration
* 5 Puncta Extraction
* 6 Base Calling
### Parameters (link to page)
Example loadParameters.m perhaps expanding comments. Will note what each parameter does, when to change them for out of memory etc.
### runPipeline Options (link to page)
Expanded --help option essentially noting what the parameters do, which loadParamters line they effect etc.
### Miscellaneous
* Performance Profile (link to page)
Description of how to use the pipeline run with -P parameter, example plots etc.
* Example Batching (link to page)
Example python script to show how can wrap runPipeline to allow for multiple FOVs or datasets to be run consecutively. 
* Summary Reporting (link to page) / Analysis (link to page)
All of above would be bullet points but thought each folder with useful scripts in the repository would have its own page with example usages and descriptions for the files under the given directory. Unsure on this as haven't used anything under these directories directly myself (i.e not through runPipeline) apart from tests/perf-profile/summarize-stat-logs.sh. Should any of these have a separate page?
* Troubleshooting (link to page)
Where to find error logs, how to rerun a stage etc.