Here we guide you through the basic process of getting SeaSTAR set up and running to analyse data either on a continual basis (e.g. while on a research cruise or while data is being collected from a mooring), or after a deployment when you might want to re-process an entire dataset in one go, or package it for upload to EcoTaxa for annotation.

## A note on updating

SeaSTAR frequently updates, and you should ensure it is updated when starting a new piece of work: `pip install --upgrade seastartool`

## Process-as-you-go

SeaSTAR can be used during research cruises to process IFCB data as you go. Ideally, images, blobs and features can be extracted roughly every hour to populate an IFCB Dashboard.

The IFCB data should be regularly copied over from the instrument to the ship's server and the backup laptop. You will need to know the path to one of those directories and have write privileges so that you can save the extracted images, blobs and features.

Example command line usage for feature extraction:

`seastar ifcb_v4_features -i ifcbdatadir/*.hdr -o outputdir/`

where `ifcbdatadir` is the directory where the IFCB data is saved, and `outputdir` is the directory where the extracted features will be saved. These can both be the same directory.

### Worked example

Assuming you have some IFCB data in a folder structure along the lines of:

```
ifcb_sn225_jc282_rebels2/
  2025/
    D20250810/
      D20250810T164958_IFCB225.adc
      D20250810T164958_IFCB225.hdr
      D20250810T164958_IFCB225.roi
      D20250810T171346_IFCB225.adc
      D20250810T171346_IFCB225.hdr
      D20250810T171346_IFCB225.roi
      D20250810T173732_IFCB225.adc
      ...etc...
  blobs/
  features/
    D20250810/
      D20250810T164958_IFCB225_features_v4.csv
      D20250810T171346_IFCB225_features_v4.csv
      ...etc...
```

...you can extract features with a command like so:
`seastar ifcb_v4_features -i ifcb_sn225_jc282_rebels2/2025/D20250810/*.hdr -o ifcb_sn225_jc282_rebels2/features/D20250810/`

While at sea, you should avoid re-extracting features for the whole dataset each time you run the feature extraction pipeline, as it will waste time and compute resources. In the ideal case, you will only extract features for those samples that have not been analysed yet. This functionality has been incorporated into a shell script [extract_all_features.sh](https://github.com/NOC-OI/seastar/blob/main/examples/extract_all_features.sh).

Use the shell script as so: `extract_all_features.sh ifcb_sn225_jc282_rebels2/`. This will process all days in all years, skipping any that have already been done. It will deposit feature files next to their corresponding ROI files, which is similar behaviour to the MATLAB code provided by the Sosik lab.

## EcoTaxa packaging

For creating EcoTaxa .zip uploads (including images and TSV tables, with complete metadata), use a command such as the following:

`seastar ifcb_to_ecotaxa -i <input_files> --operator <operator_name> --nonull --ship <ship_name> --depth <depth_in_metres> -o <output_zip_file>`

A filled example for the data structure above would be:

`seastar ifcb_to_ecotaxa -i ifcb_sn225_jc282_rebels2/2025/D20250810/*.hdr --operator "Sample Operator" --qcdby "Sample Supervisor" --project "Sample Project" --nonull --ship "Sample Ship" --depth 5 -o ifcb_sn225_jc282_rebels2/ecotaxa_upload_D20250810.zip`

*NB:* Many of these fields are optional (such as --operator). Run the command `seastar ifcb_to_ecotaxa --help` to see a breakdown of all options. Some features are switches rather than input data (e.g. --nonull skips zero-feature ROIs).

### Building a table with metadata

If you wish to include GPS or extra data in your EcoTaxa table, use a CSV file similar to below:

```csv
filename,lat,long,salinity,temperature
D20230313T132115_IFCB138,-0.607970833333333,-24.999714,35.2883,28.28
D20230313T134455_IFCB138,-0.546117166666667,-25.0007718333333,35.1289,28.2625
D20230313T140834_IFCB138,-0.4840645,-24.9993855,35.5058,28.2551
D20230313T143214_IFCB138,-0.421540166666667,-25.0002675,35.6497,28.1912
D20230313T145316_IFCB138,-0.3675785,-24.9998725,35.7224,28.1706
```

Specify this CSV file as another input file (after `-i`). As an example the command might look like:

`seastar ifcb_to_ecotaxa -i ifcb_sn225_jc282_rebels2/shipboard_metadata.csv ifcb_sn225_jc282_rebels2/2025/D20250810/*.hdr --operator "Sample Operator" --qcdby "Sample Supervisor" --project "Sample Project" --nonull --ship "Sample Ship" --depth 5 -o ifcb_sn225_jc282_rebels2/ecotaxa_upload_D20250810.zip`

*NB:* SeaSTAR can accept various column names and will automatically correct them to the correct EcoTaxa column

| EcoTaxa column | Matched names |
| -- | -- |
| sample_id | bin, filename |
| sample_lat | lat, latitude |
| sample_long | long, lon, longitude |
| sample_depth_min | depth_min |
| sample_depth_max | depth_max |

### Building a table with metadata and feature files

You need to explicitly specify the *_features_v4.csv files as inputs too in order to have calculated features joined into the EcoTaxa table.

In the example from earlier:

`seastar ifcb_to_ecotaxa -i <input_files> --operator <operator_name> --nonull --ship <ship_name> --depth <depth_in_metres> -o <output_zip_file>`

We need to add further data to the `<input_files>` parameter. An example, with metadata too would look like:

`seastar ifcb_to_ecotaxa -i ifcb_sn225_jc282_rebels2/shipboard_metadata.csv ifcb_sn225_jc282_rebels2/2025/D20250810/*.hdr ifcb_sn225_jc282_rebels2/features/D20250810/*_features_v4.csv --operator "Sample Operator" --qcdby "Sample Supervisor" --project "Sample Project" --nonull --ship "Sample Ship" --depth 5 -o ifcb_sn225_jc282_rebels2/ecotaxa_upload_D20250810.zip`

## Notes on how SeaSTAR works

Every time you run a SeaSTAR command, it is entirely re-generating the output file specified. Incremental additions are intentionally not a feature due to the performance degradation resulting from read-write operations on a single TSV. Joining everything in one command lets SeaSTAR optimise the input data for improved performance.

