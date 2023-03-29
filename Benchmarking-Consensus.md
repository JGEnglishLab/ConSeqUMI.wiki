This is an optional step for processing the data produced by the [English lab protocol name] after the UMI Processing step.

# Benchmarking Consensus
## Introduction

The overall intent of ConSeqUMI is to generate consensus sequences of nanopore sequencing reads. When generating these consensus sequences, however, there are a number of factors that can impact the quality of those consensus sequences that cannot be determined in advance. For example, it is generally understood that an accurate consensus generation is dependent on the number of nanopore sequencing reads that were used to generate it. But determining the minimum number of reads can vary depending on the consensus generation method, the quality of the basecalling software, the efficiency of the nanopore sequencing method, and ultimately the standards of the scientist. This step is purely for determining the accuracy of consensus generation methods by subsampling reads from a bin at set quantities (1 read, 10 reads, 20 reads etc.) and determining how closely the generated consensus conforms to the expected consensus.

## Command Line Help Text
```
usage: conseq benchmark [-h] -i INPUT -o OUTPUT [-r REFERENCE] [-c CONSENSUSALGORITHM] [-int INTERVALS] [-iter ITERATIONS] [-p PROCESSNUM]

options:
  -h, --help            show this help message and exit
  -i INPUT, --input INPUT
                        Path to a fastq file. Note that the fastq file should contain sequences that contribute to a single consensus. If directing at the 'umi' command output, this will be in the 'bins' directory in the 'umi' command output.
  -o OUTPUT, --output OUTPUT
                        Path for folder output. Folder should not currently exist.
  -r REFERENCE, --reference REFERENCE
                        Path to a reference fasta file. The reads in the input file should create a consensus that matches the reference. If no file is provided, the reference consensus sequence will be generated using all of the input reads before benchmarking.
  -c CONSENSUSALGORITHM, --consensusAlgorithm CONSENSUSALGORITHM
                        An option between two consensus sequence algorithms. Default is a customized algorithm that relies on pairwise alignment, which can be slow for larger sequences. Options: pairwise (default), lamassemble
  -int INTERVALS, --intervals INTERVALS
                        Intervals at which benchmarking standards are set. Default is 10. For example, at default, the program will select 10 random target sequences to generate a consensus sequence, then 20 etc. Users can also provide a comma-delimited list of integers
                        to specify specific intervals. If provided '10,25' the program will only evaluate subsamples of sizes 10 and 25.
  -iter ITERATIONS, --iterations ITERATIONS
                        Number of iterations that occur at each interval. Default is 100. For example, at default, the program will generate a consensus sequence 100 times from randomly selecting 10 sequences, then 100 times for 20 sequences etc.
  -p PROCESSNUM, --processNum PROCESSNUM
                        Number of processes to run. By default it will only use 1. If you enter a number beyond the number of processes your computer is capable of, the number of processes will automatically be set to the maximum level for your computer.
```

## GUI
Here is what the GUI looks like, with descriptions provided below.

![Screenshot 2023-03-29 at 10 53 15 AM](https://user-images.githubusercontent.com/11773171/228620902-0bbd9196-68cd-431d-8da0-cbea05a7c4bb.png)

# Files and Settings - GUI
## Input Directory Path
### Explanation of Input
Here you enter the path to a specific `fastq` file that contains reads that all contribute to an expected consensus sequence. For those running the ConSeqUMI pipeline, this is generally one of the files in the UMI Processing output `bins` directory. It is generally recommended that you use the lowest-numbered bin file, as the lower-numbered bins (at the top of a file window if looking at it on your desktop) have more reads in them than higher-numbered bins.
### Input Requirements
* Must be a file, not a directory.
* File must exist.
* File must be a `.fastq` or `.fq` file.

## Output Directory Path
### Explanation of Output
ConSeqUMI creates a new directory with a unique date and time in the directory name where all output files are written to. 
### Output Requirements
* Must not be a file.
* If the directory name already exists, a new directory will be created inside it.
* The directory must have an existing parent directory.

### Output Directory Content Description
The contents of the directory are as follows:

* Head directory (ends in `ConSeqUMI-benchmark-YYYYMMDD-HHMMSS`)
  * benchmark-[consensus algorithm method]-YYYYMMDD-HHMMSS
  * input.fastq
  * reference.fasta

Contents are described as following:

* `benchmark-[tag]`: 
  * `interval`: The interval number is the number of sequences that were used to generate the consensus sequence. As a baseline, all benchmark files include an interval of `1`. These benchmark lines refer to comparing a single read sequence to the expected consensus sequence, providing a baseline distance between reads and consensus.
  * `iteration`: The repeat number of a specific interval number.
  * `referenceSequence`: A copy of the reference sequence used to evaluate the generated consensus sequence.
  * `benchmarkSequence`: The generated consensus sequence for a single iteration of a given interval.
  * `levenshteinDistance`: The levenshtein distance between the reference sequence and the benchmark sequence.
  * `originalNumberOfSequences`: The number of reads that were in the original Input File Path file.
* `input.fastq`: A copy of the file provided as the Input File Path option.
* `reference.fasta`: A copy of the sequence used as reference to evaluate the accuracy of each generated consensus sequence.

## Output Directory Title
This is only an option for using the GUI. Effectively, this adds to the end of `Output Directory File` option. For example, if you want the created output directory to include a title like "barcode01," you would write "barcode01" in this field.

## Reference File Path
### Explanation of Reference
This is the path to a reference consensus sequence to evaluate the accuracy of each generated consensus. This is optional, as there are situations where the expected consensus sequence is hard to pin down. In those cases and by default, the program will generate a consensus from all of the reads provided as a reference for benchmark consensuses generated by given subsets of the reads.

### Reference Requirements
* Must be a file, not a directory.
* File must exist.
* File must be a `.fasta` or `.fa` file.

## Consensus Algorithm
There are three options provided. See [link to other wiki] for a description of each algorithm.
* pairwise
* lamassemble
* medaka

## Benchmark Subsample Sizes
### Explanation of Benchmark Subsample Sizes setting
This option indicates the benchmark subsample step size for generating test consensus sequences. By default this is 10, indicating that subsample sizes will be multiples of 10 after 1 (1, 10, 20 etc.). These will continue until the total number of reads is reached.

Alternatively, end users can provide a list to specify the exact intervals that will be used by the program. This would need to be as a comma-separated list of integers. This For example, if the end user provided '10,25' for the benchmark interval, the program would ONLY generate sequences from subsamples of size 10 and 25.

### Benchmark Subsample Sizes Requirements
* Must be an integer.
* Must be greater than 0.
* If providing a list of intervals they must be separated by commas.

## Iteration Number
### Explanation of Iteration Number Setting
This option indicates the number of times each interval will be repeated. By default this is 100. So in the case where the Benchmark Intervals is 10, then there will be 100 subsamplings of size 1, 10, 20 etc. each.

### Iteration Number Requirements
* Must be an integer.
* Must be greater than 0.

## Process Number
### Explanation of Process Number Setting
Number of processes to run. Various computers have the ability to run more than one process at the same time, substantially speeding up programs it runs. By default it will only use 1. If you enter a number beyond the number of processes your computer is capable of, the number of processes will automatically be set to the maximum level for your computer.

### Process Number Requirements
* Must be an integer.
* Must be greater than 0.