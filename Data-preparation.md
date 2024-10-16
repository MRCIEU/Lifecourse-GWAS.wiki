## Covariate data

There should be a single covariate file for the 'static' covariates in the analysis. It must be named `pheno_covariates.txt` and stored in the `phenotype_input_dir` folder specified in `config.env`, with the following minimum format (note you may need to provide more covariate columns as explained further below):

```
FID IID sex yob
1 1 1 1970 1
2 2 1 1974 0
3 3 2 1987 0
```

### Adding study-specific covariates

You may add further study specific covariates to the `pheno_covariates.txt` file such as genotyping batch etc. To do this:
- Update the `config.env` to read
   `static_covariates="sex yob my_covariate1 my_covariate2"`
- Update `pheno_covariates.txt` to have these extra columns e.g.
  ```
  FID IID sex yob my_covariate1 my_covariate2
  1 1 1 1970 1 1 0
  2 2 1 1974 0 1 1
  3 3 2 1987 0 0 1
  ```

## Phenotype data

This file lists all the phenotypes that can be contributed to the analysis: [phenotype_list.csv](https://github.com/MRCIEU/Lifecourse-GWAS/blob/main/phenotype_list.csv). We require one file for every phenotype that is to be contributed. 

e.g. to run the analysis for body mass index there must be a file named `bmi.txt` located in the `phenotype_input_dir` folder specified in `config.env`, with the following format:

```
FID IID value age
1 1 23.000 15
2 2 27.000 23
3 3 18.000 5
```

- `FID` = family ID (recommended to be same as individual ID)
- `IID` = individual ID
- `value` = phenotypic value. Note that the phenotypic values must be in the units specified in [phenotype_list.csv](https://github.com/MRCIEU/Lifecourse-GWAS/blob/main/phenotype_list.csv), and for sanity checking the phenotype values should be within the specified permitted range in this spreadsheet.
- `age` = age at which phenotypic value was measured **in years** (non-integer values allowed)

Note that `FID IID` doesn't have to be unique, as a single individual could be measured at multiple time points. However, duplicate values of `FID IID age` will be removed in the pipeline.

Extra columns can be included and will be ignored.

### Age-specific covariates for some phenotypes

In the [phenotype_list.csv](https://github.com/MRCIEU/Lifecourse-GWAS/blob/main/phenotype_list.csv) each phenotype lists the covariates that are required for the analysis. Most just specify `sex`, but some require age-specific covariates. For those phenotypes, please make sure that the phenotype file also has the additional covariate column(s) required. The pipeline will be expecting those age-specific covariates in the phenotype file for that phenotype. This is an example for LDL cholesterol:

```
FID IID value age cholesterol_med
1 1 2.6 15 0
2 2 2.9 23 0
3 3 2.5 65 1
```


## Imputed genotype data

These are the requirements for the imputed genotype data:

- Imputed to a recent reference panel such as HRC reference panel v1.1. The Haplotype Reference Consortium offers a free imputation service (including HRC) which you can use [here](https://www.sanger.ac.uk/tool/sanger-imputation-service/) or [here](https://imputationserver.sph.umich.edu/index.html#!). By far the easiest way to do imputation now is to use this service. 
- Variant positions in build 37
- Variants filtered to have MAF > 0.01 and imputation quality score > 0.8
- **IMPORTANT**: Converted to best guess binary plink format without a probability threshold
- A separate file for each chromosome
- No spaces in the file names
- All 22 autosomes should be provided
- Chromosome X is optional

The `config.env` file has a variable that you must define called `genotype_input_dir`, and another called `bfile_prefix`. In that directory. Suppose that those variables are defined as follows:

```
genotype_input_dir="/path/to/geno"
bfile_prefix="geno_chr"
```

Then we would expect the directory structure to look like this:

```
/path/to/geno/geno_chr1.bed
/path/to/geno/geno_chr1.bim
/path/to/geno/geno_chr1.fam
/path/to/geno/geno_chr2.bed
/path/to/geno/geno_chr2.bim
/path/to/geno/geno_chr2.fam
...
/path/to/geno/geno_chr22.bed
/path/to/geno/geno_chr22.bim
/path/to/geno/geno_chr22.fam
```

