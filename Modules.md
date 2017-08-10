**Modules** are units of applicaitons. A good module should be reusable with an exception of end point modules. Some modules are included with this transpiler and form auxiliary utilities. A module could also be seen as package. Such package is contained within single file and can export one or many symbols.

## Conventions
### Naming
Fully qualified module names are present in module declaration and import statements. 
Module name separated with dots form module path mapped to filesystem path: last part becomes file name and all others are folder names. Words in single name part must be splitted by "-" symbol.


