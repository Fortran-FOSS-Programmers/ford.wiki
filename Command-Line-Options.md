The command-line interface is given below:

```
usage: ford [-h] [-d SRC_DIR] [-p PAGE_DIR] [-o OUTPUT_DIR] [-s CSS]
            [-r REVISION] [--exclude EXCLUDE] [--exclude_dir EXCLUDE_DIR]
            [-e EXTENSIONS] [-m MACRO] [-w] [-g] [--no-search] [-q] [-V] [--debug]
            [-I INCLUDE]
            project_file
```

#### SRC\_DIR
The directory where the source-files are to be found for
this project. This must not be a subdirectory of the OUTPUT\_DIR (see
below). This option may be repeated to specify multiple project directories.
Paths are evaluated relative to the PWD.
(_default:_ ./src)

#### PAGE\_DIR
A directory containing markdown files to be processed into individuals pages within the documentation. See [[Writing Pages]] for details. Paths are evaluated relative to the PWD.
#### OUTPUT\_DIR
The directory where the project output will be placed.
**Any content already present there will be deleted.** Paths are evaluated relative to the PWD.
(_default:_ ./doc)

#### CSS
The path to a custom style-sheet which can be used to modify the
appearance of the output. Paths are evaluated relative to the PWD.

#### REVISION
The name of the source code revision being documented.

#### EXCLUDE
A source file which should not be docuemnted. Provide only the file-name,
not the full path. This option may be repeated to specify multiple
files to be excluded.

#### EXCLUDE_DIR
A directory whose contents should not be documented. Provide only the directory-name,
not the full path. This option may be repeated to specify multiple
directories to be excluded.

#### EXTENSIONS
File extensions which will be read by FORD for documentation. This
option may be repeated to specify multiple extensions. These extensions
are only for free-form code. Extensions for fixed-form code may be
specified in the [project file](https://github.com/cmacmackin/ford/wiki/Project-File-Options#fixed_extensions).
(_default:_ f90, f95, f03, f08, f15, F90, F95, F03, F08, F15)

#### INCLUDE
Directory in which to search for include files, used either by the preprocessor or Fortran's
intrinsic `include` function. This option may be repeated to specify multiple include directories.
Paths are evaluated relative to the PWD.

#### MACRO
Macros of the form `mac-name` or `mac-name=mac-value` to be used when
[preprocessing](https://github.com/cmacmackin/ford/wiki/Project-File-Options#preprocess)
files. This option may be repeated to specify multiple macros.

#### `-w`/`--warn`
Print warnings for every undocumented item encountered.

#### `-q`/`--quiet`
Do not print any description of progress.

#### `--no-search`
Do not create the search feature in the documentation. As creating this is time-consuming,
it may be useful to turn it off if your project is large.

#### `-g`/`--graph`
Enable graph generation. This only overrides the value in the project file if the file specifies `graph: false`. If the project file specifies `graph: true`, running FORD without this flag will still generate graphs.

#### `--debug`
Allows FORD to crash and display a Python backtrace if an error is encountered when parsing a file.

#### project\_file
The file containing a description of your project and various settings
for FORD.
  
---------------------------------------------------------------------------

Settings specified at the command-line will override those specified in the
project file.