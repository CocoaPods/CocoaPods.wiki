## Subspecs

Some libraries are big and encompass multiple modules. To avoid bloating clients it is possible to specify subspecs within pods. A subspec, in general, is a narrower specification that describes a single component of the parent specification.

For example lets consider the [ShareKit](https://github.com/ShareKit/ShareKit) pod. ShareKit has 12 sharers at the time of writing (Evernote, Facebook ... Vkontakte). To include the whole library it is just possible to specify `dependency 'ShareKit'` in [[a Podfile]]. On the hand if an application only wishes to include sharers for Facebook and Twitter it can just specify in its podfile:

```
dependency 'ShareKit/Facebook'
dependency 'ShareKit/Twitter'
```

It is also important to note that for convenience, a subspec inherits some attributes from its parent. For example source files, libraries and dependencies common to all the subspecs of a specification. CocoaPods is smart enough to resolve any issue related to duplicates... so in the end it just works.

If a specification doesn't want to inherit all its subspecs it can specify a preferred dependency:

```
Pod::Spec.new do |s|
  s.name = 'RestKit'
  s.preferred_dependency = 'JSON'
  ...

  s.subspec 'JSON' do |js|
    js.dependency 'RestKit/ObjectMapping/JSON'
    js.dependency 'RestKit/ObjectMapping/CoreData'
    js.dependency 'RestKit/UI'
  end

  s.subspec 'XML' do |xs|
  ...
  end
  ...
end
```

Attribute              | Required | Description
---------------------- | -------- | -------------
preferred_dependency   | no       | If a specification has subspecs which are incompatible among them it can opt in to inherit only one.

## Top level attributes

Attributes that represent the unique features of pod and can't be specified by subspecs.

Attribute              | Required | Description
---------------------- | -------- | -------------
name                   | yes      | The name of the pod or of the subspec.
version                | yes      | The version of the pod (see Semver).
authors                | yes      | The email and the name of the authors of the library.
license                | yes      | The license type, optionally the file or the text can be specified.
homepage               | yes      | The homepage of the pod.
summary                | yes      | A short description.
description            | no       | An optional longer description.
documentation          | no       | Any additional option to pass to appledoc.
source                 | yes      | The location from where the source should be retreived.
header_dir             | no       | The directory where to store the headers files so they don't break includes.
header_mappings_dir    | no       | If not provided the headers files are flattened. Otherwise the folder structure is preserved from this directory on.
prefix_header_contents | no       | Any content to inject in the prefix header of the pod project.
prefix_header_file     | no       | A file to inject in the prefix header of the pod project.
requires_arc           | no       | If the Pod uses ARC.

## Chained attributes

Attributes that are chained upstream with the value of the parent specs if any. For example if a specification includes some `source_files` any of its subspecs will include those source files in addition to their source files.

None of those attributes is strictly required, but a specification must at least have some of them.

Attribute                   | Description 
--------------------------- | -------------
source_files                | The source files of the specification.
resources                   | A list of resources. These are copied into the target bundle with a build phase script.
preserve_paths              | Any file that should not be cleaned (CocoaPods cleans all files by default).
exclude_header_search_paths | Headers that should not be visible to the Pods project.
frameworks                  | A list of frameworks that the client application needs to link against.
libraries                   | A list of libraries that the client application needs to link against.
xcconfig                    | Any flag to add to final xcconfig file.
compiler_flags              | A list of compiler flags to pass for the files of the specification.
dependency                  | Any Pods that specification depends on.

All of these attributes support platform specific values.

```
s.osx.source_files = 'MySuperNSTableView.{h,m}'
s.ios.source_files = 'MySuperUITableView.{h,m}'
```
## First defined attributes

Attributes that return the first value defined in the chain.

Attribute                   | Description 
--------------------------- | -------------
platform                    | If this specification runs on only one platform, the platform and the deployment target.
deployment_target           | If this specification runs on both platforms, the deployment targets should be specified per platform. 

## Aliases

Attribute  | Alias
---------  | -------------
authors    | author
resources  | resource
frameworks | framework
libraries  | library