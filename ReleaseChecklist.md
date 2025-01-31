## Release process

Development is done in the "develop" branch. Once all the features / bug fixes are in, we create a new release and merge into the "release" branch.

Version numbers follow the semantic versioning logic - see https://semver.org/

The first release of a new version is postfixed ".0" typically a ".1" release is made in a week or two, after translations are updated. More point releases can be made either for hotfixes or to merge further translation or documentation updates.


## Staging the release
* Merge the "develop" branch into "release" or cherry-pick fixes into the release branch
* Update the translation template using `./tools/xgettext.sh` -- and wait for weblate to pick up this template
* Merge translation updates from "weblate" (use `--no-ff`)
* Make sure test suite passes both on Linux and on Windows environment
* Depending on the size of the release use for several weeks without merging any substantial changes to avoid stupid mistakes in order to let PPA users test as a "pre release"


## Create the release
* Run `./tools/create_release.py` with a new version number in "release" branch -- to finish release run:
  > `git commit -a -m "Release $NEW"` \
  > `git tag $NEW` \
  > `git push` \
  > `git push --tags`
* Merge "release" branch back into "develop"
* Make sure to push both "release" and "develop" and tags to GitHub
* Switch to VM to build windows installer

## Publish the release
* Upload website
* Upload tar.gz, deb package & windows installer
* Announce on mailing list & discussions forum
* Check PPA distributions are still up-to-date (PPA will build automatically, but can be triggered on request)

## After the release
* Close milestone by closing or moving remaining issues
* Plan milestone next release
