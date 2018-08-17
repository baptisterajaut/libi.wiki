# libi_core
The core contains three functions, and on is gonna be moved into another module when it should be.  
If you have a strange behavior of libi, run the core (with $libi_welcome set on true) and check if there's no error.

## resetter(&$array)
removes the empty spaces in an array and gives back its new lenght (Will be sent in a module)


## getLibiCss([$insertStyleTag=false])
Returns the content of libi.css  
if $insertStyleTag is set to true, it adds `<style>` tags around it

## insertLibiCss([$insertStyleTag=true])
`echo getLibiCss`. What else?

