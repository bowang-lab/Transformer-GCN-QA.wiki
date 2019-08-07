This document presents step-by-step instructions for installing and training this package on various compute clusters.

## Compute Canada

These instructions will be written for the [Béluga](https://docs.computecanada.ca/wiki/B%C3%A9luga/en) cluster in particular, but usage across all Compute Canada (CC) clusters should be nearly identical.

### Installation

Start by SSH'ing into a login node, e.g.

```sh
$ ssh <username>@beluga.computecanada.ca
```

Then clone the repo to your `PROJECT` folder

```sh
# "def-someuser" will be the group you belong to
$ PROJECT_DIR=~/projects/<def-someuser>/<username>
$ cd $PROJECT_DIR
$ git clone https://github.com/bowang-lab/Transformer-GCN-QA.git
$ cd Transformer-GCN-QA
```

Next, we will create an environment and install the package and all its dependencies. Note, you only need to do this _once_.

```sh
# Path to where the environment will be created
$ ENVDIR=~/transformer-gcn-qa

# Create a virtual environment
$ module load python/3.7 cuda/10.0
$ virtualenv --no-download --python=python3.7 $ENVDIR
$ source $ENVDIR/bin/activate
(transformer-gcn-qa) $ pip install --upgrade pip

# Packages available in the CC wheelhouse
(transformer-gcn-qa) $ pip install spacy neuralcoref torch pytorch-pretrained-bert tensorboard torch-scatter torch-sparse torch-cluster torch-geometric  --no-index

# Install the nightly build of PyTorch (TEMPORARY)
(transformer-gcn-qa) $ pip install torch_nightly -f https://download.pytorch.org/whl/nightly/cu100/torch_nightly.html

# Install Transformer-GCN-QA
(transformer-gcn-qa) $ pip install -e .

# Download and Install a SpaCy model
python -m spacy download en-core-web-lg

# Keep track of all requirements in this env so it can be recreated (OPTIONAL)
(transformer-gcn-qa) $ pip freeze > cc_requirements.txt
```

### Downloading the datasets

Make a directory to store your datasets, e.g.

```sh
(transformer-gcn-qa) $ mkdir $PROJECT_DIR/Transformer-GCN-QA/datasets
```

Download the qangaroo datasets from [here](https://drive.google.com/file/d/1ytVZ4AhubFDOEL7o7XrIRIyhU8g9wvKA/view) and unzip them in this directory.

### Download a BERT model

Because the compute nodes are air-gapped, you will need to download a BERT model on the login node. Note that you only have to do this _once_.

- If you want to use the default BERT model (bert-base-uncased ; recommended), simply call a training session and cancel it as soon as training begins

```
(transformer-gcn-qa) $ python -m src.cli.train -i path/to/preprocessed/wiki/or/medhop
```

- If you want to use one of the BERT models from [pytorch-transformers](https://huggingface.co/pytorch-transformers/index.html) (see [here](https://huggingface.co/pytorch-transformers/pretrained_models.html) for list of pre-trained BERT models), first set `src.constants.PRETRAINED_BERT_MODEL` to your model name and run a training session, cancelling it as soon as training begins (as above).

- If you want to supply your own model, simply set `src.constants.PRETRAINED_BERT_MODEL` to your model's path on disk. There is no need to run a training session.

### Training
 
To train the model, you will need to create a `train.sh` script. For example:

```bash
#!/bin/bash
#SBATCH --account=def-someuser
# Requested resources
#SBATCH --nodes=1
#SBATCH --mem=0
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=10 
# Wall time and job details
#SBATCH --time=1:00:00
#SBATCH --job-name=example
#SBATCH --output=$SCRATCH/output/%j.txt
# Emails me when job starts, ends or fails
#SBATCH --mail-user=example@gmail.com
#SBATCH --mail-type=ALL
# Use this command to run the same job interactively
# salloc --account=def-someuser --nodes=1 --mem=0 --gres=gpu:1 --cpus-per-task=10 --time=0:30:00

# Load required models and activate the enviornment
ENVDIR=~/transformer-gcn-qa/
WORKDIR=/home/johnmg/projects/def-someuser/johnmg/Transformer-GCN-QA

module load python/3.7 cuda/10.0
source $ENVDIR/bin/activate

cd $WORKDIR

# Train the model
python -m src.cli.train -i path/to/preprocessed/wiki/or/medhop --rgcn_size 512 --evaluation_steps 2
```
Submit this job to the queue with `sbatch train.sh`. To run the same job interactively, use

```sh
salloc --account=def-someuser --nodes=1 --mem=0 --gres=gpu:1 --cpus-per-task=10 --time=0:30:00
```

> Note, on Beluga, you should use a maximum of 10 CPUs per GPU requested.


