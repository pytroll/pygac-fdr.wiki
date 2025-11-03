# Installation

## Install UV

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
for more information, have a look at https://docs.astral.sh/uv/getting-started/installation/

## Create the project directory

```bash
uv init lac_processing
cd lac_processing
```
## OpenMP

For best performance, make sure openmp is installed on the host.

## Installing the dependencies

```bash
uv venv --python 3.13
source .venv/bin/activate
uv add -r requirements.in
```
where `requirements.in` contains:
```
pyresample
satpy @ git+https://github.com/mraspaud/satpy@add_swathdef_resolution
georeferencer
pyorbital
pygac @ git+https://github.com/NPL-EO/pygac@combined_uncertainties
pygac-fdr @ git+https://github.com/nilssonjacob/pygac-fdr@main
```

# Preparations

## Generate the reference image

Use the script here to generate the reference image (8 is a good month to start with):
https://raw.githubusercontent.com/pytroll/georeferencer/129aba55f2df78707d7fdde65993856733a0b7f1/bin/create_reference_image_by_month.py

## Generate the digital elevation model (if orthocorrection is to be performed)
Note: Change paths to what you see fit. In this example `~/Downloads/copernicus` and `~/Downloads/copernicus_resampled_250m` are used. It will also require about 65gb of disk space to download all the parts needed to create the image, this step will take a long time. The image itself will be around 9gb. In order to avoid the large download to disk, the data could be streamed directly to the second function. It will of course require modification of the code.

To download all tiles:
```
aws s3 sync --no-sign-request s3://copernicus-dem-90m ~/Downloads/copernicus/   --exclude "*" --include "*.tif" --exclude "*/PREVIEW/*" --exclude "*/AUXFILES/*"
``` 
Warp all tiles:
```
#!/bin/bash

INPUT_DIR=~/Downloads/copernicus
OUTPUT_DIR=~/Downloads/copernicus_resampled_250m
mkdir -p "$OUTPUT_DIR"

find "$INPUT_DIR" -type f -name "*.tif" | while read -r input_file; do
    rel_path="${input_file#$INPUT_DIR/}"
    output_file="$OUTPUT_DIR/$rel_path"
    mkdir -p "$(dirname "$output_file")"

    echo "Resampling: $input_file → $output_file"

    gdalwarp -tr 0.00225 0.00225 -r cubic -co COMPRESS=DEFLATE -co TILED=YES "$input_file" "$output_file"

    if [ $? -eq 0 ]; then
        echo "Success, deleting original: $input_file"
        rm "$input_file"
    else
        echo "Failed to resample: $input_file"
    fi
done
```
To put the tiles together to create one image:
```
find ~/Downloads/copernicus_resampled_250m -name "*.tif" > file_list.txt && gdalbuildvrt -input_file_list file_list.txt merged_250m.vrt && gdalwarp merged_250m.vrt final_250m_merged.tif   -tr 0.00225 0.00225 -r average   -co COMPRESS=DEFLATE -co PREDICTOR=3 -co ZLEVEL=9   -co TILED=YES -co BIGTIFF=YES   -ot Float32 -dstnodata -999
```

## TLE data

Make sure you have downloaded the tle data for the satellites you want to process. TLE data has been assembled here: https://github.com/pytroll/pygac/wiki/Gapfilled-TLE-files-for-(A)VHRR-satellites

## Filename for input data

At the moment, the input l1b files are expected to have a format like:
`{creation_site:3s}.{transfer_mode:4s}.{platform_id:2s}.D{start_time:%y%j.S%H%M}.E{end_time:%H%M}.B{orbit_number:05d}{end_orbit_last_digits:02d}.{station:2s}`
eg: 
`BRN.HRPT.ND.D95152.S1730.E1715.B2102323.UB`

# Running on data

## Pygac FDR Run

Make sure the running environment is activated. If in isn’t:
```bash
source .venv/bin/activate
```
Then to run:
```bash
pygac-fdr-run --cfg pygac-fdr.yaml /path/to/level/1b/data/* --georef geo_reference_200408.tif --log-all --verbose
```

Example of pygac-fdr config:
```yaml
controls:
    debug: False
    reader_kwargs:
        tle_dir: /path/to/pygac/gapfilled_tles
        tle_name: TLE_%(satname)s.txt
        tle_thresh: 7
        compute_lonlats_from_tles: true
        adjust_clock_drift: false
        dem: /path/to/dem_file
        compute_uncertainties: true

    pytroll_chunk_size: 1024
output:
    output_dir: /path/to/avhrr_lac/output/
    fname_fmt: AVHRR-LAC_FDR_{processing_level}_{platform}_{start_time}_{end_time}_{processing_mode}_{disposition_mode}_{creation_time}_{version_int:04d}.nc
global_attrs:
    Conventions: CF-1.12, ACDD-1.3
    product_type: AVH_L1C_1P
    history: AVHRR on NOAA and Metop satellites, FDR4AVHRR reprocessing 2025
    institution: University of Bern
    title: AVHRR 1km Level 1C product
    source: satellite observations
    platform: NOAA POD, NOAA KLMNN', Metop
    instrument: AVHRR
    processing_level: 1C
    processor: pygac-fdr
    temporal: orbital
    product_version: 1.00
    reference_document: FDR4AVHRR product - ATBD (deliverable 3c)
    references: >-
        ESA AVHRR L1B/L1C Local Area Coverage Imagery, https://earth.esa.int/eogateway/catalog/avhrr-level-1b-1c-local-area-coverage-imagery

        NOAA POD & KLM user guides, https://github.com/pytroll/pygac/wiki/Reference-material

        Devasthale, A., M. Raspaud, C. Schlundt, T. Hanschmann, S. Finkensieper, A. Dybbroe, S. Hornquist,
        N. Hakansson, M. Stengel and K-G. Karlsson. "PyGAC: An open-source, community-driven Python interface to
        preprocess nearly 40-year AVHRR Global Area Coverage (GAC) data record",
        GSICS Quarterly Newsletter, Vol. 11, No. 2 (Sept. 2017): 3-5. DOI: 10.7289/V5R78CFR.

        Heidinger, A. K., W. C. Straka, C. C. Molling, J. T. Sullivan, and X. Q. Wu, Deriving an inter-sensor
        consistent calibration for the AVHRR solar reflectance data record, International Journal of Remote Sensing,
        Vol. 31, No. 24, pp. 6493-6517, 2010.

        Khlopenkov, K.V., A.P. Trishchenko, and Yi Luo. ‘Achieving Subpixel Georeferencing Accuracy in the Canadian AVHRR Processing System’. IEEE Transactions on Geoscience and Remote Sensing 48, No. 4 (April 2010): 2150–61. https://doi.org/10.1109/TGRS.2009.2034974.
    project: ESA FDR4AVHRR
    identifier_product_doi: 10.57780/esa-99a6aae
    identifier_product_doi_authority: https://doi.org
    contact: eohelp@esa.int
    creator_name: Stefan Wunderle
    creator_email: stefan.wunderle@unibe.ch
    creator_url: https://www.geography.unibe.ch/remotesensing
    publisher_name: ESA - European Space Agency
    publisher_email: eohelp@esa.int
    publisher_url: https://www.esa.int
    licence: ESA data policy, https://earth.esa.int/eogateway/documents/20142/1564626/Terms-and-Conditions-for-the-use-of-ESA-Data.pdf
    summary: Calibrated and geocoded AVHRR 1km data (reflectance, brightness temperature) with uncertainty on processing level 1C
    keywords: instruments, passive remote sensing, AVHRR
    keywords_vocabulary: NASA Global Change Master Directory Science Keywords, Version 21.0, https://gcmd.earthdata.nasa.gov/KeywordViewer/
    comment: Developed in cooperation with SMHI and NPL
gac_header_attrs:
    title: Raw LAC Header
    references: >-
        NOAA POD & KLM user guides, https://www1.ncdc.noaa.gov/pub/data/satellite/publications/podguides/
netcdf:
    engine: netcdf4
    encoding:
        qual_flags:
            'dtype': 'int16'
            '_FillValue': -32767
            'zlib': True
            'complevel': 4
        random_uncertainty:
            'dtype': 'uint16'
            'scale_factor': 0.0001
            '_FillValue': 65535
            'zlib': True
            'complevel': 4
        systematic_uncertainty:
            'dtype': 'uint16'
            'scale_factor': 0.0001
            '_FillValue':  65535
            'zlib': True
            'complevel': 4
```

# Known issues
