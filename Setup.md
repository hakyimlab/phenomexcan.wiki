# Conda environment and PYTHONPATH
Install [Miniconda](https://docs.conda.io/en/latest/miniconda.html) with Python 3.7. Download this repo content into some directory (referred to as `REPO_PATH` below), and create a new Conda environment with this command:

```bash
$ conda env create -n YOUR_CONDA_ENV_NAME -f env/environment.yml
```

Before running the code below, make sure to activate the environment and modify your `PYTHONPATH` variable:
```
$ conda activate YOUR_CONDA_ENV_NAME
$ export PYTHONPATH="[REPO_PATH]/src:$PYTHONPATH"
```

# Generating results from scratch
If you want to run everything from scratch (S-PrediXcan, S-MultiXcan, TORUS and fastENLOC), check out these directories:

 * [scripts/000_spredixcan](https://github.com/hakyimlab/phenomexcan/tree/master/scripts/000_spredixcan)
 * [scripts/010_smultixcan](https://github.com/hakyimlab/phenomexcan/tree/master/scripts/010_smultixcan)
 * [scripts/020_torus](https://github.com/hakyimlab/phenomexcan/tree/master/scripts/020_torus)
 * [scripts/030_fastenloc](https://github.com/hakyimlab/phenomexcan/tree/master/scripts/030_fastenloc)

If you just want to run the postprocessing scripts on these results, you can avoid running everything from scratch by downloading raw results (see next section).

# Configure main data directory
Open the file `[REPO_PATH]/src/settings.py` and modify the `BASE_DIR` to point to a directory in your computer (it will be created if doesn't exist).

# Downloading raw results and needed data
To automatically download all results and needed data for postprocessing, run these commands:
```bash
$ cd [REPO_PATH]/scripts/100_postprocessing/
$ python 00_setup.py all
```

# Figures creation