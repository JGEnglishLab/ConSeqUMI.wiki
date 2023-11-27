This is the first step for processing the data produced by the [English lab protocol name].

# UMI Processing

## Introduction
UMI stands for "Unique Molecular Identifier." They are nucleotide sequences, often randomized but of the same length. Our program uses UMIs to tag copies of a specific target sequence, allowing us to form a consensus sequence of multiple target sequences simultaneously. In data produced by the [English lab protocol name], reads are expected to appear in the following format (reverse complement can also be found):

`[nucleotides specific to PCR and other wetlab processes][top front adapter][top UMI][top back adapter][target sequence][bottom back adapter, reverse complement][bottom UMI, reverse complement][bottom front adapter, reverse complement][nucleotides specific to PCR and other wetlab processes, reverse complement]`

Or, broken down to see the overall structure:

* [nucleotides specific to PCR and other wetlab processes]
  * [top front adapter]
    * [top UMI]
  * [top back adapter]
* [target sequence]
  * [bottom back adapter, reverse complement]
    * [bottom UMI, reverse complement]
  * [bottom front adapter, reverse complement]
* [nucleotides specific to PCR and other wetlab processes, reverse complement]

In this breakdown, the adapters are known ahead of time, whereas the top and bottom UMIs are generally randomized. This UMI Processing step performs the following steps:

1. Extract the top UMI, bottom UMI, and target sequence of each read by identifying the previously-known adapters in the read.
   1. Reads where the adapters are not found or where the identified UMIs/target sequence are too short are rejected. The `data_analysis/read_error_summary.csv` described in the output description below provides an overview of what reads were rejected and why.
   2. Under default conditions all adapters are required to keep the read. However, by adjusting the UMI length option described below, you can loosen this requirement so that the external "front" adapters (top front adapter, bottom front adapter) become optional.
2. Cluster UMIs (top and bottom separately), accounting for possible sequencing error.
   1. This is accomplished using [starcode](https://github.com/gui11aume/starcode). Starcode efficiently clusters short sequences by similarity.
   2. Starcode output can be seen in the `data_analysis/starcode_output_for_top_umis.csv` and `data_analysis/starcode_output_for_bottom_umis.csv` files described in the output description below.
3. Chimeric events are identified and discarded. Chimera events are summarized in `data_analysis/chimera_summary_of_starcode_matches.csv`, an explanation for which is provided for in the output description below.
4. Target sequences associated with non-chimeric top UMI/bottom UMI pairs are binned together. Each binned collection of target sequences is provided in the `bins` directory of the output as a distinct `fastq` file, reverse ordered by the number of reads in each bin. This `bins` directory serves as the input for the Consensus Generation step.

## Command Line Help Text

For running this from the command line, the following text is provided.
```
usage: conseq umi [-h] -i INPUT -o OUTPUT -a ADAPTERS [-u UMILENGTH]

options:
  -h, --help            show this help message and exit
  -i INPUT, --input INPUT
                        Path to folder that only contains input Nanopore read
                        fastq files.
  -o OUTPUT, --output OUTPUT
                        Path for folder output. Folder should not currently
                        exist.
  -a ADAPTERS, --adapters ADAPTERS
                        A text file with f, F, r, R adapters listed in order.
  -u UMILENGTH, --umiLength UMILENGTH
                        The expected length of any UMI found, minimum 10.
                        Providing this option loosens front adapter
                        requirements and generally results in increased
                        quantity of UMIs and target sequences found.
  -k, --keep            Set this flag to keep chimeras.

```

## GUI
Here is what the GUI looks like, with descriptions provided below.

<img width="489" alt="Screenshot 2023-03-21 at 9 39 30 AM" src="https://user-images.githubusercontent.com/11773171/226659789-5207cd93-cafa-4d52-9ad0-f845408dd162.png">

# Files and Settings - GUI
## Input Directory Path
### Explanation of Input
Here you enter the path to the directory of `fastq` files that are outputs from nanopore sequencing and basecalling. 
### Input Requirements
* Must be a directory, not a file.
* Directory must exist.
* Directory must not be empty.
* Directory must only contain unzipped `fastq` files. Specific files that violate this standard will be pointed out by the program.

## Output Directory Path
### Explanation of Output
ConSeqUMI creates a new directory with a unique date and time in the directory name where all output files are written to. 
### Output Requirements
* Must not be a file.
* If the directory name already exists, a new directory will be created inside it.
* The directory must have an existing parent directory.
### General Chimera event description
Chimeric events are identified when a second UMI pairing uses the same top UMI or same bottom UMI as a more-commonly-identified UMI pairing. For example, let's say the following top UMIs were identified and clustered (each column being the UMI, the number of reads, and the specific read identifiers, respectively).

```
umi1    10    1,2,3,4,5,6,7,8,9,10
umi2    5    11,12,13,14,15
umi5    5    16,17,18,19,20
umi6    1    21
```

Similarly, the following bottom UMIs were identified and clustered:
```
umi3    8    1,2,3,4,5,6,11,12
umi4    7    7,8,9,10,13,14,15,21
umi7    5    16,17,18,19,20
```

When matching read indices between the top UMI clusters and bottom UMI clusters, you wind up with the following pairings.
```
umi1+umi3    6    1,2,3,4,5,6
umi5+umi7    5    16,17,18,19,20
umi1+umi4    4    7,8,9,10 (chimera)
umi2+umi4    3    13,14,15
umi2+umi3    2    11,12 (chimera)
umi6+umi4    1    21 (chimera)
```

In the above matchings, you see that some UMIs appear in multiple pairs. For example, `umi1` is paired with `umi3`, but it is later also paired with `umi4`. In this case, the `umi1+umi4` pairing is considered a chimeric event, as the `umi1+umi3` pairing is more common. The `umi1+umi4` pairing therefore does NOT have a representative file in the `bin` output directory.

### Output Directory Content Description
The contents of the directory are as follows:

* Head directory (ends in `ConSeqUMI-umi-YYYYMMDD-HHMMSS`)
  * bins
  * data_analysis
    * chimera_summary_of_starcode_matches.csv
    * read_error_summary.csv
    * starcode_output_for_bottom_umis.csv
    * starcode_output_for_top_umis.csv

Contents are described as following:

* `bins`: contains `fastq` files of extracted target sequences. In effect, these are the nanopore sequences where all superfluous sequences (adapters, UMIs, amplifier sequences etc.) have been removed. Each `fastq` file contains sequences that were binned by a specific UMI pairing.
* `data_analysis/chimera_summary_of_starcode_matches.csv`: Describes the UMI pairings, including chimeric events that were identified and discarded. This file has the following columns:
  * `top UMI`: The nucleotide sequence that summarizes a top UMI cluster, as determined by starcode.
  * `bottom UMI`: The nucleotide sequence that summarizes a bottom UMI cluster, as determined by starcode.
  * `Number of Reads`: The number of reads that had this top UMI/bottom UMI pairing.
  * `Read Identifiers`: The indices of the reads that had this top UMI/bottom UMI pairing, separated by "/" characters.
  * `Is A Chimera`: Indicates if the UMI pairing was determined to be a chimeric event. `0` indicates the pairing is NOT a chimeric event, `1` indicates that it is.
* `data_analysis/read_error_summary.csv`: Describes which input reads were accepted vs which were discarded and why.
  * `Read ID`: Read ID as provided in the input `fastq` file. In this way one can look up specific reads if they have further questions.
  * `Adapter not found`: Binary indicating if all the required adapters were found. `0` means all adapters were found, `1` means at least one required adapter was not found.
  * `Top UMI not found`: Binary indicating if, after all adapters were found, the top UMI was not found. At present, "not found" means the UMI was less than 8 nucleotides long.
  * `Bottom UMI not found`: Binary indicating if, after all adapters were found, the bottom UMI was not found. At present, "not found" means the UMI was less than 8 nucleotides long.
  * `Target sequence not found`: Binary indicating if, after all adapters were found, the target sequence was not found. At present, "not found" means the target sequence was completely empty.
* `data_analysis/starcode_output_for_bottom_umis.csv`: Describes the bottom UMI clustering output from starcode. 
  * `umi`: The UMI cluster representative.
  * `count`: The number of UMIs that belong to the cluster.
  * `readIndices`: The indices of the reads that produced the UMIs in the cluster, separated by commas.
* `data_analysis/starcode_output_for_top_umis.csv`: Identical to `data_analysis/starcode_output_for_bottom_umis.csv` output, but for top UMIs.

## Output Directory Title
This is only an option for using the GUI. Effectively, this adds to the end of `Output Directory File` option. For example, if you want the created output directory to include a title like "barcode01," you would write "barcode01" in this field.

## Adapter File Path
### Explanation of Adapters
This file contains the four adapters (top/bottom, front/back) required as described in the read description.

### Adapter File Requirements
* Must be an existing file.
* The file must end in `.txt`.
* The file must contain only 4 lines.
* Each line in the file can only consist of A, T, C, or G characters.

### Adapter File Description
Referencing the read description at the top of this page, the adapter file needs to have four lines, one for each of the following adapters IN ORDER:
* top front adapter, or -f
* top back adapter, or -F
* bottom front adapter, or -r
* bottom back adapter, or -R

## UMI Length
###Explanation of UMI Length Setting
This indicates the expected length of UMIs to be extracted from reads. Providing this is optional. When not provided, UMIs are identified solely through identifying the surrounding adapters. When provided, the external "front" adapter at the top and bottom is considered optional. If the "front" adapter is not found, the UMI will be considered the UMI-length-long sequence prior to an identified "back" adapter.

This option was included because there were instances in testing where reads were not fully sequenced, and an external adapter was not included. Because the UMI can technically still be identified without that external adapter, this option was included. 

### UMI Length Requirements
* Must be an integer.
* Must be greater than 10. Below 10 it is expected that the random chance of repeat UMI sequence generation is too high.