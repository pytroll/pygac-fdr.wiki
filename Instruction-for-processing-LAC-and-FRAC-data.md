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

## Installing the dependencies

```bash
uv add -r requirements.in
```
where `requirements.in` contains:
```
pyresample
satpy @ git+https://github.com/mraspaud/satpy@add_swathdef_resolution
georeferencer @ git+https://github.com/nilssonjacob/georeferencer@cpp_change_displacement_pair_to_vector
pyorbital @ git+https://github.com/mraspaud/pyorbital@allow_geolocating_gcps
pygac @ git+https://github.com/nilssonjacob/pygac@main
pygac-fdr @ git+https://github.com/nilssonjacob/pygac-fdr@main
```

# Preparations

## Generate the reference image

Use the script here to generate the reference image (8 is a good month to start with):
https://raw.githubusercontent.com/pytroll/georeferencer/129aba55f2df78707d7fdde65993856733a0b7f1/bin/create_reference_image_by_month.py

# Running on data

## Pygac FDR Run
```bash
pygac-fdr-run --cfg pygac-fdr.yaml /path/to/level/1b/data/* --georef geo_reference_200408.tif --log-all --verbose
```