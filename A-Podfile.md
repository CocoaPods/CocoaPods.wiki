A `Podfile` is the file that lists the dependencies of your application, which is usually located in the root of your project.

It **has** to specify the platform and _can_ optionally specify that CocoaPods should generate a BridgeSupport metadata file (which is for scripting languages such as MacRuby, Nu, and JSCocoa).

An example:

```Ruby
platform :ios

dependency 'SSToolkit'
dependency 'AFNetworking', '>= 0.5.1'
dependency 'CocoaLumberjack'
dependency 'Objection'

generate_bridge_support!
```

For more (up-to-date) information see the [Podfile.rb](https://github.com/alloy/cocoapods/blob/master/lib/cocoapods/podfile.rb#L17) source file.