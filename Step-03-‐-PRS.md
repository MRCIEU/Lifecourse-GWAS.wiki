
This step focuses on quality control of the GxAge interactions. It will evaluate the associations of externally weighted polygenic scores for the traits as positive controls. It will also generate LD matrices at each phenotype x age time point for the known variants for that phenotype. This will help to evaluate if age-differential selection bias could be driving GxAge interactions. Notes:

- This ran in about 2 minutes for 2 phenotypes in 450k samples in UKBiobank with `env_threads=100` and about 10Gb RAM.

## To run

```bash
./03-prs.sh
```

## Check and archive the results

Please manually look at the `$results_dir/03/ldmat` directory to check that LD matrices have been generated for each age x phenotype combination available in the study. Also check that the `$results_dir/03/scores.rds` file is there. You may wish to inspect it in R to check that the PRS associations look as expected (e.g. `scores <- readRDS("scores.rds")`, which returns a data frame that has a PRS association for each age x phenotype combination).

This will generate the tarball and md5 sums for the results for this step:

```bash
./utils/archive.sh 03
```

## Upload the results to the SFTP

```bash
./utils/upload.sh 03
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
./utils/run_docker.sh ./03-prs.sh
```

### Apptainer

Make sure you've pulled the latest image:

```bash
apptainer pull docker://mrcieu/lifecourse-gwas:latest
```

```bash
./utils/run_apptainer.sh ./03-prs.sh
```
