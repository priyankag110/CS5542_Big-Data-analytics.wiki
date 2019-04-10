## Variational Autoencoders:

* Each input image has features that can normally be described as single, discrete values. 
* Variational autoencoders describe these values as probability distributions. 
* Decoders can then sample randomly from the probability distributions for input vectors.

The encoder can be better described as a variational inference network, which is responsible for the mapping of input x​​​ to posteriors distributions q​θ​​(z∣x). 

Likelihood p(x∣z) is then parametrized by the decoder, a generative network which takes latent variables z and parameters as inputs and projects them to data distributions p​ϕ​​(x∣z).

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%209/images/Autoencoder1.PNG)

### Problem Statement:

#### **Part 1:**

1. Change the network structure.

2. Try experimenting with different hyper-parameters.

3. Plot the reconstruction loss using matplotlib.

4. Visualize the 2d latent space using matplotlib.


## Results:

Using 3 Generator/Recognizer Layers and 500 neurons in each layer:

Updated Code from 2 Layers to create 3 Layers 

```
    def _initialize_weights(self, n_hidden_recog_1, n_hidden_recog_2,
                            n_hidden_recog_3,n_hidden_gener_1, n_hidden_gener_2,
                            n_hidden_gener_3,n_input, n_z):
        all_weights = dict()
        all_weights['weights_recog'] = {
            'h1': tf.Variable(xavier_init(n_input, n_hidden_recog_1)),
            'h2': tf.Variable(xavier_init(n_hidden_recog_1, n_hidden_recog_2)),
            'h3': tf.Variable(xavier_init(n_hidden_recog_2, n_hidden_recog_3)),
            'out_mean': tf.Variable(xavier_init(n_hidden_recog_3, n_z)),
            'out_log_sigma': tf.Variable(xavier_init(n_hidden_recog_3, n_z))}
        all_weights['biases_recog'] = {
            'b1': tf.Variable(tf.zeros([n_hidden_recog_1], dtype=tf.float32)),
            'b2': tf.Variable(tf.zeros([n_hidden_recog_2], dtype=tf.float32)),
            'b3': tf.Variable(tf.zeros([n_hidden_recog_3], dtype=tf.float32)),
            'out_mean': tf.Variable(tf.zeros([n_z], dtype=tf.float32)),
            'out_log_sigma': tf.Variable(tf.zeros([n_z], dtype=tf.float32))}
        all_weights['weights_gener'] = {
            'h1': tf.Variable(xavier_init(n_z, n_hidden_gener_1)),
            'h2': tf.Variable(xavier_init(n_hidden_gener_1, n_hidden_gener_2)),
            'h3': tf.Variable(xavier_init(n_hidden_gener_2, n_hidden_gener_3)),
            'out_mean': tf.Variable(xavier_init(n_hidden_gener_3, n_input)),
            'out_log_sigma': tf.Variable(xavier_init(n_hidden_gener_3, n_input))}
        all_weights['biases_gener'] = {
            'b1': tf.Variable(tf.zeros([n_hidden_gener_1], dtype=tf.float32)),
            'b2': tf.Variable(tf.zeros([n_hidden_gener_2], dtype=tf.float32)),
            'b3': tf.Variable(tf.zeros([n_hidden_gener_3], dtype=tf.float32)),
            'out_mean': tf.Variable(tf.zeros([n_input], dtype=tf.float32)),
            'out_log_sigma': tf.Variable(tf.zeros([n_input], dtype=tf.float32))}
        return all_weights

    def _recognition_network(self, weights, biases):
        # Generate probabilistic encoder (recognition network), which
        # maps inputs onto a normal distribution in latent space.
        # The transformation is parametrized and can be learned.
        layer_1 = self.transfer_fct(tf.add(tf.matmul(self.x, weights['h1']),
                                           biases['b1']))
        layer_2 = self.transfer_fct(tf.add(tf.matmul(layer_1, weights['h2']),
                                           biases['b2']))
        layer_3 = self.transfer_fct(tf.add(tf.matmul(layer_2, weights['h3']),
                                           biases['b3']))
        z_mean = tf.add(tf.matmul(layer_3, weights['out_mean']),
                        biases['out_mean'])
        z_log_sigma_sq = \
            tf.add(tf.matmul(layer_3, weights['out_log_sigma']),
                   biases['out_log_sigma'])
        return (z_mean, z_log_sigma_sq)
```

## Using 3 Generator/Recognizer Layers and 500 neurons in each layer:

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%209/images/output1.PNG)

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%209/images/Graph1.PNG)

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%209/images/Graph2.PNG)

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%209/images/Graph3.PNG)

## Using 3 Generator/Recognizer Layers and 300 neurons in each layer:

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%209/images/output2.PNG)

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%209/images/graph21.png)

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%209/images/graph22.png)
![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%209/images/graph23.png)



