This is the first step for processing the data produced by the [English lab protocol name].

# UMI Processing

UMI stands for "Unique Molecular Identifier." They are nucleotide sequences, often randomized but of the same length. Our program uses UMIs to tag copies of a specific target sequence, allowing us to form a consensus sequence of multiple target sequences simultaneously. In data produced by the [English lab protocol name], reads are expected to appear in the following format (reverse complement can also be found):

`[nucleotides specific to PCR and other wetlab processes][top front adapter][top UMI][top back adapter][target sequence][bottom back adapter, reverse complement][bottom UMI, reverse complement][bottom front adapter, reverse complement][nucleotides specific to PCR and other wetlab processes, reverse complement]`

Or, broken down to see the overall structure:

* [nucleotides specific to PCR and other wetlab processes]
* * [top front adapter]
* * * [top UMI]
* * [top back adapter]
* [target sequence]
* * [bottom back adapter, reverse complement]
* * * [bottom UMI, reverse complement]
* * [bottom front adapter, reverse complement]
* [nucleotides specific to PCR and other wetlab processes, reverse complement]

In this breakdown, the adapters are known ahead of time, whereas the top and bottom UMIs are generally randomized. This UMI Processing step performs the following steps:

1. Extract the top UMI, bottom UMI, and target sequence of each read by identifying the previously-known adapters in the read.
   1. Reads where the adapters are not found or where the identified UMIs/target sequence are too short are rejected. The `data_analysis/read_error_summary.csv` described in the output provides an overview of what reads were rejected and why.
   2. Under default conditions all adapters are required to keep the read. However, by adjusting the UMI length option described below, you can loosen this requirement so that the external "front" adapters (top front adapter, bottom front adapter) become optional.
1. 


# Inputs
## Input Directory Path

### Explanation of Input
Here you enter the path to the directory of `fastq` files that are outputs from nanopore sequencing and basecalling. In general summary, reads are expected to appear in the following format:



### Input Requirements

* Directory must exist.
* Directory must only contain unzipped `fastq` files. Specific files that violate this standard will be pointed out by the program.

## Output Directory Path
### Explanation of Output

* Head directory (ends in `ConSeqUMI-umi-YYYYMMDD-HHMMSS`)
* * bins
* * * contains `fastq` files of extracted target sequences. Each file 


