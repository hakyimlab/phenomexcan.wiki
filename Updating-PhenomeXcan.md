# Updating PhenonomeXcan

The basic steps to update PhenomeXcan are to save the new S-PrediXcan, S-MultiXcan and fastENLOC results
in the corresponding folders and update the number of expected phenotypes. This information can be found and
changed in the file `src/settings.py`. For example, the variable `SMULTIXCAN_RESULTS_DIR` points to the folders
where the S-MultiXcan results are located for both `Rapid GWAS Project` and `GTEX GWAS`. You can place your new
results in any of them, following the current folder structure and file names.

For instance, this is a S-MultiXcan result file name in the `GTEX GWAS` folder:
```
Astle_et_al_2016_Eosinophil_counts_smultixcan_imputed_gwas_gtexv8mashr_ccn30.txt.gz
```
You can see that the phenotype code is at the beginning. So you should follow that convention for any type of results.

You also need to update the phenotypes info files with a new entry for each new phenotype. Take a look at the files pointed by variables `RAPID_GWAS_PHENO_INFO_FILE` or `GTEX_GWAS_PHENO_INFO_FILE` in the `src/settings.py` file.