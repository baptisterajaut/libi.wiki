# libi_FormBuilder
First libi object. Create quick and simple forms. 
All of the methods (apart from `render()`) returns the object, so you can chain-method if you want

## Constuctor ([$args="",$page='',$type='POST'])
Creates the formbuilder. 
All parameters are facultative. 
$args is just free html to enter, like class, id or whatever. 
$page is the `action` equivalent : enter here the page to redirect the current form
$type is `method` equivalent.

## addInput($name, $label[,$type, $args])
Replaces the legacy auto_input  
generate a two-collumns row input of your choice (not hidden or submit, see below)  
$name is the input name  
$label is what you want in front of the input (i.e. : enter your password)  
$type is the input type  
$args is to add free html. 

## addTextArea($name,$label[,$args='',$value=''])
Very similar to addInput, but insert a textArea.

## addSubmitButton([$label='',$submit=''])
To add a submit button 
$labelis the label on the left of the button
$submit is what is written on the button itself

## addSelectItemFromPdo($name,$label,PDOStatement $query)
Quite special, this adds a select input from database  
$name is the input name  
$echo is what you want in front of the input (i.e. : chose your category)   
The $query should be a PDOStatement from code like that : `$query=$pdo->query('SELECT ID, VALUE FROM TABLE);`  
and as its shown : the first column will be the select id, and the second is what's gonna be shown.

## addHiddenInput($name[,$value='1',$args=''])
Similar to addinput, the major difference is that there is no $echo (nothing to show) and you only need one parameter if you have to use this only to distinguish forms.

## render()
Returns the complete form ! You have to echo it by yourself.