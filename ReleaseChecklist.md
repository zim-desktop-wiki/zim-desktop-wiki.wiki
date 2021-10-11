## Release process

Development is done in the "develop" branch. Once all the features / bug fixes are in, we create a new release and merge into the "master" branch.

Version numbers follow the semantic versioning logic - see https://semver.org/

The first release of a new version is postfixed ".0" typically a ".1" release is made in a week or two, after translations are updated. More point releases can be made either for hotfixes or to merge further translation or documentation updates.


## Before creating the release
* Make sure test suite passes both on linux and on windows environment
* Update the translation template using `./tools/xgettext.sh`
* Merge develop into master in order to let PPA users test "pre release"
* Depending on the size of the release use for several weeks without merging any substantial changes to avoid stupid mistakes

## Create the release
* Merge translation updates from "weblate" (use `--no-ff`)
* Run `./tools/create_release.py` with a new version number in "master" branch
* Make sure to push both "master" and "develop" and tags to github
* Switch to VM to build windows installer

## Publish the release
* Upload website
* Upload tar.gz, deb package & windows installer
* Announce on mailing list & discussions forum
* Check PPA distributions are still up-to-date
* (PPA will build automatically, but can be triggered on request)

## After the release
* Close milestone by closing or moving remaining issues
* Plan milestone next release
* If release is not based on "develop" branch, merge back changes into "develop"
