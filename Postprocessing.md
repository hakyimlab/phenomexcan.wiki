# Postprocessing of results

These steps should be run after generating or obtaining the raw results (see [Setup](https://github.com/hakyimlab/phenomexcan/wiki/Setup)).
The notebooks that need to be run are located in `scripts/100_postprocessing`. All of them need to be run the postprocess the results for further analysis (figures generation, etc).

For example, to run the notebook for postprocess S-MultiXcan results:

```bash
$ cd [REPO_PATH]/scripts/
$ bash run_nb.sh 100_postprocesing/05_smultixcan.ipynb
...
```