A `Podfile` is the file that lists the dependencies of your application, which is usually located in the root of your project.

It **has** to specify the platform and _can_ optionally specify that CocoaPods should generate a BridgeSupport metadata file (which is for scripting languages such as MacRuby, Nu, and JSCocoa).

An example:

```ruby
platform :ios

pod 'SSToolkit'
pod 'AFNetworking', '>= 0.5.1'
pod 'CocoaLumberjack'
pod 'Objection', :head # 'bleeding edge'

generate_bridge_support!
```

You can also set a deployment target, for example:

```ruby
platform :ios, '4.0'
```

In iOS, if the deployment target requires it (< 4.3), armv6 will be added to ARCHS.

To target Mac OS X, you set the following platform : 

```ruby
platform :osx
```

## Multiple targets

Sometimes you may want to specify different dependencies for different targets of your app. This can be done using target block in your podfile:

```ruby
pod 'RestKit'

target :debug do
    pod 'CocoaLumberjack'
end

target :test, :exclusive => true do
    pod 'Kiwi'
end
```

This file defines three targets:

1. Main target which produces libPods.a. This target has only one dependency declared at the top level - RestKit;
2. Target "debug" which produces libPods-debug.a. This target depends on libraries declared at the top level and inside target block - RestKit and CocoaLumberjack;
3. Target "test" which produces libPods-test.a. This target is declared as exclusive, so it includes _only_ dependencies declared inside target block - Kiwi.

Some important details to take into consideration are:
- Note, that cocoapods automatically links every target in the podfile with your project. For this reason the names of the targets should match. If for any reason you want to specify a target in your podfile with a    different name, you can set the `link_with` attribute:

    ```ruby
    target :test, :exclusive => true do
      link_with 'MyAppTests'
    end
    ```

- Targets, by default, are exclusive if their parent has a different platform.
- The main target of the Podfile, is always linked with the first target of the final Project.


## A More Complex example

```ruby
platform :ios, "4.0"
pod 'SubjectiveScript.m'

target '_.m-iosTests' do
  pod 'QUnit.m'
end

target '_.m-osx', :exclusive => false do

  platform :osx
  target '_.m-osxTests' do
    pod 'QUnit.m'
  end
end
```

This podfile would result in the following resolution:

```
Resolving dependencies for target `default' (iOS 4.0):
  - SubjectiveScript.m

Resolving dependencies for target `_.m-iosTests' (iOS 4.0):
  - QUnit.m
  - SubjectiveScript.m

Resolving dependencies for target `_.m-osx' (OS X 10.6):
  - SubjectiveScript.m

Resolving dependencies for target `_.m-osxTests' (OS X 10.6):
  - QUnit.m
  - SubjectiveScript.m
```


For more (up-to-date) information see the [Podfile docs](http://rubydoc.info/gems/cocoapods/Pod/Podfile).