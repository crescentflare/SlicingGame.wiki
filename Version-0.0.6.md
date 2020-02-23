# Adding an image component

Sooner or later we'll need to display images to spice up our game. Let's create an image component so we can load and add them to our layouts. We'll be supporting internal and online images.


## Loading internal images

### Using an image source for loading

Android and iOS have different ways to load an image. Also we need support for online images in the future. Let's unify that by creating an image source ([iOS](https://github.com/crescentflare/SlicingGame/blob/4c1c47fe0873b73905f0a5a81f5a901b285e9a57/slicing-ios/SlicingGame/Components/Utility/ImageSource.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/4c1c47fe0873b73905f0a5a81f5a901b285e9a57/slicing-android/app/src/main/java/com/crescentflare/slicinggame/components/utility/ImageSource.kt)) object. We begin by supporting just one type: an internal image in the asset catalog for iOS and a drawable resource on Android.

To create the image source we can specify the location like a URL: app://internal_image. This will translate to UIImage(named: "internal_image") on iOS or R.drawable.internal_image on Android. Alternatively we can create it through a dictionary (iOS) or map (Android) containing a type and name value. In the example above, the type would be **app** and the name would be **internal_image**.

###### GIT reference: [4c1c47f](https://github.com/crescentflare/SlicingGame/commit/4c1c47fe0873b73905f0a5a81f5a901b285e9a57)

### Creating the component

Now we're ready to add the component. As before, we need the component itself ([iOS](https://github.com/crescentflare/SlicingGame/blob/123e12af480fed6e879cc7f8f24a0eb3f3fe50aa/slicing-ios/SlicingGame/Components/BasicViews/ImageView.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/123e12af480fed6e879cc7f8f24a0eb3f3fe50aa/slicing-android/app/src/main/java/com/crescentflare/slicinggame/components/basicviews/ImageView.kt)), a registration in the [base application](https://github.com/crescentflare/SlicingGame/commit/123e12af480fed6e879cc7f8f24a0eb3f3fe50aa#diff-cbeda39875ef926100c958bc3b620a98) and [app delegate](https://github.com/crescentflare/SlicingGame/commit/123e12af480fed6e879cc7f8f24a0eb3f3fe50aa#diff-9ab9aae63af2cb9ca5d24d43b9604edf) as well as a [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/123e12af480fed6e879cc7f8f24a0eb3f3fe50aa#diff-e73646e22a7182478299b5aa788102ed) update. With all of this done, we're ready to show an image.

The image that we will show is a background that could be revealed after slicing away the level. We'll use a [sketch file](https://raw.githubusercontent.com/crescentflare/SlicingGame/c2b394365c6c1cc4bb34b2a130307ab0c1c0cc9b/design/backgrounds/starry_night.sketch) as the source image. It can be exported to images for the asset catalog and drawable folders. For Android browse and download the drawable folders from github [here](https://github.com/crescentflare/SlicingGame/tree/b35153a578d39d19e5ee4bf30805e5e77dfd9034/slicing-android/app/src/main/res). For iOS download the imageset (also) from github [here](https://github.com/crescentflare/SlicingGame/tree/b35153a578d39d19e5ee4bf30805e5e77dfd9034/slicing-ios/SlicingGame/Resources/Assets.xcassets/background_level_starry_night.imageset). Alternatively you can download them as a zip file ([iOS](https://crescentflare.github.io/SlicingGame/download_archive.html?filename=background_level_starry_night.zip&folder=https%3A%2F%2Fraw.githubusercontent.com%2Fcrescentflare%2FSlicingGame%2Fb35153a578d39d19e5ee4bf30805e5e77dfd9034%2Fslicing-ios%2FSlicingGame%2FResources%2FAssets.xcassets&files=background_level_starry_night.imageset%2FContents.json,background_level_starry_night.imageset%2Fbackground_level_starry_night%402x.png,background_level_starry_night.imageset%2Fbackground_level_starry_night%403x.png) / [Android](https://crescentflare.github.io/SlicingGame/download_archive.html?filename=background_level_starry_night.zip&folder=https%3A%2F%2Fraw.githubusercontent.com%2Fcrescentflare%2FSlicingGame%2Fb35153a578d39d19e5ee4bf30805e5e77dfd9034%2Fslicing-android%2Fapp%2Fsrc%2Fmain%2Fres&files=drawable-mdpi%2Fbackground_level_starry_night.png,drawable-hdpi%2Fbackground_level_starry_night.png,drawable-xhdpi%2Fbackground_level_starry_night.png,drawable-xxhdpi%2Fbackground_level_starry_night.png,drawable-xxxhdpi%2Fbackground_level_starry_night.png)). 

After adding all the assets to our projects we'll modify the [page json](https://github.com/crescentflare/SlicingGame/commit/b35153a578d39d19e5ee4bf30805e5e77dfd9034#diff-144cae41bedc8dbb6a562ad5e6b2e356) file to remove the level canvas components and test the new image component. If everything went correctly you should see a nice starry background with a moon.

###### GIT references: [123e12a](https://github.com/crescentflare/SlicingGame/commit/123e12af480fed6e879cc7f8f24a0eb3f3fe50aa), [c2b3943](https://github.com/crescentflare/SlicingGame/commit/c2b394365c6c1cc4bb34b2a130307ab0c1c0cc9b) and [b35153a](https://github.com/crescentflare/SlicingGame/commit/b35153a578d39d19e5ee4bf30805e5e77dfd9034)

### Stretching the image

After making the changes above there is still something we need to fix. Right now the image is shown differently on Android (where it shows 2 white borders next to the image) than on iOS (where it stretches the images without taking the aspect ratio into account). We'll add a property to our image component ([iOS](https://github.com/crescentflare/SlicingGame/commit/1a141f7126e274f46edb59853452cebcf7f244a4#diff-1ae0765abcd33d36b960675cbb82a325) / [Android](https://github.com/crescentflare/SlicingGame/commit/1a141f7126e274f46edb59853452cebcf7f244a4#diff-29d707075302a3b57050da9469d3d9bd)) to specify how we want to stretch the image. This will also be added to our [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/1a141f7126e274f46edb59853452cebcf7f244a4#diff-e73646e22a7182478299b5aa788102ed).

There are four ways on how we can stretch our image:<br/>
**None**: just center the image without any stretching (the size of the component is ignored)<br/>
**Fill**: fill the entire component with the image, ignoring the aspect ratio<br/>
**Aspect fit**: stretch the image by keeping its aspect ratio and make sure the whole image is shown (there could be some remaining space in the component that is not filled by the image)<br/>
**Aspect crop**: stretch the image by keeping its aspect ratio and make sure the whole component is filled with the image (some parts of the image may go beyond the bounds of the view and will be cropped)<br/>

Apply the stretch setting in the [page json](https://github.com/crescentflare/SlicingGame/commit/1a141f7126e274f46edb59853452cebcf7f244a4#diff-144cae41bedc8dbb6a562ad5e6b2e356) file, so both iOS and Android will look the same.

###### GIT reference: [1a141f7](https://github.com/crescentflare/SlicingGame/commit/1a141f7126e274f46edb59853452cebcf7f244a4)

&nbsp;

![](images/0.0.6/background_level_starry_night.png)

###### Our background image


## Loading images online

### Integrating an image loader

To make online loading a lot easier we're going to use the [AlamofireImage](https://github.com/Alamofire/AlamofireImage) and [Glide](https://github.com/bumptech/glide) libraries on iOS and Android. Let's add them to [build.gradle](https://github.com/crescentflare/SlicingGame/commit/a8ccf9caa3b7468179eb93ec6fdcf91eacf1a603#diff-65669a1bd267fc22cb66b3b1d44ad3e9) and the [pod file](https://github.com/crescentflare/SlicingGame/commit/a8ccf9caa3b7468179eb93ec6fdcf91eacf1a603#diff-45ff92573ddfc9783014bbc58e238567). Don't forget to run **pod install** afterwards.

Because online images may take a while to load, we need to change our image source ([iOS](https://github.com/crescentflare/SlicingGame/commit/14fd5783cbff1b2b14a67cbb8b6ecb917ac742e2#diff-90123ac4b6158c13477f2db59d85cf0c) / [Android](https://github.com/crescentflare/SlicingGame/commit/14fd5783cbff1b2b14a67cbb8b6ecb917ac742e2#diff-abfda82d3cbdf47b8924e2e15a51741d)) to load the image asynchronously. Otherwise no user interaction would be possible while the assets are loaded online. As a result, the image view ([iOS](https://github.com/crescentflare/SlicingGame/commit/14fd5783cbff1b2b14a67cbb8b6ecb917ac742e2#diff-1ae0765abcd33d36b960675cbb82a325) / [Android](https://github.com/crescentflare/SlicingGame/commit/14fd5783cbff1b2b14a67cbb8b6ecb917ac742e2#diff-29d707075302a3b57050da9469d3d9bd)) also needs to be updated. Take note of the additional check in the callback method, it could happen that the source property is changed while an image is still loading.

With all preparations being done, we can now extend our image source ([iOS](https://github.com/crescentflare/SlicingGame/commit/14fd5783cbff1b2b14a67cbb8b6ecb917ac742e2#diff-90123ac4b6158c13477f2db59d85cf0c) / [Android](https://github.com/crescentflare/SlicingGame/commit/14fd5783cbff1b2b14a67cbb8b6ecb917ac742e2#diff-abfda82d3cbdf47b8924e2e15a51741d)) to load some online images. It can recognize the loading method (online or offline) based on the image source URL. Give it a try by changing the page json file and replacing app://background_level_starry_night with the URL of an online image, like this nice picture of [Saturn](https://hubblesite.org/uploads/image/display_image/4565/STSCI-H-p1943a-d-1280x720.png).

###### GIT references: [a8ccf9c](https://github.com/crescentflare/SlicingGame/commit/a8ccf9caa3b7468179eb93ec6fdcf91eacf1a603), [14fd578](https://github.com/crescentflare/SlicingGame/commit/14fd5783cbff1b2b14a67cbb8b6ecb917ac742e2) and [4e6a485](https://github.com/crescentflare/SlicingGame/commit/4e6a4853df637975ec651164d0aed04e797411cb)

### Scaling online images

Usually the image loading libraries will automatically scale images based on the size of the view, but we like to add a bit more control in our component. We can add additional properties to our image source ([iOS](https://github.com/crescentflare/SlicingGame/commit/735206f18b28504cdd5188dfe485325c376e4699#diff-90123ac4b6158c13477f2db59d85cf0c) / [Android](https://github.com/crescentflare/SlicingGame/commit/735206f18b28504cdd5188dfe485325c376e4699#diff-abfda82d3cbdf47b8924e2e15a51741d)) by adding support for extra parameters. When using an URL to specify the source, the parameters need to be URL encoded. Let's add a string extension ([iOS](https://github.com/crescentflare/SlicingGame/blob/735206f18b28504cdd5188dfe485325c376e4699/slicing-ios/SlicingGame/Infrastructure/CoreExtensions/String%2BURLCoding.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/735206f18b28504cdd5188dfe485325c376e4699/slicing-android/app/src/main/java/com/crescentflare/slicinggame/infrastructure/coreextensions/StringURLCoding.kt)) to handle this.

We will support three parameters to control scaling:<br/>
**Force width**: scale the image to this width<br/>
**Force height**: scale the image to this height<br/>
**Density**: the online image has this density, scale up or down depending on the density of the device<br/>

If force width is specified and force height isn't (or the other way around), the image is scaled by keeping its aspect ratio. The width and height properties are dimension units and can be specified in several ways (like 100px, 50dp or just 50), just like viewlet properties.

To implement this, we're going to add some calculated properties to the image source ([iOS](https://github.com/crescentflare/SlicingGame/commit/c2b910b4d88b511f2c7e71e7329261393f9f8967#diff-90123ac4b6158c13477f2db59d85cf0c) / [Android](https://github.com/crescentflare/SlicingGame/commit/c2b910b4d88b511f2c7e71e7329261393f9f8967#diff-abfda82d3cbdf47b8924e2e15a51741d)) that can obtain these values from the parameters. Both Glide and AlamofireImage support a custom image transformer which is used to handle our scaling logic. Let's finalize this feature by adding it to the [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/ccaa0af874b656d23bf49bcc8eef6b65e6ba891d#diff-e73646e22a7182478299b5aa788102ed).

###### GIT references: [735206f](https://github.com/crescentflare/SlicingGame/commit/735206f18b28504cdd5188dfe485325c376e4699), [c2b910b](https://github.com/crescentflare/SlicingGame/commit/c2b910b4d88b511f2c7e71e7329261393f9f8967) and [ccaa0af](https://github.com/crescentflare/SlicingGame/commit/ccaa0af874b656d23bf49bcc8eef6b65e6ba891d)