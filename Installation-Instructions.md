# ConseqUMI

## Basic Installation

### Conda Environment by Consensus Algorithm
It is recommended you create an [anaconda](https://docs.anaconda.com/anaconda/install/) environment with python for installing all the necessary packages. Presuming you have `anaconda` installed, you can create a python environment with the following commands from the command line:

```
conda create -y -n conseq
conda activate conseq
```

If you are planning on using Medaka, you will need to run the following commands.

```
conda install python=3.6
conda install mamba
```

Bear in mind that medaka tends to have problems. If you are running into those problems, just download python.

```
conda install python
```

#### Medaka

You will need to download [medaka](https://github.com/nanoporetech/medaka) separately. Instructions for downloading `medaka` can be found in their repository, but for simplicity they are listed here as well. I am including the download of `mamba`, a faster way to download `conda` packages.

```
mamba install -c conda-forge -c bioconda medaka
```

Or, if mamba is giving you grief, you can do the following instead. This will take longer, though.

```
conda install -c conda-forge -c bioconda medaka
```

To adjust the default medaka settings used by this program, edit the `medakaCommandLine` variable in the `consensus_generators/config.py` file.

#### Lamassemble

You will need to download [lamassemble](https://gitlab.com/mcfrith/lamassemble/) separately. Instructions for downloading `lamassemble` can be found in their repository, but for simplicity they are listed here as well. From the command line enter:

`conda install -c bioconda lamassemble`

At present, these instructions download an outdated version of the `lastal` dependency, so you will also need to run:

`conda update last`

Lastly, in accordance with the website instructions, a last-train file needs to be present for `lamassemble` to run properly. From the gitlab repository copy `lamassemble/train/promethion.mat` into this repository's `dependencies_download` folder.

To adjust the default lamassemble settings used by this program, edit the `lamassembleCommandLine` variable in the `consensus_generators/config.py` file.

### Package dependencies

Clone this repository and download the dependencies with the following commands.

```
git clone https://github.com/JGEnglishLab/ConSeqUMI.git
cd ConSeqUMI
pip install .
```

## Starcode Installation

**NOTE: This step will be skipped for pairwise-only conda environment in the future.**

You will need to download [starcode](https://github.com/gui11aume/starcode) using the three steps below.

1. Clone the starcode github repository.
2. `cd` into the repository. Enter `make`. Executables should be available in the repository now.
3. Move the executables into the necessary `bin` directory, or change your PATH variable to point to these directories. 

## Running ConseqUMI

Run `conseq` to start a user-friendly GUI. For command line instructions, run `conseq -h`.
