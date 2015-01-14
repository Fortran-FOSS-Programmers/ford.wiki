###Meta-Data in Documentation
When documenting your source files you can provide meta-data at the top of an
item's documentation. Meta-data is specified in the same way as in the
[[project file|Project File Options]]. There can not be any other documentation
before it; not even a blank line of documentation. This will work

```fortran
! Good
type :: cat
  !! author: C. MacMackin
  !! version: v0.2
  !!
  !! This data-type represents a cat.
```
but this won't
```fortran
! Bad
type :: cat
  !!
  !! author: C. MacMackin
  !! version: v0.2
  !!
  !! This data-type represents a cat.
```

The meta-data will be displayed for procedures, derived types,
files, programs, modules, type-bound procedures, and interfaces. It may be
displayed in more cases in future. Recognized types of meta-data are:

####author
The author of this part of the code.
####date
The date that this part of the code was written (or that the documentation was
written; whichever makes more sense to you).
####license
The license for this part of your code. If you want to provide a link then it
will have to be in HTML, as it won't be processed by Markdown.
####version
The version number (or version name) of this part of the code.
####category
A category for this part of the code. In future, FORD may provide lists of
things in each category. Currently it is primarily decorative, although it
is used when the documentation is being searched.
####summary
A brief description of this part of the code. If not specified, then FORD will
use the first paragraph of the body of your documentation.
####deprecated
If this is present and not empty then a label saying "Deprecated" will be
placed in the documentation.


