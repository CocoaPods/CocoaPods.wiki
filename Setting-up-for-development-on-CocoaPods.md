1. Create a clone of the CocoaPods source and update the git submodules that are used in the integration spec.

        $ git clone git://github.com/CocoaPods/CocoaPods.git
        $ cd CocoaPods

2. Install the dependencies.

      If you are using RVM:

        $ echo "rvm use --create ruby-1.9.3-p125@cocoapods" > .rvmrc
        $ echo ".rvmrc" >> .git/info/exclude
        $ cd .. && cd -   # to reload rvm config. follow rvm instructions
        $ gem install bundler # if it's not already installed into global gemset for selected ruby version
        $ rake bootstrap # init/update git submodules and install dependencies using this task

      Otherwise:

        $ sudo gem install bundler # if it's not already installed
        $ rake bootstrap # init/update git submodules and install dependencies using this task

3. Verify that all specs pass and all examples build. (See rake -T for other tasks.)

        $ rake spec
        $ rake examples:build

4. Start kicker, which will run the specs relevant to the files you update.

        $ kicker -c

5. Create your patch, verify all specs still pass and examples still build, and create a pull request.

## Using latest pod version

If you would like to run latest pod command in terminal for you project. You could run it with full path, i.e.

    $HOME/code/CocoaPods/bin/pod install

For convenience you could add next alias to you .zshrc or .bashrc or somewhere else:

    alias pod-dev='$HOME/code/CocoaPods/bin/pod'

If you are using RVM and have specific gemset for cocoapods (i.e. with the same name) than you could use next alias:

    alias pod-dev='rvm ruby-1.9.3-p125@cocoapods do $HOME/code/CocoaPods/bin/pod'