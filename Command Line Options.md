The command-line interface is given below:

```
ford.py [-h] [-d PROJECT_DIR] [-o OUTPUT_DIR] [-s CSS]
             [--exclude EXCLUDE] [-e [EXTENSIONS [EXTENSIONS ...]]]
             project_file
```

####PROJECT\_DIR
The directory where the source-files are to be found for
this project. This must not be a subdirectory of the OUTPUT\_DIR (see
below).
(_default:_ ./src)
####OUTPUT\_DIR
The directory where the project output will be placed.
**Any content already present there will be deleted.**
(_default:_ ./doc)
####CSS
The path to a custom style-sheet which can be used to modify the
appearance of the output.
####EXCLUDE
A source file which should not be read. If you want to specify more than
one then you will need to do it in the project file.
####EXTENSIONS
File extensions which will be read by FORD for documentation.
(_default:_ f90, f95, f03, f08)
####project\_file
The file containing a description of your project and various settings
for FORD.
  
---------------------------------------------------------------------------

Settings specified at the command-line will override those specified in the
project file.
