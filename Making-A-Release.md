### Releases ###

* Releases will be tagged when the script is deemed by the current contributors to be in working order and contains good changes to release.
* Releases are created using `setup.py`, which automatically creates a Zip archive of the release and any additional files.
* Releases will be tagged and and the Zip archive hosted using [GitHub Releases](https://github.com/le717/LDR-Importer/releases).
[Semantic versioning](http://semver.org/) is used to denote both the script version and tag URL.
* Normally a condensed change log highlighting notable new features, changes, and bug fixes is listed in the release notes.
* When the version number is changed, _always_ remember to update the version in `__version.py__`, as it defines the version number
`setup.py` uses. The version number is expressed in integers and tuple, i.e. `(1, 1, 0)`.