This step will generate principal components if required. Notes:

- Ensure that `env_family_data="true"` in the `config.env` file is set if the data has substantial relatedness. This will ensure that the relatedness is handled appropriately. If it is set to `"false"` then this step will identify a subset of ~unrelated individuals for the main analyses.
- The number of PCs that will be used by default is 10, but set the `config.env` file to the appropriate number for your study.
- The pipeline expects the analysis to be run on a single ancestral group. If your cohort has substantial numbers of samples across multiple ancestral groups please ensure that you run the pipeline separately for each of those major ancestral groups. Some cohorts may be comprised of largely admixed individuals. In general we suggest treating such cohorts as a single group, but we would defer to your experience of how best to handle your cohort.
- If you have pre-calculated PCs for the samples in these data you are welcome to provide them. Please store them in `$genotype_processed_dir/pcs.txt`, with columns `FID, IID, PC1, PC2, ...`. 
- This ran in ~2 hours on 450k samples in UKBiobank using `env_threads=100` and up to 32Gb RAM

To run:

```bash
./01-ancestry.sh
```

If necessary the script can be resumed at different steps e.g. `related`, `pcs`, `grm`, `keeplists`. i.e.

```bash
./01-ancestry.sh pcs
```

will run from the `pcs` step to the end of the file.

### Check and archive the results

Please manually look at the `$results_dir/pcaplot.png` file to check that ancestral clustering looks as expected before uploading the results. 

This will generate the tarball and md5 sums for the results for this step:

```bash
./utils/archive.sh 01
```

### Upload the results to the SFTP

```bash
./utils/upload.sh 01
```

Note that to upload you will need a valid token defined in your `config.env` file under the `sas_token=""` variable. Please contact the lead analysts to get your token. Each token lasts for 7 days, so if it expires please request a new token.

## (Optional) Running in containers

### Docker

Make sure you've pulled the latest image:

```bash
docker pull mrcieu/lifecourse-gwas:latest
```

and then run:

```bash
./utils/run_docker.sh ./01-ancestry.sh
```

### Apptainer

Make sure you've pulled the latest image:

```bash
apptainer pull docker://mrcieu/lifecourse-gwas:latest
```

```bash
./utils/run_apptainer.sh ./01-ancestry.sh
```
