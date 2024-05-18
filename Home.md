This details the efforts associated with running some of the modules in the TopFit package detailed [here](https://github.com/YuchiQiu/TopFit). The main paper is [here](https://www.nature.com/articles/s43588-022-00394-y).
The GitHub summarizes the modules involved in processing data.  

Some of these are specific versions of various python modules whereas others are independent open source projects on GitHub such as ESM which are fully-featured projects with code and pre-built models which themselves require other modules or specific versions of support modules. 

## Conda Environments 
It's not always obvious how to structure a top to bottom processing flow and it is only through experimentation that things start to make sense. From what I can see there are three conda environments to work with one of which requires the use of Theano which is an older Deep Learning module that has been superseded by more modern frameworks such as PyTorch. More on this in a moment.

The TopFit repo has the .yml files for only two of the environments but it's simple enough to create the third environment using the listed packages at least it appears so using the 12 or so modules listed at the top of the README.


| Conda Environment  | Related Modules / Files |
| ------------- | ------------- |
| deep_sequence  |vae_train.py <br> vae_inference.py |
| protein_fitness_prediction | eunirep_embedding.py <br> eunirep_inference.py <br> unirep_evotune.py |
| Topfit (no .yml in repo) | PST <br> TAPE <br> ESM <br> Ensemble Regression |

| Modules  | Dependencies |
| ------------- | ------------- |
| PST  |VMD <br> Jackal <br> HERMES (optional to get Laplacians which is probably a good idea)|
| TAPE | tensorflow=1.13.0 <br> disk space for models|
| ESM | ESM-2 and Huggingface model |



## VAE 

I started with the DeepSequence VAE because it was the Theano.

