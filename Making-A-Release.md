Making a release is not hard at all. The hard part is figuring out what all should be included! :P

* Releases will be made when the script is deemed by the current developers to be in working order and contains good changes to release. Release date milestones are never set.

1. Upon a version bump, _always_  update the tuple in `__version.py__`, as it defines the version number for the
`setup.py` packaging script. The version number is expressed in integers, i.e. `(1, 1, 0)`.
2. Run `setup.py`, which automatically creates a Zip archive of the release and any additional files and saves it to the (always unpublished!) `Archives` folder.
3. Normally, each release is accompanied by a codename. This codename is generated soon before release and refers to the majority of changes made in the release.
4. Tag the release  using [GitHub Releases](https://github.com/le717/LDR-Importer/releases) and upload the newly created Zip archive there as well. [Semantic versioning](http://semver.org/) is used to denote both the script version and tag URL. Follow the existing releases formatting for a good picture on how to write the release. The codename is usually added by [**@le717**](https://github.com/le717/), but the current contributors can always collaborate to decide on one. ;)
5. A condensed change log highlighting notable new features, changes, and bug fixes is listed on the release page, in addition to thanking the contributors (remember to **@** mention them!) for their hard work.