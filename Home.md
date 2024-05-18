This details the efforts associated with running some of the modules in the TopFit package detailed [here](https://github.com/YuchiQiu/TopFit). The main paper is [here](https://www.nature.com/articles/s43588-022-00394-y).
The GitHub summarizes the modules involved in processing data. 

Some of these are specific versions of various python modules whereas others are independent open source projects on GitHub such as ESM which are fully-featured projects with code and pre-built models which themselves require other modules or specific versions of support modules. To be clear, it's not always obvious how to structure a top to bottom processing flow and it is only through experimentation that things start to make sense. 

From what I can see there are thee Honda environments to work with one of which requires the use of Theano which is an older Deep Learning module that has been superseded by more modern frameworks such as PyTorch. Oddly, the TopFit repo has the .yml files for only two of the environments. 

The other environment is something they refer to near the top of the README where they list about 15 or so Python models generally necessary to implement the methods described in the paper. So some of the activities might require the activation of one of the environments to complete the work.




## VAE 

I started with the DeepSequence VAE because it was the Theano.

