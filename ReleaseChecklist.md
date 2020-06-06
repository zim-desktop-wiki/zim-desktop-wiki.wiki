## Release process

Development is done in the "develop" branch. Once all the features / bug fixes are in, we create a new release and merge into the "master" branch.

Version numbers follow the semantic versioning logic - see https://semver.org/

The first release of a new version is postfixed ".0" typically a ".1" release is made in a week or two, after translations are updated. More point releases can be made either for hotfixes or to merge further translation or documentation updates.


## Before creating the release

* Use the "develop" branch for about 2 weeks without merging any substantial changes to avoid stupid mistakes
* Make sure test suite passes both on linux and on windows environment
* Merge "master" into "develop" in case there are any pending hotfixes on "master"
* Update the translation template using `./tools/xgettext.sh`


## Create the release

* Checkout branch "develop"
* Run `./tools/create_release.py` with a new version number
* Merge "develop" into "master"
* Make sure to push both "master" and "develop" and tags to github


## Publish the release

* Upload website
* Upload tar.gz and deb packages
* Announce on mailing list
* Check PPA distributions are still up-to-date
* (PPA will build automatically, but can be triggered on request)


## After the release

* Merge translations:
  * Request download from launchpad
  * Create temporary branch deriving from "master"
  * Merge translations with `tools/import-launchpad-translations.py`
  * Run `./tools/create_release.py` to create point release
  * Merge temporary branch back into "master"
* Merge hotfix:
  * Create temporary branch deriving from "master"
  * Merge fix
  * Run `./tools/create_release.py` to create point release
  * Merge temporary branch back into "master"
