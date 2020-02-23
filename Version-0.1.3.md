# Adding collision detection

While moving our sprites, we have a simple check against the level boundaries to make sure they will not move outside of our view. Let's expand on that and implement collision detection. With it, we're able to let the sprites bounce off each other instead of just letting them pass through.


## Bounding box collision detection

### How it works

Each sprite, no matter what appearance we may give it in the future, will have a rectangle that indicates which part of the sprite is solid (its bounding box). When moving a sprite, we can check if that box overlaps with the bounding box of another sprite. In our case we want the sprites to bounce off each other, so we'll change the movement direction when that happens.

For now the sprite's bounding box is same size as the sprite (because we're drawing simple rectangles). When using sprite images, making the bounding box a bit smaller is usually better. Otherwise the player would have the feeling that the sprites are bouncing off of thin air (because sprite images are not perfectly rectangular).

![](images/0.1.3/bounding_box_none.png)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![](images/0.1.3/bounding_box_horizontal.png)&nbsp;&nbsp;![](images/0.1.3/bounding_box_vertical.png)&nbsp;&nbsp;![](images/0.1.3/bounding_box_corner.png)

###### (The different kind of collisions that can happen: horizontal, vertical or in a corner)

### Bouncing sprites

Let's start simple and do a simple bounding box test in the update function of the sprite object ([iOS](https://github.com/crescentflare/SlicingGame/commit/3520653119b4b029ecf4ff25cc7ed9fbe51710e6#diff-59df3d31e98aebb6460329d7aa591830) / [Android](https://github.com/crescentflare/SlicingGame/commit/3520653119b4b029ecf4ff25cc7ed9fbe51710e6#diff-9627512c3f2b8b82f8de0566977ee65c)). Update the sprite container ([iOS](https://github.com/crescentflare/SlicingGame/commit/3520653119b4b029ecf4ff25cc7ed9fbe51710e6#diff-289adec4d24d0b9953e806409eeff4bb) / [Android](https://github.com/crescentflare/SlicingGame/commit/3520653119b4b029ecf4ff25cc7ed9fbe51710e6#diff-c32ca1739e8b4da365739cbc50363345)) as well so we can give the sprite access to all the other sprites.

With a little amount of code we can detect collisions and change the movement of the sprite. However, there are some flaws in our code. For example, the sprites are more likely to change direction between left and right, rather than up and down. Also they are not moved out of their collision range which may trigger multiple collisions. We'll fix that soon.

###### GIT reference: [3520653](https://github.com/crescentflare/SlicingGame/commit/3520653119b4b029ecf4ff25cc7ed9fbe51710e6)

### Using physics

To properly handle collisions with multiple sprites we need to move the collision detection logic out of the sprite class and move it into a class that specializes in physics. Sprites will request movement from the physics engine which will check all other sprites for collision and will determine how far they can move. When colliding with another sprite, both get notified with an event so they can change their direction.

Let's start with a physics object protocol and interface ([iOS](https://github.com/crescentflare/SlicingGame/blob/5be6e45095575186d33531d30ceab55d8e463762/slicing-ios/SlicingGame/Infrastructure/Physics/PhysicsObject.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/5be6e45095575186d33531d30ceab55d8e463762/slicing-android/app/src/main/java/com/crescentflare/slicinggame/infrastructure/physics/PhysicsObject.kt)) which our sprites will implement. With them, the physics engine can check and change their position as well as sending events when a collision occurred. Continue by adding the physics engine itself ([iOS](https://github.com/crescentflare/SlicingGame/blob/5be6e45095575186d33531d30ceab55d8e463762/slicing-ios/SlicingGame/Infrastructure/Physics/Physics.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/5be6e45095575186d33531d30ceab55d8e463762/slicing-android/app/src/main/java/com/crescentflare/slicinggame/infrastructure/physics/Physics.kt)). Now we're ready to adjust our sprite object ([iOS](https://github.com/crescentflare/SlicingGame/commit/5be6e45095575186d33531d30ceab55d8e463762#diff-59df3d31e98aebb6460329d7aa591830) / [Android](https://github.com/crescentflare/SlicingGame/commit/5be6e45095575186d33531d30ceab55d8e463762#diff-9627512c3f2b8b82f8de0566977ee65c)) to implement the physics object protocol and interface.
 
To complete our implementation we need to adjust the sprite container ([iOS](https://github.com/crescentflare/SlicingGame/commit/5be6e45095575186d33531d30ceab55d8e463762#diff-289adec4d24d0b9953e806409eeff4bb) / [Android](https://github.com/crescentflare/SlicingGame/commit/5be6e45095575186d33531d30ceab55d8e463762#diff-c32ca1739e8b4da365739cbc50363345)) as well. This component will contain the physics engine and manages physics object registration when sprites are added. This new setup fixes many things. For example, it only registers the biggest collision a sprite can have. Also it moves the sprite back until it's not touching the other sprite anymore.

Now that everything is in place, we can do some stress-testing on the physics engine. Try to add many sprites in the [page json](https://github.com/crescentflare/SlicingGame/commit/5be6e45095575186d33531d30ceab55d8e463762#diff-144cae41bedc8dbb6a562ad5e6b2e356) file and see if it all works properly.

###### GIT reference: [5be6e45](https://github.com/crescentflare/SlicingGame/commit/5be6e45095575186d33531d30ceab55d8e463762)

## Swept collision detection

### How the algorithm works

We saw some flaws in our collision detection and fixed them. However, there is one flaw that can only be fixed by changing our algorithm. The problem happens if objects move too fast for them to intersect so they pass through each other (for example, when the frame rate is low). Also it's easier for sprites to skip collision detection on the corners.

This is where our swept collision detection algorithm comes into play. The idea behind the algorithm is to check how much distance an object needs to move before hitting the other object. If the distance is within the range of the sprite movement, they will collide (otherwise collision would have happened in the past, or would occur in the future).

The distance can be converted to a time value relative to the amount of movement. For example, if an object has to move 100 pixels to the left but can only move 25 pixels until collision, this time value would become 0.25. This is done for each axis (horizontal and vertical) separately. It needs to hit both axes, so the highest of these values is taken as the point of collision.

Another part of the algorithm is to check when the object would move past the other object, also for each axis separately. The intersection would stop after getting past the first axis, so the lowest of these values is used for the algorithm. Using these, we can check if the collision happened. The point of collision needs to happen sooner than the point where it moves past the other object.

![](images/0.1.3/swept_volume.png)&nbsp;![](images/0.1.3/swept_entry_x.png)&nbsp;![](images/0.1.3/swept_entry_y.png)&nbsp;![](images/0.1.3/swept_exit_x.png)

###### (Shows the traveling distance of a box in a single frame and the entry/exit of collision in each axis with red, blue and green colors)

### Implementing the algorithm

Before implementing the algorithm itself, first let's simplify our collision checks a bit. We're going to replace the manual check against the physics boundaries with some custom physics objects which act as solid walls ([iOS](https://github.com/crescentflare/SlicingGame/blob/b49dbbe4a6c8999caaa596863bbad677a0312547/slicing-ios/SlicingGame/Infrastructure/Physics/PhysicsBoundary.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/b49dbbe4a6c8999caaa596863bbad677a0312547/slicing-android/app/src/main/java/com/crescentflare/slicinggame/infrastructure/physics/PhysicsBoundary.kt)). These are added and registered automatically in the physics engine ([iOS](https://github.com/crescentflare/SlicingGame/commit/b49dbbe4a6c8999caaa596863bbad677a0312547#diff-547f17024e77d17bd1962c49c0712324) / [Android](https://github.com/crescentflare/SlicingGame/commit/b49dbbe4a6c8999caaa596863bbad677a0312547#diff-e0a758ca5608e7479c3255d71a7b49f9)). They will also update if the size of the physics engine changes.

Now we're ready to implement the algorithm in the physics engine ([iOS](https://github.com/crescentflare/SlicingGame/commit/9d6edead81fdd50ba76a86ceb6fa005a8d0d1e00#diff-547f17024e77d17bd1962c49c0712324) / [Android](https://github.com/crescentflare/SlicingGame/commit/9d6edead81fdd50ba76a86ceb6fa005a8d0d1e00#diff-e0a758ca5608e7479c3255d71a7b49f9)). It checks the time of entering and exiting the object (as explained above) and then checks if the values are correct to register a collision. The axis that has the last hit also determines which side of the object generated the collision (together with the direction it moved in).

Finally we need to add an additional fix to the physics engine ([iOS](https://github.com/crescentflare/SlicingGame/commit/3bbcf2f8b645a4806c3b28630952d571db0bc931#diff-547f17024e77d17bd1962c49c0712324) / [Android](https://github.com/crescentflare/SlicingGame/commit/3bbcf2f8b645a4806c3b28630952d571db0bc931#diff-e0a758ca5608e7479c3255d71a7b49f9)). The problem is that positions and distances are stored as floating point which can have rounding errors. The result is that an object can move a bit too far into the other object which can make them pass through each other afterwards in some cases. We're making our collision check a bit more robust by letting it register a collision, even if the time of entering the other object had happened a bit in the past.

###### GIT references: [b49dbbe](https://github.com/crescentflare/SlicingGame/commit/b49dbbe4a6c8999caaa596863bbad677a0312547), [9d6edea](https://github.com/crescentflare/SlicingGame/commit/9d6edead81fdd50ba76a86ceb6fa005a8d0d1e00) and [3bbcf2f](https://github.com/crescentflare/SlicingGame/commit/3bbcf2f8b645a4806c3b28630952d571db0bc931)

### Adding some improvements

With the main algorithm working, we can add some improvements. Let's begin with the first one. Right now the collided object always sits right next to the other object at the end of the frame (because the object's position is set back just to the point of collision). The extra movement that could have happened after collision is just discarded by the algorithm.

To implement this, we need to adjust our physics object interface and protocol ([iOS](https://github.com/crescentflare/SlicingGame/commit/8f011e9329df5cf9c0d4d29013a04ca16150ab5e#diff-526d1735996a10c341cc7b69344142d3) / [Android](https://github.com/crescentflare/SlicingGame/commit/8f011e9329df5cf9c0d4d29013a04ca16150ab5e#diff-922af959f47f0ee2caa0bd8e83ffc725)) including our derived classes: sprite ([iOS](https://github.com/crescentflare/SlicingGame/commit/8f011e9329df5cf9c0d4d29013a04ca16150ab5e#diff-59df3d31e98aebb6460329d7aa591830) / [Android](https://github.com/crescentflare/SlicingGame/commit/8f011e9329df5cf9c0d4d29013a04ca16150ab5e#diff-9627512c3f2b8b82f8de0566977ee65c)) and the physics boundary object ([iOS](https://github.com/crescentflare/SlicingGame/commit/8f011e9329df5cf9c0d4d29013a04ca16150ab5e#diff-4f8e170ce661c39878269d2cbed3bd7d) / [Android](https://github.com/crescentflare/SlicingGame/commit/8f011e9329df5cf9c0d4d29013a04ca16150ab5e#diff-ab8bfc042bdc9c0f5a462bce2f39cd1d)). Then we can apply the calculation in the physics engine ([iOS](https://github.com/crescentflare/SlicingGame/commit/8f011e9329df5cf9c0d4d29013a04ca16150ab5e#diff-547f17024e77d17bd1962c49c0712324) / [Android](https://github.com/crescentflare/SlicingGame/commit/8f011e9329df5cf9c0d4d29013a04ca16150ab5e#diff-e0a758ca5608e7479c3255d71a7b49f9)). The idea is to calculate how much movement is absorbed by the collision, convert that to a time interval and feed this back into the sprite. After the sprite changes its direction, it can call the update function again to apply the remaining movement.

Now we need to add an improvement to prevent the app from getting stuck. It's possible that the remaining movement can not be applied (because the sprite keeps on colliding in the same frame) causing an infinite loop. Let's add a safety mechanism for that. Add a recursion counter to the physics object ([iOS](https://github.com/crescentflare/SlicingGame/commit/e8dcf1ba284185a35033d71ff4b1e8300ec4f2fc#diff-526d1735996a10c341cc7b69344142d3) / [Android](https://github.com/crescentflare/SlicingGame/commit/e8dcf1ba284185a35033d71ff4b1e8300ec4f2fc#diff-922af959f47f0ee2caa0bd8e83ffc725)), sprite ([iOS](https://github.com/crescentflare/SlicingGame/commit/e8dcf1ba284185a35033d71ff4b1e8300ec4f2fc#diff-59df3d31e98aebb6460329d7aa591830) / [Android](https://github.com/crescentflare/SlicingGame/commit/e8dcf1ba284185a35033d71ff4b1e8300ec4f2fc#diff-9627512c3f2b8b82f8de0566977ee65c)) and physics boundary ([iOS](https://github.com/crescentflare/SlicingGame/commit/e8dcf1ba284185a35033d71ff4b1e8300ec4f2fc#diff-4f8e170ce661c39878269d2cbed3bd7d) / [Android](https://github.com/crescentflare/SlicingGame/commit/e8dcf1ba284185a35033d71ff4b1e8300ec4f2fc#diff-ab8bfc042bdc9c0f5a462bce2f39cd1d)).

This counter needs to be reset every frame by the sprite container ([iOS](https://github.com/crescentflare/SlicingGame/commit/e8dcf1ba284185a35033d71ff4b1e8300ec4f2fc#diff-289adec4d24d0b9953e806409eeff4bb) / [Android](https://github.com/crescentflare/SlicingGame/commit/e8dcf1ba284185a35033d71ff4b1e8300ec4f2fc#diff-c32ca1739e8b4da365739cbc50363345)). The physics engine ([iOS](https://github.com/crescentflare/SlicingGame/commit/e8dcf1ba284185a35033d71ff4b1e8300ec4f2fc#diff-547f17024e77d17bd1962c49c0712324) / [Android](https://github.com/crescentflare/SlicingGame/commit/e8dcf1ba284185a35033d71ff4b1e8300ec4f2fc#diff-e0a758ca5608e7479c3255d71a7b49f9)) will only increase that counter if no movement could be made before collision. If that happened multiple times, the sprite can't move at all and any remaining movement should be discarded.

###### GIT references: [8f011e9](https://github.com/crescentflare/SlicingGame/commit/8f011e9329df5cf9c0d4d29013a04ca16150ab5e) and [e8dcf1b](https://github.com/crescentflare/SlicingGame/commit/e8dcf1ba284185a35033d71ff4b1e8300ec4f2fc)