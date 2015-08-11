The command-line interface is given below:

```
usage: ford.py [-h] [-d PROJECT_DIR] [-p PAGE_DIR] [-o OUTPUT_DIR]
               [-s CSS] [--exclude EXCLUDE] [--exclude_dir EXCLUDE_DIR]
               [-e EXTENSIONS] [-m MACRO] [-w] [--no-search] [-q] [-V] 
               [--debug]
               project_file
```

####PROJECT\_DIR
The directory where the source-files are to be found for
this project. This must not be a subdirectory of the OUTPUT\_DIR (see
below). This option may be repeated to specify multiple project directories.
(_default:_ ./src)
####PAGE\_DIR
A directory containing markdown files to be processed into individuals pages within the documentation. See [[Writing Pages]] for details.
####OUTPUT\_DIR
The directory where the project output will be placed.
**Any content already present there will be deleted.**
(_default:_ ./doc)
####CSS
The path to a custom style-sheet which can be used to modify the
appearance of the output.
####EXCLUDE
A source file which should not be docuemnted. Provide only the file-name,
not the full path. This option may be repeated to specify multiple
files to be excluded.
####EXCLUDE_DIR
A directory whose contents should not be documented. Provide only the directory-name,
not the full path. This option may be repeated to specify multiple
files to be excluded.
####EXTENSIONS
File extensions which will be read by FORD for documentation. This
option may be repeated to specify multiple extensions.
(_default:_ f90, f95, f03, f08, F90, F95, F03, F08)
####MACRO
Macros of the form `mac-name` or `mac-name=mac-value` to be used when
[preprocessing](https://github.com/cmacmackin/ford/wiki/Project-File-Options#preprocess)
files. This option may be repeated to specify multiple macros.
####`-w`/`--warn`
Print warnings for every undocumented item encountered.
####`-q`/`--quiet`
Do not print any description of progress.
####`--no-search`
Do not create the search feature in the documentation. As creating this is time-consuming,
it may be useful to turn it off if your project is large.
####`--debug`
Allows FORD to crash and display a Python backtrace if an error is encountered when parsing a file.
####project\_file
The file containing a description of your project and various settings
for FORD.
  
---------------------------------------------------------------------------

Settings specified at the command-line will override those specified in the
project file.