# The core gameplay design

Let's start with an idea. For this game it's going to be a very simple idea (sometimes simple ideas can make the greatest games...). It can be summarized with one sentence: a game about slicing away parts of a level while avoiding moving obstacles with the goal to reveal a nice background image.

Now let's describe this in more detail.


### The goal

In this case, the goal is to slice away parts of the level (the background image is actually the reward). To reach the goal the player can use his finger to slice the level area in two (with one of them disappearing). The player doesn't have to slice away the complete level. For example, removing 90% of the level could be enough to finish it.

With these touch controls, the game will be perfectly suitable for mobile devices.

![](images/0.0.0/first_slice.png)![](images/0.0.0/second_slice.png)![](images/0.0.0/third_slice.png)


### The challenge

Only slicing away parts of the level sounds a bit too easy, so let's introduce a challenge. We'll start with some balls that bounce around inside the level. The player must evade these while slicing, adding a bit more difficulty to the gameplay. We can increase or decrease difficulty by adjusting the amount and speed of the balls.

Further on, we can expand on this idea by adding different kind of obstacles to the level.

![](images/0.0.0/moving_balls.png)![](images/0.0.0/incorrect_slice.png)![](images/0.0.0/correct_slice.png)


### The reward

The player needs to have a reward to look forward to while overcoming these challenges. In this game there is a background image below the level. When the level is sliced away, this image will be revealed to the player, giving a small reward. If we have multiple images, the player will become curious to see what other images the game has to reveal.

This will keep the player coming back for more.