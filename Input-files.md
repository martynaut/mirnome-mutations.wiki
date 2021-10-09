# VCF / VCF.GZ files

Standard VCF or compressed VCF.GZ files can be used. The pipeline was mainly used for output VCF/VCF.GZ files from SomaticSniper, Mutect2, MuSe and Varscan, but it does not exclude output files from other software to be used.

In the header it is expected to have INDIVIDUAL defined, e.g.:

`##INDIVIDUAL=<NAME=sample01, ID=sample010101>`

Columns expected to be present in the VCF/VCF.GZ files are as shown in the table below.

| CHROM | POS | ID | REF | ALT | QUAL | FILTER | INFO |
| --- | --- | --- | --- | --- | --- | --- | --- |
| chr1 | 16859005 | . | C | T | . | . | . |
| chr17 | 59841293 | . | GACTGTTGAATCTCATGGCA | G | . | . | . |

See example VCF file within the repository: https://github.com/martynaut/mirnome-mutations/blob/master/input_files/input_vcf/example_vcf_set/sample01.vcf

# CSV files

The user may also run miRMut on an external CSV file. The CSV file needs to contain the following columns: chrom (with chromosome defined as, e.g., chr1), pos (with nucleotide position of a mutation in the chromosome), ref (reference allele), alt (alternative allele), and indiv_name (with sample ID; the script will accept empty values here but to enable all summaries sample ID is recommended). Any additional columns can be present in the file.

| chrom | pos | ref | alt | indiv_name | additional column |
| --- | --- | --- | --- | --- | --- |
| chr11 | 64341843 | GGTTGTGGTCTGAGGTCTTGGG | G | sample01 | additional info |
| chrX | 121370973 | C | T | sample01 | additional info |

See example CSV file within the repository: https://github.com/martynaut/mirnome-mutations/blob/master/input_files/input_csv/example_csv_file/example_csv.csv


