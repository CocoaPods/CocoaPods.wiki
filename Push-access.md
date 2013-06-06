Hello, contributing friend!

We used to have a ‘1-patch for commit bit’ policy, which means that after one of your patches has been merged you can ask for push access. The reasons we did this are:

* Small changes, like doc changes, can be pushed directly. Having push access lowers the barrier for such ‘simple’ yet very important changes.

* For significant changes you can still use a pull-request to discuss, but after having discussed it and you possibly making suggested changes to the patch, there comes a point where the response will be: “after you change X the patch is good and can be merged”, having push access means that we don’t have to yet again spend time on it, because you can then merge it yourself.

-

Since the start of 2013 we've moved off this idea. Having so many people with push access and no way to enforce who can edit a Podspec has meant for example that we can have specs breaking for a lot of people because someone has decided that everyone should use their forks. To combat this we spent a lot of time making a command line lint that gets ran using TravisCI, this means that a pull request will typically be accepted within a day as we can tell in the pull request whether a change will break.

We are working on a system similar to `gem push` wherein you can push directly to the Specs Repo if you are either the maintainer of the library or the Podspec. It's not quite there yet but it is being actively worked on.