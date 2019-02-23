# Objectives:
* Download the Dataset as listed in Project Dataset as provided in Project Sheet.
* Perform Basic NLP (Tokenization, Lemmatization) on top of image captions.
* Report the Image Statistics based on each word after the processing.
* Sample images based on words in project theme and perform SIFT Feature Extraction.

## **Download the Dataset as listed in Project Dataset as provided in Project Sheet.**

* Downloaded SBU Dataset from http://www.cs.virginia.edu/~vicente/sbucaptions/
* Created a CSV(**SBU_captioned_photo_dataset**) using SBU_captioned_photo_dataset_captions and SBU_captioned_photo_dataset_urls text files in the dataset

![Dataset](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab1/Documentation/Dataset.PNG)


## **Perform Basic NLP (Tokenization, Lemmatization) on top of image captions**

![Libraries used](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab1/Documentation/Libraries.PNG)

Above are different libraries used for performing Tokenization and  Lemmatization

![Keywords](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab1/Documentation/Keywords.PNG)

* Used **'yellow', 'red', 'stop', 'road','traffic'** as Keywords for compressing dataset size
* Used Punctuation and stop words to clean the data later

![Tokenization](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab1/Documentation/Tokenization.PNG)

* Read the CSV data into 2 arrays **Captions** and **Urls**, and converted each caption into tokens of words
* **Removed Punctuations** from the tokens
* **Removed Stop words** from the tokens


![Lemmetization](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab1/Documentation/Lemmetization.PNG)

* Removed duplicates from token list.
* From the set of tokens for each caption, found the word after Lemmetization.
* Stored count of each keywords against tokens across all the captions for later use
* Filtered the captions and Urls which contains tokens and stored into 2 new arrays **my_captions** and **my_urls**.
* Stored these 2 arrays into 2 new columns in a CSV called **NewDataSet** 
* Created different arrays for storing images based on keywords

## **Report the Image Statistics based on each word after the processing**

![Statistics](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab1/Documentation/Statistics.PNG)

* Above is the code and Output after performing Image statistics using keywords.
* Used Matlplotllib library for visualization

## **Sample images based on words in project theme**

![Sampling](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab1/Documentation/Sampling.PNG)

Created Folders for each of the keywords
Downloading the images from Urls using Urlllib library

![Folders](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab1/Documentation/sampling_folders.PNG)

## **Perform SIFT Feature Extraction**

![Interest Points](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab1/Documentation/Interest%20Points.PNG)

![Image Matches](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab1/Documentation/Image%20matches.PNG)

![Function Call](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab1/Documentation/result.PNG)

![1](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab1/Documentation/IntPoints.PNG)

![2](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab1/Documentation/IntPoints2.PNG)

![3](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab1/Documentation/IntPoints3.PNG)

![4](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab1/Documentation/IntPoints4.PNG)