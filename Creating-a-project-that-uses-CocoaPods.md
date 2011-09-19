# Preliminary version of the basic usage howto.

In Xcode:

* Create workspace
* Add new app project

Outside Xcode:

* Create Podfile with dependencies
* Run `pod install`

In Xcode:

* Add the `./Pods/Pods.xcodeproj` static library project to the workspace
* Edit scheme:
  * Enable `Find Implicit Dependencies`
  * build => add libPods.a to targets
* Add libPods.a to: targets => build phases => link with libraries.
* Add the `./Pods/Pods.xcconfig` file to your app’s project
* Change app's target configurations to be based on Pods/Pods.xcconfig
* If you define your own User Header Search Paths setting, be sure to add `$(inherited)` to it, so the xcconfig's setting is not overwritten.
* Where needed, add `#import "$LIBRARY_NAME.h"`, but `#import "Pods/$LIBRARY_NAME.h"` may be needed depending on your Xcode version and/or how you have set things up

Is that it?

Info: http://blog.carbonfive.com/2011/04/04/using-open-source-static-libraries-in-xcode-4/