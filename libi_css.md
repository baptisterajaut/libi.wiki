# libi_css
Inserted in the 0.1.5, the libi css framework has some nice things. 

## Recomended usage
You should import the libi_css.scss file into your own scss file.

## If you don't use scss
inside your `<head> `tag, use `insertLibiCss()` (see [Core](libi_core) to see the parameters)

# Possibilities
## Minor / simple classes
### centerMe
`centerMe` centers the item. yay.
### halfsize
`halfsize` put a half width of the parent (width:50%)
### fullwidth
`fullwhidth` put the current item at the width of the screen (width:100vw)

## floatWrapper
The floatWrapper is for now the big css class. using following classes requires the item to be in an floatWrapper item.
### floatLeft / floatRight
Put a float:left or float/right. 
Also, a text-align:right is put on `<p>` childs of floatRight
## floatToggler
:warning: Use it on the same level as `floatWrapper`
Very interesting, this class allow an automatic invertion of floats in child :  
For that you have to apply a `toggleMe` class in the children of floatToggler.