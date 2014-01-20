Like many other projects, a [**Travis CI**] (https://travis-ci.org/) builder is [attached](https://travis-ci.org/le717/LDR-Importer) to LDR Importer. Unlike other projects however, this one exists not to ensure the importer works, but to ensure it is coded well.

Because Travis obviously does not host copies of Blender to test the import process for errors, we have to do this ourselves. The purpose of Travis is to test LDR Importer against [Flake8](http://flake8.readthedocs.org/en/latest/), a wrapper script for
* [PyFlakes](https://launchpad.net/pyflakes)
* [pep8](https://github.com/jcrocholl/pep8)
* [McCabe](http://nedbatchelder.com/blog/200803/python_code_complexity_microtool.html)

Upon each commit, be it to a branch, pull request, or a tag, Travis will test the script again Flake8 to check for

1. PEP 8 violations
2. Coding errors
3. [Cyclomatic complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity) level

As said already, these tests are run to help ensure LDR Importer's syntax is correct, it conforms to PEP 8 guidelines, and help you code better.

## Responding to Results ##

Travis CI is built to treat all non-zero (`0`) exit codes as errors. Thus is Flake8 finds an error, Travis says the build has failed although the script may actually work.

Now you may be wondering 

> "How should I respond to the test results? Do I need to attempt to fix all errors before I stop coding?"
The answer is always almost "No".




