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
- `value` = phenotypic value
- `age` = age at which phenotypic value was measured

Note that `FID IID` doesn't have to be unique, as a single individual could be measured at multiple time points. However, duplicate values of `FID IID age` will be removed in the pipeline.

## Covariate data

There should be a single covariate file for the entire analysis. It must be named `pheno_covs.txt` and stored in the `phenotype_input_dir` folder specified in `config.env`, with the following format:

```
FID IID sex yob cholesterol_med
1 1 1 1970 1
2 2 1 1974 0
3 3 2 1987 0
```

In the [phenotype_list.csv](https://github.com/MRCIEU/Lifecourse-GWAS/blob/main/phenotype_list.csv) each phenotype lists the covariates that are required for the analysis. Please ensure that all covariates required across all phenotypes are stored in this single covariate file. The pipeline will generate subsets of the file for analysis so that only the relevant covariates are used for each phenotype.

## Imputed genotype data


