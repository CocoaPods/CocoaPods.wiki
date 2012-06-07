We should strive for a fast release cycle, following [‘semantic versioning’](http://semver.org). The only difference being that since we are not yet passed version 1.0.0, we don’t increase the major version when an API change is introduced.

# When a release should be made

* After every ‘session’ of bug fixes. This should increase the ‘patch’ version: `x.x.PATCH`
* After every ‘session’ of feature additions. This should increase the ‘minor’ version and set the patch version to zero: `x.MINOR.0`

A ‘session’ is generally an evening/day worth of work pushed to the develop branch, unless discussed otherwise.

# Where the work should occur

### ‘master’ branch

This branch should contain the code of the _currently_ released version. This ensures that the README that people see when visiting the repo is correct for the current version.

### ‘develop’ branch

This branch is where all work for the next release should be merged. These should be either fixes, small features, or signed-off big features.

### ‘feature’ branches

For a ‘not so small feature’ a separate branch should be created, named after the feature. This branch should branch-off from the ‘develop’ branch, to which it eventually will be merged.