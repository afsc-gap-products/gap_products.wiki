This is a guide for those who have been tasked with updating the tables in the GAP_PRODUCTS schema. 

## Install Software
* If your current version of R is < 4.0 or if you do not have R and RStudio on your local machine, install R and R Studio using the Self Service Portal . To access the Self Service Portal: right-click the NOAA icon in the bottom right of your screen and then click on “Self Service Portal” (see below).
* Set up your means of accessing Github from your local machine (Zack’s preference is through GitHub Desktop which can also be installed via the Self Service Portal)

![](https://github.com/afsc-gap-products/gap_products/blob/main/img/NOAA_Self_Service_Portal.png)
![](https://github.com/afsc-gap-products/gap_products/blob/main/img/NOAA_Self_Service_Portal_2.png)

## Fork the gap_products GitHub Repository
The [gap_products GitHub repo](http://github.com/afsc-gap-products/gap_products) houses the series of R scripts used for production. 
Create a fork of the gap_products repo off of the main branch. Use this naming convention "gap_products_yourinitials" when creating the fork, i.e., gap_products_ZSO.

A GitHub fork is a copy of a repository that allows users to make changes without affecting the original code. Any changes that you push to your forked version of the repo will not be reflected on the main branch unless you make a formal pull request. 
If you already have a forked copy of gap_products: sync your fork with the main branch to pull the most recent changes to the repository. 

![](https://github.com/afsc-gap-products/gap_products/blob/main/img/Github_Fork.png)

Source: https://www.earthdatascience.org/workshops/intro-version-control-git/about-forks/

## Install Packages
Locate the forked copy of the gap_products repo on your machine and open gap_products.Rproj. This opens an RStudio Session with the working directory automatically set to the location of the forked copy of gap_products on your machine. Install the dependency packages used by gapindex, i.e., 

```
install.packages(c("getPass", "keyring", "rmarkdown", "terra", "devtools", "RODBC", "data.table"))
```

## Get Started
Open R script code/run.R to start the production process. There are six major steps:
1) Pull Existing GAP_PRODUCTS Tables - Import current versions of the data tables in GAP_PRODUCTS locally within your fork. These local versions of the tables are used to compare against the updated production tables that we create in a later step to what is currently in the GAP_PRODUCTS schema.
2) Create Production Tables - Calculate the four major standard data products: CPUE, BIOMASS, SIZECOMP, AGECOMP for all taxa, survey years, survey regions. Then, compare the updated tables to current versions of those tables locally saved in your fork, and save any new/removed/modified changes to an R object called mismatches.RDS.  At this point, review these changes before continuing.
3) Update Production Tables - Create a changelog describing the updates. Then update the removed, new, and modified records to the GAP_PRODUCTS tables. 
4) Update Derivative Tables - Run queries for the materialized views created for AKFIN and FOSS.
Archive GAP_PRODUCTS  - Archive the bits that would allow one to reproduce the standard data tables. The session info and package versions are also .csv files in the temp/folder. The NEWS html is currently the way that changes are reported.
5) Create a pull request to merge your contributions to the main branch of gap_products.

