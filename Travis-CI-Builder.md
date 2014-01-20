Like many other projects, a [**Travis CI**] (https://travis-ci.org/) builder is [attached](https://travis-ci.org/le717/LDR-Importer) to LDR Importer. Unlike other projects however, this one exists not to ensure the importer works, but to ensure it is coded well.

Because Travis obviously does not host copies of Blender to test the import process for errors, we have to do this ourselves. The purpose of Travis is to test LDR Importer against [Flake8](https://pypi.python.org/pypi/flake8/), a wrapper script for the
* [PyFlakes](https://pypi.python.org/pypi/pyflakes)
* [pep8](https://pypi.python.org/pypi/pep8)
* Ned Batchelder's McCabe script


