#Exact Asymptotics for the Scan Statistic and Fast Alternatives

##Paper

You can find the latex file and all of the images in the *writing* folder.  Notice that the authors claim any copyright, and reproduction should only occur with their permission.

The arXiv location for the paper can be found here: [1409.7127](http://arxiv.org/abs/1409.7127)

##Code

There were two iterations of the code.  
1. The first is using basic python packages such as numpy and scipy.  It can be found in the *code/scan* folder.  
2. The second is an implementation using the deep neural network package: [Theano](http://deeplearning.net/software/theano/).  It is optimized for using an NVIDIA GPU and the cuda software package for deep neural networks, CUdnn, and it can be found in the *code/cuda* folder.  The installation can be very difficult, so we provide an Amazon AWS machine image- ami-58884c38 -which can be found on the EC2 AMI registry.  This way you can reproduce the experiments by starting this instance on a GPU instance (notice: there is a cost).  

