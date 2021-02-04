This page describe some technical notes of the project such as the output structure

## Output subdirectory structure:

The basic directory tree for the output will be

```
parent directory
│   README.md
│   run.log    
│
└───carrier_analysis_output
│   │   *.single_variant_carrier.csv
│   │
│   └───reformatted
│       │   single_var_list_reformat.csv
│   
└───formated_ibd_output
│   │   *.allpair.txt
│   │   confirmed_carriers.txt
│   │   {insert name}
│   │   {failed_file_2}
│   │  
│   └───reformated_ibd_output
│   │   *.small.txt.gz
│
└───networks
│
│
└───plink_output_files
│
│
└───haplotype_analysis

```
*Further explanation of the contents of each subdirectory are described below:*

* **carrier_analysis_output**: This directory contains output that list iids that are identified as carrying a variant of interest on the MEGA_Ex array. These files usually end in single_variant_carrier.csv. This directory also has a file 'allele_frequencies.txt' that describes the allele frequencies for each variant based on Piper's dataset.

* **formated_ibd_output**: This directory contains the output from the steps of the program that convert the ibd_files to a more human readable format. These files are the .small.txt.gz files. There are also output files from the steps that determine which pairs share segments. These files are the allpair.txt files. This directory also contains a file titled confirmed_carriers.txt that list which of the carriers identified on the MEGA array are actual confirmed carriers based on the shared segment analysis.

* **networks**: This directory contains information about the percent of confirmed carriers for each variant (this is found in the carriers_in_networks.csv file) and about which network the confirmed carriers belong to (This is found in the network_groups.csv file).

* **plink_output_files**: This directory contains the output from running the recode, recodeA, and freq option for plink.

* **shell_scripts**:This directory contains the script that was used to run the program

* **haplotype_analysis**: This directory contains output files that describe the start and the end positions of the shared haplotypes as well as the length of the haplotype for each pair (This is found in the haplotype_info.txt file). This directory also contains a file called failed_haplotype_analysis.txt file that list haplotypes that do not pass the haplotype analysis. There is also another file called all_genotypes.txt that lists the genotypes at each variant for all individuals within the provided dataset.
