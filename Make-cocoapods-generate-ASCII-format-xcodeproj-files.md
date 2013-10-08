### TL;DR

Install [`xcproj`](https://github.com/0xced/xcproj/blob/develop/README.md).

### The issue

_See also issues [CocoaPods/#1275](https://github.com/CocoaPods/CocoaPods/issues/1275) and [Xcodeproj/#61](https://github.com/CocoaPods/Xcodeproj/issues/61)_

Every time CocoaPods creates the `Pods.xcodeproj` project (when running `pod update`) or alters your application `xcodeproj` project (on the first time when you `pod install`), CocoaPods generates the project using the XML PLIST format, whereas Xcode usually generates its `xcodeproj` files using the ASCII PLIST format.

This has no consequence at all and works great (Xcode is capable of reading your `PLIST` files like the `xcodeproj` files whether they are ASCII-PLIST or XML-PLIST, or even if they were in the binary-PLIST format for what matter).

But when it comes to merging, it can be annoying because your `Pods.xcodeproj` can change from XML format (when generated after a `pod update`) to ASCII format (when Xcode modifies it), not really helping you see nice diffs in your diff tool.

### The solution

Since CocoaPods 0.24.0 (see [CHANGELOG.md](https://github.com/CocoaPods/CocoaPods/blob/master/CHANGELOG.md#0240), CocoaPods automatically converts the generated `xcodeproj` file to ASCII format if the [`xcproj`](https://github.com/0xced/xcproj) is available in the PATH.

Simply install `xcproj` by following the instructions in the [README.md](https://github.com/0xced/xcproj/blob/develop/README.md) and CocoaPods will now touch the `xcodeproj` files it generates with it to convert them to the ASCII PLIST format.