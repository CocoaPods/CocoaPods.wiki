A dependency requirement is defined by the name of the Pod and _optionally_
a list of version requirements.


When starting out with a project it is likely that you will want to use the
latest version of a Pod. If this is the case, simply omit the version
requirements.

``` ruby
  pod 'SSZipArchive'
```

Later on in the project you may want to freeze to a specific version of a
Pod, in which case you can specify that version number.

``` ruby
  pod 'Objection', '0.9'
```

Besides no version, or a specific one, it is also possible to use operators:

* `> 0.1`    Any version higher than 0.1
* `>= 0.1`   Version 0.1 and any higher version
* `< 0.1`    Any version lower than 0.1
* `<= 0.1`   Version 0.1 and any lower version
* `~> 0.1.2` Version 0.1.2 and the versions upto 0.2, not including 0.2


Finally, a list of version requirements can be specified for even more fine
grained control.

For more information, regarding versioning policy, see:

* http://semver.org
* http://docs.rubygems.org/read/chapter/7

## Dependency on a library, outside those available in a spec repo.

### From a podspec in the root of a library repo.

Sometimes you may want to use the fork of a repo, or a
specific revision. If this is the case, you can specify that with your
dependency declaration.


To use the `master` branch of the repo:

``` ruby
  pod 'AFNetworking', :git => 'https://github.com/gowalla/AFNetworking.git'
```

To specify a specific branch of the repo:

To use the `master` branch of the repo:

``` ruby
  pod 'AFNetworking', :git => 'https://github.com/gowalla/AFNetworking.git', :branch=>'mybranch'
```

Or specify a commit:

``` ruby 
  pod 'AFNetworking', :git => 'https://github.com/gowalla/AFNetworking.git', :commit => '082f8319af'
```

It is important to note, though, that this means that the version will
have to satisfy any other dependencies on the Pod by other Pods.


The `podspec` file is expected to be in the root of the repo, if this
library does not have a `podspec` file in its repo yet, you will have to
use one of the approaches outlined in the sections below.


### From a remote podspec

If a podspec is available from another source outside of the library’s
repo. Consider, for instance, a podspec available via HTTP:

``` ruby
  pod 'JSONKit', :podspec => 'https://raw.github.com/gist/1346394/1d26570f68ca27377a27430c65841a0880395d72/JSONKit.podspec'
```

### For a library without any available podspecs

Finally, if no man alive has created a podspec, for the library you want
to use, yet, you will have to specify the library yourself.

We encourage creating the podspec yourself and referring to it using the :podspec option in your podfile. You can then optionally submit this to the [Cocoapods/Specs](https://github.com/CocoaPods/Specs) repository. 

``` ruby
   pod 'PonyDebugger', :podspec => 'config/pods/PonyDebugger.podspec'
```

For more info on the definition of a Pod::Specification see:
https://github.com/CocoaPods/CocoaPods/wiki/A-pod-specification

## Using the head version of a spec

If you want to use the most recent revision of a library you can use the
head option.

```ruby
  pod 'libPusher', :head
```

__Note:__ Not all libraries support this option and the podspec of the pod might
not be compatible with the latest revision of the library.

## Working on a Pod

If you want to work on a Pod you can use a working copy from a local folder. Using this option the Pods project links directly to the files of this copy. This option requires a podspec in the folder. 

```ruby
  pod 'libPusher', :path => '~/path/libPusher'
```