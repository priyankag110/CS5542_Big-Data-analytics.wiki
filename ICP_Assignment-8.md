**Problem Statement:**

1. Increase the number of 20 News group dataset categories to 5.

2. Perform dimensionality reduction using Deep Autoencoders.

3. Finally Apply K-means clustering and visualize the groups.

4. Try experimenting with different hyper-parameters.


## Autoencoder: 

Autoencoders are a specific type of feedforward neural networks where the input is the same as the output. They compress the input into a lower-dimensional code and then reconstruct the output from this representation. The code is a compact “summary” or “compression” of the input, also called the latent-space representation.


![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%208/images/Autoencoder.PNG)

#### Increase the number of 20 News group dataset categories to 5.

Following are the 20 categories present:

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%208/images/Categories.PNG)

Number of categories are increased to 5 now.
### 'comp.graphics', 'rec.sport.baseball', 'talk.politics.guns', 'sci.crypt', 'talk.religion.misc'

```
def read_NewsGroup_data(similarity):
    categories_3NG = ['comp.graphics', 'rec.sport.baseball', 'talk.politics.guns', 'sci.crypt', 'talk.religion.misc']
    dataset = fetch_20newsgroups(subset='train', categories=categories_3NG,
                                 shuffle=True, random_state=42)
    labels = dataset.target[:600]

```

Number of colors and range value is updated accordingly to show 5 clusters:

```
colors = [('c', '1'), ('g', '2'), ('m', '3'), ('k', '4'), ('y','4')]
plt.figure(figsize=(14, 5))
for num in range(5):

```

Hyperparamters remains same and code is executed for 5 categories:

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%208/images/Figure_1.png)
![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%208/images/Figure_2.png)

NMI score is shown below:
![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%208/images/Figure_3.png)
![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%208/images/Output.PNG)

### Using CountVectorizer:
By changing hyperparameters as shown below and instead of using tfidf using **countvectorizer** NMI score is improved till 61.34

```
learning_rate = 0.0020  # ---------- The learning rate.
stop_learning = 1.05 # --------------------- The stop learning point.
```
![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%208/images/Figure_1cnew.png)
![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%208/images/Figure_2cnew.png)

## NMI Score:

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%208/images/Figure_3cnew.png)

Source code:
[Source Code](https://github.com/priyankag110/CS5542_Big-Data-analytics/tree/master/ICP%208/autoencoder_clustering)








