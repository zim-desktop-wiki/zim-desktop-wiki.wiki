## Release process

Once all the features / bug fixes are in we release one or more "release candidates" - these have the intended version number, but with "-rc1", "-rc2" etc. attached.

The goal of these release candidates is to find regressions and bugs that break the release. And one the other hand, it will give translators time to update the translation files before the release becomes final.

**Don't give in to the temptation to put new last minute features in after the first release candidate goes out -- stupid mistakes will happen and force a bug fix release the next day.**

## Create the release patch

1. Merge translations:
  * Request download from launchpad
  * Merge it with `tools/import-launchpad-translations.py`
2. Prepare the package:
  * Set version in `zim/__init__.py`
  * Update CHANGELOG.txt -- go over the git log to remember all changes
  * Update `debian/changelog` -- **for debian release number use "~rc" instead of "-rc" to avoid messing up the debian package version**
  * Update version number in website downloads page
3. Check the package:
  * `./setup.py sdist` (updates meta data etc.)
  * `make builddeb` and check `lintian -Ivi ../zim_version.changes`
  * Test website with `./tools/test_website.py`
  * Run `make clean` and check `git status` for any remaining build files
4. Run `./test.py` for the last time
5. Commit + tag + push

## Build release packages:

* `./setup.py sdist` (updates meta data etc.)
* `make builddeb` + `make clean`
* `./tools/build_website.sh`

* Update build recipe for PPA with latest tag
* Request build for PPA with releases

## Publish the release:
* Upload website
* Upload tar.gz and deb packages
* Announce on mailing list
