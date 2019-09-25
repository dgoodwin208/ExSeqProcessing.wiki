The ExSequence pipeline consists of the following stages:

| # | Stage | Desciption |
| :-- |:------------- | :-----|
|1. |[Setup Cluster](https://github.com/dgoodwin208/ExSeqProcessing/wiki/1-Setup-Cluster) | prepares for running MATLAB parallel processing.|
| 2. | [Color Correction](https://github.com/dgoodwin208/ExSeqProcessing/wiki/2-Color-Correction) | does downsampling and tries to normalize across color channels. |
| 3. | [Normalization](https://github.com/dgoodwin208/ExSeqProcessing/wiki/3-Normalization) | does some normalization within rounds. |
| 4. | [Registration](https://github.com/dgoodwin208/ExSeqProcessing/wiki/4-Registration) | registers rounds to a reference round |
| 5. | [Punta Extraction](https://github.com/dgoodwin208/ExSeqProcessing/wiki/5-Puncta-Extraction) | tries to find puncta in the normalized and combined images. |
| 6. | [Base Calling](https://github.com/dgoodwin208/ExSeqProcessing/wiki/6-Base-Calling) | uses a ground truth dictionary, a list of expected types of puncta, to reduce the number of found puncta in the previous step. Additionally, this step labels the extracted puncta. |