1. Install [MacRuby version 0.10](http://www.macruby.org/files).
2. Install the MacBacon gem, which is used to run the specs.

        $ sudo macgem install mac_bacon

3. Create a clone of the CocoaPods source.

        $ git clone git://github.com/alloy/cocoapods.git

4. Verify that all specs pass.

        $ rake spec

5. Create your patch and a pull request.