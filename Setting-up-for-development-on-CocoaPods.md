1. Install [MacRuby version 0.10](http://www.macruby.org/files).
2. Install the MacBacon gem, which is used to run the specs.

        $ sudo macgem install mac_bacon

3. Create a clone of the CocoaPods source and update the git submodules that are used in the integration spec.

        $ git clone git://github.com/alloy/cocoapods.git
        $ cd cocoapods
        $ git submodule update --init

4. Verify that all specs pass. (See rake -T for other tasks.)

        $ rake spec

5. Create your patch and a pull request.