##Version 1.1.0
- Added support for Python3 (thanks to [Jacob Williams](https://github.com/jacobwilliams) for implementing
  this)
- Added a `-V`/`--version` option to the command line interface, so that you can check which version of FORD
  is installed.
- Fixed a regression where FORD was looking for any included markdown files relative to where it was being
  run, rather than relative to the project file.

##Version 1.0.1

- Fixed a bug which was causing FORD to crash in some circumstances when handling abstract interfaces. This bug would likely have also been present for the handling of interfaces to non-module procedures.

##Version 1.0.0

- Formal adoption of semantic versioning. The API, as described here, should now be considered stable.
- Ability to specify documentation preceding the code which it is documenting (thanks to [mrestelli](https://github.com/mrestelli) for contributing that improvement).
- Small bug fixes.

##Version 0.5

- Fixed a problem in reader.py which caused it to split lines even if
  semi-colons were within strings.
- Fixed conflicts between including Markdown files in documentation and any
  other syntax (particularly that found in code fragments). However, this
  required breaking the API, as the syntax for including a file is now
  ``{! filename !}``.
- Fixed a bug whereby if documentation lacks meta-data but has a colon in
  the first line it would cause an error (as Markdown would try to interpret
  that as meta-data).
