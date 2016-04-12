#libi_core
The core contains three functions, and two gonna be moved into another module when it should be.  
If you have a strange behavior of libi, run the core (with $libi_welcome set on true) and check if there's no error.

##resetter(&$name)
removes the empty spaces in an array and gives back its new lenght (Will be sent in a module)

##autoinput($type, $name, $echo, $args)
**TODO : pass $type into third argument, because it's optionnal**  
this function is LIFE,very simple but how helpful  
generate a two-collumns row input of your choice  
$type is the inout type  
$name is the input name  
$echo is what you want in front of the input (i.e. : enter your password)  
$args is to add html info in more.

##show($var)
simply show something into a debu way.