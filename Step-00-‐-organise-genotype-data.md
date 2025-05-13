This step checks the input genotype data, extracts an LD pruned subset for subsequent analysis, and identifies a subset of high quality variants to use for subsequent analysis. Notes:

- Please ensure that the genetic data is setup according to the instructions in the [[Data preparation]] page
- This ran in 25 minutes on 450k samples in UK Biobank with `env_threads=100` and used approx 10Gb RAM

## To run

```bash
./00a-genotype-organisation.sh
./00b-genotype-organisation.sh
```

## Check and archive the results

```bash
./utils/archive.sh 00
```

## Upload the results to the SFTP

Contact us to alert us that you plan to upload your results!

```bash
./utils/upload.sh 00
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
./utils/run_docker.sh ./00a-genotype-organisation.sh
./utils/run_docker.sh ./00b-genotype-organisation.sh

```

### Apptainer

Make sure you've pulled the latest image:

```bash
apptainer pull docker://mrcieu/lifecourse-gwas:latest
```

```bash
./utils/run_apptainer.sh ./00a-genotype-organisation.sh
./utils/run_apptainer.sh ./00b-genotype-organisation.sh
```
