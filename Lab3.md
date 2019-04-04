**Submitted by : Saran Akkiraju**

**Class ID     : 1**

**Team         : 4**

# Objectives:
## Image Caption Generator:
1. Create your own Show and Tell Model using your dataset. (Describe why did you choose the dataset for creating the model)
1. Generate captions for your own dataset using the Show and Tellmodel.
1. Report your accuracy in BLEU, CIDER, METEOR and ROGUE measures.

## Data Analytics based on Unsupervised Learning

1. Perform analytics on your own dataset using a machine learning and Deep Learning based Unsupervised Learning.


## Create your own Show and Tell Model using your dataset

## Preprocess the caption data
* First, take the input i.e caption.txt file.
* Convert the text into lower and remove the punctuation

### Code
![Pre](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/Code1.PNG)


* Save the image id and the description in a text file 

* Make two different text file for train and validation

* The following sets are divided into 70:30 ratio. 

![gen](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/Code2.PNG)

### Extract Features

* First, give the images as "input" to the pre-trained model -"VGG MODEL" to get the image features out of it.
* We have removed the last layer for the extracting of the features not for the classification
* Store the image features and it is saved as "features.pkl" 
Reference link:- https://machinelearningmastery.com/use-pre-trained-vgg-model-classify-objects-photographs/

### Code
![extract](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/Code3.PNG)

### Output
![op1](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/Op1.PNG)
![Op2](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/OP2.PNG)


## Training a Deep Learning Model
* Give the train images, output features.pkl file and description.txt as inputs for the model.
* Load the datasets load_set()(this is used for loading)
* Give the descriptions.txt to "load_clean_descriptions()" which parses and makes a dictionary of caption with a startseq and endseq.It is used as a signal i.e end of the process.
![Code4](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/Code4.PNG)

* load_photo_features() will load the photo features and filter only what we needed

* to_lines() will convert the dictionary into a list of strings and create_tokenizer to fit a tokenizer. 
![code6](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/Code6.PNG)

* create_sequences() will transform the data into two input arrays.
   1. photo feature
   1. encoded text
* The above output is sent for next word sequence.
* Input text is encoded as integers ad fed into word embedding layer.
* The model gives the output i.e prediction as a probability distribution over other words.
* output data is encoded using one-hot.

![code7](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/Code7.PNG)
## Model
* The feature extractor model needs input photo features of a vector of 4096 elements.

* The sequence processor model needs input sequences with a predefined length which is fed to the embedding layer and followed by an LSTM layer with 256 memory units.

* Both of the above models produce 256 element vector and 50% dropout to avoid overfitting.

* At last decoder, the model combines both using an addition operation and fed to a dense 256 neuron layer that can predict the entire output vocabulary for the next word. 
![code5](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/Code5.PNG)
* Saving the best-trained model 
![code8](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/Code8.PNG)

### Output
![Op3](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/Op3.PNG)

## Generate the captions
Give the description.txt and tokenizer.pkl as input for generating the caption for the image

### Code
![Code](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/Code9.PNG)

### Measure the accuracy of the generated captions in BLEU and ROGUE

### code
![cd](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/code11.PNG)

### Output
![Op5](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/Op5.PNG)

## Data Analytics based on Unsupervised Learning
* Text classification is done with the help of K-Means Clustering.

* Give the captions data as input to the k-means.

* The number of clusters = 5 is given to the code.

* The code will form 5 clusters on the caption data

* Test a caption to which cluster it belongs

### Code
![Code10](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/Code10.PNG)

### Output
### Clusters & Prediction
![Op4](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/Op4.PNG)

## Libraries Installed:
* Keras
* Pylot
* Tensorflow
* nltk
