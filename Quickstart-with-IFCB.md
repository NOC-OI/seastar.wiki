Here we guide you through the basic process of getting SeaSTAR set up and running to analyse data either on a continual basis (e.g. while on a research cruise or while data is being collected from a mooring), or after a deployment when you might want to re-process an entire dataset in one go, or package it for upload to EcoTaxa for annotation.

## 1. Process-as-you-go

SeaStar can be used during research cruises to process IFCB data as you go. Ideally, images, blobs and features can be extracted roughly every hour to populate an IFCB Dashboard.

The IFCB data should be regularly copied over from the instrument to the ship's server and the backup laptop. You will need to know the path to one of those directories and have write privileges so that you can save the extracted images, blobs and features.

Example command line usage for feature extraction:

`seastar ifcb_v4_features -i ifcbdatadir/*.hdr -o outputdir/`

where `ifcbdatadir` is the directory where the IFCB data is saved, and `outputdir` is the directory where the extracted features will be saved. These can both be the same directory.

Assuming you have some IFCB data in a folder structure along the lines of:

```
2025/
  D20250810/
    D20250810T164958_IFCB225.adc
    D20250810T164958_IFCB225.hdr
    D20250810T164958_IFCB225.roi
    D20250810T171346_IFCB225.adc
    D20250810T171346_IFCB225.hdr
    D20250810T171346_IFCB225.roi
    D20250810T173732_IFCB225.adc
blobs/
features/
  D20250810/
```

...you can extract features with a command like so:
```
$ seastar ifcb_v4_features -i 2025/D20250810/*.hdr -o features/D20250810/
```

While at sea, you should avoid re-extracting features for the whole dataset each time you run the feature extraction pipeline, as it will waste time and compute resources. In the ideal case, you will only extract features for those samples that have not been analysed yet. This functionality has been incorporated into a shell script (**ADD name of shell script here**)

## 2. Full dataset processing

At times you may find it necessary to process an entire dataset all in one go. In that case, the process is the same as above, **but need to override the check for existing features files**

## 3. EcoTaxa packaging

For creating EcoTaxa .zip uploads (including images and TSV tables, with complete metadata), use a command such as the following:
```
$ seastar ifcb_to_ecotaxa -i raw/D20250810/*.hdr ./metadata/A16N_metadata_filtered.csv --operator "Sample Operator" --qcdby "Sample Supervisor" --project "Sample Project" --nonull --ship "Sample Ship" --depth 5 -o
```
NB: Many of these fields are optional (such as --operator). Run the command "seastar ifcb_to_ecotaxa --help" to see a breakdown of all options.

