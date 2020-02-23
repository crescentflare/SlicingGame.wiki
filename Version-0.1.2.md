# Implementing a sprite layer

The obstacle sprites, unlike most components, will move around continuously. We need to change our approach a bit on how we're going to implement them. Creating a view for each object would require a layout pass for every frame of movement, which is too expensive.
 
For the best performance, we could use a graphic library like [Metal](https://developer.apple.com/metal) or [OpenGL](https://developer.android.com/guide/topics/graphics/opengl). However, our game won't feature that many moving objects or special effects. Using [Core Graphics](https://developer.apple.com/documentation/coregraphics) on iOS and a [view canvas](https://developer.android.com/reference/android/graphics/Canvas) on Android for custom drawing could be good enough for our game. Let's see how far that will take us.


## Drawing sprites

### Adding a sprite container component

The idea is to create a container that will hold our sprite objects, which will then defer the actual drawing to the sprites themselves. Let's begin by adding the sprite container component ([iOS](https://github.com/crescentflare/SlicingGame/blob/f0f8ca863fe94897c320ed9be4ceb2e5cd199aab/slicing-ios/SlicingGame/Components/Containers/SpriteContainerView.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/f0f8ca863fe94897c320ed9be4ceb2e5cd199aab/slicing-android/app/src/main/java/com/crescentflare/slicinggame/components/containers/SpriteContainerView.kt)) and then add the actual sprite itself ([iOS](https://github.com/crescentflare/SlicingGame/blob/f0f8ca863fe94897c320ed9be4ceb2e5cd199aab/slicing-ios/SlicingGame/Sprites/Core/Sprite.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/f0f8ca863fe94897c320ed9be4ceb2e5cd199aab/slicing-android/app/src/main/java/com/crescentflare/slicinggame/sprites/core/Sprite.kt)). These components start simple, the container manually adds one sprite which draws a black square.

Let's now make the component visible. Register it in the [base application](https://github.com/crescentflare/SlicingGame/commit/f0f8ca863fe94897c320ed9be4ceb2e5cd199aab#diff-cbeda39875ef926100c958bc3b620a98) and [app delegate](https://github.com/crescentflare/SlicingGame/commit/f0f8ca863fe94897c320ed9be4ceb2e5cd199aab#diff-9ab9aae63af2cb9ca5d24d43b9604edf) and also add it to the [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/f0f8ca863fe94897c320ed9be4ceb2e5cd199aab#diff-e73646e22a7182478299b5aa788102ed). Then temporarily remove the game container from the [page json](https://github.com/crescentflare/SlicingGame/commit/f0f8ca863fe94897c320ed9be4ceb2e5cd199aab#diff-144cae41bedc8dbb6a562ad5e6b2e356) file and replace it with our new component. Now we'll have full focus on this new component without being distracted by the other things that we've made before.

###### GIT reference: [f0f8ca8](https://github.com/crescentflare/SlicingGame/commit/f0f8ca863fe94897c320ed9be4ceb2e5cd199aab)

### Scaling the sprite container

Right now the sprite container is square, but we want it to be the same size as the level canvas. Let's take the same approach we took there and add some custom layout measuring to the component ([iOS](https://github.com/crescentflare/SlicingGame/commit/06733b888095604c53092686ae64b88e75e7d190#diff-289adec4d24d0b9953e806409eeff4bb) / [Android](https://github.com/crescentflare/SlicingGame/commit/06733b888095604c53092686ae64b88e75e7d190#diff-c32ca1739e8b4da365739cbc50363345)). Just like the level canvas, it needs an additional width and height property to make this work. Let's add these to the [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/06733b888095604c53092686ae64b88e75e7d190#diff-e73646e22a7182478299b5aa788102ed). Make the final adjustment in the [page json](https://github.com/crescentflare/SlicingGame/commit/06733b888095604c53092686ae64b88e75e7d190#diff-144cae41bedc8dbb6a562ad5e6b2e356) file.

The container now scales properly, but the sprites themselves are unaffected. To fix that, the sprite drawing coordinates need to match the grid sizes of the container. We'd like to keep this complexity outside of our sprite object, so let's create a sprite canvas ([iOS](https://github.com/crescentflare/SlicingGame/blob/503c13de507bdbcd5bdacf82b02e213e0adca680/slicing-ios/SlicingGame/Sprites/Core/SpriteCanvas.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/503c13de507bdbcd5bdacf82b02e213e0adca680/slicing-android/app/src/main/java/com/crescentflare/slicinggame/sprites/core/SpriteCanvas.kt)) to handle the scaling and drawing. This object will be created in the sprite container ([iOS](https://github.com/crescentflare/SlicingGame/commit/503c13de507bdbcd5bdacf82b02e213e0adca680#diff-289adec4d24d0b9953e806409eeff4bb) / [Android](https://github.com/crescentflare/SlicingGame/commit/503c13de507bdbcd5bdacf82b02e213e0adca680#diff-c32ca1739e8b4da365739cbc50363345)) and sent to the sprite ([iOS](https://github.com/crescentflare/SlicingGame/commit/503c13de507bdbcd5bdacf82b02e213e0adca680#diff-59df3d31e98aebb6460329d7aa591830) / [Android](https://github.com/crescentflare/SlicingGame/commit/503c13de507bdbcd5bdacf82b02e213e0adca680#diff-9627512c3f2b8b82f8de0566977ee65c)) for drawing itself.

###### GIT references: [06733b8](https://github.com/crescentflare/SlicingGame/commit/06733b888095604c53092686ae64b88e75e7d190) and [503c13d](https://github.com/crescentflare/SlicingGame/commit/503c13de507bdbcd5bdacf82b02e213e0adca680)

### Loading sprites from JSON

Currently we can place a sprite container in the layout and show a single sprite, but we'd like to be able to make this more dynamic and add more sprites. For that we have to turn the single sprite into an array and add functionality to the container to add more sprites as well as being able to load them from the page json file.

Let's go ahead and start by adjusting the sprite container component ([iOS](https://github.com/crescentflare/SlicingGame/commit/6ae9846cdf285c3b97df9bf43e152ecb425bf2fd#diff-289adec4d24d0b9953e806409eeff4bb) / [Android](https://github.com/crescentflare/SlicingGame/commit/6ae9846cdf285c3b97df9bf43e152ecb425bf2fd#diff-c32ca1739e8b4da365739cbc50363345)). After that, add the new sprite properties to the [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/6ae9846cdf285c3b97df9bf43e152ecb425bf2fd#diff-e73646e22a7182478299b5aa788102ed). Now we can add a couple of sprites to the [page json](https://github.com/crescentflare/SlicingGame/commit/6ae9846cdf285c3b97df9bf43e152ecb425bf2fd#diff-144cae41bedc8dbb6a562ad5e6b2e356) file and test if everything works as expected.

###### GIT reference: [6ae9846](https://github.com/crescentflare/SlicingGame/commit/6ae9846cdf285c3b97df9bf43e152ecb425bf2fd)

## Moving sprites

### Basic sprite movement

We can draw sprites now, but we'd like to make them move as well. How it usually works in games is that there is a timer that signals all objects to move. We're going for a similar implementation. Each sprite gets an update callback which we'd like to trigger 60 times per second to make it look smooth. We begin by moving them in a random direction, and make them bounce back if they hit a level boundary.

Start by adding the update callback to the sprite component ([iOS](https://github.com/crescentflare/SlicingGame/commit/e6971cd3d022644e34fdf7a3e0328879b4813611#diff-59df3d31e98aebb6460329d7aa591830) / [Android](https://github.com/crescentflare/SlicingGame/commit/e6971cd3d022644e34fdf7a3e0328879b4813611#diff-9627512c3f2b8b82f8de0566977ee65c)). We also need to extend the vector object ([iOS](https://github.com/crescentflare/SlicingGame/commit/e6971cd3d022644e34fdf7a3e0328879b4813611#diff-b6f942d3f34f192571f6e7e3c9bd8e0e) / [Android](https://github.com/crescentflare/SlicingGame/commit/e6971cd3d022644e34fdf7a3e0328879b4813611#diff-14609dd79a88f6896a455e645a523376)) so it can convert a random angle into movement along the x/y axis. If it gets past a level boundary the movement is simply reversed. For now it's a simple system which we'll expand upon once we start with collision detection later.

The sprites won't move yet until we make the final change in the sprite container component ([iOS](https://github.com/crescentflare/SlicingGame/commit/e6971cd3d022644e34fdf7a3e0328879b4813611#diff-289adec4d24d0b9953e806409eeff4bb) / [Android](https://github.com/crescentflare/SlicingGame/commit/e6971cd3d022644e34fdf7a3e0328879b4813611#diff-c32ca1739e8b4da365739cbc50363345)). The idea is that after each draw cycle it triggers an event to update the sprites (with a simple delay to spare the battery of the device). Then after each update it signals the view to draw itself again. They will keep triggering each other unless the view is paused or destroyed (because drawing only occurs when the view is visible).

###### GIT reference: [e6971cd](https://github.com/crescentflare/SlicingGame/commit/e6971cd3d022644e34fdf7a3e0328879b4813611)

&nbsp;

![](images/0.1.2/sprite_update_loop.png)

###### (Shows the loop of updating and redrawing sprites)

### Increasing movement time accuracy

The sprite movement works but the timing mechanism isn't very accurate. Now it assumes that there are always 10 milliseconds between each update call. In reality, time gets spent on the drawing itself and other things the device has to do. Also the DispatchQueue async call or the Coroutine delay call may spent more time then requested. To solve that we need to keep track of the time difference between each update call.

Let's make our final changes to the sprite container component ([iOS](https://github.com/crescentflare/SlicingGame/commit/dafbd46649382e62560eccd05ba5b945e44f97ee#diff-289adec4d24d0b9953e806409eeff4bb) / [Android](https://github.com/crescentflare/SlicingGame/commit/dafbd46649382e62560eccd05ba5b945e44f97ee#diff-c32ca1739e8b4da365739cbc50363345)). It will keep track of the time difference and also has an fps setting to indicate how smooth we want our sprites to move (add this to the [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/dafbd46649382e62560eccd05ba5b945e44f97ee#diff-e73646e22a7182478299b5aa788102ed) as well). Additionally it keeps track of the time accuracy of the DispatchQueue or Coroutine methods and applies some correction when needed.

###### GIT reference: [dafbd46](https://github.com/crescentflare/SlicingGame/commit/dafbd46649382e62560eccd05ba5b945e44f97ee)