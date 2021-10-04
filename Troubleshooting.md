# Problem 1:

In some projects, multiple sequencing is performed on a single sample, e.g., TCGA project. Treating such samples separately is not recommended as some mutations specific for the sample (patient or tumor) may be redundant and, in some cases, generate artefacts in downstream analyses. However, in unique situations, e.g., if sections of the same cancer sample are tested in the context of cancer heterogeneity, the particular sections may need to be considered separate samples.

## Potential Solution:

Here, we provide a script that merges VCF.GZ files. The script was prepared to be compatible with VCF.GZ files provided by TCGA consortium and may not be suitable for other files.

The script checks all the VCF.GZ files gathered in the input directory, defines which samples have multiple files available, merges the files, saves the files in the output folder, and moves all unique VCF.GZ files to the output folder. Alternatively, the user may force the script to create a copy of the input files (instead of moving them), keeping the original files intact in the input directory.

This step assumes that the user cloned the repository of the project as described in the previous sections.

To run the script, use one of the following commands:

`python3 merge_vcf_files.py /path/to/input/folder/with/vcfs /path/to/new/output/folder/`

If the user wants to copy unchanged files instead of moving them, the command is as follows:

`python3 merge_vcf_files.py /path/to/input/folder/with/vcfs /path/to/new/output/folder/ -c 1`

There are several output files in addition to merged and copied/moved VCF.GZ files saved in the defined output folder:
* files_summary_before_merging.csv - summary of files in the defined output directory before merger, including the path to the files, sample identifier (indiv_name, indiv_ID, sample_ID_tumor_name, sample_ID_tumor_aliQ, sample_ID_normal_name, sample_ID_normal_aliQ), and algorithm used to create VCF.GZ file (type_of_file)
* files_summary_count_per_patient_before_merging.csv - count of files per sample using the same algorithm
* not_unique_patients.csv – a fragment of the files_summary_count_per_patient_before_merging.csv file with nonunique samples
* do_not_use.txt - list of paths to files of nonunique samples that are used to create merged files

**IMPORTANT**: Please note that if the defined output folder does exist, the current content of the folder will be removed by the script.

# Problem 2:

The VCF/VCF.GZ files were prepared on a different genome version for the human genome or for another organism.

## Potential Solution:

Reference files may be prepared based on the reference files available within the repository and described in the “Reference files” section for any organism and genome version. Alternatively, we provide a script that creates reference files based on files from miRBase and MirGeneDB. The GitHub repository needs to be cloned as defined in the “Installing prerequisites” section.

1. Installing ViennaRNA

Download ViennaRNA distribution from https://www.tbi.univie.ac.at/RNA/#download to a selected folder.
Install ViennaRNA using the following instructions:

`tar -zxvf ViennaRNA-2.4.11.tar.gz`

`cd ViennaRNA-2.4.11`

`./configure`

`make`

`sudo make install`

2. Preparing input files from miRBase and mirgeneDB

From miRBase, download the following files (from ftp site for chosen miRBase release):
* hairpin.fa
* hsa.gff3.txt
* confidence.txt
* confidence_score.txt
* aliases.txt
* mirna_chromosome_build.txt

From mirgeneDB, download the following file:
* hsa.gff (Genomic coordinates gff file)

Run `prepare_localization_file.py` script in a similar way as shown below on the downloaded files: 		

`python3 prepare_localization_file.py /path/to/ViennaRNA-2.4.11
/path/to/hairpin.fa
/path/to/hsa.gff3.txt
/path/to/confidence.txt
/path/to/confidence_score.txt
/path/to/aliases.txt
/path/to/mirna_chromosome_build.txt
/path/to/hsa.gff
/path/to/output/folder`

**CRITICAL**: While running the preparation script, use the absolute path to the Vienna package.