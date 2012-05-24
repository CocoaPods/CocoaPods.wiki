
A specification can have subspecs. A subspec, in general, is a narrower specification that describes a single component of the pod. A subspec in turn can have other subspecs. By default a specification inherits all its subspecs.

For convenience a subspec inherits some attributes from its parent.

## Regular attributes

Attribute              | Description 
---------------------- | -------------
name                   | The name of the pod or of the subspec
summary                | A short description
description            | An optional longer description
homepage               | The homepage of the pod
preferred_dependency   | If a specification has incompatible subspecs it can opt in to inherit only one


## Top level attributes

Attributes that represent the unique features of pod and can't be specified by subspecs.

Attribute              | Description 
---------------------- | -------------
authors                |
license                |
source                 |
version                |
documentation          |
header_dir             |
header_mappings_dir    |
prefix_header_contents |
prefix_header_file     |
requires_arc           |

## Chained attributes

Attributes that are chained upstream with the value of the parent specs if any.
These attributes support platform specific values.

```ruby
# TODO
```

Attribute                   | Example       | Comments
----------------------      | ------------- | --------
source_files                |
resources                   |
preserve_paths              |
exclude_header_search_paths |
frameworks                  |
libraries                   |
xcconfig                    |
compiler_flags              |
dependency                  |

## First defined attributes

Attributes that return the first value defined in the chain.

Attribute                   | Example       | Comments
----------------------      | ------------- | --------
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

