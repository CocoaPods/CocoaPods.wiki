Every time you run `pod install` the `Pods/Pods.xcodeproj` file is overwritten and thus shouldn't be used to set project specific settings. If, however, you do need custom settings then you should use a custom template.

* Create a local template: `pod generate-template` copies over the normal template to `Pods/ProjectTemplate`.
* Edit the template
* From now on when you run `pod install` it will use the custom project template instead of the normal one.