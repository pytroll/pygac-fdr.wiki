# CCN1

## Installation

### Install UV

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
for more information, have a look at https://docs.astral.sh/uv/getting-started/installation/

### Create the project directory

```bash
uv init lac_processing
cd lac_processing
```
### OpenMP

For best performance, make sure openmp is installed on the host.

### Installing the dependencies

```bash
uv venv --python 3.13
source .venv/bin/activate
uv add -r requirements.in
```
where `requirements.in` contains:
```
pyresample
satpy @ git+https://github.com/mraspaud/satpy@fdr4avhrr
georeferencer
pyorbital
pygac @ git+https://github.com/mraspaud/pygac@fdr4avhrr
pygac-fdr @ git+https://github.com/mraspaud/pygac-fdr@fdr4avhrr
```

## Preparations

### Generate the reference image

Use the script here to generate the reference image (8 is a good month to start with):
https://raw.githubusercontent.com/pytroll/georeferencer/129aba55f2df78707d7fdde65993856733a0b7f1/bin/create_reference_image_by_month.py

### Generate the digital elevation model (if orthocorrection is to be performed)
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

### TLE data

Make sure you have downloaded the tle data for the satellites you want to process. TLE data has been assembled here: https://github.com/pytroll/pygac/wiki/Gapfilled-TLE-files-for-(A)VHRR-satellites

### Filename for input data

At the moment, the input l1b files are expected to have a format like:
`{creation_site:3s}.{transfer_mode:4s}.{platform_id:2s}.D{start_time:%y%j.S%H%M}.E{end_time:%H%M}.B{orbit_number:05d}{end_orbit_last_digits:02d}.{station:2s}`
eg: 
`BRN.HRPT.ND.D95152.S1730.E1715.B2102323.UB`

## Running on data

### Pygac FDR Run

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
    institution: Example company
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
    creator_name: My Name
    creator_email: my.name@example.com
    creator_url: https://example.com/avhrr
    publisher_name: ESA - European Space Agency
    publisher_email: eohelp@esa.int
    publisher_url: https://www.esa.int
    licence: ESA data policy, https://earth.esa.int/eogateway/documents/20142/1564626/Terms-and-Conditions-for-the-use-of-ESA-Data.pdf
    summary: Calibrated and geocoded AVHRR 1km data (reflectance, brightness temperature) with uncertainty on processing level 1C
    keywords: instruments, passive remote sensing, AVHRR
    keywords_vocabulary: NASA Global Change Master Directory Science Keywords, Version 21.0, https://gcmd.earthdata.nasa.gov/KeywordViewer/
    comment: Developed in cooperation with Partner 1 and Partner 2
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

# CCN2

Follow the instructions for CCN1 to process LAC and FRAC data, with the following exceptions.

# Software versions

The latest versions are here:
```
pyresample
satpy @ git+https://github.com/mraspaud/satpy@add_swathdef_resolution
georeferencer @ git+https://github.com/mraspaud/georeferencer@shoreline-georeferencing
pyorbital @ git+https://github.com/mraspaud/pyorbital@yaw-fixes
pygac @ git+https://github.com/mraspaud/pygac@combined_uncertainties
pygac-fdr @ git+https://github.com/mraspaud/pygac-fdr@fdr4avhrr-release
```

# Configuring a pygac run

Three settings an operator is likely to need for a reprocessing campaign: the per-platform
scan angle, the resampling chunk size, and which quality flags mark a scanline unusable. Each
is set in a different place, and one of them has a trap in it.

## Per-platform scan angle

The half-swath angle each platform is navigated **and fitted** with is taken, in order, from

1. a `[scan_angles]` section of the pygac configuration file,
2. the built-in `MAX_SCAN_ANGLES` table in `pygac.reader`,
3. the nominal 55.37°, which is `0.05409868099 × 1023.5` — the outermost sample centre of a
   2048-sample scan, from Appendix J of the NOAA KLM User's Guide.

To retune a platform, name it in the file `PYGAC_CONFIG_FILE` points at. No code change is
needed:

```ini
[scan_angles]
noaa16 = 55.25
metopa = 55.245
```

The same value reaches both the navigation and the attitude fit, and they must agree. Fitting
against one swath while navigating with another leaves an across-track tilt that grows toward
the swath edge — that was a real defect in pygac, where NOAA-16's fit used 55.25° while its
navigation used 55.37°.

### Angles measured from imagery

Each pass is navigated at three scan angles, the across-track tilt of the double difference
against GSHHG is fitted against angle, and the angle at which that tilt crosses zero is the
answer. Sweeping is what makes these trustworthy: an earlier round measured one tilt per pass
and divided by an assumed sensitivity of 13.64 px/degree, a figure taken when the fit had four
free parameters and could absorb about a quarter of any scan-angle error into roll. With the
pitch now held, the measured sensitivity is 12 to 16 px/degree, so every angle derived through
the old constant was overstated by roughly 15%.

```ini
[scan_angles]
noaa6  = 55.508
noaa7  = 55.270
noaa8  = 55.321
noaa9  = 55.335
noaa10 = 55.290
noaa11 = 55.308
noaa12 = 55.389
noaa15 = 55.397
noaa16 = 55.228
noaa17 = 55.352
noaa19 = 55.336
metopa = 55.248
metopb = 55.308
metopc = 55.280
```

| platform | angle | passes | chips | slope px/deg | spread |
|---|---:|---:|---:|---:|---:|
| noaa6 | 55.508 | 4 | 246 | -13.2 | 0.019 |
| noaa7 | 55.270 | 2 | 202 | -11.9 | 0.014 |
| noaa8 | 55.321 | 2 | 136 | -15.1 | 0.003 |
| noaa9 | 55.335 | 6 | 472 | -14.9 | 0.020 |
| noaa10 | 55.290 | 8 | 606 | -15.1 | 0.029 |
| noaa11 | 55.308 | 4 | 405 | -16.0 | 0.012 |
| noaa12 | 55.389 | 4 | 408 | -15.0 | 0.006 |
| noaa15 | 55.397 | 4 | 267 | -15.3 | 0.028 |
| noaa16 | 55.228 | 2 | 229 | -15.3 | 0.003 |
| noaa17 | 55.352 | 3 | 180 | -15.7 | 0.055 |
| noaa19 | 55.336 | 3 | 514 | -14.7 | 0.001 |
| metopa | 55.248 | 4 | 427 | -14.4 | 0.016 |
| metopb | 55.308 | 5 | 382 | -15.7 | 0.022 |
| metopc | 55.280 | 6 | 557 | -15.3 | 0.029 |

**NOAA-14 has no usable estimate**: both its passes return a slope outside the physical range
(-7.8 and -26.8 against -15 everywhere else), so its crossing is not believed and no value is
given.

**NOAA-18 has no usable estimate either**, and it is worth saying why, because the reason is
not the one a thin result usually has. Its five passes yield four to twelve chips each where
other platforms yield eighty. Counting every candidate through every filter shows nothing lost
to coastline geometry -- not one site fails the variance or corner test -- and 187 of 209 lost
at the agreement threshold, with the pass matching its coastline at a median of 0.15 where the
reference in the same pixels matches at 0.26 to 0.53. The imagery is cloudy, not misplaced;
where a coast is visible at all, the coastline sits on it.

Pooling all five passes clears the twenty-chip floor but does not give an answer:

| agreement floor | pooled chips | slope px/deg | crossing |
|---|---:|---:|---:|
| 0.30 (standard) | 60 | -4.7 | 55.365 |
| 0.25 | 101 | -9.1 | 55.310 |
| 0.20 | 191 | -7.1 | 55.268 |

The crossings disagree by 0.10 degrees where every measured platform's passes agree to 0.03,
and the slopes are a third of the -12 to -16 seen elsewhere, which is the diagnostic: the
chips do not reach the swath edges, so the angle has little leverage on them. One pass spans
-41.5 to +12.8 degrees with two chips either side of nadir. A one-sided pass cannot separate a
scan-angle tilt from a roll, and returns an absurd answer rather than a noisy one. What NOAA-18
needs is more passes with coast on both sides of nadir, not a looser threshold -- relaxing it
admits precisely the cloud-matched chips that carry no coastline.

Two of these can be checked against numbers measured elsewhere, and both agree:

- **Metop-A 55.248** against the 55.24 NOAA publishes for it -- 0.008 degrees apart.
- **NOAA-16 55.228** against the 55.25 pygac has always carried, which is the platform NOAA
  singled out precisely because it differs from the rest.

Getting both right, on instruments built two decades apart, from coastlines alone and with no
knowledge of either published figure, is the main reason to believe the rest.

### What the angles are worth

The same passes were measured twice, once at the nominal 55.37 and once at the configured
angle, with nothing else changed. Over 43 NOAA passes and 3066 chips:

| | nominal | configured |
|---|---:|---:|
| across-track offset, local pixels | 0.48 | **0.12** |
| across-track tilt, px per 45 degrees of scan | 0.81 | **0.24** |
| along-track offset, local pixels | 0.10 | 0.09 |

Along track is untouched, as it must be: the angle acts only across the swath. The clearest
cases are NOAA-10, where the across-track offset falls from 1.01 to 0.10, and NOAA-6, where
the tilt falls from 1.91 to 0.18. On Metop-A the across-track offset goes from 1.31 to 0.18
local pixels and -- more importantly -- the chip-to-chip across-track scatter from 1.40 to
0.37, because a wrong angle does not displace a pass but stretches it, so its error varies
with scan position and no median can remove it.

**One platform is made worse.** NOAA-15's tilt goes from 0.73 to 1.77, driven entirely by its
two 1999 passes, which carry 22 and 34 chips and both predate the 2001 frame-buffer fix, so an
along-track correction is in play on them as well. Its two 2000 passes, with 144 and 50 chips,
behave normally. Treat NOAA-15's value as the least settled of the fourteen.

Caveats, in the order they should worry you:

- **Sample sizes are small.** Two passes for noaa7, noaa8 and noaa16; three for noaa17 and
  noaa19. The spread column is the scatter of the per-pass answers, not a standard error.
- **What is being measured is whatever produces an across-track tilt**; "scan angle" is the
  label, not a proven identification. Atmospheric refraction and terrain height both displace
  apparent ground position outward with view angle and would be absorbed into this number.
- **Metop is the strongest evidence** that the effect is per-instrument: three units built
  together, on the same orbit, sitting 0.06 degrees apart while each is internally consistent
  to 0.03, with Metop-A's passes spanning 2012 and 2020.
- **noaa6 at 55.508** is a quarter of a degree from nominal, which is far larger than anything
  else in the series, yet its four passes agree to 0.019. Believe the measurement before
  believing the label.

### Reaching a run: name the file in `PYGAC_CONFIG_FILE`

`max_scan_angle_for` opens the file `PYGAC_CONFIG_FILE` names if nothing else has loaded a
configuration, so a `[scan_angles]` section reaches any caller, including one that drives the
reader directly as pygac-fdr does:

```
$ PYGAC_CONFIG_FILE=/eodata/fdr/pygac_measured_angles.cfg python -c \
    "import pygac.reader as R; print(R.max_scan_angle_for('metopa'))"
55.248
$ python -c "import pygac.reader as R; print(R.max_scan_angle_for('metopa'))"
55.37
```

This was not always so. The lookup used to ask for the configuration with
`get_config(initialized=False)`, which returns whatever has already been loaded and never
opens the file itself. The pygac command-line runner calls `get_config()` and so initialises
it; pygac-fdr does not, so in the one chain that matters a configured angle was accepted,
ignored, and never complained about.

Two things still to know:

- **One file, not two.** pygac reads only the single file the variable names. If a production
  configuration already holds other pygac settings, add `[scan_angles]` to *that* file rather
  than pointing the variable somewhere else, or the other settings go unread.
- **The angle is not recorded on the product.** `max_scan_angle` is not among the attributes
  pygac-fdr copies from the reader, so an L1C file does not say which angle navigated it.

### A related setting that is still order-dependent

`has_a_trusted_clock` -- which decides whether a platform is fitted for pitch or for time --
still asks `get_config(initialized=False)` directly, so a `[trusted_clocks]` entry is honoured
only if a scan-angle lookup happened first in the same process:

```
trusted clock noaa16 asked first:  False   (the configuration says true)
scan angle    noaa16:              55.228
trusted clock noaa16 asked again:  True
```

Scan angles are unaffected. Until this is fixed, do not rely on `[trusted_clocks]`.

## Resampling chunk size

Set the environment variable **before the process starts**:

```bash
export PYTROLL_CHUNK_SIZE=1024
```

**The `pytroll_chunk_size` key in `pygac-fdr.yaml` does not do this.** It assigns
`satpy.CHUNK_SIZE`, an attribute satpy removed in 0.56, so the assignment succeeds and
changes nothing. What actually reads the setting is pyresample, once, as it is imported:

```python
CHUNK_SIZE = int(os.getenv('PYTROLL_CHUNK_SIZE', 4096))
```

By the time a configuration file has been parsed, pyresample has long taken its value.
Only the environment variable changes anything.

It is the resampling of the reference onto the swath that it governs. The gradient
search resampler asks for its destination in blocks of exactly this size
(`pyresample/gradient/__init__.py`: `chunks = list(data.shape[:-2]) + [CHUNK_SIZE,
CHUNK_SIZE]`), and ignores any chunking the caller puts on the swath itself. At the
default of 4096 a LAC pass comes back as a single block; at 1024 it comes back in
1024-sample blocks.

### Why 1024

Measured on 22 passes, one invocation each, same code and machine, varying nothing but
this setting:

| | 512 | 1024 |
|---|---:|---:|
| wall clock, total | 1124 s | **1076 s** |
| cpu, total | 1825 s | **1657 s** |
| peak memory, median | 8.7 GB | **8.2 GB** |
| peak memory, worst | 12.0 GB | 12.0 GB |

Control points are unchanged: identical counts on 16 of the 17 products written by both,
and the one exception differs by a single point (342 against 341) and 3 m of median
distance. Three of twenty passes were slower at 1024; the rest were faster.

The earlier recommendation of 512 came from comparing against the 4096 default, where
polar passes lost reference coverage at the longitude seam -- one pass went from 5
control points to 693. That effect does not return at 1024.

## Corrupt scanline flags

Which per-scanline quality flags mark a scanline unusable is a reader keyword, `corrupt_flags`,
given as a string of flag names joined by `|`. In `pygac-fdr.yaml` it goes under
`controls: reader_kwargs:`, which is passed straight through to the satpy reader:

```yaml
controls:
    reader_kwargs:
        tle_dir: /data/avhrr_gac/tle
        tle_name: TLE_%(satname)s.txt
        corrupt_flags: FATAL_FLAG|NO_EARTH_LOCATION
```

Names are validated against the platform's own flag enumeration; an unknown name raises
`ReaderError` listing the valid ones, so a typo fails at read time rather than silently masking
nothing. Left unset, the built-in default applies.

Two things to know:

- **The names differ between the POD and KLM families**, so a value chosen for one will not
  necessarily be accepted by the other.
- **`SYNC_INVALID` and `FLYWHEELING` are both `2**21`** in the KLM flag table, so naming either
  selects both.

The default folds `CALIBRATION` into the mask applied to geolocation. On two early NOAA-19
passes that bit is set on 96.8 % of scanlines, which NaNs almost all of their lon/lat; naming
`FATAL_FLAG|NO_EARTH_LOCATION` instead recovers them, at the cost of keeping scanlines whose
calibration is suspect.

