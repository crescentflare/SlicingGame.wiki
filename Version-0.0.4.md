# Creating a title bar component

To create a title bar we need several things. A text component to show the title text, the title bar component itself and a page layout container to contain the title bar and the rest of the layout. Also we need to take the safe area into account (for example, to work around the front camera cutout on the iPhone 11).


## Adding a text component

### Set up localization

Before we can start, we need to create a [Localizable.strings](https://github.com/crescentflare/SlicingGame/blob/f36ff24abf483326feead31cd4b3b0c7c8d0f2f9/slicing-ios/SlicingGame/Resources/Localization/Base.lproj/Localizable.strings) file on iOS to the project (don't worry about the uppercase/lowercase differences between iOS and Android, it will not matter). Also we'll add a useful string extension on [iOS](https://github.com/crescentflare/SlicingGame/blob/f36ff24abf483326feead31cd4b3b0c7c8d0f2f9/slicing-ios/SlicingGame/Infrastructure/CoreExtensions/String%2BLocalization.swift) and [Android](https://github.com/crescentflare/SlicingGame/blob/f36ff24abf483326feead31cd4b3b0c7c8d0f2f9/slicing-android/app/src/main/java/com/crescentflare/slicinggame/infrastructure/coreextensions/StringLocalization.kt) for localization.

For Android there is a neat feature where we can link one entry in the strings.xml file to another with an alias (by using an @string/localized_string_key reference instead of the text of the string). In the extension there is also a way to do this on iOS (by using a #REF/LOCALIZED_STRING_KEY reference). This will be useful if there are different entries in the strings file sharing the same text (where both of them needs to stay in sync).

###### GIT reference: [f36ff24](https://github.com/crescentflare/SlicingGame/commit/f36ff24abf483326feead31cd4b3b0c7c8d0f2f9)

### Component styling

For the text component we want to have a default size and color if they are not specified in the JSON file. We'll need to define this somewhere, so let's take the opportunity to set up component styling. For Android we can use the [dimens.xml](https://github.com/crescentflare/SlicingGame/blob/35d99c3bbfe2ccfe8581150efb4c0b8413d5480e/slicing-android/app/src/main/res/values/dimens.xml) and [colors.xml](https://github.com/crescentflare/SlicingGame/commit/35d99c3bbfe2ccfe8581150efb4c0b8413d5480e#diff-cc7a68db91a34ad7f39a9782f3734d34) files. On iOS we create the [AppDimensions](https://github.com/crescentflare/SlicingGame/blob/35d99c3bbfe2ccfe8581150efb4c0b8413d5480e/slicing-ios/SlicingGame/Components/Styling/AppDimensions.swift) singleton class as well as extensions to UIColor for [color customization](https://github.com/crescentflare/SlicingGame/blob/35d99c3bbfe2ccfe8581150efb4c0b8413d5480e/slicing-ios/SlicingGame/Components/Styling/UIColor%2BAppColors.swift) and [color conversion](https://github.com/crescentflare/SlicingGame/blob/35d99c3bbfe2ccfe8581150efb4c0b8413d5480e/slicing-ios/SlicingGame/Infrastructure/CoreExtensions/UIColor%2BHexValue.swift) to create a UIColor from a hexadecimal value. A set of system colors are also available in the color table for our convenience.

For iOS you may have noticed that there are lookup tables for the values in the color and dimension files. We will use these to register the definitions in the [app delegate](https://github.com/crescentflare/SlicingGame/commit/35d99c3bbfe2ccfe8581150efb4c0b8413d5480e#diff-9ab9aae63af2cb9ca5d24d43b9604edf) so we can use them in our JSON files (for example, by setting a backgroundColor property to $green). On Android we can let the resource system handle it, but we still need to link it to JSON inflator in the [base application](https://github.com/crescentflare/SlicingGame/commit/35d99c3bbfe2ccfe8581150efb4c0b8413d5480e#diff-cbeda39875ef926100c958bc3b620a98).

Other than the colors and dimensions, we also need to create a font table ([iOS](https://github.com/crescentflare/SlicingGame/blob/76ec05cd04e79a9c1a418742e66a4e0972727f35/slicing-ios/SlicingGame/Components/Styling/AppFonts.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/76ec05cd04e79a9c1a418742e66a4e0972727f35/slicing-android/app/src/main/java/com/crescentflare/slicinggame/components/styling/AppFonts.kt)). For Android we need to link the context to the font table, do this in the [base application](https://github.com/crescentflare/SlicingGame/commit/76ec05cd04e79a9c1a418742e66a4e0972727f35#diff-cbeda39875ef926100c958bc3b620a98). As we can expect there is also a lookup table here. Using that we'll be able to specify the text component font as **bold** or *italics* in the JSON file.

###### GIT references: [35d99c3](https://github.com/crescentflare/SlicingGame/commit/35d99c3bbfe2ccfe8581150efb4c0b8413d5480e) and [76ec05c](https://github.com/crescentflare/SlicingGame/commit/76ec05cd04e79a9c1a418742e66a4e0972727f35)

### The text component

After all this preparation work we're now ready to add the component itself ([iOS](https://github.com/crescentflare/SlicingGame/blob/5b0dceb359dec1fcb4b1ff0d3b0eef9256899917/slicing-ios/SlicingGame/Components/BasicViews/TextView.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/5b0dceb359dec1fcb4b1ff0d3b0eef9256899917/slicing-android/app/src/main/java/com/crescentflare/slicinggame/components/basicviews/TextView.kt)). Register it in the [app delegate](https://github.com/crescentflare/SlicingGame/commit/5b0dceb359dec1fcb4b1ff0d3b0eef9256899917#diff-9ab9aae63af2cb9ca5d24d43b9604edf) and [base application](https://github.com/crescentflare/SlicingGame/commit/5b0dceb359dec1fcb4b1ff0d3b0eef9256899917#diff-cbeda39875ef926100c958bc3b620a98). Also extend the [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/e1e75c1ada42db8f44692a6655e0385dcd0b3b16#diff-e73646e22a7182478299b5aa788102ed) to easily see all the available properties when we edit our JSON file. Give it a try :)

###### GIT references: [5b0dceb](https://github.com/crescentflare/SlicingGame/commit/5b0dceb359dec1fcb4b1ff0d3b0eef9256899917) and [e1e75c1](https://github.com/crescentflare/SlicingGame/commit/e1e75c1ada42db8f44692a6655e0385dcd0b3b16)

&nbsp;

![](images/0.0.4/layout_challenge.png)

###### (Challenge: try to recreate the layout above with the components that we currently have)


## Adding a page container

### Creating the component

The page container component will work like the other containers that we have (linear and frame container). The difference is that this one will have a custom layout and will be made specifically to hold our title bar and other component items. The title bar will occupy the space used for the status and navigation bars, the background component item will take up the entire screen (and can even go below a transparent title bar) while the content items will stay within the safe area.

Let's add the component itself ([iOS](https://github.com/crescentflare/SlicingGame/blob/665b8c89ac55a7775b8893b429dfac70e1739fcb/slicing-ios/SlicingGame/Components/Containers/PageContainerView.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/665b8c89ac55a7775b8893b429dfac70e1739fcb/slicing-android/app/src/main/java/com/crescentflare/slicinggame/components/containers/PageContainerView.kt)) together with a new method in the viewlet utility ([iOS](https://github.com/crescentflare/SlicingGame/commit/665b8c89ac55a7775b8893b429dfac70e1739fcb#diff-316fdbb0646421e21246b6ee64528804) / [Android](https://github.com/crescentflare/SlicingGame/commit/665b8c89ac55a7775b8893b429dfac70e1739fcb#diff-9702e70132ca6122367a2bfe1cc4ea99)) to create our background component item. Also register it in the [app delegate](https://github.com/crescentflare/SlicingGame/commit/665b8c89ac55a7775b8893b429dfac70e1739fcb#diff-9ab9aae63af2cb9ca5d24d43b9604edf) and the [base application](https://github.com/crescentflare/SlicingGame/commit/665b8c89ac55a7775b8893b429dfac70e1739fcb#diff-cbeda39875ef926100c958bc3b620a98). We will then adjust our [view controller](https://github.com/crescentflare/SlicingGame/commit/665b8c89ac55a7775b8893b429dfac70e1739fcb#diff-357f468d41e32e4fac7869798e5f1bf9) and [activity](https://github.com/crescentflare/SlicingGame/commit/665b8c89ac55a7775b8893b429dfac70e1739fcb#diff-b1758f6598c33535af6d90ce42f3f06d) to use the page container as the root view and set up support for transparent system bars on Android (if the operating system supports it nicely).

Before we're going to add a title bar, let's test it out first. Add the new container to our [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/59cf8e7211491b1853bde886c6adcec8749a9e11#diff-e73646e22a7182478299b5aa788102ed) and adjust our [page json](https://github.com/crescentflare/SlicingGame/commit/59cf8e7211491b1853bde886c6adcec8749a9e11#diff-144cae41bedc8dbb6a562ad5e6b2e356). Then run the app. The background item should go under the status bar while the content item should stay within the safe area.

###### GIT references: [665b8c8](https://github.com/crescentflare/SlicingGame/commit/665b8c89ac55a7775b8893b429dfac70e1739fcb) and [59cf8e7](https://github.com/crescentflare/SlicingGame/commit/59cf8e7211491b1853bde886c6adcec8749a9e11)

### Prepare the page container for a title bar

We're going to start simple. The title bar can be a simple view and if it's set, the content area becomes smaller depending on the height of the title bar. Let's add a title bar property and adjust our custom layout in the page container ([iOS](https://github.com/crescentflare/SlicingGame/commit/248d99fe4d6587d4783aed66c06c3487f587aa7c#diff-bc48c669e02426c2ba211164ac2b4691) / [Android](https://github.com/crescentflare/SlicingGame/commit/248d99fe4d6587d4783aed66c06c3487f587aa7c#diff-f1d591795dc2a066b40395917fa97acc)). The new title bar property will also be part of the [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/248d99fe4d6587d4783aed66c06c3487f587aa7c#diff-e73646e22a7182478299b5aa788102ed).

Right now the title bar view works, but only if its color is bright (otherwise icons like battery level and cellular strength will be unreadable). Let's add an extension ([iOS](https://github.com/crescentflare/SlicingGame/blob/428839b70fe0b077f6cd686497b4f2f455b33abc/slicing-ios/SlicingGame/Infrastructure/CoreExtensions/UIColor%2BIntensity.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/428839b70fe0b077f6cd686497b4f2f455b33abc/slicing-android/app/src/main/java/com/crescentflare/slicinggame/infrastructure/coreextensions/IntColorIntensity.kt)) that's able to calculate the light intensity of a color and use that value to adjust our status bar style in the [view controller](https://github.com/crescentflare/SlicingGame/commit/428839b70fe0b077f6cd686497b4f2f455b33abc#diff-357f468d41e32e4fac7869798e5f1bf9) and [activity](https://github.com/crescentflare/SlicingGame/commit/428839b70fe0b077f6cd686497b4f2f455b33abc#diff-b1758f6598c33535af6d90ce42f3f06d).

###### GIT references: [248d99f](https://github.com/crescentflare/SlicingGame/commit/248d99fe4d6587d4783aed66c06c3487f587aa7c) and [428839b](https://github.com/crescentflare/SlicingGame/commit/428839b70fe0b077f6cd686497b4f2f455b33abc)

## Adding the title bar

### Creating the component

The title bar is the first component that consists of other components (a few containers and a text). Instead of adding the components manually as component items, we can create a JSON file ([iOS](https://github.com/crescentflare/SlicingGame/blob/13b98970dfffd30d1229a26007a7b4335105c28f/slicing-ios/SlicingGame/Resources/ComponentLayout/GameTitleBar.json) / [Android](https://github.com/crescentflare/SlicingGame/blob/13b98970dfffd30d1229a26007a7b4335105c28f/slicing-android/app/src/main/res/raw/game_title_bar.json)) and inflate it with JSON inflator. For now we use hard coded values for the status bar height and bar content height, we'll fix that later. Android only: if you want auto completion for these JSON files as well, you could link the viewlet schema for the Android raw resources folder.

Now let's add the component itself ([iOS](https://github.com/crescentflare/SlicingGame/blob/13b98970dfffd30d1229a26007a7b4335105c28f/slicing-ios/SlicingGame/Components/NavigationBars/GameTitleBarView.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/13b98970dfffd30d1229a26007a7b4335105c28f/slicing-android/app/src/main/java/com/crescentflare/slicinggame/components/navigationbars/GameTitleBarView.kt)). Also register it in the [base application](https://github.com/crescentflare/SlicingGame/commit/13b98970dfffd30d1229a26007a7b4335105c28f#diff-cbeda39875ef926100c958bc3b620a98), the [app delegate](https://github.com/crescentflare/SlicingGame/commit/13b98970dfffd30d1229a26007a7b4335105c28f#diff-9ab9aae63af2cb9ca5d24d43b9604edf) and the [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/13b98970dfffd30d1229a26007a7b4335105c28f#diff-e73646e22a7182478299b5aa788102ed). In the component we use an inflator binder for the first time. It will hook up the ref ID values of the json structure and then manually binds them to the views (iOS) or use annotations to link them (Android). Now let's adjust our [page json](https://github.com/crescentflare/SlicingGame/commit/13b98970dfffd30d1229a26007a7b4335105c28f#diff-144cae41bedc8dbb6a562ad5e6b2e356) file and see the title bar in action.

###### GIT reference: [13b9897](https://github.com/crescentflare/SlicingGame/commit/13b98970dfffd30d1229a26007a7b4335105c28f)

### Making the component more dynamic

The title bar has hard coded sizes and a hard coded background color but we want to make this more dynamic. The background color of the view will be forwarded to the containers inside the bar (except for the divider) and the sizes will be set by the page container (which knows the safe area sizes). We'll probably add more title bar components in the future, so let's create an [interface](https://github.com/crescentflare/SlicingGame/blob/64c9cfeae05faeb0010404f41458b2d8f415d1a9/slicing-android/app/src/main/java/com/crescentflare/slicinggame/components/types/NavigationBarComponent.kt) on Android and a [protocol](https://github.com/crescentflare/SlicingGame/blob/64c9cfeae05faeb0010404f41458b2d8f415d1a9/slicing-ios/SlicingGame/Components/Types/NavigationBarComponent.swift) on iOS for this.

Let's continue to adjust the title bar component ([iOS](https://github.com/crescentflare/SlicingGame/commit/64c9cfeae05faeb0010404f41458b2d8f415d1a9#diff-69f5797c21c0d792868ba7b645d314ad) / [Android](https://github.com/crescentflare/SlicingGame/commit/64c9cfeae05faeb0010404f41458b2d8f415d1a9#diff-9619560d1139dd35610c701f497402b9)) and remove the hard coded sizes from its JSON files ([iOS](https://github.com/crescentflare/SlicingGame/commit/64c9cfeae05faeb0010404f41458b2d8f415d1a9#diff-a72c69eafcb5d1559b40e04596e7f01f) / [Android](https://github.com/crescentflare/SlicingGame/commit/64c9cfeae05faeb0010404f41458b2d8f415d1a9#diff-5f5703ef01128a7471d86b1d631df35a)). Also adjust the page container ([iOS](https://github.com/crescentflare/SlicingGame/commit/64c9cfeae05faeb0010404f41458b2d8f415d1a9#diff-bc48c669e02426c2ba211164ac2b4691) / [Android](https://github.com/crescentflare/SlicingGame/commit/64c9cfeae05faeb0010404f41458b2d8f415d1a9#diff-f1d591795dc2a066b40395917fa97acc)), [activity](https://github.com/crescentflare/SlicingGame/commit/64c9cfeae05faeb0010404f41458b2d8f415d1a9#diff-b1758f6598c33535af6d90ce42f3f06d) and [view controller](https://github.com/crescentflare/SlicingGame/commit/64c9cfeae05faeb0010404f41458b2d8f415d1a9#diff-357f468d41e32e4fac7869798e5f1bf9). For iOS we have to hard code our title bar height value in the [app dimensions](https://github.com/crescentflare/SlicingGame/commit/64c9cfeae05faeb0010404f41458b2d8f415d1a9#diff-c344b945be159e55b10bb427dc233187) singleton, it's not available as a public property (unfortunately).

After all these changes, we're now able to change the color of the bar. Also, the status bar and title text colors will automatically update based on the background color. Adjust the page json file and try out some different colors (dark and bright) to see how everything changes.

###### GIT reference: [64c9cfe](https://github.com/crescentflare/SlicingGame/commit/64c9cfeae05faeb0010404f41458b2d8f415d1a9)

&nbsp;

![](images/0.0.4/safe_areas_iphonex.png)&nbsp;&nbsp;![](images/0.0.4/safe_areas_android.png)

###### (The page layout: the safe area with the content items is dark grey, the title bar light grey and everything not part of the safe area is white)


## Wrapping up

### Moving the Android long press menu

Before finishing this version, let's do some minor cleaning. On Android, the debug menu is opened by a long press on the screen. This can get in the way of the game interaction, so let's move it to a smaller spot. We're going to add an invisible view to the [page container component](https://github.com/crescentflare/SlicingGame/commit/81a348a40176524bb8c35377a35d753d0f0541f1#diff-f1d591795dc2a066b40395917fa97acc) at the center of the title bar and add a long click listener to it. With that in place, we can remove the code from our [activity](https://github.com/crescentflare/SlicingGame/commit/81a348a40176524bb8c35377a35d753d0f0541f1#diff-b1758f6598c33535af6d90ce42f3f06d).

###### GIT reference: [81a348a](https://github.com/crescentflare/SlicingGame/commit/81a348a40176524bb8c35377a35d753d0f0541f1)

### Customizing the bottom part outside the safe area

Until now we've kind of ignored the part that's outside the safe area at the bottom. This is where the slider is on the iPhone 11 or the bottom navigation bar (with the back, home and open apps buttons) is on most Android devices. Like the title bar, let's add a custom, but very simple component ([iOS](https://github.com/crescentflare/SlicingGame/blob/a2aa540c6363a6816d96a2eaf2a539ecda7bbf1b/slicing-ios/SlicingGame/Components/NavigationBars/SimpleBottomBarView.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/a2aa540c6363a6816d96a2eaf2a539ecda7bbf1b/slicing-android/app/src/main/java/com/crescentflare/slicinggame/components/navigationbars/SimpleBottomBarView.kt)) and register it in the [base application](https://github.com/crescentflare/SlicingGame/commit/a2aa540c6363a6816d96a2eaf2a539ecda7bbf1b#diff-cbeda39875ef926100c958bc3b620a98) and [app delegate](https://github.com/crescentflare/SlicingGame/commit/a2aa540c6363a6816d96a2eaf2a539ecda7bbf1b#diff-9ab9aae63af2cb9ca5d24d43b9604edf).

Continue to add the component to the page container ([iOS](https://github.com/crescentflare/SlicingGame/commit/a2aa540c6363a6816d96a2eaf2a539ecda7bbf1b#diff-bc48c669e02426c2ba211164ac2b4691) / [Android](https://github.com/crescentflare/SlicingGame/commit/a2aa540c6363a6816d96a2eaf2a539ecda7bbf1b#diff-f1d591795dc2a066b40395917fa97acc)). For Android we'll also extend the [activity](https://github.com/crescentflare/SlicingGame/commit/a2aa540c6363a6816d96a2eaf2a539ecda7bbf1b#diff-b1758f6598c33535af6d90ce42f3f06d) so it can change the color of the system icons in the bottom navigation bar. This is only supported on Android Oreo and later, for older versions the bar reverts to black if the color is too bright. We can now test it out by adding the bottom bar to our [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/6071cc7894787a4ddb5c926b5912b68810596947#diff-e73646e22a7182478299b5aa788102ed) and changing our [page json](https://github.com/crescentflare/SlicingGame/commit/6071cc7894787a4ddb5c926b5912b68810596947#diff-144cae41bedc8dbb6a562ad5e6b2e356) file.

###### GIT references: [a2aa540](https://github.com/crescentflare/SlicingGame/commit/a2aa540c6363a6816d96a2eaf2a539ecda7bbf1b) and [6071cc7](https://github.com/crescentflare/SlicingGame/commit/6071cc7894787a4ddb5c926b5912b68810596947)