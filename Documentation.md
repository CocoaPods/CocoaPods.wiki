CocoaPods will generate documentation for every library with the
[`appledoc`](http://gentlebytes.com/appledoc/) tool and install it into Xcode’s documentation viewer.

You can override the default options passed to the appledoc to tool in the following way:

```ruby
s.documentation = {
  :html => 'http://EXAMPLE/#{@name}/documentation',
  :appledoc => [
    '--project-name',      'Pod name',
    '--project-company',   'Company name',
    '--docset-copyright',  'Copyright holder',
    '--ignore',            'Common',
    '--index-desc',        'readme.markdown',
    '--no-keep-undocumented-objects',
    '--no-keep-undocumented-members',
    ]}
```

See [#149](https://github.com/CocoaPods/CocoaPods/issues/149) and
[#151](https://github.com/CocoaPods/CocoaPods/issues/151) for more info.

The once installed the documentation files are name spaced as `org.cocoapods`. The files are stored at:

```
~/Library/Developer/Shared/Documentation/DocSets/
```