This is the second step for processing the data produced by the [English lab protocol name]. If following that protocol, you will need to complete the UMI Processing step first.

# Consensus Generation

## Introduction
This workflow takes `fastq` files where each file contains nanopore sequencing reads that represent multiple sequencing events of the same sequence, generates a consensus sequence from each and writes them to a single file.

## Command Line Help Text
For running this from the command line, the following text is provided.
```
usage: conseq cons [-h] -i INPUT -o OUTPUT [-c CONSENSUSALGORITHM] [-m MINIMUMREADS] [-p PROCESSNUM]

options:
  -h, --help            show this help message and exit
  -i INPUT, --input INPUT
                        Path to directory that only contains fastq files. Note that each individual fastq file should contain sequences that contribute to a single consensus. If directing at the 'umi' command output, this will be the 'bins' directory in the 'umi'
                        command output.
  -o OUTPUT, --output OUTPUT
                        Path for folder output. The folder will be created with a time stamp.
  -c CONSENSUSALGORITHM, --consensusAlgorithm CONSENSUSALGORITHM
                        An option between two consensus sequence algorithms. Default is a customized algorithm that relies on pairwise alignment, which can be slow for larger sequences. Options: pairwise (default), lamassemble
  -m MINIMUMREADS, --minimumReads MINIMUMREADS
                        Minimum number of cluster reads required to generate a consensus sequence. Default is 50.
  -p PROCESSNUM, --processNum PROCESSNUM
                        Number of processes to run. By default it will only use 1. If you enter a number beyond the number of processes your computer is capable of, the number of processes will automatically be set to the maximum level for your computer.
```

## GUI
Here is what the GUI looks like, with descriptions provided below.

![Screenshot 2023-03-29 at 10 53 33 AM](https://user-images.githubusercontent.com/11773171/228621995-171f6df7-e4c4-42aa-9266-21554ecc62de.png)

# Files and Settings - GUI
## Input Directory Path
### Explanation of Input
Here you enter the path to the directory of `fastq` files, where each file consists of reads that are nanopore sequence copies of a single consensus sequence. For those following the lab protocol, this directory is the `bins` directory in the UMI Processing output.
 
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

### Output Directory Content Description
The contents of the directory are as follows:

* Head directory (ends in `ConSeqUMI-consensus-YYYYMMDD-HHMMSS`)
  * consensus-[consensus algorithm method]-YYYYMMDD-HHMMSS

Contents are described as following:

* `consensus-[tag]`: 
## Output Directory Title
This is only an option for using the GUI. Effectively, this adds to the end of `Output Directory File` option. For example, if you want the created output directory to include a title like "barcode01," you would write "barcode01" in this field.

## Consensus Algorithm
There are three options provided. See [link to other wiki] for a description of each algorithm.
* pairwise
* lamassemble
* medaka

## Minimum Reads
### Explanation of Minimum Reads Setting
The minimum number of reads required to generate a consensus sequence. The default number is 50, though it is recommended that you determine the best minimum number of reads by running the Benchmarking Consensus workflow.

### Minimum Reads Requirements
* Must be an integer.
* Must be greater than 0.

## Process Number
### Explanation of Process Number Setting
Number of processes to run. Various computers have the ability to run more than one process at the same time, substantially speeding up programs it runs. By default it will only use 1. If you enter a number beyond the number of processes your computer is capable of, the number of processes will automatically be set to the maximum level for your computer.

### Process Number Requirements
* Must be an integer.
* Must be greater than 0.
