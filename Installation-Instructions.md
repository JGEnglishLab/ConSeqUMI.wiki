# Installation Instructions

## 1. Directory Setup

In general, it is recommended you follow these instructions in a directory specific to your project (something like a directory called `~/Desktop/conseq/`, for example). You could do this by typing something like the following at the command line:

```
mkdir ~/Desktop/conseq
cd ~/Desktop/conseq
```

## 2. Basic Installation

### 2.1. Conda Environment
It is recommended you create an [anaconda](https://docs.anaconda.com/anaconda/install/) environment with python for installing all the necessary packages. Presuming you have `anaconda` installed, you can create a python environment with the following commands from the command line:

```
conda create -y -n conseq
conda activate conseq
```

If you are planning on using Medaka, you will need to run the following commands.

```
conda install python=3.8
```

Bear in mind that medaka tends to have problems. If you are running into those problems or otherwise are not planning on running medaka, don't worry about setting a specific version of python. Just run:

```
conda install python
```

### 2.2. ConSeqUMI Dependencies (pairwise consensus method automatically included)

It is recommended you complete these steps starting in the `~/Desktop/conseq` directory indicated at the top of the page.

Clone this repository and download the dependencies with the following commands.

```
git clone https://github.com/JGEnglishLab/ConSeqUMI.git
cd ConSeqUMI
pip install -e .
cd ..
```

### 2.3. Starcode Installation

It is recommended you complete these steps starting in the `~/Desktop/conseq` directory indicated at the top of the page.

You will need to download [starcode](https://github.com/gui11aume/starcode) using the code below.

```
git clone https://github.com/gui11aume/starcode.git
cd starcode
make
```

This will make a `starcode` executable that you will need to place in your `PATH`. Let's put it specifically in the `bin` folder of this conda environment. To find where that bin folder is, enter the following command:

```
$PATH
```

You will see several paths separated by `:` characters appear, each one generally ending in `bin`. You should see one like the following if you have been following this tutorial from the beginning:

```
<other parent directories>/envs/conseq/bin
```

Copy and paste this specific line into the below code:

```
mv starcode [PASTE HERE]
```

### 2.4. Lamassemble (optional)

You will need to download [lamassemble](https://gitlab.com/mcfrith/lamassemble/) separately. Instructions for downloading `lamassemble` can be found in their repository, but for simplicity they are listed here as well. From the command line enter:

```
conda install -c bioconda lamassemble
```

At present, these instructions download an outdated version of the `lastal` dependency, so you will also need to run:

```
conda install -c bioconda last==1254
```

Lastly, in accordance with the website instructions, a last-train file needs to be present for `lamassemble` to run properly. Here are instructions for doing so:

1. Download [promethion.mat](https://gitlab.com/mcfrith/lamassemble/-/blob/master/train/promethion.mat) from the lamassemble website.
2. Move promethion.mat to the `ConSeqUMI/dependencies_download` folder. This will be in the `ConSeqUMI` directory made in step 2.2.
3. Figure out the complete path to the promethion.mat file. If you enter the `ConSeqUMI/dependencies_download` file and enter `pwd` it will give you the path to that directory. For example, the path to the file on the author's computer is `/Users/calebcranney/Documents/Projects/JGEnglishLab/ConSeqUMI/dependencies_download/promethion.mat`.
4. Open `ConSeqUMI/src/ConSeqUMI/consensus/config.py` in a text editor and replace `[PATH TO LAST-TRAIN FILE]` with the complete path to the promethion.mat file. Don't forget to save your changes!

### 2.5. Medaka (optional)

You will need to download [medaka](https://github.com/nanoporetech/medaka) independently. Below are some instructions that have worked for this program before.

#### 2.5.1. Ubuntu Installation Instructions
Enter the following:

```
pip install medaka
```

#### 2.5.2. Mac Installation Instructions

It is recommended you complete these steps starting in the `~/Desktop/conseq` directory indicated at the top of the page.

It is recommended you go to their website for instructions on how to install it. However, because this package can be difficult to download especially for Mac users, I will include step-by-step instructions that worked for an M1 Mac computer.

```
conda install -c anaconda git-lfs
git clone https://github.com/nanoporetech/medaka.git --branch v1.5.0
cd medaka
make install
. ./venv/bin/activate
```

This will start a python-based environment called "medaka" that will work along with the "conseq" conda environment created earlier.

## 3. Running ConseqUMI

Every time you open a new terminal, you will need to re-activate the conda environment created above. This is done by running:

```
conda activate conseq
```

Furthermore, if you are using medaka USING THE MAC INSTRUCTIONS ABOVE, you will need to start the python environment created above as well.

```
cd [PATH TO MEDAKA DOWNLOAD]/medaka
. ./venv/bin/activate
```

While in this environment, you can run the following to start the user-friendly GUI.

```
conseq
```

And to see command line help, type:

```
conseq -h
```

When you are finished, you can deactivate the environment(s) with the following commands. Note that closing the terminal will automatically close the environment(s).

If you are in the medaka environment, enter the following:

```
deactivate
```

Regardless, you should then enter the following:

```
conda deactivate
```
