## Module Naming Convention
Each module should following the below naming convention:

- Plify[ModuleName]  

## Module Help System
Plify looks for the following help files for modules and actions:

- Plify[ModuleName]
    - Pliffy[ModuleName].help
    - [ActionName].help

'Plify[ModuleName].help' is the default help for the module, and will be called automatically if plify doesn't know how to handle an action for the module, or if the user has requested help with 'plify [moduleName] -help'

'[ActionName].help' is help files for specific actions that this module is responsible for. Each action should have a corresponding help file.

If the module 'foo' has an action 'show', then the module should be configered as follows:

- PlifyFoo
    - PlifyFoo.ps1
        - the powershell modules containing the module's functions (plify maps actions to functions)
        - Suppose this module contains a Get-PlifyFoo function. plify would map a command like 'plify foo show' to PlifyFoo\Get-PlifyFoo
    - PlifyFoo.help
        - the module's main help file
        - this help would be displayed with a command like 'plify foo -help'
    - Get-PlifyFoo.help
        - action specific help for a command similar too 'plify foo show'
        - this help would be displayed with a command like 'plify foo show -help'

## .help files

plify .help files are plain text files. they will be disaplyed on the console exactly as they appear in the text file with a bit of processing. At present these are the highlighting rules that you can use in the help files:

- All lines that begin with a '#' symbol will be treated like headings. The '#' symbol will be removed, and that line will be displayed in Green.