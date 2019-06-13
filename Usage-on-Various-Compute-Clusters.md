This document presents step-by-step instructions for installing and training this package on various compute clusters.

## Compute Canada

These instructions will be written for the [Béluga](https://docs.computecanada.ca/wiki/B%C3%A9luga/en) cluster in particular, but usage across all Compute Canada (CC) clusters should be nearly identical.

### Installation

First, clone the repo to your `PROJECT` folder

```
$ cd ~/projects/def-someuser/username
$ git clone https://github.com/berc-uoft/Transformer-GCN-QA.git 
$ cd Transformer-GCN-QA
```

Next, we will create an environment and install the package on a login node. 

First, remove the SpaCy language model from `requirements.txt` by deleting the following line (e.g. using `vim` or `nano`)

```
# SpaCy language model, straight from GitHub
https://github.com/explosion/spacy-models/releases/download/en_core_web_lg-2.1.0/en_core_web_lg-2.1.0.tar.gz
```

We will install this dependency directly. Then create the environment and install the package

```
$ module load python/3.7 cuda/10
$ ENVDIR=~/transformer-gcn-qa
$ virtualenv --no-download $ENVDIR
$ source $ENVDIR/bin/activate
(transformer-gcn-qa) $ pip install --upgrade pip
# Install Torch seperately to make sure we get the latest version avail on CC
(transformer-gcn-qa) $ pip install torch==1.1.0 --no-index
(transformer-gcn-qa) $ pip install --no-index -r requirements.txt
(transformer-gcn-qa) $ python -m spacy download en_core_web_lg
(transformer-gcn-qa) $ pip install --verbose --no-cache-dir torch-scatter --no-index
(transformer-gcn-qa) $ pip install --verbose --no-cache-dir torch-sparse --no-index
(transformer-gcn-qa) $ pip install --verbose --no-cache-dir torch-cluster --no-index
(transformer-gcn-qa) $ pip install torch-geometric --no-index
# Optional, keep track of all requirements in this env so it can be recreated
(transformer-gcn-qa) $ pip freeze > compute_node_requirements.txt
```

### Download a BERT model

Because the compute nodes are air-gapped, you will need to download a BERT model on the login node. Note that you only have to do this _once!_.

- If you want to use the default BERT model (recommended), simply call a training session and cancel it as soon as training begins

```
(transformer-gcn-qa) $ python -m src.cli.train -i path/to/preprocessed/wiki/or/medhop
```

- If you want to use one of the BERT models from [pytorch-pretrained-bert](https://github.com/huggingface/pytorch-pretrained-BERT) (see [here](https://github.com/huggingface/pytorch-pretrained-BERT/blob/2a329c61868b20faee115a78bdcaf660ff74cf41/pytorch_pretrained_bert/modeling.py#L536) for list of pre-trained BERT models), first set `src.constants.PRETRAINED_BERT_MODEL` to your model name and run a training session, cancelling it as soon as training beings (as above).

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
#SBATCH --output=$SCRATCH/output/example_%j.txt
# Emails me when job starts, ends or fails
#SBATCH --mail-user=example@gmail.com
#SBATCH --mail-type=ALL
# Use this command to run the same job interactively
# salloc --account=def-gbader --nodes=1 --mem=0 --gres=gpu:1 --cpus-per-task=10 --time=0:30:00

# Load required models and activate the enviornment
ENVDIR=~/transformer-gcn-qa/

module load python/3.7 cuda/10.0
source $ENVDIR/env/bin/activate

# Train the model
python -m src.cli.train -i path/to/preprocessed/wiki/or/medhop --rgcn_size 512 --evaluation_steps 2
```

Submit this job with `sbatch train.sh`.


