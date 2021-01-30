## Module Naming Convention
Each module should following the below naming convention:

- Plify[ModuleName]  

## Module Help System
Each Module should contain a 'Plify[ModuleName]Help' function:
- if the plify  'Action' (which is mapped to Module functions) can't be located, plify will automatically call this function
- this function is the Module's main help and should do two things:
    - Call PlifyHelp\Get-PlifyHelp
    - Display the appropriate Help messages that pertain to your module

Each Module Function should take a '-Help' parameter:
- the router will call your functions -Help parameter automatically when -Help is requested/passed to plify