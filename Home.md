Welcome to the Object Detection TensorFlow wiki!

TensorFlow is an Open-source software libraries developed by google to do varies of applications using numerical inputs. It is most used in Machine learning.

This tutorial will work with an existing model (MobileNet-) which contains hundreds of defined objects.

> It will be assumed that Python3 is already installed.


To start training your model with tensorflow, some configurations must be configured.

First, Downloads:

1. Anaconda3 prompt https://www.anaconda.com/products/individual#windows
2. Models-Master
3. Protons
4. Resporites files

Then, from the search bar type “Anaconda”, the Anaconda Prompt will pop. Click it!

Now in Anaconda3 window start the dependencies installation:

conda install tensorflow
pip install open box-python
pip install Cython
pip install pillow
pip install lxml
pip install jupyter

 
***

Second, move below files from the rasperotiy to models-master/research
- 1.1 Object
- 1.2 custom
- 1.3 custom
- proto.exe

***

Third, now to start implementing all together.

In the search bar type “jupyter notebook” open the application -> it will take you to jupyter website window

On the top bar there is “Upload” button, click it and upload the three files type ipynb in the models/research 

Then, open the 1.1 Object file. For first time opening, the models will be downloaded automatically from the internet from the Load part in the code.

Go through each part of the code and run it till the end without any error. You can change the photos tested in the code from the imgtest folder in models-master/research/object-detection 

You may face an error in importing tensorflow as tf which will be solved if you create an environment for installing the tensorflow, by the commands in the Anaconda3 prompt:

conda —-name newenv
conda activate newenv
conda install tensorflow 

