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

#