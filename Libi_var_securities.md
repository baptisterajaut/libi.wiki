# Libi_var_securities
For the record, this is the part that made me create a common library for all my php projects

## secure_var($var)
Very simple, it add slashes and do an htmlentites on $var.

## post($name) (and posts)
post (named for long fpost, but since i cant call a fonction fget...) gives you back a post variable name $name
It's either something or null, it's never empty, you can then use an isset to know if its set  
For example   
`$foo = post('foo');`  
`if(isset($foo))`  
`echo 'post foo contains'.$foo;`  
`else`   
`echo 'post foo is empty';`  

post uses secure_var, and posts doesn't.

## posta($name)
Enhanced post function but with session variables!  
sends something which in in post and send it in session  
if post is empty, send which is in session  
if session is empty, returns null  

## get($name) (and gets)
like post and posts, but for get

## path_info($number {,delimiter='/'})
send you the $number value of the path_info. By default it uses the / for slicing your variables but you can use whatever you want


## filter_int($var)
secure_var and filter_var($var, FILTER_SANITIZE_NUMBER_INT);  
that's it



