# Preliminary version of the basic usage howto.

Outside Xcode:

1. Create a [Podfile](A-Podfile) with dependencies.
2. Run `pod install`.

In Xcode:

1. [Create workspace.][creating-a-workspace]
2. [Add new app project.][adding-projects-to-workspace]
3. [Add the `./Pods/Pods.xcodeproj` static library project to the workspace.][adding-projects-to-workspace]
4. [Edit scheme][configuring-project-scheme]:
  * Enable `Find Implicit Dependencies`.
  * Build => add libPods.a to targets. (_Note: this should not be necessary, however, in practice it seems most people do need to add it._)
5. [Add libPods.a to: targets => build phases => link with libraries.][adding-build-target-dependencies]
6. Add the `./Pods/Pods.xcconfig` file to your app’s project
7. [Change app's target configurations to be based on Pods/Pods.xcconfig.][basing-target-configurations-on-xcconfig] (Expand the ‘To add a new build configuration…’ section of the linked page for a howto.)
8. In case any of the Pods have resources, those will have to be copied into the app bundle. For this, add a ‘Script build phase’ after all other build phases with the following:
  * Shell: `/bin/sh`
  * Script: `${SRCROOT}/Pods/PodsResources.sh`

## FAQ

_“Cursing on Xcode one time a day keeps the doctor away.”_

1. If something doesn’t seem to work, first of all ensure that you are not completely overriding any options set form the `Pods.xcconfig` file in your project’s build settings. To add values to options from your project’s build settings, prepend the value list with `$(inherited).

2. If Xcode can’t find the headers of the dependencies:
   * Make sure you are not completely overriding `User Header Search Paths` as instructed in FAQ #1.
   * Sometimes Xcode doesn’t seem to build in the correct order. I have solved this a few times by first explicitly building the Pods library and then the app.
   * If Xcode still can’t find them, as a last resort you can prepend your imports, e.g. `#import "Pods/SSZipArchive.h"`.

_There seem to be some issues with different Xcode versions (I still use 4.0.2) and settings._ **_If you find other solutions please do add them here!_**

Largely based on: http://blog.carbonfive.com/2011/04/04/using-open-source-static-libraries-in-xcode-4.

## TODO:

* Add images for each step and expand on steps. Feel free to improve.

[creating-a-workspace]: http://blog.carbonfive.com/2011/04/04/using-open-source-static-libraries-in-xcode-4/#creating_a_workspace
[adding-projects-to-workspace]: http://blog.carbonfive.com/2011/04/04/using-open-source-static-libraries-in-xcode-4/#adding_projects_to_a_workspace
[configuring-project-scheme]: http://blog.carbonfive.com/2011/04/04/using-open-source-static-libraries-in-xcode-4/#configuring_the_projects_scheme
[adding-build-target-dependencies]: http://blog.carbonfive.com/2011/04/04/using-open-source-static-libraries-in-xcode-4/#adding_build_target_dependencies
[basing-target-configurations-on-xcconfig]: http://developer.apple.com/library/ios/documentation/ToolsLanguages/Conceptual/Xcode4UserGuide/Building/Building.html#//apple_ref/doc/uid/TP40010215-CH9-SW24