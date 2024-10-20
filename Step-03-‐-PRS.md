
This step focuses on quality control of the GxAge interactions. It will evaluate the associations of externally weighted polygenic scores for the traits as positive controls. It will also generate LD matrices at each phenotype x age time point for the known variants for that phenotype. This will help to evaluate if age-differential selection bias could be driving GxAge interactions. Notes:

- The speed of this step will depend on the number of threads specified in the `env_threads` variable in `config.env`.
- It takes about 5 minutes for 2 phenotypes using the UK Biobank European dataset.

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

(Note that this will prompt you for your SFTP password - contact us if you haven't received this.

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
