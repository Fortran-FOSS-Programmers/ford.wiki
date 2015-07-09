##Version 3.1.0
Fixed bugs causing certain files (e.g. CSS and JavaScript) to appear to never be updated. This can be problematic with certain build systems. Also fixed an error which caused the pages feature to be unable to copy sub-directories. Finally, fixed an issue which could have potentially broken the command-line `-w`/`--warn` option.

Added a `-q`/`--quiet` option to the CLI (as well as a `quiet` setting for project file metadata) which suppresses all output from FORD.

##Version 3.0.2
Fixed bug in link to a single source file in the main menu, if the file name contained an uppercase letter.

##Version 3.0.1
Fixed errors when documentation followed alternative documentation. Also added checks to ensure that none of the docmarks are the same. This was supposed to be in the previous release, but was overlooked.

##Version 3.0.0
- Added option to exclude contents of [directories](https://github.com/cmacmackin/ford/wiki/Project-File-Options#exclude_dir)
- Fixed a bug in creating output files in Windows
- Now preprocesses code from files whose extensions indicate that this is necessary, prior
  to extracting documentation. This can be
  [deactivated](https://github.com/cmacmackin/ford/wiki/Project-File-Options#preprocess). The
  user can also specify which 
  [macros](https://github.com/cmacmackin/ford/wiki/Project-File-Options#macro)
  should be provided to the preprocessor.
- Change the meta-data settings "deprecated" and "warn" so that their value now needs to be "true"
  in order to have any effect.
- predocmark, docmark_alt, and predocmark_alt now have the default values of `>`, `*`, and `#`,
  respectively.
- Improved support for parsing type-bound procedures.

##Version 2.1.0
- Added support for [linking](https://github.com/cmacmackin/ford/wiki/Writing-Documentation#links)
  to other parts of the documentation. 
- Introduced option to include a procedure's, derived type's, or programs's
  syntax-highlighted source code at the bottom of its documentation page.
  Can be specified [globally](https://github.com/cmacmackin/ford/wiki/Project-File-Options#source)
  and [overridden](https://github.com/cmacmackin/ford/wiki/Documentation-Meta-Data#source)
  for specific items.
- Added option to change what will be displayed for a particular portion of
  a project. Also added a 'none' option to
  [display settings](https://github.com/cmacmackin/ford/wiki/Project-File-Options#display),
  causing all contents of an item to be hidden.
- Created new way of specifying documentation. This allows a special docmark
  to be designated which indicates that all comments in the following block
  should be counted as documentation. This can apply for comments 
  [before](https://github.com/cmacmackin/ford/wiki/Project-File-Options#predocmark_alt)
  or [after](https://github.com/cmacmackin/ford/wiki/Project-File-Options#docmark_alt)
  whatever item is to be documented.

##Version 2.0.0
- Altered the CLI so that the Python argparse help message is more accurate
- Added support for extra variable types (useful when software uses certain libraries)
- Fixed handling of abstract interfaces, so that they are now treated as distinct from normal
  interfaces
- Added ability to produces links to abstract interfaces when being used to declare a procedure pointer
- Reworked internal treatment of interfaces in general
- Added support for multiple directories containing source files
- Improved checking if `project_dir` within `output_dir`
- Added `|url|` and `|media|` macros
- Added ability to produce a page hierarchy, not linked to any particular source code
- Added ability to recognize implicitly declared arguments
- Added F90, F95, F03, F08 to list of default extensions to scan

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
