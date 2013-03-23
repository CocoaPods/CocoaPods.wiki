## transition to `0.17.*`

### hooks

If you were using hooks, like `post_install` or `pre_install` in your spec, there has been some modifications in the parameters used.
Now, the method accepts only one parameter `library` which is an instance of the [`Pod::Hooks::LibraryRepresentation`](https://github.com/CocoaPods/CocoaPods/blob/master/lib/cocoapods/hooks/library_representation.rb#L3) class.

Real world example: [MapBox.podspec](https://github.com/dulaccc/mapbox-ios-sdk/blob/e2d8db264464d62994899e0758a6098491732b6a/MapBox.podspec#L22-L35)

> NB: Use hooks only if you can't do it another way. Indeed, the core development team will soon replace this workaround-methods with a new proper set of parameters that will increase security and avoid to deal with complex code.

### inline podspec dependency

You may have used *inline podspec dependencies* for libraries without any official podspec files. This feature is not available anymore and instead you should [use the `:local` option](https://github.com/CocoaPods/CocoaPods/wiki/Dependency-declaration-options#working-on-a-pod) and add a podspec file yourself.


### screenshots in the spec

The pod specification supports screenshots now through the attribute [`screenshots`](https://github.com/CocoaPods/Core/blob/master/lib/cocoapods-core/specification/root_attribute_accessors.rb#L116) as an array of strings.

### preferred_dependency

The `preferred_dependency` attribute has been renamed `default_subspec`