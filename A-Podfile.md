A `Podfile` is the file that lists the dependencies of your application, which is usually located in the root of your project.

It **has** to specify the platform and _can_ optionally specify that CocoaPods should generate a BridgeSupport metadata file (which is for scripting languages such as MacRuby, Nu, and JSCocoa).

An example:

```ruby
platform :ios

dependency 'SSToolkit'
dependency 'AFNetworking', '>= 0.5.1'
dependency 'CocoaLumberjack'
dependency 'Objection'

generate_bridge_support!
```
For iOS applications you can also set a deployment target, for example:

```ruby
platform :ios, :deployment_target=>'4.0'
```

If the deployment target requires it (< 4.3), armv6 will be added to ARCHS.

For more (up-to-date) information see the [Podfile docs](http://rubydoc.info/gems/cocoapods/Pod/Podfile).
