## ICP 5 CNN CLASSIFICATION and RETRAIN INCEPTION MODEL



#### 1. Retrain Inception Model final layer for Image Dataset and report accuracy


#### 2. Visualizations (Tensor Board) of training, loss, weights, and validation


## Preprocessing of Data:

It is conducted on a subset of the images pertaining to our project on context based on Parks.

The subset includes categories of: bench,grass and trees



## Output Results:

```
2019-02-21 21:13:46.810405: Step 0: Train accuracy = 84.0%
2019-02-21 21:13:46.810405: Step 0: Cross entropy = 0.917812
2019-02-21 21:13:49.467410: Step 0: Validation accuracy = 84.0% (N=100)
2019-02-21 21:13:50.874412: Step 10: Train accuracy = 100.0%
2019-02-21 21:13:50.874412: Step 10: Cross entropy = 0.328250
2019-02-21 21:13:50.999212: Step 10: Validation accuracy = 100.0% (N=100)
2019-02-21 21:13:52.186815: Step 20: Train accuracy = 100.0%
2019-02-21 21:13:52.186815: Step 20: Cross entropy = 0.187614
2019-02-21 21:13:52.311615: Step 20: Validation accuracy = 100.0% (N=100)
2019-02-21 21:13:53.516817: Step 30: Train accuracy = 100.0%
2019-02-21 21:13:53.516817: Step 30: Cross entropy = 0.129681
2019-02-21 21:13:53.626017: Step 30: Validation accuracy = 100.0% (N=100)
2019-02-21 21:13:54.827219: Step 40: Train accuracy = 100.0%
2019-02-21 21:13:54.827219: Step 40: Cross entropy = 0.096949
2019-02-21 21:13:54.952020: Step 40: Validation accuracy = 100.0% (N=100)
2019-02-21 21:13:56.158222: Step 50: Train accuracy = 100.0%
2019-02-21 21:13:56.158222: Step 50: Cross entropy = 0.077435
2019-02-21 21:13:56.268422: Step 50: Validation accuracy = 100.0% (N=100)
2019-02-21 21:13:57.470624: Step 60: Train accuracy = 100.0%
2019-02-21 21:13:57.470624: Step 60: Cross entropy = 0.067872
2019-02-21 21:13:57.595425: Step 60: Validation accuracy = 100.0% (N=100)
2019-02-21 21:13:58.813227: Step 70: Train accuracy = 100.0%
2019-02-21 21:13:58.813227: Step 70: Cross entropy = 0.045883
2019-02-21 21:13:58.938027: Step 70: Validation accuracy = 100.0% (N=100)
2019-02-21 21:14:00.115030: Step 80: Train accuracy = 100.0%
2019-02-21 21:14:00.115030: Step 80: Cross entropy = 0.055206
2019-02-21 21:14:00.239830: Step 80: Validation accuracy = 100.0% (N=100)
2019-02-21 21:14:01.426432: Step 90: Train accuracy = 100.0%
2019-02-21 21:14:01.426432: Step 90: Cross entropy = 0.044997
2019-02-21 21:14:01.551232: Step 90: Validation accuracy = 100.0% (N=100)
2019-02-21 21:14:02.737834: Step 100: Train accuracy = 100.0%
2019-02-21 21:14:02.737834: Step 100: Cross entropy = 0.038812
2019-02-21 21:14:02.863635: Step 100: Validation accuracy = 100.0% (N=100)
2019-02-21 21:14:04.065837: Step 110: Train accuracy = 100.0%
2019-02-21 21:14:04.065837: Step 110: Cross entropy = 0.039761
2019-02-21 21:14:04.190637: Step 110: Validation accuracy = 100.0% (N=100)
2019-02-21 21:14:05.376239: Step 120: Train accuracy = 100.0%
2019-02-21 21:14:05.376239: Step 120: Cross entropy = 0.030547
2019-02-21 21:14:05.501039: Step 120: Validation accuracy = 100.0% (N=100)
2019-02-21 21:14:06.688641: Step 130: Train accuracy = 100.0%
2019-02-21 21:14:06.688641: Step 130: Cross entropy = 0.029890
2019-02-21 21:14:06.814442: Step 130: Validation accuracy = 100.0% (N=100)
2019-02-21 21:14:08.032244: Step 140: Train accuracy = 100.0%
2019-02-21 21:14:08.032244: Step 140: Cross entropy = 0.026701
2019-02-21 21:14:08.141444: Step 140: Validation accuracy = 100.0% (N=100)
2019-02-21 21:14:09.343646: Step 150: Train accuracy = 100.0%
2019-02-21 21:14:09.343646: Step 150: Cross entropy = 0.027359
2019-02-21 21:14:09.468446: Step 150: Validation accuracy = 100.0% (N=100)
2019-02-21 21:14:10.657049: Step 160: Train accuracy = 100.0%
2019-02-21 21:14:10.657049: Step 160: Cross entropy = 0.026118
2019-02-21 21:14:10.781849: Step 160: Validation accuracy = 100.0% (N=100)
2019-02-21 21:14:11.998651: Step 170: Train accuracy = 100.0%
2019-02-21 21:14:11.998651: Step 170: Cross entropy = 0.020421
2019-02-21 21:14:12.123451: Step 170: Validation accuracy = 100.0% (N=100)
2019-02-21 21:14:13.312454: Step 180: Train accuracy = 100.0%
2019-02-21 21:14:13.312454: Step 180: Cross entropy = 0.021064
2019-02-21 21:14:13.421655: Step 180: Validation accuracy = 100.0% (N=100)
2019-02-21 21:14:14.624857: Step 190: Train accuracy = 100.0%
2019-02-21 21:14:14.624857: Step 190: Cross entropy = 0.021031
2019-02-21 21:14:14.749657: Step 190: Validation accuracy = 100.0% (N=100)
2019-02-21 21:14:15.826059: Step 199: Train accuracy = 100.0%
2019-02-21 21:14:15.826059: Step 199: Cross entropy = 0.021616
2019-02-21 21:14:15.937259: Step 199: Validation accuracy = 100.0% (N=100)
Final validation accuracy = 98.4% (N=124)

```

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%205/images/Inception.PNG)


## TensorBoard Task:
![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%205/images/tensorboard_CNN.PNG)


# CNN Classification
![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%205/images/CNNClassification.PNG)

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%205/images/Classificationop.PNG)