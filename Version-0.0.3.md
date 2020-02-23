# Adding a layout system

Before we can add more components, we need to set up a layout system. To get the most potential out of our framework, we want to unify layouts between iOS and Android. Let's start integrating [UniLayout](https://github.com/crescentflare/UniLayout).


## Adding layout containers

### Set up UniLayout

Start by adding the library to the [Podfile](https://github.com/crescentflare/SlicingGame/commit/250f7b04e18809ba4b417141ac40ce7d23244d2e#diff-45ff92573ddfc9783014bbc58e238567) and [build.gradle](https://github.com/crescentflare/SlicingGame/commit/250f7b04e18809ba4b417141ac40ce7d23244d2e#diff-65669a1bd267fc22cb66b3b1d44ad3e9). After this we convert our basic view to a UniView as well as supporting new layout properties (like visibility and padding) in the generic view properties function. Make these changes to the viewlet utility ([iOS](https://github.com/crescentflare/SlicingGame/commit/965298f986b05ced284fd9f0f43e1f237bc6fdf7#diff-316fdbb0646421e21246b6ee64528804) / [Android](https://github.com/crescentflare/SlicingGame/commit/965298f986b05ced284fd9f0f43e1f237bc6fdf7#diff-9702e70132ca6122367a2bfe1cc4ea99)) class. Also don't forget to change the [view controller](https://github.com/crescentflare/SlicingGame/commit/965298f986b05ced284fd9f0f43e1f237bc6fdf7#diff-357f468d41e32e4fac7869798e5f1bf9) and [activity](https://github.com/crescentflare/SlicingGame/commit/965298f986b05ced284fd9f0f43e1f237bc6fdf7#diff-b1758f6598c33535af6d90ce42f3f06d) to create the UniView as well. It's a good idea to also add these properties to the [viewlet JSON schema](https://github.com/crescentflare/SlicingGame/commit/965298f986b05ced284fd9f0f43e1f237bc6fdf7#diff-e73646e22a7182478299b5aa788102ed) while we're at it.

###### GIT references: [250f7b0](https://github.com/crescentflare/SlicingGame/commit/250f7b04e18809ba4b417141ac40ce7d23244d2e) and [965298f](https://github.com/crescentflare/SlicingGame/commit/965298f986b05ced284fd9f0f43e1f237bc6fdf7)

### Adding a frame container

Our layout system works with containers in which we can place our view components. We'll start with a simple frame container ([iOS](https://github.com/crescentflare/SlicingGame/blob/c2c07824eadb369370f364cd6a50efa51d9524b9/slicing-ios/SlicingGame/Components/Containers/FrameContainerView.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/c2c07824eadb369370f364cd6a50efa51d9524b9/slicing-android/app/src/main/java/com/crescentflare/slicinggame/components/containers/FrameContainerView.kt)), used for overlapping views which are drawn over each other. The frame container uses a new method in the viewlet utility ([iOS](https://github.com/crescentflare/SlicingGame/commit/c2c07824eadb369370f364cd6a50efa51d9524b9#diff-316fdbb0646421e21246b6ee64528804) / [Android](https://github.com/crescentflare/SlicingGame/commit/c2c07824eadb369370f364cd6a50efa51d9524b9#diff-9702e70132ca6122367a2bfe1cc4ea99)) to create its sub components. Don't forget to register this new component in the [base application](https://github.com/crescentflare/SlicingGame/commit/c2c07824eadb369370f364cd6a50efa51d9524b9#diff-cbeda39875ef926100c958bc3b620a98) and [app delegate](https://github.com/crescentflare/SlicingGame/commit/c2c07824eadb369370f364cd6a50efa51d9524b9#diff-9ab9aae63af2cb9ca5d24d43b9604edf).

In the new viewlet utility method you may have noticed two properties: recycling and refId. When inflating new properties over the same view (which happens when hot reloading) it can be useful to enable recycling on the container. Then it will keep the view structure (if possible) and just overwrites its sub components with the new properties. The refId property of a component can be used to access it later from our source code (by using a binder).

Before we can use the container, we need to apply some layout properties on its sub components (for example: width, height and margin). Let's extend the viewlet utility ([iOS](https://github.com/crescentflare/SlicingGame/commit/656788485920b13e02ed6f362007dee16a7cd4a2#diff-316fdbb0646421e21246b6ee64528804) / [Android](https://github.com/crescentflare/SlicingGame/commit/656788485920b13e02ed6f362007dee16a7cd4a2#diff-9702e70132ca6122367a2bfe1cc4ea99)) to read out those properties. Use properties like **width**/**height** to set the size of the sub component and **gravity** to align the component either horizontally or vertically within its container.

Our container is now ready. It's time to replace our simple view with a frame container in the [view controller](https://github.com/crescentflare/SlicingGame/commit/65db2d4c159ab215773b72b7fac00c3762ce3244#diff-357f468d41e32e4fac7869798e5f1bf9) and [activity](https://github.com/crescentflare/SlicingGame/commit/65db2d4c159ab215773b72b7fac00c3762ce3244#diff-b1758f6598c33535af6d90ce42f3f06d) as well as improving the onPageUpdated method. If the root element of the page layout is not a frame container, it will wrap it as a sub component. To finish it up we're adding the frame container component and all those new layout properties to the [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/9a00dd3c5bb3cb694903231abde2a20f95029657#diff-e73646e22a7182478299b5aa788102ed). We'll also adjust our [game.json](https://github.com/crescentflare/SlicingGame/commit/9a00dd3c5bb3cb694903231abde2a20f95029657#diff-144cae41bedc8dbb6a562ad5e6b2e356) page to test the result.

###### GIT references: [c2c0782](https://github.com/crescentflare/SlicingGame/commit/c2c07824eadb369370f364cd6a50efa51d9524b9), [6567884](https://github.com/crescentflare/SlicingGame/commit/656788485920b13e02ed6f362007dee16a7cd4a2), [65db2d4](https://github.com/crescentflare/SlicingGame/commit/65db2d4c159ab215773b72b7fac00c3762ce3244) and [9a00dd3](https://github.com/crescentflare/SlicingGame/commit/9a00dd3c5bb3cb694903231abde2a20f95029657)

&nbsp;

![](images/0.0.3/frame_container.png)

###### (Visualization of a stacked layout within a frame container)

### Adding a linear container

Linear containers are used to layout sub items horizontally next to each other or vertically below each other (depending on its orientation, the default is vertical). Let's add the component on [iOS](https://github.com/crescentflare/SlicingGame/blob/dd9ed3ea644af545538560b4d5dffa36862b35e8/slicing-ios/SlicingGame/Components/Containers/LinearContainerView.swift) and [Android](https://github.com/crescentflare/SlicingGame/blob/dd9ed3ea644af545538560b4d5dffa36862b35e8/slicing-android/app/src/main/java/com/crescentflare/slicinggame/components/containers/LinearContainerView.kt). Also register it in the [app delegate](https://github.com/crescentflare/SlicingGame/commit/dd9ed3ea644af545538560b4d5dffa36862b35e8#diff-9ab9aae63af2cb9ca5d24d43b9604edf) and [base application](https://github.com/crescentflare/SlicingGame/commit/dd9ed3ea644af545538560b4d5dffa36862b35e8#diff-cbeda39875ef926100c958bc3b620a98).

In some cases a linear container has additional space available after performing the layout of its sub items. If we want a view to occupy this remaining space, we can use the weight layout property. Add it to the viewlet utility ([iOS](https://github.com/crescentflare/SlicingGame/commit/dd9ed3ea644af545538560b4d5dffa36862b35e8#diff-316fdbb0646421e21246b6ee64528804) / [Android](https://github.com/crescentflare/SlicingGame/commit/dd9ed3ea644af545538560b4d5dffa36862b35e8#diff-9702e70132ca6122367a2bfe1cc4ea99)). This is a layout property specified per view. If multiple views have a weight, the remaining space is divided evenly based on the total weight of all the items.

Now it's time to start testing. Add the new component and the weight property to the [viewlet schema](https://github.com/crescentflare/SlicingGame/commit/35323de533de85440eed8face8910375a6585346#diff-e73646e22a7182478299b5aa788102ed) and try multiple type of layouts in the [game.json](https://github.com/crescentflare/SlicingGame/commit/35323de533de85440eed8face8910375a6585346#diff-144cae41bedc8dbb6a562ad5e6b2e356) file. With hot reloading enabled you can easily explore all the possibilities.

###### GIT references: [dd9ed3e](https://github.com/crescentflare/SlicingGame/commit/dd9ed3ea644af545538560b4d5dffa36862b35e8) and [35323de](https://github.com/crescentflare/SlicingGame/commit/35323de533de85440eed8face8910375a6585346)

&nbsp;

![](images/0.0.3/linear_container.png)

###### (Visualization of horizontal and vertical linear containers)