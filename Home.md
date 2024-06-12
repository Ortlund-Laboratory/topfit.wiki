This details the efforts associated with running some of the modules in the TopFit package detailed [here](https://github.com/YuchiQiu/TopFit). The main paper is [here](https://www.nature.com/articles/s43588-022-00394-y).
The GitHub summarizes the modules involved in processing data.  

Some of these are specific versions of various python modules whereas others are independent open source projects on GitHub such as ESM which are fully-featured projects with code and pre-built models which themselves require other modules or specific versions of support modules. 

## Work Flow

There is a suggested flow listed at the bottom of the README which provides **general** instructions on how to start with a PDB file. I say general because in running just the VAE programs I had to experiment to see where the programs expected the input to be as well as where any output would go. 

For example, the TopFit repo expects to have access to the DeepSequence repo structure. There are env variables in **vae_training.py** and it's possible more experimentation might yield a cleaner folder structure. Let's just say that it's something to keep in mind. 

## Conda Environments

From what I can see there are three conda environments to work with one of which requires the use of Theano which is an older Deep Learning module that has been superseded by more modern frameworks such as PyTorch. More on this in a moment.

The TopFit repo has the .yml files for only two of the environments but it's simple enough to create the third environment using the listed packages at least it appears so using the 12 or so modules listed at the top of the README.


| Conda Environment  | Related Modules / Files |
| ------------- | ------------- |
| deep_sequence  |vae_train.py <br> vae_inference.py |
| protein_fitness_prediction | eunirep_embedding.py <br> eunirep_inference.py <br> unirep_evotune.py |
| Topfit (no .yml in repo) | PST <br> TAPE <br> ESM <br> Ensemble Regression |

Here are some additional modules which themselves are Github projects with their own requirements both in terms of python packages and disk space associated with pre-trained weights and models.

| Modules  | Dependencies |
| ------------- | ------------- |
| PST  |VMD <br> Jackal <br> HERMES (optional to get Laplacians which is probably a good idea)|
| TAPE | tensorflow=1.13.0 <br> disk space for models|
| ESM | ESM-2 and Huggingface model |

## Theano vs PyTorch

The **deep_sequence** environment uses Theano and python 2.7 owing to the fact that Theano is pretty old and it's generally agreed that things like tensorflow / Keras and PyTorch have superseded it. This environment is needed only for the VAE section. To this end, while I could create the environment on **enterprise1** I couldn't seem to get by the "pygpu / libgpuarray" error which made it ineffective for using the GPU. I tried a large number of things to get it to work in **enterprise1** but finally abandoned it. 

I was, however, able to get the VAE working on an Amazon g4dn.xlarge instance with Ubuntu 20.04. I didn't have to do too much to get it to work with the 12.1 GPU drivers. Note that there are still error messages about theano not being able to find the right cudnn library but it still allocates the GPU.

## VAE

So I was able to run some test cases with the **vae_train.py** and **vae_inference.py** scripts. But it was not a turn-key experience. They had some test data they supplied but found that I needed to create and/or populate some folders within the TopFit repository. In particular I need to do the following:

### Creating folders

* Downloaded the DeepSequence and TopFit folders in a common folder such as /home/ubuntu/REPOS 
This isn't necessarily a requirement but it made it easier for me to manage. 

* Copy the alignments folder from DeepSequence over to the TopFit repo. Or, there is also a [download script](https://github.com/debbiemarkslab/DeepSequence/blob/master/examples/download_alignments.sh) in the DeepSequence repo folder that will download the alignments.

* I also had to create the **logs** folder within TopFit. 

* I also had to create a **params** folder inside the ~/mount/DeepSequence folder. 

* There is also a script in **TopFit/src/vae_inference.py** which, at the top, has instructions on modifying the **DeepSequence/DeepSequence/helper.py** script.

* In TopFit/src/vae_train.py change the following variable to reflect your environment

```
WORKING_DIR="/mnt/ufs18/home-015/qiuyuchi/PST_benchmark/DeepSequence/

to 

WORKING_DIR=/home/ubuntu/REPOS/DeepSequence
```

* If you get an import error about vae_train.py not finding DeepSequence then adjust the PYTHONPATH

```
export PYTOHNPATH=/home/ubuntu/REPOS/DeepSequence:$PYTHONPATH
```

To actually run an example involves the following. Make sure you have activate the DeepSequence environment which uses theano and Python version 2.7.

```
seed=1
uniprot=YAP1_HUMAN_1_b0.5

cd ~/REPOS/TopFit
THEANO_FLAGS='floatX=float32,device=cuda' python src/vae_train.py alignments/"$uniprot".a2m "$uniprot"_seed$seed $seed
```

Now, this should issue output for 300,000 iterations which will take quite some time to run. So you can edit **vae_train.py** to reduce that number to say 3,000.

### Creating multiple files for Training

So the above will generate just one file when it's best practice to generate several to average out performance. This is what the **seed** argument is for. This will generate 5 output files. This takes about 15 minutes.

```
#!/bin/bash

uniprot=YAP1_HUMAN_1_b0.5
for seed in {1..5}
do
    THEANO_FLAGS='floatX=float32,device=cuda' python src/vae_train.py alignments/"$uniprot".a2m "$uniprot"_seed$seed $seed
done

```

Training with different seed values means that the initial weights of the model and potentially the data shuffling are different for each run. This results in different models that can capture various aspects of the data.

After generating predictions from multiple models (each trained with a different seed), these predictions are averaged (or combined using another method) to produce the final output. This ensemble method often results in better generalization performance compared to a single model. To this end there is another script I wrote to implement the TopFit **vae_inference.py** file.

```
#!/bin/bash

uniprot=YAP1_HUMAN_1_b0.5
dataset=YAP1_HUMAN_Fields2012-singles-linear

for seed in {1..5}
do
   THEANO_FLAGS='floatX=float32,device=cuda' python src/vae_inference.py $uniprot data/"$dataset"/seqs.fasta data/"$dataset"/wt.fasta inference/
"$dataset"/ --seed $seed

done
```

This will generate output in the TopFit folder

```
TopFit/inference/YAP1_HUMAN_Fields2012-singles-linear
```

```
-rw-rw-r-- 1 ubuntu ubuntu 8260 Jun 12 22:41 elbo_seed5.npy
-rw-rw-r-- 1 ubuntu ubuntu 8266 Jun 12 22:38 elbo_seed4.npy
-rw-rw-r-- 1 ubuntu ubuntu 8259 Jun 12 22:35 elbo_seed3.npy
-rw-rw-r-- 1 ubuntu ubuntu 8260 Jun 12 22:32 elbo_seed2.npy
-rw-rw-r-- 1 ubuntu ubuntu 8262 Jun 12 22:29 elbo_seed1.npy
-rw-rw-r-- 1 ubuntu ubuntu 8262 Jun  4 18:02 elbo.npy
```

So next we have to merge these

```
python src/merge_elbo.py $dataset
```

This will create a combined file called **elbo.npy**


### Getting Results

So you now need to run the ensemble regression which uses the above files. I chose to do a 5 fold cross validation script:


```
#!/bin/bash

seed=1
dataset=YAP1_HUMAN_Fields2012-singles-linear
encoder=vae+PST
n_train=-1
reg_para=Inputs/RegressorPara_Ridge.csv

for seed in {1..5}
do
#python src/evaluate_singleprocess.py $dataset $encoder --seed $seed --n_train $n_train --reg_para $reg_para
    python src/evaluate_cv5.py $dataset $encoder --seed $seed --n_train $n_train --reg_para $reg_para
done

```

Next up we the results in "results_cv/YAP1_HUMAN_Fields2012-singles-linear/" Note you have to create the "results_cv/YAP1_HUMAN_Fields2012-singles-linear" folder. It won't do it for you. Therein you will see files like the following:


```
-rw-rw-r-- 1 ubuntu ubuntu 10529 Jun 12 23:06 results_vae+PST_n_seed1_cv0.npz
-rw-rw-r-- 1 ubuntu ubuntu 10530 Jun 12 23:11 results_vae+PST_n_seed2_cv0.npz
-rw-rw-r-- 1 ubuntu ubuntu 10530 Jun 12 23:12 results_vae+PST_n_seed3_cv0.npz
-rw-rw-r-- 1 ubuntu ubuntu 10530 Jun 12 23:12 results_vae+PST_n_seed4_cv0.npz
-rw-rw-r-- 1 ubuntu ubuntu 10529 Jun 12 23:12 results_vae+PST_n_seed5_cv0.npz
```

Let's get a single results file.


## PST Embedding

So the process of embedding using PST is described in the Github for TopFit. This example uses YAP1_HUMAN which is what is being used to illustrate a number of functions in TopFit. So I ran into various problems but got it to work. Here are some things to keep in mind. These variables have to be set.

```
export JACKALDIR=/home/ubuntu/jackal_64bit/bin/jackal.dir
export PATH=$PATH:/home/ubuntu/jackal_64bit/bin
```

### Editing file_path.py

So file_path.py lets you specify where things are but it also seems like the environment variables might override that (or vice versa). Can't be sure. So here is what I put into this file:

```
def software_path():
    vmd_path = '/usr/local/bin/'
    jackal_path = '/home/ubuntu/jackal_64bit/bin/'
    HERMES_path='/mnt/ufs18/home-015/qiuyuchi/software/HERMES/build/'

    path={'vmd_path':vmd_path,'jackal_path':jackal_path,'HERMES_path':HERMES_path}
    return path
```

## Generating files 

So according to the examples (the version I got to work) this will generate a series of output folders corresponding to **a** and **b** variables.

```
dataset=YAP1_HUMAN_Fields2012-singles-linear 
a=0 
b=319
python3 src/PST_embedding.py $dataset $a $b
```

You will see things like this:


```
0
running on >>>>>>>>>YAP1_HUMAN/LA173F/
4rex
PH0 done
PH0 done
PH12 done
PH12 done
PST done
PST done
1
running on >>>>>>>>>YAP1_HUMAN/LA173H/
4rex
PH0 done
PH0 done
PH12 done
PH12 done
PST done
PST done
```

If this is successful then you will need to run the following:

```
dataset=YAP1_HUMAN_Fields2012-singles-linear
python src/merge_PST.py $dataset
```