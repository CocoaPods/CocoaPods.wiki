Installing by cloning the github repo
-------------------------------------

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

Installing from a tag
-----------------------

Surf to https://github.com/CocoaPods/CocoaPods/tags and select a tag to download.

In the case of 0.6.0.rc2 (on OS X), the file ~/Downloads/CocoaPods-CocoaPods-0.6.0.rc2-0-g3c34ade.zip will be fetched, and unzipping it will result in the directory ~/Downloads/CocoaPods-CocoaPods-5170afa.

Follow the same procedure as above to install this tag:

```
mkdir -p ~/opt
mv ~/Downloads/CocoaPods-CocoaPods-5170afa ~/opt/CocoaPods-0.6.0.rc2
cd ~/opt/CocoaPods-0.6.0.rc2
bundle install
```

Optionally, update your $PATH as follows:

```
$ export PATH=~/opt/CocoaPods-0.6.0.rc2/bin:$PATH
```

Start up a new terminal and verify you are running the correct version:

```
pod --version
```