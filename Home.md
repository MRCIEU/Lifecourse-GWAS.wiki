## Background

Welcome to the Lifecourse-GWAS wiki!

This wiki will guide you through the Lifecourse-GWAS consortium analysis. Here, you will be able to find instructions for data preparation and access code to generate genome-wide association studies (GWASs) on time-varying phenotypes. We are collecting data on a comprehensive list of phenotypes every year up until 18 years of age and every five years after 18 years of age. 

We have prepared the pipeline to minimise time and energy required by analysts to contribute data to the overall effort, ensure harmonisation across cohorts, and minimise errors. The use of standardised procedures across all samples is critical in order to increase the effectiveness of the subsequent meta-analyses that we be run internally upon receipt of these GWAS. Because there is always a chance of error, we may ask some analyses to be re-run. We encourage analysts to organize and save their scripts, files, and directories just in case a re-analysis is required.

This pipeline forms part of the overall [Analysis plan](https://uob-my.sharepoint.com/:w:/g/personal/sd20930_bristol_ac_uk/EcHc2YS4szBAmEyCbVH5vpYBGEIBMDO5fx0Wpxbv-BJpgg?e=Cq6aXW). Specifically, it implements the per-cohort age-stratified GWAS studies that will contribute to an overall age-stratified meta analysis.

![LifecourseGWAS-cohort-pipeline drawio-2](https://github.com/user-attachments/assets/af9745a3-bb50-4c50-b477-8ca639457844)


## Principles of collaboration

Please read the Principles of Collaboration [here](https://uob-my.sharepoint.com/:w:/g/personal/sd20930_bristol_ac_uk/EYsqbaHSoYhCusA5zi39nicBmUC15LDaq_nIh4lVBWDtmw?e=2Zp14b) which details information about software and data sharing, publication and authorship, and extensions to the work.

## Sign up

If you have a cohort that could make a contribution to these analyses please use the [sign up form](https://forms.office.com/Pages/ResponsePage.aspx?id=MH_ksn3NTkql2rGM8aQVG0U72k35TltGgATkuYTORv1UOFpZQVlHRDBHWUlVUFkzVjNZMjdBMTdMWS4u) to register. 

## Contact details

Questions about this Wiki or running the pipeline can be directed to: lifecourse-gwas-group@bristol.ac.uk

The working group for this consortium consists of:

- Grace M. Power
- Genevieve Leyden
- David Carslake
- Eleanor Sanderson
- Gibran Hemani

Code reviewers: Aimee Hanson and Venexia Walker

Lifecourse GWAS consortium website: https://lifecourse-gwas.github.io

## Bug reports

Please use the [Github Issues](https://github.com/MRCIEU/Lifecourse-GWAS/issues) page to describe any technical issues you encounter with running the pipeline.

## Credits

This pipeline uses a number of important pieces of software

- [R](https://cran.r-project.org) (plus numerous R packages, see `renv.lock`)
- [Plink2](https://www.cog-genomics.org/plink/2.0/)
- [FlashPCA2](https://github.com/gabraham/flashpca)
- [GCTA](https://yanglab.westlake.edu.cn/software/gcta/)
- [KING](https://www.kingrelatedness.com)
- [Docker](https://docker.com)
- [Apptainer](https://apptainer.org)
- [Snakemake](https://snakemake.readthedocs.io)
