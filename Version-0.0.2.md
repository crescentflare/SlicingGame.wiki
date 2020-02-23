# Loading online JSON pages

With the JSON page structure in place, we can now add support for online JSON pages as well as hot reloading. It will allow us prototype and test our work more quickly, because we won't have to rebuild and restart the app.

To test this, we're going to run a local NodeJS server to host our page files.

## Basic online page loading

### Setting up a NodeJS server

Let's start by installing [NodeJS](https://nodejs.org). When done, create a devserver folder in your project and add a [package.json](https://github.com/crescentflare/SlicingGame/blob/4c03b8dac93d15c371757cc50bf6115f45ad58e9/devserver/package.json) file. Then open a terminal, go to the devserver folder and run **npm install**. This will install the [SmartMockServer](https://github.com/crescentflare/SmartMockServer) module so we can easily set up a file server.

To be able to run the server, we need to add a [server.js](https://github.com/crescentflare/SlicingGame/blob/4c03b8dac93d15c371757cc50bf6115f45ad58e9/devserver/server.js) file that boots the mock server module and a [config.json](https://github.com/crescentflare/SlicingGame/blob/4c03b8dac93d15c371757cc50bf6115f45ad58e9/devserver/config.json) file with the configuration. Also we need to create an devserver/endpoints folder. In the endpoints folder add the [properties.json](https://github.com/crescentflare/SlicingGame/blob/4c03b8dac93d15c371757cc50bf6115f45ad58e9/devserver/endpoints/properties.json) file. This will be the main index page. It will not work until we add the file server, which is up next.

To finish it up we set a symlink at devserver/endpoints/pages pointing to ../../pages. The pages folder also needs a [properties.json](https://github.com/crescentflare/SlicingGame/blob/d315a2a6499704cc1660b8aca2a129fe7f393ff8/pages/properties.json) for the file server. Finally add a [shell script](https://github.com/crescentflare/SlicingGame/blob/d315a2a6499704cc1660b8aca2a129fe7f393ff8/devserver/runserver) or [batch file](https://github.com/crescentflare/SlicingGame/blob/d315a2a6499704cc1660b8aca2a129fe7f393ff8/devserver/runserver.bat) to easily launch the devserver from Finder or Explorer (for the shell script, you may need to execute **chmod +x runserver** command in the terminal to make it runnable). When you run the mock server, it will show the IP-addresses that it can be reached at. Paste the entire URL (including the port) in your browser to test the file server. If it works correctly, you can browse to your game.json file.

###### GIT references: [4c03b8d](https://github.com/crescentflare/SlicingGame/commit/4c03b8dac93d15c371757cc50bf6115f45ad58e9) and [d315a2a](https://github.com/crescentflare/SlicingGame/commit/d315a2a6499704cc1660b8aca2a129fe7f393ff8)

### Preparations for online loading

Before we can add our network code, we need to set up a network library. On Android we'll use [OkHttp](https://github.com/square/okhttp), on iOS [Alamofire](https://github.com/Alamofire/Alamofire). Also we'll add a [configuration menu](https://github.com/crescentflare/DynamicAppConfig) so we can easily enter the IP-address the app will connect to. Add these to the [Podfile](https://github.com/crescentflare/SlicingGame/commit/d1cc5846c60e17a254894cbb6f8eba2e5af24823#diff-45ff92573ddfc9783014bbc58e238567) and [build.gradle](https://github.com/crescentflare/SlicingGame/commit/d1cc5846c60e17a254894cbb6f8eba2e5af24823#diff-65669a1bd267fc22cb66b3b1d44ad3e9) files. In a terminal, run **pod install** inside the iOS project folder to install the libraries.

Now let's set up the configuration menu. The available options can be specified in a model file ([iOS](https://github.com/crescentflare/SlicingGame/blob/878cac0d8e5342baaef2c2f4ff5fa63b0cadb51c/slicing-ios/SlicingGame/Infrastructure/AppConfig/CustomAppConfigModel.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/878cac0d8e5342baaef2c2f4ff5fa63b0cadb51c/slicing-android/app/src/main/java/com/crescentflare/slicinggame/infrastructure/appconfig/CustomAppConfigModel.kt)). We also need to add the page loading mode enum ([iOS](https://github.com/crescentflare/SlicingGame/blob/878cac0d8e5342baaef2c2f4ff5fa63b0cadb51c/slicing-ios/SlicingGame/Infrastructure/AppConfig/AppConfigPageLoadingMode.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/878cac0d8e5342baaef2c2f4ff5fa63b0cadb51c/slicing-android/app/src/main/java/com/crescentflare/slicinggame/infrastructure/appconfig/AppConfigPageLoadingMode.kt)) in which we can choose to load our pages locally or online. Finally there is an app config manager ([iOS](https://github.com/crescentflare/SlicingGame/blob/878cac0d8e5342baaef2c2f4ff5fa63b0cadb51c/slicing-ios/SlicingGame/Infrastructure/AppConfig/CustomAppConfigManager.swift) / [Android](https://github.com/crescentflare/SlicingGame/blob/878cac0d8e5342baaef2c2f4ff5fa63b0cadb51c/slicing-android/app/src/main/java/com/crescentflare/slicinggame/infrastructure/appconfig/CustomAppConfigManager.kt)) that returns our model.

For iOS we're going to listen for a shake event to open the configuration menu. For this we need a custom UIWindow class together with our page view controller. Also we need to activate the menu (except if it's a release build). Adjust the [AppDelegate](https://github.com/crescentflare/SlicingGame/commit/7749a30e41bcba74332e6412191ecf4108fadb2c#diff-9ab9aae63af2cb9ca5d24d43b9604edf) class to implement this. For Android the configuration menu will be opened by a long press. First register the menu activities in the [manifest](https://github.com/crescentflare/SlicingGame/commit/7749a30e41bcba74332e6412191ecf4108fadb2c#diff-7fd091f8ad8ded1c5b803b803127c04a) and activate the menu in the [base application](https://github.com/crescentflare/SlicingGame/commit/7749a30e41bcba74332e6412191ecf4108fadb2c#diff-cbeda39875ef926100c958bc3b620a98). Then we can open the menu by adding the long press listener in the [page activity](https://github.com/crescentflare/SlicingGame/commit/7749a30e41bcba74332e6412191ecf4108fadb2c#diff-b1758f6598c33535af6d90ce42f3f06d).

###### GIT references: [d1cc584](https://github.com/crescentflare/SlicingGame/commit/d1cc5846c60e17a254894cbb6f8eba2e5af24823), [878cac0](https://github.com/crescentflare/SlicingGame/commit/878cac0d8e5342baaef2c2f4ff5fa63b0cadb51c) and [7749a30](https://github.com/crescentflare/SlicingGame/commit/7749a30e41bcba74332e6412191ecf4108fadb2c)

### Implement online loading

We will support two ways to load our pages online. One is to use the configuration menu and set the page loading mode to server. The other is to use a URL directly when creating the page activity or view controller (instead of just the filename). Start by adding online loading support to the page loader class ([iOS](https://github.com/crescentflare/SlicingGame/commit/a09069f2ade54ac69607e302713dce289ba984ce#diff-4e9756039a3226a78a60f2fd2f12dc87) / [Android](https://github.com/crescentflare/SlicingGame/commit/a09069f2ade54ac69607e302713dce289ba984ce#diff-db06e855ff18b55867935c425fedb0ed)).

For Android we need a bit of extra work. On newer versions of Android traffic over http is disabled. We're going to enable it for debug builds only by adding 2 boolean resource files ([debug](https://github.com/crescentflare/SlicingGame/blob/f79b0e7e8acef0e16a2aa5d53656f88667aecff1/slicing-android/app/src/debug/res/values/booleans.xml) / [release](https://github.com/crescentflare/SlicingGame/blob/f79b0e7e8acef0e16a2aa5d53656f88667aecff1/slicing-android/app/src/main/res/values/booleans.xml)). Create the src/debug/res/values folder if needed. This boolean value will be used in our [manifest](https://github.com/crescentflare/SlicingGame/commit/f79b0e7e8acef0e16a2aa5d53656f88667aecff1#diff-7fd091f8ad8ded1c5b803b803127c04a) (we'll also enable the internet permission there).

With everything set up, we can finally integrate the online page loading support in our [view controller](https://github.com/crescentflare/SlicingGame/commit/6a53b5e4ec0151c856bf7d8cb2c96c9608ac496a#diff-357f468d41e32e4fac7869798e5f1bf9) and [activity](https://github.com/crescentflare/SlicingGame/commit/6a53b5e4ec0151c856bf7d8cb2c96c9608ac496a#diff-b1758f6598c33535af6d90ce42f3f06d). During creation of the activity or view controller, the page is preloaded when loading it locally or if it's already cached. If the page was changed during inactivity, it tries to inflate the page again. If may also reload the page when needed in any other case. Also it re-initializes the page loader if there was a change in the configuration menu.

###### GIT references: [a09069f](https://github.com/crescentflare/SlicingGame/commit/a09069f2ade54ac69607e302713dce289ba984ce), [f79b0e7](https://github.com/crescentflare/SlicingGame/commit/f79b0e7e8acef0e16a2aa5d53656f88667aecff1) and [6a53b5e](https://github.com/crescentflare/SlicingGame/commit/6a53b5e4ec0151c856bf7d8cb2c96c9608ac496a)

### Testing the result

We can now test loading pages both locally or remotely by using the configuration menu and the NodeJS server. Set the page loading mode to server and try to change the background color by [changing the game.json file](https://github.com/crescentflare/SlicingGame/commit/c2618ae10da9307a39e2168b63b525424e104558#diff-144cae41bedc8dbb6a562ad5e6b2e356) and restarting the app. If you're feeling like it, you may even try to host the JSON file somewhere else (like [firebase hosting](https://firebase.google.com/docs/hosting)).

###### GIT reference: [c2618ae](https://github.com/crescentflare/SlicingGame/commit/c2618ae10da9307a39e2168b63b525424e104558)

&nbsp;

![](images/0.0.2/online_page_loader.png)

###### (A diagram showing the online page loading flow)


## Adding hot reloading

### Updating the page loader

Let's start by extending the page loading mode with the new hot reloading option ([iOS](https://github.com/crescentflare/SlicingGame/commit/5ffa4f8043a71250a1b690a4e17ceb2ba3bc1b84#diff-336d360ddfb389c993f57ee852557b1f) / [Android](https://github.com/crescentflare/SlicingGame/commit/5ffa4f8043a71250a1b690a4e17ceb2ba3bc1b84#diff-878a2eead0ae42043e0285c3d7f26808)) so we can enable or disable it. Then we're going to adjust our page loader ([iOS](https://github.com/crescentflare/SlicingGame/commit/5ffa4f8043a71250a1b690a4e17ceb2ba3bc1b84#diff-4e9756039a3226a78a60f2fd2f12dc87) / [Android](https://github.com/crescentflare/SlicingGame/commit/5ffa4f8043a71250a1b690a4e17ceb2ba3bc1b84#diff-db06e855ff18b55867935c425fedb0ed)). For Android we also need a [page loader listener](https://github.com/crescentflare/SlicingGame/blob/5ffa4f8043a71250a1b690a4e17ceb2ba3bc1b84/slicing-android/app/src/main/java/com/crescentflare/slicinggame/page/storage/PageLoaderListener.kt). Finally we will integrate it with our [activity](https://github.com/crescentflare/SlicingGame/commit/33782f862d82f6601df8ea029a9d974fe2c18a2d#diff-b1758f6598c33535af6d90ce42f3f06d) and [view controller](https://github.com/crescentflare/SlicingGame/commit/33782f862d82f6601df8ea029a9d974fe2c18a2d#diff-357f468d41e32e4fac7869798e5f1bf9).

There are many changes here. The page loader becomes more event-driven: the view controller or activity kicks off the loading process and receives an event when the page is updated. When hot reloading is enabled, the page loader will try to load the JSON file continuously while sending events. There are two kind of events, one for page updates and the other for state changes (which can be used to listen for errors). The page loader only remains active while the view controller and activity are listening. It's the responsibility of the view controller and activity to register themselves as a listener when they become active, and unregister when they are inactive or destroyed.

Additionally the page loader uses SHA256 hashing to only send page updates if the file was changed (to prevent the user interface from updating continuously). With hot reloading enabled, it also sends this hash to the NodeJS server. The server is then able to keep the connection open until the file is changed (also known as long polling). We're ready to try it out. Make changes to the background color in your game.json file again and see the changes almost immediately on your devices when saving the file (isn't that cool?).

###### GIT references: [5ffa4f8](https://github.com/crescentflare/SlicingGame/commit/5ffa4f8043a71250a1b690a4e17ceb2ba3bc1b84) and [33782f8](https://github.com/crescentflare/SlicingGame/commit/33782f862d82f6601df8ea029a9d974fe2c18a2d)

### Adding JSON schema support

Now that the basics are in place, let's take a bit of time to make an improvement. Right now the page JSON structure needs to be guessed when creating a new file. With [JSON schema](http://json-schema.org) we're able to add validation to our JSON files as well as autocompletion. As an example, we're going to integrate the some JSON schemas in Android Studio (but you may prefer another editor, there are multiple alternatives like [Visual Studio Code](https://code.visualstudio.com)). Add the [page schema](https://github.com/crescentflare/SlicingGame/blob/84cb4626856e26444d2380c11ea4a234acb118c7/slicing-android/schema_page.json) and [viewlet schema](https://github.com/crescentflare/SlicingGame/blob/84cb4626856e26444d2380c11ea4a234acb118c7/slicing-android/schema_viewlet.json) files to your Android project folder.

The JSON schemas can be configured in Android Studio preferences. Go to languages & frameworks -> schemas and DTDs -> JSON schema mappings. Add a new entry (by clicking + in the top left corner), browse to the schema_page.json file and set it to version 7. Add a new directory mapping (by clicking + in the bottom left corner) and set it to your pages folder in assets. Open the game.json file in Android Studio and try it out.

###### GIT reference: [84cb462](https://github.com/crescentflare/SlicingGame/commit/84cb4626856e26444d2380c11ea4a234acb118c7)

### Wrapping it up

Before we finish this version, let's add a little safety check in our page loading. Right now the app will stop during inflation if the page JSON structure isn't correct. We're going to fix this by showing a red screen if the layout doesn't have a viewlet 'view' as its root element. Adjust the [activity](https://github.com/crescentflare/SlicingGame/commit/a1b0a3f9d94ceeaaae3053cca1b9b49761e08d38#diff-b1758f6598c33535af6d90ce42f3f06d) and [view controller](https://github.com/crescentflare/SlicingGame/commit/a1b0a3f9d94ceeaaae3053cca1b9b49761e08d38#diff-357f468d41e32e4fac7869798e5f1bf9) to improve stability.

###### GIT reference: [a1b0a3f](https://github.com/crescentflare/SlicingGame/commit/a1b0a3f9d94ceeaaae3053cca1b9b49761e08d38)

&nbsp;

![](images/0.0.2/event_based_page_loader.png)

###### (A diagram showing the new event based page loader integration)