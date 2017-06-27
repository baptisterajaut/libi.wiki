# Libi_pdo

## pdoco($libi_pdo)
Very simple : gives back a pdo object  
Give always $libi_pdo to parameters, it comes from libi_config

## $libi_pdo
Currently, the pdo module is the only on who has an array to configate him
The tricky part is the strconnection, which is purely pdo, cant do anything about that  
If you enable auto_pdo, then youll have access to $pdo in each page without calling him each time