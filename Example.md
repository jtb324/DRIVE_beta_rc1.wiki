This page will show an example of a script used to run the program. Specific file names may be left out but the general file expectation will be mentioned in parentheses.

```
python MEGA_ID.py \
    --variant_file (excel or csv file listing the variant/variants of interest) \
    --output (output directory for the program to write to) \
    --recode_options recode recodeA freq \
    --bfile (binary file directory containing the genotyped files to use when running plink) \
    --pop_info (Text file that list the population demographics of the input genotype files) \
    --pop_code EUR \
    --ibd_programs hapibd ilash 
```

## Breakdown of the above example:
* *--variant_file:* This argument takes and xlsx or csv file that list the variants of interest and what chromosome number the variant is on. This file needs to have at least two columns one labeled "SNP" and another labeled "Chr". The snp label corresponds to the Illumina Mega-ex Array probe id not the rsid.

* *--output:* This argument take the directory that the program will output all files to. There will be several subdirectories formed to contain the output files.

* *--recode_options:* This argument will take the flags used by plink to extract files. The recode and recodeA flag are required but the freq flag can be added to get more information in the plink output

* *--bfile:* This argument will take the path to the directory containing the .bed, .bim, and .fam file that are typically provided to plink when extracting variants

* *--pop_info:* This argument will list the path to a text file that contains ethnicity information about all of the individuals in the provided binary file

* *--pop_code:* This argument list the population code being used. The population code is based on 1000 genomes. An example is if you only wanted the analysis to consist of those having European ancestry then you can use EUR to filter the input. These codes should be completely capitalized

* *ibd_programs:* This argument takes a list of which ibd programs were used to get the shared segment data used during the analysis. Currently the program only supports the output from hap-ibd and iLASH so this argument expects either both programs to be listed or just one of those programs

