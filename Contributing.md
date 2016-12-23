_**Rough Draft**_

For the latest news and information pertaining to the finer points of development visit the contributor forums located at https://www.adsbreceiver.net/forums/forum/contributors/.

Contributions by the community are always welcome.

However there are a few guidelines I have put in place in order to keep everything organized.

## Branch Structure

**master**  
The master branch must always remain in a stable condition and ready at all times for use by the public. Any pull requests to the master branch will not be excepted and will be ignored.

**development branches**  
At any given time there will be at least two branches which the public is welcome to make pull requests to. Each of these branches will be named after the release they target. One targeting the next minor release and another targeting a bug fix release. If your submission pertains to a new feature it more than likely should be submitted to the minor release branch. If your submission pertains to a minor bug fix then the bug fix branch is what the pull request should target. Generally unless a bug is found which warrants the release of a new image contributions to the bug fix branch are merged directly into the master branch after testing.

## Pull Requests

All pull requests should be made to the branch named after the version to which the commits belong. If you have any questions regarding which branch a pull request should target feel free to ask. Keep in mind that at no time will any pull request targeting the master branch be accepted.

## Coding Guidelines

* Please comment your code so others know exactly what your code is doing.
* Indentation should be done using 4 spaces no tabs.
* All environmental variables must be prefixed with `RECEIVER_`.
* All imported environmental variables must be unset at some point in the scripts.