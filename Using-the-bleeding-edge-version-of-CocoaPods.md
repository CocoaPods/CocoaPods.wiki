In order to use the bleeding-edge version of CocoaPods, you should use it directly from a clone of the CocoaPods repo.

There is only one dependency that you will have to install before installing CocoaPods this way, which is [Bundler](http://gembundler.com/) that is used to install all the actual dependencies of CocoaPods:

```
$ [sudo] gem install bundler
```

Now you can proceed to the actually CocoaPods installation. In this example we install it in `~/CocoaPods`, but any location will do.

```
$ cd ~
$ git clone git://github.com/CocoaPods/CocoaPods.git
$ cd CocoaPods
$ bundle install
```

That’s it, now you will be able to use `~/CocoaPods/bin/pod` from anywhere and it will ‘just work’.

If you prefer to always use this version, then you might want to add this path to your environment `PATH`.

```
$ export PATH=~/CocoaPods/bin:$PATH
```