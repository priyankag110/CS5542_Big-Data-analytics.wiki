# Cartpole Game

* Usually, training an agent to play an Atari game takes a while (from few hours to a day). So we will make an agent to play a simpler game called CartPole, but using the same idea used in the paper.

* CartPoleis one of the simplest environments in OpenAIgym (a game simulator).

* As you can see in the animation from the top, the goal of CartPoleis to balance a pole connected with one joint on top of a moving cart.

* Instead of pixel information, there are 4 kinds of information given by the state, such as angle of the pole and position of the cart. 

* An agent can move the cart by performing a series of actions of 0 or 1 to the cart, pushing it left or right.


# Libraries Used

OpenAIGym: which  provides  a simple  interface for interacting  with the environment of a lot of old video games (they’ve got a good collection of Atari games).

Keras: which  is capable of running  on top of the  Deep Learning library.


# Changes to code:

```
env = gym.make('MountainCar-v0')

```

By making above changes we get following output:

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%2011/New%20folder/images.PNG)


## Output:

Following is output screenshot of code executed:

![](https://github.com/priyankag110/CS5542_Big-Data-analytics/blob/master/ICP%2011/New%20folder/image2.PNG)


## Code is at below link:

[ICP 11 Code](https://github.com/priyankag110/CS5542_Big-Data-analytics/tree/master/ICP%2011/Tutorial%2011%20Source%20Code/deep-q-learning-master)

## References:
[AI](https://gym.openai.com/envs/MountainCar-v0/)