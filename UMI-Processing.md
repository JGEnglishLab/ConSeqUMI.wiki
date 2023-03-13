This is the first step for processing the data produced by the [English lab protocol name].

# Inputs
## Input Directory Path

### Explanation of Input
Here you enter the path to the directory of `fastq` files that are outputs from nanopore sequencing and basecalling. In general summary, reads are expected to appear in the following format:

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

The program can interpret the reverse complement version of such a read as well.

