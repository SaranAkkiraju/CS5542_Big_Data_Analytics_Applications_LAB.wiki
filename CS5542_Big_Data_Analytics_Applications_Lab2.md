# **Objective**
**Image Caption Generator**

* Generate captions for your own dataset using the Show and Tell model
* Generate 4 captions for each image. (Beam Search3. k=4)
* Report your accuracy in any of BLEU, CIDER, METEOR and ROGUE measures.

## Preprocessing
![Images](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab2/Documentation/Images.PNG)

![Data_CSV](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab2/Documentation/Datacsv.PNG)

* Downloaded all the images of the dataset into a folder.
* Generated a csv file with Urls of Images and Captions corresponding to Images as columns.
* Used the columns of Captions in the Csv as Ground Truth.

## **Generate captions for your own dataset using the Show and Tell model**

![Dataset](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab2/Documentation/Dataset.PNG)

* Loading all the images stored in the imgs folder.
* Sorted them in order to have a reference of its caption to compare later.

## **Generate 4 captions for each image. (Beam Search3. k=4)**

![Caption4](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab2/Documentation/Caption4.PNG)

* Updated beam_size to 4 in Caption Generator to generate 4 captions instead of 3 

## **Report your accuracy in any of BLEU, CIDER, METEOR and ROGUE measures**

![Output](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab2/Documentation/Bleu_and_rouge.PNG)

![Code](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab2/Documentation/Bleu_and_rough_code.PNG)
