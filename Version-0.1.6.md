# Processing the first round of feedback

When developing an app it's very important to gather feedback. It's especially true for games, because their interactions are more unique. Basically the player must be able to learn playing the game with little or no tutorials. While letting others play our game we try to see if they understand how to play it, look or listen for moments they may be confused and ask how the game can be improved to take those away. Also we're interested in the fun factor, to see if they enjoy the challenges and rewards the game provide.

The first improvement is an important one. The slicing mechanism caused some confusion, mostly the part where the slice preview is extended to the screen edges with the penalty of hitting an obstacle (even if the player didn't actually moved its finger there). Also the player has a tendency to drag the slice to both edges of the level area.

The second improvement we need is improving the challenge. The penalty for hitting an obstacle was hardly noticeable. We need add a game over state for that.


## Adding changes to the slicing mechanic

### How to improve

The first thing we want to do is to remove one part of the slicing algorithm. The slice shouldn't automatically be extended to the screen edges. However, the consequence is that the player needs to drag the slice from both level area edges, which are rather close to the border of the screen. We need to implement a snapping mechanic so the player doesn't have to make pixel perfect slices for them to work.

Another improvement is handling multiple level areas when the level has been split. The idea is that we usually only want to slice one of the level areas, which should be easy to do with the snapping mechanic in place. However, it would be nice if the player would still be able to slice two separate level areas in one go by dragging a bit further. We will add this situation to our snapping mechanic as well.

![](images/0.1.6/basic_slice.png)&nbsp;![](images/0.1.6/single_slice.png)&nbsp;![](images/0.1.6/double_slice.png)

###### (Shows the slices that can be made with the improved slicing mechanic)

### Adjusting the slice preview

Let's start by changing the slice preview component ([iOS](https://github.com/crescentflare/SlicingGame/commit/5177a6408e7cb380ac527949b24faa47acbcafbc#diff-53d7aea11556ba206a90bb82fc2565ef) / [Android](https://github.com/crescentflare/SlicingGame/commit/5177a6408e7cb380ac527949b24faa47acbcafbc#diff-bf08c3f3eecc8c4b603bdf23c9a30366)). Because the slice won't automatically extend to the screen edges anymore, we can remove the thin preview line. As a result, we need to update the game container component as well ([iOS](https://github.com/crescentflare/SlicingGame/commit/5177a6408e7cb380ac527949b24faa47acbcafbc#diff-fff57f2cc77d41eb262ea97f1115bf8c) / [Android](https://github.com/crescentflare/SlicingGame/commit/5177a6408e7cb380ac527949b24faa47acbcafbc#diff-d2afad1501c1ac99238900d13c539b7b)). Update the level component ([iOS](https://github.com/crescentflare/SlicingGame/commit/5177a6408e7cb380ac527949b24faa47acbcafbc#diff-a91b17e6bd58da33ebc13164cbe2d6e0) / [Android](https://github.com/crescentflare/SlicingGame/commit/5177a6408e7cb380ac527949b24faa47acbcafbc#diff-8c8c00ef2d5960cedc4495631dfc35b0)) to fix the collision detection algorithm.

After making these changes, some code is not used anymore and can be cleaned up. We can remove a color from the [colors resource](https://github.com/crescentflare/SlicingGame/commit/5177a6408e7cb380ac527949b24faa47acbcafbc#diff-cc7a68db91a34ad7f39a9782f3734d34) and [UIColor extension](https://github.com/crescentflare/SlicingGame/commit/5177a6408e7cb380ac527949b24faa47acbcafbc#diff-cb04b6b24bcf0545984b5a49bd79c1bd) files, a dimension from the [dimensions resource](https://github.com/crescentflare/SlicingGame/commit/5177a6408e7cb380ac527949b24faa47acbcafbc#diff-e3344a54fa24b907e83a490f2f53b45a) and [app dimensions](https://github.com/crescentflare/SlicingGame/commit/5177a6408e7cb380ac527949b24faa47acbcafbc#diff-c344b945be159e55b10bb427dc233187) files and finally remove a configurable property from the [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/5177a6408e7cb380ac527949b24faa47acbcafbc#diff-e73646e22a7182478299b5aa788102ed) file.

###### GIT reference: [5177a64](https://github.com/crescentflare/SlicingGame/commit/5177a6408e7cb380ac527949b24faa47acbcafbc)

### Snapping the slice

With the snapping mechanic we'd like to do two things. To check on which level areas we're slicing on and how close our touch start and end positions are to the edges of these areas. To find the points lying on these edges, we're going to store our touch positions into a vector, extend it to the screen edges and then collect the intersection points of the level area edges. We can then calculate the distance of each point relative to the touch positions as well (to check how far we need to move before the touch positions snap into place).

Start by extending the vector object ([iOS](https://github.com/crescentflare/SlicingGame/commit/dcaf2a6a1d58356317a46496d64ac16aa54ceb9f#diff-b6f942d3f34f192571f6e7e3c9bd8e0e) / [Android](https://github.com/crescentflare/SlicingGame/commit/dcaf2a6a1d58356317a46496d64ac16aa54ceb9f#diff-14609dd79a88f6896a455e645a523376)) to gather these intersection points and then implement the algorithm in the level component ([iOS](https://github.com/crescentflare/SlicingGame/commit/dcaf2a6a1d58356317a46496d64ac16aa54ceb9f#diff-a91b17e6bd58da33ebc13164cbe2d6e0) / [Android](https://github.com/crescentflare/SlicingGame/commit/dcaf2a6a1d58356317a46496d64ac16aa54ceb9f#diff-8c8c00ef2d5960cedc4495631dfc35b0)). In the result of the algorithm we can't just return the vector, we also need to know which level areas can be sliced. The slice still need to be extended to the screen edges for the actual slice algorithm (otherwise it may fail due to precision errors), but now we can restrict it to certain level areas based on the result of the snapping mechanic. Update the game container component ([iOS](https://github.com/crescentflare/SlicingGame/commit/dcaf2a6a1d58356317a46496d64ac16aa54ceb9f#diff-fff57f2cc77d41eb262ea97f1115bf8c) / [Android](https://github.com/crescentflare/SlicingGame/commit/dcaf2a6a1d58356317a46496d64ac16aa54ceb9f#diff-d2afad1501c1ac99238900d13c539b7b)) to hook it up with the touch interaction.

###### GIT reference: [dcaf2a6](https://github.com/crescentflare/SlicingGame/commit/dcaf2a6a1d58356317a46496d64ac16aa54ceb9f)

## Adding a game over state

### Implementing multiple events

We've now reached a limit of our event system. For a proper game over we'd like to do three things: vibrate the device, show a message that the player needs to start over and actually reset the game. However, we can only trigger one event the moment a slice is hit by an obstacle. To solve this, we're going to change the single event into an array. Then when the events are triggered, it will send all three of them to the event system which can then be picked up by the different modules.

To easily create one or more events from our JSON structure we can add a new factory method to our app event object ([iOS](https://github.com/crescentflare/SlicingGame/commit/c8c0d278db527fbb89c4a211d852353829578bdd#diff-366618756f6a4d89ba9e8f9025971799) / [Android](https://github.com/crescentflare/SlicingGame/commit/c8c0d278db527fbb89c4a211d852353829578bdd#diff-c31aa589dcb142640960e7cef29376a1)). With that in place we can place the array in our game container component ([iOS](https://github.com/crescentflare/SlicingGame/commit/c8c0d278db527fbb89c4a211d852353829578bdd#diff-fff57f2cc77d41eb262ea97f1115bf8c) / [Android](https://github.com/crescentflare/SlicingGame/commit/c8c0d278db527fbb89c4a211d852353829578bdd#diff-d2afad1501c1ac99238900d13c539b7b)). The old single event property is still supported in the JSON file which is used as a fallback when the array is not needed. Make sure to update the [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/c8c0d278db527fbb89c4a211d852353829578bdd#diff-e73646e22a7182478299b5aa788102ed) as well.

###### GIT reference: [c8c0d27](https://github.com/crescentflare/SlicingGame/commit/c8c0d278db527fbb89c4a211d852353829578bdd)

### Implementing the events

Now that we have support for multiple events we can easily add them to our [json page](https://github.com/crescentflare/SlicingGame/commit/39ea3bd16e80b92ec755d8f147a94430d9f4a491#diff-144cae41bedc8dbb6a562ad5e6b2e356) file. It will trigger the alert module to show a message, the vibrate module to vibrate the device and the game module to reset the game to its initial state (all at the same time). In addition to that we also need to add the new message to our [localizable strings](https://github.com/crescentflare/SlicingGame/commit/39ea3bd16e80b92ec755d8f147a94430d9f4a491#diff-0187e79a30524f61a8d81ee5cca89fea) and [string resource](https://github.com/crescentflare/SlicingGame/commit/39ea3bd16e80b92ec755d8f147a94430d9f4a491#diff-feb39318777aa13e84dd22ac693c3eeb) files.

It would be nice if our other components also had support to trigger multiple events. Let's make that happen by extending the image button ([iOS](https://github.com/crescentflare/SlicingGame/commit/07e4fce43d9ca067db3a5025b11c234d2254b19e#diff-3e8e19a3138fa4e7490261511f444fd9) / [Android](https://github.com/crescentflare/SlicingGame/commit/07e4fce43d9ca067db3a5025b11c234d2254b19e#diff-65c273d0d27b2eaf1042087675545373)), game title bar ([iOS](https://github.com/crescentflare/SlicingGame/commit/07e4fce43d9ca067db3a5025b11c234d2254b19e#diff-69f5797c21c0d792868ba7b645d314ad) / [Android](https://github.com/crescentflare/SlicingGame/commit/07e4fce43d9ca067db3a5025b11c234d2254b19e#diff-9619560d1139dd35610c701f497402b9)) and game container ([iOS](https://github.com/crescentflare/SlicingGame/commit/07e4fce43d9ca067db3a5025b11c234d2254b19e#diff-fff57f2cc77d41eb262ea97f1115bf8c) / [Android](https://github.com/crescentflare/SlicingGame/commit/07e4fce43d9ca067db3a5025b11c234d2254b19e#diff-d2afad1501c1ac99238900d13c539b7b)) components. Add these changes to the [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/07e4fce43d9ca067db3a5025b11c234d2254b19e#diff-e73646e22a7182478299b5aa788102ed) as well.

###### GIT references: [39ea3bd](https://github.com/crescentflare/SlicingGame/commit/39ea3bd16e80b92ec755d8f147a94430d9f4a491) and [07e4fce](https://github.com/crescentflare/SlicingGame/commit/07e4fce43d9ca067db3a5025b11c234d2254b19e)