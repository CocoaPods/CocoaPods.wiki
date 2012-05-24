## Subspecs

A specification can have subspecs. A subspec, in general, is a narrower specification that describes a single component of the pod. A subspec in turn can have other subspecs. By default a specification inherits all its subspecs.

For convenience a subspec inherits some attributes from its parent.

### Example

```ruby
Pod::Spec.new do |s|
  s.name          = 'ShareKit'
  s.source_files  = 'Classes/ShareKit/{Configuration,Core,Customize UI,UI}/**/*.{h,m,c}', 'Classes/ShareKit/Sharers/Actions/**/*.{h,m,c}'
  # ...

  s.subspec 'Evernote' do |evernote|
    evernote.source_files = 'Classes/ShareKit/Sharers/Services/Evernote/**/*.{h,m}'
  end

  s.subspec 'Facebook' do |facebook|
    facebook.source_files   = 'Classes/ShareKit/Sharers/Services/Facebook/**/*.{h,m}'
    facebook.compiler_flags = '-Wno-incomplete-implementation -Wno-protocol -Wno-missing-prototypes'
    facebook.dependency 'Facebook-iOS-SDK'
  end
  # ...
end
```

In a podfile `require ShareKit` result in the inclusion of the whole library, while `require ShareKit/Facebook` can be used if you are interested only in the Facebook sharer.



## Regular attributes

Attribute              | Description 
---------------------- | -------------
name                   | The name of the pod or of the subspec.
summary                | A short description.
description            | An optional longer description.
homepage               | The homepage of the pod.
preferred_dependency   | If a specification has incompatible subspecs it can opt in to inherit only one.





## Top level attributes

Attributes that represent the unique features of pod and can't be specified by subspecs.

Attribute              | Description 
---------------------- | -------------
authors                | The email and the name of the authors of the library.
license                | The license type, optionally the file or the text can be specified.
source                 | The location from where the source should be retreived. 
version                | The version of the pod (see Semver).
documentation          | Options to pass to appledoc
header_dir             | I forgot :-)
header_mappings_dir    | If not provided the headers files are flattened. Otherwise the folder structure is preserved from this directory on.
prefix_header_contents | 
prefix_header_file     |
requires_arc           | If the Pod uses ARC.

## Chained attributes

Attributes that are chained upstream with the value of the parent specs if any.
These attributes support platform specific values.

```ruby
Pod::Spec.new do |s|
  s.name         = 'libPusher'
  s.version      = '1.3'
  s.license      = 'MIT'
  s.summary      = 'An Objective-C client for the Pusher.com service'
  s.homepage     = 'https://github.com/lukeredpath/libPusher'
  s.author       = 'Luke Redpath'
  s.source       = { :git => 'git://github.com/lukeredpath/libPusher.git', :tag => 'v1.3' }
  s.source_files = 'Library/*'
  s.clean_paths  = ["Frameworks", "Functional Specs", "Sample", "Scripts", "Unit Tests", "*.xcodeproj", "*.xcworkspace"]
  s.requires_arc = true
  s.dependency 'SocketRocket', :git => "git://github.com/square/SocketRocket", :commit => "ec6c145f4a"
end
```

Attribute                   | Description 
--------------------------- | -------------
source_files                | The source files of the library
resources                   | A list of resources included with the Pod. These are copied into the target bundle with a build phase script.
preserve_paths              | CocoaPods deletes all the unused files, this option can be used to specify some files that should not be deleted. 
exclude_header_search_paths | Headers that should not be visible to the Pods project.
frameworks                  | a list of frameworks that the application needs to link against for this Pod to work.
libraries                   | a list of libraries that the application needs to link against for this Pod to work.
xcconfig                    |
compiler_flags              | a list of compiler flags to pass for the files of the specification.
dependency                  | any Pods that this Pod depends on

## First defined attributes

Attributes that return the first value defined in the chain.

Attribute                   | Example       | Comments
--------------------------- | ------------- | --------
platform                    |
deployment_target           |



## Deprecated attributes

- `authors` is aliased to `author`.
-  alias_method :resource=,    :resources=
-  alias_method :framework=,   :frameworks=
-  alias_method :library=,     :libraries=

## Deprecated attributes

Attribute           | Comment
-------------       | -------------
part_of_dependency  | Download only pods are deprecated use subspecs instead
part_of             | Download only pods are deprecated use subspecs instead
clean_paths         | All the files that are not used by CocoaPods are cleaned by default. Use `preserve_paths`