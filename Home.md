Welcome to the ExSeqProcessing wiki!

Usage: ./runPipeline.sh [OPTIONS]
  -N    # of rounds; 'auto' means # is calculated from files.
  -b    file basename
  -c    channel names; ex. 'chn01','ch02corr'
  -d    deconvolution image directory
  -n    normalization image directory
  -r    registration image directory
  -p    puncta extraction directory
  -t    transcript information directory
  -R    registration MATLAB directory
  -V    vlfeat lib directory
  -I    Raj lab image tools MATLAB directory
  -L    log directory
  -s    skip stages;  profile-check,normalization,registration,calc-descriptors,register-with-descriptors,puncta-extraction,transcripts
  -y    continue interactive questions
  -h    print help


For example, we have a directory including deconvolution images as follows.

/mp/nas1/share/ExSEQ/ExSeqSlice/input

We prepare a deconvolution that is needed to run a script.

$ ln -s /mp/nas1/share/ExSEQ/ExSeqSlice/input 1_deconvolution

ex 1)

$ ./runPipeline.sh -N auto -b sa0916slicedncv -c "'chan1','chan2','chan3','chan4'"

We set automatically # or rounds from files in deconvolution directory, set file basename (project name) to 'sa0916slicedncv', and set channel names to 'chan1','chan2','chan3','chan4', each of which has to be enclosed with single quotation marks.

ex 2)

$ ./runPipeline.sh -N auto -b sa0916slicedncv -c "'chan1','chan2','chan3','chan4'" -s 'profile-check,normalization,registration,puncta-extraction'

In addition to ex 1) parameters, we set to skip stages of 'profile-check,normalization,registration,puncta-extraction' which means that a script only runs transcripts stage.

ex 3)
$ ./runPipeline.sh -R ../Registration

We can set 'Registration' base directory including MATLAB directory.