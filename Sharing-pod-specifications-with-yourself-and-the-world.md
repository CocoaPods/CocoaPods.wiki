**_NOTE that as of yet pushing specs hasn't been implemented yet, you will have to perform the work manually for now._**

With yourself (and in general)
==========

CocoaPod uses git repositories with `.podspec` files as its database. In order
to share your pod, its `.podspec` file will have to be added to such a repo.

    $ pod repo add my-spec-repo http://github.com/my-account/spec-repo.git
    $ pod push my-spec-repo

This will:

1. Validate the `.podspec` file.
1. Update the clone of the local spec-repo called `my-spec-repo`.
2. Add the `.podspec` file to the spec-repo, namespaced by name and version.
3. Push the changes from the local spec-repo to its remote.


With the world
==============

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
    $ git remote set-url origin git@github.com:CocoaPods/Specs.git

[master]: http://github.com/CocoaPods/Specs
