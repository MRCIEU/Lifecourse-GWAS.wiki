
### 1. Get the code

Use git to clone the repository: 

```
git clone https://github.com/MRCIEU/Lifecourse-GWAS.git
```

### 2. Configure the analysis

Setup your directory locations. Copy the `config-template.env` to a new file called `config.env`, then edit it to have the paths to genotype / phenotype data locations etc as required

```
cp config-template.env config.env
```

We recommend using data paths that are outside of the cloned code repository. You will see that you need the following working data directories, ideally on fast disk that can be accessed by HPC nodes.

```
phenotype_input_dir="/EDIT/THIS/PATH"
genotype_input_dir="/EDIT/THIS/PATH"
phenotype_processed_dir="/EDIT/THIS/PATH"
genotype_processed_dir="/EDIT/THIS/PATH"
```

Note that we will never request you to transfer any data from the raw individual-level data directories listed above. All the results from the pipeline will be stored in the `results_dir`.

```
results_dir="/EDIT/THIS/PATH"
```

We will only store non-disclosive summary data in here that is safe to transfer to our servers for checking and subsequent meta-analysis etc.

For the `sftp_username` parameter - please contact us if you haven't received this username and password - it is used to upload results from the analysis to the SFTP server.

For the `cohort_name` parameter - please provide only an alphanumeric string with no spaces or special characters (e.g. `ALSPAC`).

### 3. Installing R packages

In R (ideally version 4.3.2) run the following:

```r
install.packages("renv")
renv::restore()
```

This will automatically install all the correctly versioned R packages required to run the pipeline.

### 4. Check things are working

To see if the R packages are installed and the binaries are working please run

```
./utils/check.sh
```

You should see the following output:

```
Checking R packages...
No issues found -- the project is in a consistent state.
Checking plink...
All good!
Checking flashpca...
All good!
Checking gcta...
All good!
Checking gcta...
All good!
```

If you see otherwise, let us know. You may need to use containers to provide the appropriate executable environment.

### 4. Containers (optional)

If you wish to run the analysis in a controlled containerised environment, which we have tested to work with the relevant R packages and binaries pre-installed, you can use docker or apptainer. If you need to use alternative container environments let us know.

For docker:

```
docker pull mrcieu/lifecourse-gwas:latest
```

For aptainer:

```
apptainer pull docker://mrcieu/lifecourse-gwas:latest
```
