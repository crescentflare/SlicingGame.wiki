# Refining the design

So far we've built a basic prototype, but the game doesn't have a challenge yet. Before we start implementing, we'll need to refine the design a bit and see if it's solid enough to handle all the situations we can come up with.


### Handling obstacles

At first we need to think on how the obstacles (for example, bouncing balls) will actually challenge the player when the slices are being made. The player prepares a slice by drawing a red line and finalizes the slice by lifting its finger. The slice itself happens instantly, so we'll make the obstacles have their effect during the preparation phase. If one of them collides with the red line, the game will be over.

It seems like a solid idea, but the player could cheat by using two fingers to quickly prepare the slice. Thankfully, we disabled multi-touch so this situation can not occur.

![](images/0.1.1/slice_drag_hit.png)![](images/0.1.1/slice_extended_hit.png)![](images/0.1.1/slice_no_hit.png)


### Slicing away parts of the level

Currently we take the smallest area when determining which part of the level to slice away. When dealing with obstacles, we want to do something different. A better idea is to slice away the part of the level that isn't covered by an obstacle. That way the player can remove an even bigger part of the level with a single slice, but there would be an increased risk to hit one of these objects.

So far so good, but there is one edge case we haven't covered yet. Imagine we would slice between two obstacles, so both areas are covered by at least one object. We could continue with the slice and either move the object to the other area or remove it. A more interesting idea is to split the level in two halves and keep the obstacles in their own area. It allows for more options if we want to expand on our design.

![](images/0.1.1/clear_smallest_area.png)![](images/0.1.1/clear_empty_area.png)![](images/0.1.1/clear_split_area.png)


### Keeping the obstacles inside the level

We'd like to keep the obstacles inside the level while it becomes smaller and smaller. It would make it harder for the player to prepare the slices while getting closer to the goal. We can use collision detection to see if an obstacle hits a level boundary, and then reverse its movement direction.
 
To make it even more interesting, we can take the shape of the level boundaries into account when calculating the new direction of the obstacle. That way the player has even more control over the movement of the obstacles. This could open up some interesting possibilities for the future as well.

![](images/0.1.1/collide_flat_surface.png)![](images/0.1.1/collide_sloped_surface.png)![](images/0.1.1/collide_sloped_surface_2.png)