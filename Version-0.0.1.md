# Making the skeleton app

To get started we like to have something running as quick as possible and then iterate on it. In this article we'll go through the process of creating both an iOS and Android app, but if you're only interested in making one, you can ignore the other.

For iOS we'll be programming in Swift, on Android we'll use Kotlin. Make sure that Xcode 11 is installed when building for iOS.


## Creating a new project

### A new iOS project in Xcode

When making a new project it's best to choose the 'single view app' template, it's the most simple. Enter the product name (like 'SlicingGame'), select storyboard as the user interface (it's easier to set up, even if we're not going to use them) and choose where to save it. After selecting a location the project template should be ready. We'll need to remove the storyboard so we'll have a little bit of cleaning to do.

First let's adjust the existing view controller and move/rename it (as [PageViewController](https://github.com/crescentflare/SlicingGame/blob/9fd0664398e01a0aac5b1eb2da1e72fcc147c002/slicing-ios/SlicingGame/Page/ViewControllers/PageViewController.swift)). In the loadView method the view is set to an empty UIView. The background color is set to .green so we can check that the app opens correctly. In the [app delegate](https://github.com/crescentflare/SlicingGame/blob/9fd0664398e01a0aac5b1eb2da1e72fcc147c002/slicing-ios/SlicingGame/AppDelegate.swift), we will remove everything except application didFinishLaunchingWithOptions. In that method it creates a new UIWindow object with the background color set to .black and has a root view controller set to the view controller we've just created. Then the window becomes a key window and is set to visible.

Now let's clean up some unused classes and settings. Remove the scene delegate class and the Main.storyboard file. To make the build work we also need to set the 'Main Interface' setting to an empty string in the target build settings as well as delete the 'Application Scene Manifest' entry in the [plist file](https://github.com/crescentflare/SlicingGame/blob/9fd0664398e01a0aac5b1eb2da1e72fcc147c002/slicing-ios/SlicingGame/Info.plist). That plist file also enabled the portrait orientation only, the others are disabled.

In the future we want to disable certain debug features in our release builds. To prepare for that, go to the build settings of the slicing game target and look for 'Swift Compiler - Custom Flags'. In the active compilation conditions category it already makes a definition for DEBUG. Add one for RELEASE as well. Also we want to set the deployment target to iOS 9.0, to support many devices.

###### GIT reference: [9fd0664](https://github.com/crescentflare/SlicingGame/commit/9fd0664398e01a0aac5b1eb2da1e72fcc147c002)

### A new Android project in Android Studio

For the new project we'll be using the 'Empty Activity' template. Set the minimum API level to 16, choose a product name and save location and the project should be ready for use. Now let's do some cleaning.

The layout xml setup will be replaced by a simple view. Let's make our adjustments in the empty activity and move/rename it (as [PageActivity](https://github.com/crescentflare/SlicingGame/blob/ed135a01370963e8b0bafa7da886770ec2b4a38a/slicing-android/app/src/main/java/com/crescentflare/slicinggame/page/activities/PageActivity.kt)). In the onCreate method of the activity, it manually creates a new view object, changes the background color to Color.GREEN and sets it as a content view. Remove the layout and test folders (including all files) and finalize the [styles.xml](https://github.com/crescentflare/SlicingGame/blob/ed135a01370963e8b0bafa7da886770ec2b4a38a/slicing-android/app/src/main/res/values/styles.xml), [strings.xml](https://github.com/crescentflare/SlicingGame/blob/ed135a01370963e8b0bafa7da886770ec2b4a38a/slicing-android/app/src/main/res/values/strings.xml) and [colors.xml](https://github.com/crescentflare/SlicingGame/blob/ed135a01370963e8b0bafa7da886770ec2b4a38a/slicing-android/app/src/main/res/values/colors.xml) files. Also remove the constraint layout and test dependencies in the [build.gradle](https://github.com/crescentflare/SlicingGame/blob/ed135a01370963e8b0bafa7da886770ec2b4a38a/slicing-android/app/build.gradle) file. In the [manifest file](https://github.com/crescentflare/SlicingGame/blob/ed135a01370963e8b0bafa7da886770ec2b4a38a/slicing-android/app/src/main/AndroidManifest.xml) set the screen orientation property of the activity to portrait.

###### GIT reference: [ed135a0](https://github.com/crescentflare/SlicingGame/commit/ed135a01370963e8b0bafa7da886770ec2b4a38a)

### Running your apps

We can now run the basic skeleton app on the iOS simulator or device as well as the Android emulator or device. It should show a screen filled with a green color. We can now continue to set up our JSON framework.

![](images/0.0.1/apple_skeleton.png)&nbsp;&nbsp;![](images/0.0.1/android_skeleton.png)

###### (Took inspiration from Sandor at [Dribbble](https://dribbble.com/shots/3905146-Android-Skeleton) for the Android skeleton logo)


## Loading JSON files

### Setting up a pages folder

Our apps will load the user interface from JSON files. The idea is to share these between Android and iOS, so we only have to create these once. In the root of the project create a pages folder with a [new page](https://github.com/crescentflare/SlicingGame/blob/08f4cc779fc7b401460d363742b26a348c06af81/pages/game.json). The layout is a bit deeper in the JSON structure. This allows us to add more things than just the layout to these files later on (making it future proof).

To share these pages, we're going to create [symlinks](https://www.google.com/search?q=how+to+create+a+symlink) in the Android and iOS projects that point to the shared pages folder. For iOS add it in the same folder as the project file, for Android add it the main/assets folder (create the folder if needed). When done, your folder structure should look something like this:

```
pages
  game.json
slicing-ios
  slicing.xcodeproj
  Pages (pointing to ../pages)
  Other files
slicing-android
  build.gradle
  app
    src
      main
        assets
          pages (pointing to ../../../../../pages)
        java
          Nested source code structure
  Other files
```

For Android the folder will work as is. For iOS it needs to be dragged into the Xcode project. Make sure to select 'Create folder references' before confirming this action. In Xcode the folder should have a blue color. Don't forget to select the 'Create groups' option again when adding the next source code file.

###### GIT references: [08f4cc7](https://github.com/crescentflare/SlicingGame/commit/08f4cc779fc7b401460d363742b26a348c06af81) and [129d4bf](https://github.com/crescentflare/SlicingGame/commit/129d4bf8a4e55a309b5b4e2502e9ebe90e063662)

### Adding JSON inflator

We'll be using the [JSON inflator](https://github.com/crescentflare/JsonInflator) library to create or adjust the view object (which currently has a green color) with JSON. On Android we can easily add the library to the [build.gradle](https://github.com/crescentflare/SlicingGame/commit/d8c9aa893ca2598e5c1632174a6a428625e52496#diff-65669a1bd267fc22cb66b3b1d44ad3e9) file. On iOS we need to set up [CocoaPods](https://guides.cocoapods.org/using/getting-started.html). After installing it, create a [Podfile](https://github.com/crescentflare/SlicingGame/blob/d8c9aa893ca2598e5c1632174a6a428625e52496/slicing-ios/Podfile) with the JSON inflator library in the same folder as your Xcode project. Run pod install in the terminal to convert the project to a CocoaPods enabled workspace.

###### GIT reference: [d8c9aa8](https://github.com/crescentflare/SlicingGame/commit/d8c9aa893ca2598e5c1632174a6a428625e52496)

### Creating your first viewlet

JSON inflator works by making classes with static (factory) methods which are able to create or update an object (like a view), let's call these classes viewlets. These viewlets are then centralized in a registry so we can have multiple kind of views being created by several of these viewlet objects. Let's start by making a singleton containing a viewlet registry for [iOS](https://github.com/crescentflare/SlicingGame/blob/dfbc18314e40f44568403addbe27716444ecfe26/slicing-ios/SlicingGame/Infrastructure/Inflator/Inflators.swift) and [Android](https://github.com/crescentflare/SlicingGame/blob/dfbc18314e40f44568403addbe27716444ecfe26/slicing-android/app/src/main/java/com/crescentflare/slicinggame/infrastructure/inflator/Inflators.kt).

Further on we'll create one viewlet and register it as a type 'view'. In the future we'll add even more (like 'text' and 'image'). The name 'viewlet' is used as the first parameter in creating the registry and it's also used as a field in the game.json file (which is no coincidence, this is how the library knows which viewlet to use).

Now that the basics are set up, let's create a viewlet class. We'll wrap it in a viewlet utility for [iOS](https://github.com/crescentflare/SlicingGame/blob/8fb368b639d0a1b1da14815384a7cc0b22d30d79/slicing-ios/SlicingGame/Components/Utility/ViewletUtil.swift) and [Android](https://github.com/crescentflare/SlicingGame/blob/8fb368b639d0a1b1da14815384a7cc0b22d30d79/slicing-android/app/src/main/java/com/crescentflare/slicinggame/components/utility/ViewletUtil.kt). The viewlet is simple, it has a create method to make a new view, an update method to set properties on that view and a recycle method (which we'll handle later). Setting the background color is part of an **applyGenericViewAttributes** method so we can reuse that code for other viewlets later on. For Android also add the junit library in the [build.gradle](https://github.com/crescentflare/SlicingGame/commit/8fb368b639d0a1b1da14815384a7cc0b22d30d79#diff-65669a1bd267fc22cb66b3b1d44ad3e9) file.

The assertInflateOn method will be called to replace the properties of the root view (like the green color) with properties from the JSON file. It contains additional assertion checks that will help us if we make a mistake (for example, trying to set image view properties on a text label). The last step is to register the viewlet in the [AppDelegate](https://github.com/crescentflare/SlicingGame/commit/b3ca554f99cdd570067e5089b83010b7959da711#diff-9ab9aae63af2cb9ca5d24d43b9604edf) (iOS) and [BaseApplication](https://github.com/crescentflare/SlicingGame/blob/b3ca554f99cdd570067e5089b83010b7959da711/slicing-android/app/src/main/java/com/crescentflare/slicinggame/BaseApplication.kt) (Android). On Android the BaseApplication also needs to be added to the [manifest](https://github.com/crescentflare/SlicingGame/commit/b3ca554f99cdd570067e5089b83010b7959da711#diff-7fd091f8ad8ded1c5b803b803127c04a).

###### GIT references: [dfbc183](https://github.com/crescentflare/SlicingGame/commit/dfbc18314e40f44568403addbe27716444ecfe26), [8fb368b](https://github.com/crescentflare/SlicingGame/commit/8fb368b639d0a1b1da14815384a7cc0b22d30d79) and [b3ca554](https://github.com/crescentflare/SlicingGame/commit/b3ca554f99cdd570067e5089b83010b7959da711)

### Loading the page

We're now going to finalize the code so we can load the page file. For that we'll create a Page class to store the JSON data ([iOS](https://github.com/crescentflare/SlicingGame/blob/4412ca1765daff2e7191a4d88a52db51c745b5c3/slicing-ios/SlicingGame/Page/Storage/Page.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/4412ca1765daff2e7191a4d88a52db51c745b5c3/slicing-android/app/src/main/java/com/crescentflare/slicinggame/page/storage/Page.kt)). It can be created with JSON data, then we can fetch the layout data structure from that class.

The Page class also stores an SHA256 hash of its data, which we can use to detect if the page has changed. For iOS we're going to add an [SHA256 string extension](https://github.com/crescentflare/SlicingGame/blob/4412ca1765daff2e7191a4d88a52db51c745b5c3/slicing-ios/SlicingGame/Infrastructure/CoreExtensions/String%2BSHA256.swift) and an [SHA256 data extension](https://github.com/crescentflare/SlicingGame/blob/4412ca1765daff2e7191a4d88a52db51c745b5c3/slicing-ios/SlicingGame/Infrastructure/CoreExtensions/Data%2BSHA256.swift). For Android we only need the [string extension](https://github.com/crescentflare/SlicingGame/blob/4412ca1765daff2e7191a4d88a52db51c745b5c3/slicing-android/app/src/main/java/com/crescentflare/slicinggame/infrastructure/coreextensions/StringSHA256.kt). For Android we also need to add the [GSON library](https://github.com/google/gson) to the [build.gradle](https://github.com/crescentflare/SlicingGame/commit/4412ca1765daff2e7191a4d88a52db51c745b5c3#diff-65669a1bd267fc22cb66b3b1d44ad3e9) file to parse the JSON string.

We like to store our pages in a cache, so we won't have to load them every time. Add the PageCache singleton class ([iOS](https://github.com/crescentflare/SlicingGame/blob/8acf65fded4fc067c7936fea05fc26b7cf38c20c/slicing-ios/SlicingGame/Page/Storage/PageCache.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/8acf65fded4fc067c7936fea05fc26b7cf38c20c/slicing-android/app/src/main/java/com/crescentflare/slicinggame/page/storage/PageCache.kt)) to the project. We can add the PageLoader ([iOS](https://github.com/crescentflare/SlicingGame/blob/8acf65fded4fc067c7936fea05fc26b7cf38c20c/slicing-ios/SlicingGame/Page/Storage/PageLoader.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/8acf65fded4fc067c7936fea05fc26b7cf38c20c/slicing-android/app/src/main/java/com/crescentflare/slicinggame/page/storage/PageLoader.kt)) class as well. The Android page loader uses Kotlin coroutines, add it to the [root build.gradle](https://github.com/crescentflare/SlicingGame/commit/8acf65fded4fc067c7936fea05fc26b7cf38c20c#diff-6947fbd7e256861bd106909ca9a54121) and [app build.gradle](https://github.com/crescentflare/SlicingGame/commit/8acf65fded4fc067c7936fea05fc26b7cf38c20c#diff-65669a1bd267fc22cb66b3b1d44ad3e9) files. For now the loader is only able to load pages locally.

Now that everything is prepared, we can hook our page loader to our [view controller](https://github.com/crescentflare/SlicingGame/commit/9b28acaf73703e6bc7602f9d38eacaf2be11e0ac#diff-357f468d41e32e4fac7869798e5f1bf9) and [activity](https://github.com/crescentflare/SlicingGame/commit/9b28acaf73703e6bc7602f9d38eacaf2be11e0ac#diff-b1758f6598c33535af6d90ce42f3f06d). We also like to pass the JSON file as a parameter when creating these, so we can (re-)launch the same view controller or activity for multiple pages. For iOS we will specify the game.json file in the [AppDelegate](https://github.com/crescentflare/SlicingGame/commit/9b28acaf73703e6bc7602f9d38eacaf2be11e0ac#diff-9ab9aae63af2cb9ca5d24d43b9604edf). On Android we have a fallback to a default parameter (game.json) if the intent parameter is not given (which is always the case when launching the first activity).

###### GIT references: [4412ca1](https://github.com/crescentflare/SlicingGame/commit/4412ca1765daff2e7191a4d88a52db51c745b5c3), [8acf65f](https://github.com/crescentflare/SlicingGame/commit/8acf65fded4fc067c7936fea05fc26b7cf38c20c) and [9b28aca](https://github.com/crescentflare/SlicingGame/commit/9b28acaf73703e6bc7602f9d38eacaf2be11e0ac)

### Testing the result

After all of this hard work we're finally able to see the result. If everything went correctly, the activity or view controller loads a page through the page loader, and then uses the viewlet utility (and JSON inflator) to apply the properties on the root view. This will change the background color from green to blue.

![](images/0.0.1/page_loader.png)

###### (A diagram showing the page loading process)