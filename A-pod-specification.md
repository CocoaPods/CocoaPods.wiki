    Pod::Spec.new do |s|
      s.name         = 'LibraryName'
      s.version      = '1.0.0'                                                                  # 1
      s.summary      = 'A library that retrieves the current price of your favorite ice cream.' # 2
      s.author       = { 'Eloy Durán' => 'eloy.de.enige@gmail.com' }                               # 3
      s.source       = { :git => 'https://github.com/alloy/ice-pop.git', :tag => '0.4.2' }      # 4
      s.source_files = 'Classes', 'External/**/*.{h,m}'                                         # 5
      s.dependency     'JSONKit', '~> 1.4'                                                      # 6
    end

1. The version of this pod.
2. A short summary of this pod’s description. Add `description` for a more elaborate description.
3. The author of this pod and his/her email address.
4. Where to retrieve this pod’s source. :tag specifies a tagged version. This can be overridden in the Podfile by specifying :head instead of a version.
5. A list of file patterns that indicate the source files to add to the static library project.
6. Defines a dependency of the library itself, with a version requirement
   of 1.4 through 1.9.

See the [existing specs][spec-repo] and the [example PodSpec file][example] for a full list of the available
attributes and more detailed information.

[spec-repo]: https://github.com/CocoaPods/Specs
[example]: https://github.com/CocoaPods/CocoaPods/blob/master/examples/Example.podspec
