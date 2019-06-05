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

Next, create an enviornment and install the package on a login node. This is required to generate a `compute_node_requirements.txt` file which will contain all requirments to be installed for each queued job.

First, remove the SpaCy language model from `requirements.txt` by deleting the following line (e.g. using `vim` or `nano`)

```
# SpaCy language model, straight from GitHub
https://github.com/explosion/spacy-models/releases/download/en_core_web_lg-2.1.0/en_core_web_lg-2.1.0.tar.gz
```

The create the enviornment and install the package

```
$ module load python/3.7 cuda/10
$ ENVDIR=/tmp/$RANDOM
$ virtualenv --no-download $ENVDIR
$ source $ENVDIR/bin/activate
$ pip install --upgrade pip
$ pip install --no-index -r requirements.txt
$ pip install --verbose --no-cache-dir torch-scatter --no-index
$ pip install --verbose --no-cache-dir torch-sparse --no-index
$ pip install --verbose --no-cache-dir torch-cluster --no-index
$ pip install torch-geometric --no-index
$ pip freeze > compute_node_requirements.txt
$ deactivate
$ rm -rf $ENVDIR
```


