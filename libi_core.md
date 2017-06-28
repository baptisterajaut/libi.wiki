# libi_core
The core contains three functions, and two gonna be moved into another module when it should be.  
If you have a strange behavior of libi, run the core (with $libi_welcome set on true) and check if there's no error.

## resetter(&$name)
removes the empty spaces in an array and gives back its new lenght (Will be sent in a module)

## autoinput($name, $echo [,$type, $args])
this function is LIFE,very simple but how helpful  
generate a two-collumns row input of your choice  
:warning: Deprecated and will be move into a new "legacy" module in 0.1.6. Please use the [FormBuilder](Libi_Formbuilder) for that  
$type is the input type  
$name is the input name  
$echo is what you want in front of the input (i.e. : enter your password)  
$args is to add html info in more.

## show($var)
simply show something into a debug way.