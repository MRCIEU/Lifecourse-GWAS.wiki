This step checks the input genotype data, extracts an LD pruned subset for subsequent analysis, and identifies a subset of high quality variants to use for subsequent analysis. Notes:

- Make sure that you have your genotype data in plink `bed/bim/fam` format, with a different dataset for each chromosome.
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

(Note that this will prompt you for your SFTP password - contact us if you haven't received this.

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
