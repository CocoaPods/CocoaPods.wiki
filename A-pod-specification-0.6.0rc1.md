## Subspecs

Some libraries are big and encompass multiple modules. To avoid bloating clients it is possible to specify subspecs within pods. A subspec, in general, is a narrower specification that describes a single component of the parent specification.

For example lets consider the [ShareKit](https://github.com/ShareKit/ShareKit) pod. ShareKit has 12 sharers at the time of writing (Evernote, Facebook ... Vkontakte). To include the whole library it is just possible to specify `dependency 'ShareKit'` in [[a Podfile]]. On the hand if an application only wishes to include sharers for Facebook and Twitter it can just specify in its podfile:

```
dependency 'ShareKit/Facebook'
dependency 'ShareKit/Twitter'
```

It is also important to note that for convenience, a subspec inherits some attributes from its parent. For example source files, libraries and dependencies common to all the subspecs of a specification. CocoaPods is smart enough to resolve any issue related to duplicates... so in the end it just works.

## Regular attributes

Attribute              | Required | Description
---------------------- | -------- | -------------
name                   | yes      | The name of the pod or of the subspec.
homepage               | yes      | The homepage of the pod.
summary                | yes      | A short description.
description            | no       | An optional longer description.
preferred_dependency   | no       | If a specification has subspecs which are incompatible among them it can opt in to inherit only one.

## Top level attributes

Attributes that represent the unique features of pod and can't be specified by subspecs.

Attribute              | Required | Description
---------------------- | -------- | -------------
authors                | yes      | The email and the name of the authors of the library.
license                | yes      | The license type, optionally the file or the text can be specified.
source                 | yes      | The location from where the source should be retreived.
version                | yes      | The version of the pod (see Semver).
documentation          | no       | Any additional option to pass to appledoc.
header_dir             | no       |
header_mappings_dir    | no       | If not provided the headers files are flattened. Otherwise the folder structure is preserved from this directory on.
prefix_header_contents | no       |
prefix_header_file     | no       |
requires_arc           | no       | If the Pod uses ARC.


## Chained attributes

Attributes that are chained upstream with the value of the parent specs if any.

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

All of these attributes support platform specific values.

```
s.osx.source_files = 'MySuperNSTableView.{h,m}'
s.ios.source_files = 'MySuperUITableView.{h,m}'
```
## First defined attributes

Attributes that return the first value defined in the chain.

Attribute                   | Description 
--------------------------- | -------------
platform                    | If this Pod runs only on iOS or OS X, then specify the platform and the deployment target.
deployment_target           | If this Pod runs on boths platforms, the deployment targets can be specified per platform. 

## Aliases

Attribute                   | Alias
--------------------------- | -------------
authors | author
resource | resources
framework | frameworks
library | libraries

## Deprecated attributes

Attribute           | Comment
-------------       | -------------
part_of_dependency  | Download only pods are deprecated use subspecs instead.
part_of             | Download only pods are deprecated use subspecs instead.
clean_paths         | All the files that are not used by CocoaPods are cleaned by default. Use `preserve_paths`.