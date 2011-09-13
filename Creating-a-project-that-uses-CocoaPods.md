# Preliminary version of the basic usage howto.

In Xcode:

* Create workspace
* Add new app project

Outside Xcode:

* Create Podfile with dependencies
* Run `pod install`

In Xcode:

* Add Pods static library project to workspace
* Change app's target configurations to be based on Pods/Pods.xcconfig

That's it.

Info: http://blog.carbonfive.com/2011/04/04/using-open-source-static-libraries-in-xcode-4/