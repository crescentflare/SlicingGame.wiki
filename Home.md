# Building the game

In this wiki we'll go through the steps to create a mobile game from scratch for both iOS and Android. It starts from designing the game, making the graphics and handling the technical implementation. Because making a game is a lot of work, we'll split it up in versions, each having their own article. You can check the result of each version by cloning this repository (and checking out the version tag).

Now, let's get started!

---

<img src="images/previews/preview_0.0.0.png" align="left">

### Version 0.0.0: the core gameplay design

Before we start building, we need to have an idea for a game. This includes having a goal, challenge and reward for the player. Also the game needs to control well on a mobile device. [Continue...](Version-0.0.0)
<br clear="left"/>

---

<img src="images/previews/preview_0.0.1.png" align="left">

### Version 0.0.1: making the skeleton app

With the basic design being known, we can now focus on a basic app. We will also invest a bit of extra time to set up a framework so we can create future versions more rapidly. [Continue...](Version-0.0.1)
<br clear="left"/>

---

<img src="images/previews/preview_0.0.2.png" align="left">

### Version 0.0.2: loading online JSON pages

After setting up our skeleton JSON framework, we can continue to extend it with loading files from online sources as well as adding hot reloading support to do some quick prototyping in the future. [Continue...](Version-0.0.2)
<br clear="left"/>

---

<img src="images/previews/preview_0.0.3.png" align="left">

### Version 0.0.3: adding a layout system

With the basic page structure in place, we're ready to add some layout containers. These will be essential for building the screens for our game later on. [Continue...](Version-0.0.3)
<br clear="left"/>

---

<img src="images/previews/preview_0.0.4.png" align="left">

### Version 0.0.4: creating a title bar component

It's time for some real components. We'll add a text component, a basic title bar and a page container to properly handle the safe area as well adding support for translucent status bars. [Continue...](Version-0.0.4)
<br clear="left"/>

---

<img src="images/previews/preview_0.0.5.png" align="left">

### Version 0.0.5: implementing a basic slicing mechanic

Something different this time. We're going to start on our first game-related component. We'll add the slicing algorithm as well as a level canvas component to contain our sliced level area. [Continue...](Version-0.0.5)
<br clear="left"/>

---

<img src="images/previews/preview_0.0.6.png" align="left">

### Version 0.0.6: adding an image component

For our game we'll eventually have the need to show some images, so let's take the time to add another component. With the new image component we'll be able to load internal images and images online. [Continue...](Version-0.0.6)
<br clear="left"/>

---

<img src="images/previews/preview_0.0.7.png" align="left">

### Version 0.0.7: adding player interaction

A game isn't a real game without some player input. Let's combine our previous work into a game container component so we can have the player make its own slices to reveal a background image. [Continue...](Version-0.0.7)
<br clear="left"/>

---

<img src="images/previews/preview_0.0.8.png" align="left">

### Version 0.0.8: completing a level with events

Let's refine the game a bit by adding an indicator to show the progress of the player. Also we'll add an event system so we can show a completion popup when the background is fully shown. [Continue...](Version-0.0.8)
<br clear="left"/>

---

<img src="images/previews/preview_0.0.9.png" align="left">

### Version 0.0.9: adding page modules

To prevent the creation of a massive view controller, we're going to move some of our logic (like showing the alert popup) into modules. Also we'll add a button so we can reset the game. [Continue...](Version-0.0.9)
<br clear="left"/>

---

<img src="images/previews/preview_0.1.0.png" align="left">

### Version 0.1.0: finalizing the first prototype

Let's call what we currently have the first prototype and polish it up a bit. We're going to improve how the game reset button looks and add some new images. [Continue...](Version-0.1.0)
<br clear="left"/>

---

<img src="images/previews/preview_0.1.1.png" align="left">

### Version 0.1.1: refining the design

The time has come to implement some challenge into the game. Before we start, let's take a look at the design again and refine it a bit and see if we can handle some edge cases. [Continue...](Version-0.1.1)
<br clear="left"/>

---

<img src="images/previews/preview_0.1.2.png" align="left">

### Version 0.1.2: implementing a sprite layer

Let's begin by implementing a simple sprite layer drawing a couple of black squares. We're going to add a sprite container component including sprite drawing and movement. [Continue...](Version-0.1.2)
<br clear="left"/>

---

<img src="images/previews/preview_0.1.3.png" align="left">

### Version 0.1.3: adding collision detection

We'll continue to improve our sprite movement by adding collision detection. We'll start by adding simple bounding box collision checks and then improve it with swept collision detection. [Continue...](Version-0.1.3)
<br clear="left"/>

---

<img src="images/previews/preview_0.1.4.png" align="left">

### Version 0.1.4: integrating sprites in the game

Let's return to our slicing demo by using the game container again and add the sprite container component. Also we're going to extend our collision detection algorithm to support rotated boxes. [Continue...](Version-0.1.4)
<br clear="left"/>

---

<img src="images/previews/preview_0.1.5.png" align="left">

### Version 0.1.5: handle slicing with sprites

We're almost ready to have all core mechanics in place for a demo, we just have to make sure that we can't slice through our sprites anymore. Also we're going to add some checks to keep the sprites within our level. [Continue...](Version-0.1.5)
<br clear="left"/>

---

<img src="images/previews/preview_0.1.6.png" align="left">

### Version 0.1.6: processing the first round of feedback

After making a first demo we're ready to process any feedback that we may have received. An important improvement is to change the way a slice is made to remove some mechanics that can confuse the player. Also we're improving the support for multiple events to implement a proper game over state. [Continue...](Version-0.1.6)
<br clear="left"/>
