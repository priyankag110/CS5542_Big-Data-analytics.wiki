**Create a KMeans and EMModel with context-based textdatase.**




* Term Frequency :
1. Tf-idf stands for term frequency-inverse document frequency, and the tf-idf weight is a weight often used in information retrieval and text mining. 
1. A statistical measure used to evaluate how important a word is to a document in a collection or corpus. 
1. The importance increases proportionally to the number of times a word appears in the document but is offset by the frequency of the word in the corpus. 
1. Variations of the tf-idf weighting scheme are often used by search engines as a central tool in scoring and ranking a document's relevance given a user query.

## K means clustering

**Basic Idea :**

•Partitioning (k cluster center means to represent k cluster and assigning objects to the closest cluster center) where k is given.

•Similarity measure using Euclidean distance

## Implementation:

* Tried running K means clustering on question answer data from our project and concatenated question answer pair.

Number of Question Answer data: 4291 

### Output screenshot:

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%207/Capture%201.PNG)

Total 10 clusters are created. By taking data in excel sheet we can check corresponding clusters along with data.

#### Examples of few clusters with data:

**Cluster 0:**
 1. what parked at their gates airplanes
 2. what parked on an airport tarmac airliner
 3. what parked near it 's hanger outside airplane
 4. what parked against the bench near the water bicycles

All the question answer pairs with parked are within Cluster 0.

**Cluster 1:**

 1. how many elephants does some trainers taking out for a stroll in the park four

 2. how many vehicles parked next to the lifeguards beach hut two

 3. how many different pictures of men asleep on park benches with their faces covered two

 4. how many motorcycles are parked on the road together two

All with counts as answer are clustered together.

Following is graph representation of clusters along with count:

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%207/graph.PNG)


Cluster 0 has maximum number of data belonging to it.


## Create a KMeans and EM Model with context-based text dataset
For this task I used abstracts which were used for Ontology creation of Breast Cancer in KDM course.
I reduced the number of clusters as 5.
Following is screenshot of output for abstracts data:
![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%207/abstractKM.PNG)

1. There is little possibility for the combination therapy with ERI and GEM at the specific doses to be regarded as a new 
   treatment option for Japanese patients.
1. Emerging evidence suggests that the biological functions of circRNAs including serving as ceRNAs or miRNA sponges
1. Breast cancer is the most frequently occurring cancer and the leading cause of cancer-related death among women 
    worldwide.

Above data is combined under Cluster 2:


## EM model for clustering:

Alternate steps until model parameters don’t change much:

E step: Estimate distribution over labels given a certain fixed model.

M step: Choose new parameters for model to maximize expected log-likelihood of observed data and hidden variables.

#### Output screenshot:

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%207/EM%20cluster%20output.PNG)

There is difference in the output of K means and EM clustering as with EM only 5 clusters are formed as most of the questions have park word in common.

Cluster 0 has now 419 words as compared with K means clustering.

Source Code at below link:
[Source Code ICP 7](https://github.com/priyankag110/CS5542_Big-Data-analytics/tree/master/ICP%207)











 


