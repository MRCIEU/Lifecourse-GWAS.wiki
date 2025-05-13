
This step will organise the phenotype and covariate data ready for the GWAS analysis. It will create summaries and plots for each phenotype so that we can evaluate the distributional overlaps across cohorts. Efforts have been made to ensure that no individual-level will be shared, and no disclosive data will be included in the summary data that is shared (e.g. jitters are applied to plots etc). Notes:

- Check the `static_covariates="sex yob"` flag in the `config.env` file. You may wish to add cohort specific covariates to your covariates file in which case they must be declared here also. The GWAS is performed in an age stratified manner so covariates that covary with age should not necessarily be a problem but please discuss with us if you're unsure.
- See the [[Data-preparation]] and [[Phenotype-definitions]] pages to guide you as to how the phenotype and covariate data should be prepared.
- This ran in ~20 minutes on 450k samples (two phenotypes) on UK Biobank with `env_threads=100` using 10Gb RAM

## To run

```bash
./02-phenotype-organisation.sh
```

## Check and archive the results

Please manually look at the `$results_dir/phenotype_organisation.html` page to check that each phenotype is distributed as you would expect. Also monitor the samples that are being excluded and included and that they are as you expect.

This will generate the tarball and md5 sums for the results for this step:

```bash
./utils/archive.sh 02
```

## Upload the results to the SFTP

```bash
./utils/upload.sh 02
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
./utils/run_docker.sh ./02-phenotype-organisation.sh
```

### Apptainer

Make sure you've pulled the latest image:

```bash
apptainer pull docker://mrcieu/lifecourse-gwas:latest
```

```bash
./utils/run_apptainer.sh ./02-phenotype-organisation.sh
```
