## Problem Statement:

Make changes to the given source code as below:

1. Change the dataset to your own dataset and run the source code.

2. Print Accuracy and the Confusion Matrix.


## Image Classification:

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%2010/images/imageclassification.PNG)

**Supervised classification:**

Supervised classification uses the spectral signatures obtained from training samples to classify an image. With the assistance of the Image Classification toolbar, you can easily create training samples to represent the classes you want to extract. You can also easily create a signature file from the training samples, which is then used by the multivariate classification tools to classify the image.


### Steps for Random Forest Algorithm:

* Select random samples from a given dataset.

* Construct a decision tree for each sample and get a prediction result from each decision tree.

* Perform a vote for each predicted result.

* Select the prediction result with the most votes as the final prediction.


## Implementation:

Using dataset from Our Project, we have datasets based on 4 Image Categories:

* Fence
* Path
* Park 
* Trail

Divided dataset into Training and Testing Images.
For Image classification considering only subset of images.Following is a screenshots of images:

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%2010/images/images.PNG)

By making following changes to source code provided:

1. Changing Image Categories to keywords:

```
  val IMAGE_CATEGORIES = List("fence", "path", "park", "trail")
```

2. Changing Image dataset path poiting to Images:

```
object IPSettings {

  val PATH = "data3/"
  val INPUT_DIR = PATH + "train"
  val TEST_INPUT_DIR = PATH + "test"
  val FEATURES_PATH = PATH + "model/features"

  val KMEANS_PATH = PATH + "model/clusters"
  val HISTOGRAM_PATH = PATH + "model/histograms"
  val RANDOM_FOREST_PATH = PATH + "model/nbmodel"
}

```

3. Changing number of Classes to 4.

```
 val numClasses = 4
```


## Results and Evaluation:

Following are the results for project data:

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%2010/images/output1.PNG)


```
Predicting test image : trail as path
(1.0,3)
(0.0,3)
(3.0,3)
(3.0,3)
(3.0,3)
(3.0,1)
(2.0,1)
(1.0,1)
(1.0,1)
(3.0,1)
(0.0,2)
(0.0,2)
(1.0,2)
(2.0,2)
(2.0,2)
(1.0,0)
(0.0,0)
(0.0,0)
(1.0,0)
(2.0,0)
accuracy
0.45
 |=================== Confusion matrix ==========================
2.0  2.0  1.0  0.0  
0.0  2.0  1.0  2.0  
2.0  1.0  2.0  0.0  
1.0  1.0  0.0  3.0  
0.45

```


## Source code at
[Source Code](https://github.com/priyankag110/CS5542_Big-Data-analytics/tree/master/ICP%2010)














