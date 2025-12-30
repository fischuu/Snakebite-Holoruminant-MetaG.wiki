Like any pipeline, also this one here barely ever runs from start to end without adjusting parameters, resources etc.

We collect here common reasons, why certain rules fail to help users tuning their settings.

# read_annotate

## read_annotate__phyloflash__run

### Too less memory allocated
Phyloflash is a rather memory consuming tool and we have observed that the default ram allocation of 160Gb (or even 320Gb) is not always sufficient. While applying it to annotate one project with about 40 mio reads of metaT soil data per sample (which is relatively small), we had to increase the memory to 700Gb. 

In the log-files located at `results/read_annotate/phyloflash/log` was indicated that phyloflash couldn't request the memory.

# General problems while running the pipeline

## Resource allocation values are not used in slurm submission 

This happened to me, when I forgot to change the executor from generic to slurm. So, the first check should be to see if in the profile the correct executor is provided.
