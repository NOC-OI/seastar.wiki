Here we guide you through the basic process of getting SeaSTAR set up and running to analyse data either on a continual basis (e.g. while on a research cruise or while data is being collected from a mooring), or after a deployment when you might want to re-process an entire dataset in one go, or package it for upload to EcoTaxa for annotation.

## 1. Process-as-you-go

SeaStar can be used during research cruises to process IFCB data as you go. Ideally, images, blobs and features can be extracted roughly every hour to populate an IFCB Dashboard.

The IFCB data will regularly copied over from the instrument to the ship's server and the backup laptop. You will need to know the path to one of those directories and have write privileges so that you can save the extracted images, blobs and features.

Example command line usage for feature extraction:

`seastar ifcb_v4_features -i ifcbdatadir/*.hdr -o outputdir/`

where `ifcbdatadir` is the directory where the IFCB data is saved, and `outputdir` is the directory where the extracted images, blobs and features shoudl be saved. These can both be the same directory.

While at sea, you should avoid re-extracting features for the whole dataset each time you run the feature extraction pipeline, as it will waste time and compute resources. In the ideal case, you will only extract features for those samples that have not been analysed yet. This functionality has been incorporated into a shell script (**ADD name of shell script here**)

## 2. Full dataset processing

## 3. Ecotaxa packaging
