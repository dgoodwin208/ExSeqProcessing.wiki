The color correction stage downsamples and color corrects the input images. It is important to note that this stage requires exactly 4 color channels in the input. In the input directory, the downsampled files will be created with 
* `-downsample` 

added between the file based name and the round number string. 

The downsampled files are then further used in color correction. In the color correction folder, each round will have the shifted images created with names determined by the parameter:

* `params.SHIFT_CHAN_STRS`  (in the [parameters file](https://github.com/dgoodwin208/ExSeqProcessing/wiki/Parameters)). 

The first channel will be a symlink directing to the file with the same name in the input folder. Additionally a file `colorcals.mat` will be created for each round which contains a `chan_offsets`, 4x3 matrix with the shifts for the round. 

 