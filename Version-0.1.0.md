# Finalizing the first prototype

Let's take the time to take a look at what we have and add some final polish so we can finish our first prototype as version 0.1.0. The game reset button doesn't look as good as it could be, so let's improve that. Also we're going to add some more background artwork.


## Improving the reset button

### Differences between iOS and Android

The title bar would be a great spot to place our reset button. However, the title bar looks and behaves a bit differently between the two platforms. On iOS the title is centered and there is room for two buttons which fade out when highlighted. On Android the title is left aligned and the background behind the button is highlighted instead of the button itself.

Thankfully we can easily support both behaviors by doing a different implementation on each platform while keeping the properties in component the same. Each one has a tricky problem to solve. On iOS we need to keep the title centered no matter what button is shown. On Android we want to simulate the ripple effect of the background which extends outside of the component.

### Extending the title bar component

Before we start we need a couple of drawable xml files for Android to highlight the background (download the zip file [here](https://crescentflare.github.io/SlicingGame/download_archive.html?filename=title_bar_drawables.zip&folder=https%3A%2F%2Fraw.githubusercontent.com%2Fcrescentflare%2FSlicingGame%2F29e3b6cc77556a4046de7cdaaaea29c2ff7867d7%2Fslicing-android%2Fapp%2Fsrc%2Fmain%2Fres&files=drawable%2Ftitle_bar_highlight_black.xml,drawable%2Ftitle_bar_highlight_circle_black.xml,drawable%2Ftitle_bar_highlight_circle_white.xml,drawable%2Ftitle_bar_highlight_white.xml,drawable-v21%2Ftitle_bar_highlight_black.xml,drawable-v21%2Ftitle_bar_highlight_white.xml,drawable-v21%2Ftitle_bar_rounded_corners.xml)). Depending on the Android version we can use the ripple effect or fall back to a simple highlight (both will use a circle shape).

Now we can adjust the component ([iOS](https://github.com/crescentflare/SlicingGame/commit/29e3b6cc77556a4046de7cdaaaea29c2ff7867d7#diff-69f5797c21c0d792868ba7b645d314ad) / [Android](https://github.com/crescentflare/SlicingGame/commit/29e3b6cc77556a4046de7cdaaaea29c2ff7867d7#diff-9619560d1139dd35610c701f497402b9)) including its layout file ([iOS](https://github.com/crescentflare/SlicingGame/commit/29e3b6cc77556a4046de7cdaaaea29c2ff7867d7#diff-a72c69eafcb5d1559b40e04596e7f01f) / [Android](https://github.com/crescentflare/SlicingGame/commit/29e3b6cc77556a4046de7cdaaaea29c2ff7867d7#diff-5f5703ef01128a7471d86b1d631df35a)). Let's also extend the [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/29e3b6cc77556a4046de7cdaaaea29c2ff7867d7#diff-e73646e22a7182478299b5aa788102ed) to include the new title bar buttons and their events when tapped.

For iOS there is a neat trick to keep the title centered. It works by having both buttons (left and right) occupy the same space and making sure they are both visible or both hidden. Even if there should be only one button available, the other visible button won't have an image so the player can't see it (but it will take its place in the layout).

On Android the trick is to use a circle that extends outside of the component to give the illusion of a curved rectangle. To make this work, there is a negative margin on a container that holds the button. To position of the button is then corrected by using padding in the opposite direction of the negative margin. 

###### GIT reference: [29e3b6c](https://github.com/crescentflare/SlicingGame/commit/29e3b6cc77556a4046de7cdaaaea29c2ff7867d7)

&nbsp;

![](images/0.1.0/game_title_bar_android.png)

###### (Shows the layout of the trick on the Android title bar)

### Moving the button 

With everything prepared we can now remove the overlay button and move it to the title bar. The event to reset the game will stay the same. Apply the changes in the [page json](https://github.com/crescentflare/SlicingGame/commit/7aa84fb006aaf36e2f8d31b9307d865f9a1c4690#diff-144cae41bedc8dbb6a562ad5e6b2e356) file. Things look a lot better now does it?

###### GIT reference: [7aa84fb](https://github.com/crescentflare/SlicingGame/commit/7aa84fb006aaf36e2f8d31b9307d865f9a1c4690)

## Adding more backgrounds

### Adding the background images

Until now we've been looking at the same background image for a while, it's time to add some variation. The [sketch file](https://raw.githubusercontent.com/crescentflare/SlicingGame/906aa0fd24dfd07bc9803ccdd0975544e73fb714/design/backgrounds/starry_night.sketch) of the starry night background has been updated and there are new images for a [lightning storm](https://raw.githubusercontent.com/crescentflare/SlicingGame/906aa0fd24dfd07bc9803ccdd0975544e73fb714/design/backgrounds/lightning_storm.sketch) and [morning mist](https://raw.githubusercontent.com/crescentflare/SlicingGame/906aa0fd24dfd07bc9803ccdd0975544e73fb714/design/backgrounds/morning_mist.sketch) background. Exports are available as a zip file ([iOS](https://crescentflare.github.io/SlicingGame/download_archive.html?filename=backgrounds.zip&folder=https%3A%2F%2Fraw.githubusercontent.com%2Fcrescentflare%2FSlicingGame%2F68572f5ed56efaa00a5e4e8cd4897c65c52923a6%2Fslicing-ios%2FSlicingGame%2FResources%2FAssets.xcassets&files=background_level_starry_night.imageset%2FContents.json,background_level_starry_night.imageset%2Fbackground_level_starry_night%402x.png,background_level_starry_night.imageset%2Fbackground_level_starry_night%403x.png,background_level_morning_mist.imageset%2FContents.json,background_level_morning_mist.imageset%2Fbackground_level_morning_mist%402x.png,background_level_morning_mist.imageset%2Fbackground_level_morning_mist%403x.png,background_level_lightning_storm.imageset%2FContents.json,background_level_lightning_storm.imageset%2Fbackground_level_lightning_storm%402x.png,background_level_lightning_storm.imageset%2Fbackground_level_lightning_storm%403x.png) / [Android](https://crescentflare.github.io/SlicingGame/download_archive.html?filename=backgrounds.zip&folder=https%3A%2F%2Fraw.githubusercontent.com%2Fcrescentflare%2FSlicingGame%2F68572f5ed56efaa00a5e4e8cd4897c65c52923a6%2Fslicing-android%2Fapp%2Fsrc%2Fmain%2Fres&files=drawable-mdpi%2Fbackground_level_starry_night.png,drawable-hdpi%2Fbackground_level_starry_night.png,drawable-xhdpi%2Fbackground_level_starry_night.png,drawable-xxhdpi%2Fbackground_level_starry_night.png,drawable-xxxhdpi%2Fbackground_level_starry_night.png,drawable-mdpi%2Fbackground_level_morning_mist.png,drawable-hdpi%2Fbackground_level_morning_mist.png,drawable-xhdpi%2Fbackground_level_morning_mist.png,drawable-xxhdpi%2Fbackground_level_morning_mist.png,drawable-xxxhdpi%2Fbackground_level_morning_mist.png,drawable-mdpi%2Fbackground_level_lightning_storm.png,drawable-hdpi%2Fbackground_level_lightning_storm.png,drawable-xhdpi%2Fbackground_level_lightning_storm.png,drawable-xxhdpi%2Fbackground_level_lightning_storm.png,drawable-xxxhdpi%2Fbackground_level_lightning_storm.png))

###### GIT references: [906aa0f](https://github.com/crescentflare/SlicingGame/commit/906aa0fd24dfd07bc9803ccdd0975544e73fb714) and [68572f5](https://github.com/crescentflare/SlicingGame/commit/68572f5ed56efaa00a5e4e8cd4897c65c52923a6)

### Implementing random backgrounds

The idea is to make our three backgrounds available in a random order, and cycle through them with each game restart event. The best place for this logic is the game module ([iOS](https://github.com/crescentflare/SlicingGame/commit/4b75f82c089a55153ff79ea9497648a328c0647b#diff-5f632983aa35da1a7485ae4efa209477) / [Android](https://github.com/crescentflare/SlicingGame/commit/4b75f82c089a55153ff79ea9497648a328c0647b#diff-b3d38625f67c3218eb6f770f0db6a572)). It has a small optimization which checks the backgrounds and only updates the component when they are actually different. To verify this, we need to implement an interface and protocol for comparison in our image source object ([iOS](https://github.com/crescentflare/SlicingGame/commit/4b75f82c089a55153ff79ea9497648a328c0647b#diff-90123ac4b6158c13477f2db59d85cf0c) / [Android](https://github.com/crescentflare/SlicingGame/commit/4b75f82c089a55153ff79ea9497648a328c0647b#diff-abfda82d3cbdf47b8924e2e15a51741d)).

We can now update our [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/154c1a825dbea6b52da5e8c97bb9633ce1f8bc15#diff-e73646e22a7182478299b5aa788102ed) and [module schema](https://github.com/crescentflare/SlicingGame/commit/154c1a825dbea6b52da5e8c97bb9633ce1f8bc15#diff-861d2ee52057e6511f2282c8cb334ea6) files. We'll have to put the image source object in a separate [schema](https://github.com/crescentflare/SlicingGame/blob/154c1a825dbea6b52da5e8c97bb9633ce1f8bc15/slicing-android/schema_image_source.json) to make it work with the module schema. For now the dimension object is duplicated in both viewlet and image source schemas (which we may fix later, if more things get duplicated in the future).

Update the [page json](https://github.com/crescentflare/SlicingGame/commit/154c1a825dbea6b52da5e8c97bb9633ce1f8bc15#diff-144cae41bedc8dbb6a562ad5e6b2e356) file to define our new random background images. If you feel like it, you could even look up a few images online and directly add their URLs to the mix :)

###### GIT references: [4b75f82](https://github.com/crescentflare/SlicingGame/commit/4b75f82c089a55153ff79ea9497648a328c0647b) and [154c1a8](https://github.com/crescentflare/SlicingGame/commit/154c1a825dbea6b52da5e8c97bb9633ce1f8bc15)

&nbsp;

![](images/0.1.0/background_level_starry_night.png)&nbsp;![](images/0.1.0/background_level_lightning_storm.png)&nbsp;![](images/0.1.0/background_level_morning_mist.png)

###### (Our new background images)