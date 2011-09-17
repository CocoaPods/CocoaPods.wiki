CocoaPods, itself, has a [spec-repo][master], called the `master` spec-repo.
This repo is meant as a central public place for any open-source pod. All
installations of CocoaPods will have a local clone of this repo.

However, normally you will have read-only access only. Thus to get a pod spec
into the `master` spec-repo you will have to push to your own fork and send
a pull request.

Once your first pod spec has been merged, you will be given push access to the
`master` spec-repo and are allowed to update and add `.podspec` files at your
own leisure.

Once you receive push acces, you will have to change your `master` spec-repo’s
remote URL with:

    $ cd ~/.cocoapods/master
    $ git set-url master git@github.com:alloy/cocoapod-specs.git

[master]: http://github.com/alloy/cocoapods-specs