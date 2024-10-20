This step will perform the GWAS analysis using [fastGWA](https://yanglab.westlake.edu.cn/software/gcta/#fastGWA). It will attempt to perform a linear mixed model using the sparse kinships and PCs generated in step `01`. However if that fails to converge it will revert to running a linear model on unrelated samples. Because there are potentially a large number of GWASs that will be run the pipeline will store the results in a `.rds` file that contains only the beta and SE for each variant in order to minimise the amount of disk storage required. Notes:

- One GWAS took approximately 23 minutes using on 450k samples in UKBiobank with `env_threads=100`, using about 3Gb RAM.

## To run

One GWAS needs to be run for every age x phenotype x sex combination. To run all of them at once:

```
./04-gwas.sh
```

This will be use the `env_threads` variable in `config.env` to determine how many threads to use for each GWAS, but it will still run each GWAS one at a time.

You can specify which phenotype to run by providing the row number for the `$phenotype_processed_dir/phenolist` file. E.g. to run the first GWAS:

```
./04-gwas.sh 1
```

And so to run in parallel on a cluster (e.g. using slurm), supposing you have 100 GWASs to run and your `env_threads=10`, create a `submit.sh` script that looks a bit like this:

```
#SBATCH --array 1-100
#SBATCH --account=<your HPC account name>
#SBATCH --partition=<your HPC partition name>
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=10
#SBATCH --time=00:10:00

./04-gwas.sh ${SLURM_ARRAY_TASK_ID}
```

and submit with `sbatch submit.sh`

## Check and archive the results

Please manually look at the `$results_dir/04` directory. You should see a `*.fastGWA.rds` file for every phenotype x age x sex combination.

This will generate the tarball and md5 sums for the results for this step:

```bash
./utils/archive.sh 04
```

Note that we expect one GWAS to require ~200Mb storage, so if you have run 100 GWASs the resulting tarball will be about 20Gb.


## Upload the results to the SFTP

```bash
./utils/upload.sh 04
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
./utils/run_docker.sh ./04-gwas.sh
```

### Apptainer

Make sure you've pulled the latest image:

```bash
apptainer pull docker://mrcieu/lifecourse-gwas:latest
```

```bash
./utils/run_apptainer.sh ./04-gwas.sh
```

