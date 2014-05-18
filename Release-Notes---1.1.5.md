# v1.1.5 - _Standards_ #
### Released January 18, 2014 ###

* Read `LDConfig.ldr` and `config.py` using UTF-8 encoding
* Added support for reading models in `UCS-2BE` & `UCS-2LE` encoding (Issue #37)
* Always save `config.py` in user's `%AppData%` on Windows (Issue #38)
* Remove `GameFix` cleanup option
* Improve part path lookup (Issue #40, #50)
* Give unofficial files precedence over official ones, correct usage of `p/8` primitives folder (Issue #52)
* Add MinnieTheMoocher to author list
* Reworked display of import options
* Initialize paths array at the beginning of the script
* Fix bug with high-/low-res primitives not being imported properly
* `debugPrint()` behavior was not as expected
* Fixed issue with multiple edge split modifiers being added to each brick (Issue #57)
