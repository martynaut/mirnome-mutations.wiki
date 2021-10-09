Example run of miRMut on VCF and CSV files can be found in [test bash file](https://github.com/martynaut/mirnome-mutations/blob/master/run_test.sh).

### Run whole analysis at once 

For default to run the whole procedure, the user should run the following command within the repository:

<code>python3 run_mirnaome_analysis.py /path/to/input/folder/with/vcfs
/path/to/output/folder/ \
/path/to/reference/files/coordinates.bed \
/path/to/reference/files/localizations.csv \
/path/to/reference/files/coordinates_with_seq.bed</code>

To run the script on example files provided in the repository, run the following command:

<code>python3 run_mirnaome_analysis.py input_files/input_vcf/examplary_vcf_set \
output_folder/user_examplary_output_from_vcf \
reference_files/coordinates_hg38.bed \
reference_files/localizations_hg38.csv \
reference_files/coordinates_with_seq_hg38.bed</code>

For non default parameters, please see the table below.

### Run each step separately

If the script is run but not completed, the user may define from which step analysis should start using the “from_step” (“-s”) optional argument, e.g.,

<code>python3 run_mirnaome_analysis.py /path/to/input/folder/with/vcfs \
/path/to/output/folder/ \
/path/to/reference/files/coordinates.bed \
/path/to/reference/files/localizations.csv \
/path/to/reference/files/coordinates_with_seq.bed \
-s 2</code>

The command will start the analysis from step 2 of the procedure.

The end step of the analysis can also be defined (e.g., if the full analysis is not yet wanted) using the “end_step” (“-es”) optional argument as follows:

<code>python3 run_mirnaome_analysis.py /path/to/input/folder/with/vcfs \
/path/to/output/folder/ \
/path/to/reference/files/coordinates.bed \
/path/to/reference/files/localizations.csv \
/path/to/reference/files/coordinates_with_seq.bed \
-s 2 \
-es 2</code>

Each step may be also run separately with a function name

#### 1 - Filtering miRNA gene mutations

<code>python3 extract_results_for_mirnaome.py /path/to/input/folder/with/vcfs \
/path/to/output/folder/ \
/path/to/reference/files/coordinates.bed</code>

#### 2 – Processing mutation list

`python3 merge_algorithms.py /path/to/output/folder/`

#### 3 - Adding miRNA-specific information to specific mutations

<code>python3 add_mirna_info.py /path/to/output/folder/ \
/path/to/reference/files/localizations.csv</code>

or for a CSV input file

<code>python3 add_mirna_info.py /path/to/output/folder/ \
/path/to/reference/files/localizations.csv \
-c /path/to/csv/file/with/mutations.csv</code>

#### 4 - Calculating mutation weights and HGVS nomenclature

<code>python3 add_weights.py /path/to/output/folder/ \
/path/to/reference/files/coordinates_with_seq.bed</code>

#### 5 - Generating summaries

`python3 distinct_occur.py /path/to/output/folder/`

#### 6 - Generating visualization of mutations

`python3 mutation_loc_figures.py /path/to/output/folder/`

### Parameters

| Parameter | Function | Scripts that accepts the parameter |
| --- | --- | --- |
| --from_step, -s | Accepts a number value from 1 to 6. Starts analysis from chosen step (inclusive), where: 1 - Filtering miRNA gene mutations; 2 – Processing mutation list; 3 - Adding miRNA-specific information to specific mutations; 4 - Calculating mutation weights and HGVS nomenclature; 5 - Generating summaries; 6 - Generating visualization of mutations; Please note that previous steps need to be run before as each step depends on output files from earlier steps. Please also note that --from_step parameter is overwritten when --csv_file parameter is used if defined --from_step value is lower than 3. | run_mirnaome_analysis.py |
| --end_step, -es | Accepts a number value from 1 to 6. Stop analysis on the chosen step (inclusive). For numbers description see --from_step parameter. | run_mirnaome_analysis.py |
| --include_merger, -m | Accepts a number value 0 (disabled) and 1 (enabled). It must be enabled if analysed VCF/VCF.GZ files were created with multiple algorithms (e.g. Muse, Mutect2, etc.). If the merger of algorithms is enabled, mutations are grouped by position, individual ID of patient, and mutation type (reference and alternative allele), and if the same mutation is found in multiple algorithms, it is treated as one mutation. This transformation prevents counting the same mutation multiple times. If the merger of algorithms is enabled, the “indiv_name” has to be defined in the VCF/VCF.GZ files. | run_mirnaome_analysis.py, merge_algorithms.py |
| --include_filtering, -f | Accepts a number value 0 (disabled) and 1 (enabled). If filtering is enabled, for each “results_{file type}.csv” file, “results_{file type}_eval.csv” is created with an additional column “eval”, which contains information if the mutation passes filtering as defined below. If filtering is enabled, the following criteria are taken into account (only if available in VCF/VCF.GZ files): SSC > 30; BQ of an alternative allele in tumor sample > 20; QSS of an alternative allele in tumor samples divided by alternative allele count in tumor samples > 20; At least two mutation-supporting reads in a tumor sample (if no mutation-supporting read was detected in the corresponding normal sample) OR at least 5 × higher frequency of mutation-supporting reads in the tumor sample than in the corresponding normal sample; Please note that some of the filtering criteria are strictly cancer-related and are not relevant in other projects. | run_mirnaome_analysis.py, merge_algorithms.py |
| --csv_file, -c | Accepts path to a CSV file. The parameter is used when the miRMut is to be used on a CSV file instead of VCF/VCF.GZ files. The CSV file needs to be formatted as defined in 3 - Adding miRNA-specific information to specific mutations section. When used with run_mirnaome_analysis.py script, the input folder argument will not be used (but needs to be defined), and the script will automatically start from step 3 (unless a later step is defined using --from_step parameter), skipping the first two steps. | run_mirnaome_analysis.py, add_mirna_info.py |
| --pass_arg, -p | Accepts a number value 0 (disabled) and 1 (enabled). When PASS filtering is enabled using --pass_arg parameter only mutations with PASS value in the FILTER column from VCF/VCF.GZ files are included in the analysis. Although there is this option, it is recommended to do VCF/VCF.GZ filtering prior to the miRMut usage. | run_mirnaome_analysis.py, extract_results_for_mirnaome.py |
| --weight_filter, -w | Accepts numbers 1, 1.5 and 2. The default value is set to 1. It filters out only mutations with selected weight or higher. It is done on the 4th step of the script and affects files with hgvs nomenclature, summaries and figures. | run_mirnaome_analysis.py, add_weghts.py |

