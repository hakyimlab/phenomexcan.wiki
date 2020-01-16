# Postprocessing of results

These steps should be run after generating or obtaining the raw results (see [Setup](https://github.com/hakyimlab/phenomexcan/wiki/Setup)).
The notebooks that need to be run are located in `scripts/100_postprocessing`. All of them need to be run *in order* (considering to the leading numbers of the filename) to postprocess the results for further analysis (figures generation, etc).

For example, to run the notebook for postprocessing S-MultiXcan results, first you need to run the previous notebooks according to its filename ordering: in this case you only need to run `100_postprocessing/01_genes_mappings.ipynb`. Then you can run the specific notebook to process S-MultiXcan results:

```bash
$ cd [REPO_PATH]/scripts/
$ bash run_nb.sh 100_postprocesing/05_smultixcan.ipynb
...
```
