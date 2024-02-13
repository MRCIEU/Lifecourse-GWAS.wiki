Welcome to the Lifecourse-GWAS wiki!

This wiki will guide you through the Lifecourse-GWAS consortium analysis. We have tried to write the pipeline to minimise time and energy required by analysts to contribute data to the overall effort, to ensure harmonisation across cohorts, and minimise errors. 

The main objective of the pipeline is to perform age-stratified GWAS for a number of phenotypes.

## Setup

1. **Get the code** by using git to clone the repository: `git clone https://github.com/MRCIEU/Lifecourse-GWAS.git`
2. **Setup your environment** by copying the `config-template.env` file to `config.env`, and changing the values in the file as needed.
3. **Install the required software** by starting R (ideally version 4.3.2), and running the following:
    
    ```r
    install.packges("renv")
    renv::restore()
    ```

## Support

If you need support with any of the steps in this pipeline please contact:
