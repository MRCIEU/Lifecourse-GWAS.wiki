
To run every phenotype in serial:

```
./03-gwas.sh
```

You can specify which phenotype to run by providing the row number for the `output/phenolist` file. E.g. to run the first phenotype:

```
./03-gwas.sh 1
```

And so to run in parallel on a cluster


```
#SBATCH 
#SBATCH --task-id 1-100


./03-gwas.sh ${ARRAY_ID}
```


