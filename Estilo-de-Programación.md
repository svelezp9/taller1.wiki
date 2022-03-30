# PHP_CodeSniffer
CodeSniffer es una herramienta para php que usa un estándar para el estilo de programación, para instalar codeSniffer correr el siguiente comando `composer global require "squizlabs/php_codesniffer=*"` y despues usar el comando phpcs /archivos/file.php o /archivos para que codesniffer haga el check del código

# Antes de hacer un commit
Por favor antes de realizar cualquier commit asegurese de correr el Codesniffer, y que pase las pruebas exceptuando doc missing y más caracteres en una linea de las permitidas(exceptuando que se pueda recortar facilmente) 