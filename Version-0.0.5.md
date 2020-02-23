# Implementing a basic slicing mechanic

Let's add a component that's needed for the game itself. First we'll take the time to go through all the logic that's behind the slicing algorithm. We'll start with the basics, in future versions we'll add more logic around it that makes more sense to the player.

After going through the algorithm we'll implement it in a level canvas component and test our slices by adding them manually in our page json file.


## The slicing algorithm

### Clipping the level with a polygon

Imagine we want to draw a level view with three of its corners already sliced away. We can use the path classes on [Android](https://developer.android.com/reference/android/graphics/Path) and [iOS](https://developer.apple.com/documentation/uikit/uibezierpath) to define the shape, and then apply it as a mask to only draw that part of the level. To be able to store and slice the shape, we're going to add a polygon ([iOS](https://github.com/crescentflare/SlicingGame/blob/0aaddc5e33d8e1b86abe4fd966edaa68504ab9c4/slicing-ios/SlicingGame/Infrastructure/Geometry/Polygon.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/0aaddc5e33d8e1b86abe4fd966edaa68504ab9c4/slicing-android/app/src/main/java/com/crescentflare/slicinggame/infrastructure/geometry/Polygon.kt)) class.

As seen in the images below, the shape is built from a set of points. When drawing arrows between these points we'll see that it goes in a clockwise direction. From now on we'll call these vectors and they will be needed for our slicing algorithm as well. Let's add a vector class to our project ([iOS](https://github.com/crescentflare/SlicingGame/blob/0aaddc5e33d8e1b86abe4fd966edaa68504ab9c4/slicing-ios/SlicingGame/Infrastructure/Geometry/Vector.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/0aaddc5e33d8e1b86abe4fd966edaa68504ab9c4/slicing-android/app/src/main/java/com/crescentflare/slicinggame/infrastructure/geometry/Vector.kt)).

![](images/0.0.5/slicing_algorithm_shape.png)![](images/0.0.5/slicing_algorithm_vectors.png)

Because the vectors have a direction, we can have a left and a right side (relative to the arrow). The last image shows the left side of each vector being red and the right side being blue. With our connected shape the result is that the inner edges are blue and the outer edges are red. This will be important for our slicing algorithm and will only work if the points of the polygon go in a clockwise direction.

![](images/0.0.5/slicing_algorithm_vector_sides.png)![](images/0.0.5/slicing_algorithm_shape_sides.png)

###### GIT reference: [0aaddc5](https://github.com/crescentflare/SlicingGame/commit/0aaddc5e33d8e1b86abe4fd966edaa68504ab9c4)

### Validating the polygon shape

To make sure the polygon doesn't get corrupted, let's add some validation to it. First we'll need to extend our vector ([iOS](https://github.com/crescentflare/SlicingGame/commit/8c6e5e1dd7b983ab8ef7e7b37e1cc07ede08b132#diff-b6f942d3f34f192571f6e7e3c9bd8e0e) / [Android](https://github.com/crescentflare/SlicingGame/commit/8c6e5e1dd7b983ab8ef7e7b37e1cc07ede08b132#diff-14609dd79a88f6896a455e645a523376)) object. It has an optimized formula to check on which side another point is located (left, right or in the middle).

There is a neat trick to check whether a polygon is clockwise or counter-clockwise. The idea is to locate the highest point of the shape (and if there are multiple, using the one that has the highest x position). Make a vector from the highest point (x) and the previous point (p), then check if the next point (n) is to the left or right of the vector. If it's to the right the points go clockwise. Add this check to the polygon object ([iOS](https://github.com/crescentflare/SlicingGame/commit/8c6e5e1dd7b983ab8ef7e7b37e1cc07ede08b132#diff-9687ce17b214df89193819bc8b2fea26) / [Android](https://github.com/crescentflare/SlicingGame/commit/8c6e5e1dd7b983ab8ef7e7b37e1cc07ede08b132#diff-b4b9126cfe37ea77a82802f9cdca6adb)).

![](images/0.0.5/slicing_algorithm_clockwise_check.png)

###### GIT reference: [8c6e5e1](https://github.com/crescentflare/SlicingGame/commit/8c6e5e1dd7b983ab8ef7e7b37e1cc07ede08b132)

### Making the slice

The idea is to create a slicing vector that goes through our polygon shape and, if successful, return a newly sliced polygon. We'll make a simplified version and ignore many edge cases which won't be possible in our game (like slicing away two tiny corners in an odd shape with one slice).

![](images/0.0.5/slicing_algorithm_not_supported.png)![](images/0.0.5/slicing_algorithm_supported.png)

Let's begin by adding a line intersection formula to our vector object ([iOS](https://github.com/crescentflare/SlicingGame/commit/46093bf7b7435115dee2ee5d2da082bf9456b816#diff-b6f942d3f34f192571f6e7e3c9bd8e0e) / [Android](https://github.com/crescentflare/SlicingGame/commit/46093bf7b7435115dee2ee5d2da082bf9456b816#diff-14609dd79a88f6896a455e645a523376)). To implement our slicing algorithm we can convert our polygon to a list of vectors and do an intersection test with the vector that we slice with.

It should hit only two vectors of the shape, one to enter the shape (the red left side) and one to exit the shape again (the blue right side). The sliced shape can then be created by beginning with the intersection point that entered the shape, then going to the second intersection point and finally taking the remaining points that are on the right side of the slicing vector.

![](images/0.0.5/slicing_algorithm_slice_right.png)![](images/0.0.5/slicing_algorithm_slice_left.png)

Let's add that algorithm together with the vector conversion to our polygon object ([iOS](https://github.com/crescentflare/SlicingGame/commit/6d43c1c1d9f3faac6830eead191a41f80d93bc3e#diff-9687ce17b214df89193819bc8b2fea26) / [Android](https://github.com/crescentflare/SlicingGame/commit/6d43c1c1d9f3faac6830eead191a41f80d93bc3e#diff-b4b9126cfe37ea77a82802f9cdca6adb)). With that in place, we've finished our algorithm and are ready to integrate it in a component.

###### GIT references: [46093bf](https://github.com/crescentflare/SlicingGame/commit/46093bf7b7435115dee2ee5d2da082bf9456b816) and [6d43c1c](https://github.com/crescentflare/SlicingGame/commit/6d43c1c1d9f3faac6830eead191a41f80d93bc3e)

## The level canvas component

### Creating the component

The level canvas contains the part of the level that's not sliced away. It has a polygon to keep track of that area which is a square filling the entire canvas by default. The size of the polygon also depends on the canvas width and height, which are available as component properties. This size doesn't depend on the screen size to keep our game logic simple.

Let's begin by adding this component ([iOS](https://github.com/crescentflare/SlicingGame/blob/1b9895a2e4cb5b01490722743c486d80c9eaf9a0/slicing-ios/SlicingGame/Components/Game/LevelCanvasView.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/1b9895a2e4cb5b01490722743c486d80c9eaf9a0/slicing-android/app/src/main/java/com/crescentflare/slicinggame/components/game/LevelCanvasView.kt)). We also need to adjust the polygon object ([iOS](https://github.com/crescentflare/SlicingGame/commit/1b9895a2e4cb5b01490722743c486d80c9eaf9a0#diff-9687ce17b214df89193819bc8b2fea26) / [Android](https://github.com/crescentflare/SlicingGame/commit/1b9895a2e4cb5b01490722743c486d80c9eaf9a0#diff-b4b9126cfe37ea77a82802f9cdca6adb)) to be able to convert it to a native path object. This object can then be used as a clipping mask to prevent drawing outside of our polygon shape. To finish it, also register it in the [app delegate](https://github.com/crescentflare/SlicingGame/commit/1b9895a2e4cb5b01490722743c486d80c9eaf9a0#diff-9ab9aae63af2cb9ca5d24d43b9604edf) and [base application](https://github.com/crescentflare/SlicingGame/commit/1b9895a2e4cb5b01490722743c486d80c9eaf9a0#diff-cbeda39875ef926100c958bc3b620a98).

For Android the clipping works a bit differently than on iOS. On Android the clipping path only works on the child views, rather than the view itself (like iOS). That's why it needs a separate drawing view and forwards the background color to it. What's also important to know is that the clipping mask doesn't automatically change when the view size changes. It needs to listen for events that changes the layout or size of the view, and then update the path accordingly.

Before we continue with the slice test, let's check if the basic component works. Add it to the [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/ef6cd5ab5d9174b99da88689fcb79260127ff97d#diff-e73646e22a7182478299b5aa788102ed) and the [page json](https://github.com/crescentflare/SlicingGame/commit/ef6cd5ab5d9174b99da88689fcb79260127ff97d#diff-144cae41bedc8dbb6a562ad5e6b2e356) file to test it out using a white background color. For simplicity the component will be square, its width and height are 90% of the total screen width.

###### GIT references: [1b9895a](https://github.com/crescentflare/SlicingGame/commit/1b9895a2e4cb5b01490722743c486d80c9eaf9a0) and [ef6cd5a](https://github.com/crescentflare/SlicingGame/commit/ef6cd5ab5d9174b99da88689fcb79260127ff97d)

### The component slicing test

We're now ready to put our slicing algorithm in action. Extend the viewlet of the level canvas component ([iOS](https://github.com/crescentflare/SlicingGame/commit/12763792842ee156e60f42d44706a8db24c1b330#diff-1a819827fa1357a7caec1ee2519447ef) / [Android](https://github.com/crescentflare/SlicingGame/commit/12763792842ee156e60f42d44706a8db24c1b330#diff-9f0d0a9bc16da4ae634696aff1dc8fd2)) to apply the slicing vectors to its polygon. Because it's just for testing, the slicing property will be a simple array of 4 coordinates (2 sets of x/y positions) per slice. Add it to the [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/e06e18e94e7c5937e1db0e3a4c7f1c087f093619#diff-e73646e22a7182478299b5aa788102ed) as well. Adjust the [page json](https://github.com/crescentflare/SlicingGame/commit/e06e18e94e7c5937e1db0e3a4c7f1c087f093619#diff-144cae41bedc8dbb6a562ad5e6b2e356) file as an example for multiple slices in several level canvas components.

###### GIT references: [1276379](https://github.com/crescentflare/SlicingGame/commit/12763792842ee156e60f42d44706a8db24c1b330) and [e06e18e](https://github.com/crescentflare/SlicingGame/commit/e06e18e94e7c5937e1db0e3a4c7f1c087f093619)