# Microstructure-Informed Connectomics database (MICs).  

> bioRxiv pre-print: [An Open MRI Dataset for Multiscale Neuroscience](https://www.biorxiv.org/content/10.1101/2021.08.04.454795v1)  

## MICs | `DICOMS`  
Source data as copied from the scanner: `/host/fladgate/local_raid/prismaScans/MICA-MTL`  

## MICs | `BIDS`  
Current physical location: `/data_/mica3/BIDS_MIC/rawdata`  

### Organization
[[images/bids_mic.png ]]

| Directory     | Content                                 |
|---------------|-----------------------------------------|
| `derivatives` | Files processed with [micapipe](https://micapipe.readthedocs.io/en/latest/) |
| `rawdata`     | Database in [BIDS](https://bids.neuroimaging.io) 1.5.1 format           |.

## MICs | `rawdata`  
Our database is organized following the Brain Imaging Data Structure (BIDS) specifications. We validate our neuroimaging and behavioural data using the BIDS validator v1.5.1.   

## MICs | `derivatives`  
This directory contains all the processed files and outputs per subject generated with our custom pipeline (micapipe). Inside each subject directory on `BIDS_MIC/derivatives/sub-<id>` you will see the session directory (e.g `ses-01`). The description of the directories and files is below.  

### MICs and *micapipe*  
> For further information regarding the output organization and how to run *micapipe* see [micapipe ReadTheDocs](https://micapipe.readthedocs.io/en/latest/).  

> More details about processing the [MICs dataset](https://micapipe.readthedocs.io/en/latest/pages/04.databases/index.html#microstructure-informed-connectomics-mics)
