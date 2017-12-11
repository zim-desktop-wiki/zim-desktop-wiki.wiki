# Development Planning

## Short version:
* Update to gtk3 python 3
* Beautify project
* Streamline interface usability

## How:
* Cleanup code base for every part we touch 
* Bug fix releases in between
* Only new features that are part of above goals

## Details:
* Only critical fixes in python2 / Gtk2 branch, at least one more bug fix release
* In parallel get python3 / Gtk3 branch ready
* Include change in plugin extension classes, because port will break plugins anyway
* Use several "RC" releases to find all porting issues
* No support for python2 or Gtk2 once python3 / Gtk3 branch is considered release worthy
* Once port is complete, spent time on beatifying project data - README files, HACKING documentation, polish the links to github / launchpad and refactor the User Manual
* Port application "main" logic to GtkApplication
* Update the user interface to take advantage of new Gtk3 features (header bar, application menu, ...) and remove deprecated widgets
