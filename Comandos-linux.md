
cut | cut -d " " -f 1 | Este comando nos permite sacar campos o simplificar ficheros mucho más complejosEl parámetro -d específica el “delimitador” el elemento que separa los campos, y el -f el número de “field” o de campo
-- | -- | --
ksh | finger | similar al comando who pero proporcina mas informacion
w | proporcina informacion similar a finger |  
command -v comando | te muestra el path de la shell que lo especifica |  
unset | para descartar una variable de entorno |  
env | muestra una lista de todas las variables de entorno |  
set | muestra una lista de todas las variables de entorno |  
echo | muestra el valor de una variable de entorno, para hacer esto tienes que poner la variable precedida de un $ |  
set | especificar el valor de una variable en la shell set = 'valor' |  
export | para poner variables de entorno en la bourne shell |  
2> | dirige el error estandar hacia un fichero de salida |  
history | para ver el historial de todos los comandos, para rellamar a un comando, exclamacion y num comando !12 y !! para rellamar al ultimo comando |  
alias | nombre alternativo para un comando |  
unalias | para borrar un alias |  
bg | para mover el trabajo a background |  
fg | para traer un trabajo a foreground |  
jobs | muestra los trabajos que estan en background |  
set -o comando |   |  
tput | para limpiar un terminal |  
kshPS1='$PWD)>' | te sale siempre en el prompt la ruta en la que te encuentras. |  
ksh -x ./cv055500.sh | te pone paso a paso lo que se va haciendo en el script |  
$ nohup ./miscript.sh & | nohup: Mantiene la ejecución de un comando pese a salir de la terminal
tr [-Ccsu] string1 string2 | The tr command automatically translates (substitutes, or maps) one set of characters to another. for example capital letter in  lowercase
SPLIT | split -b 22 prueba.txt nuevo Este ejemplo cortará el fichero prueba.txt en ficheros distintos llamados nuevoaa, nuevoab y nuevoac, cada uno de 22 bytes.split -l 500 prueba.txt nuevoEste ejemplo generará ficheros de 500 líneas cada uno, nuevoaa, nuevoab, nuevoac, etc… | Cómo dividir archivos en sistemas Unix con split.
HOST | host www.asyram.es | te devuelve la ip de la pagina web
SORT | Ordenar líneas de los archivos de entrada a partir de criterios de ordenación. Los espacios en blanco son tomados por defecto como separadores de campo. | Su sintaxis es de la forma:sort [opciones] [archivo]Alguno de sus opciones son:-u unico (borra duplicados)-b Ignora espacios en blanco precedentes.-d Ordena ignorando todos los caracteres salvo caracteres letras, números y espacios.-f considera iguales las mayúsculas y minúsculas.-n ordena por valor numérico.-r invertirá el orden.-k n1,[n2] Especifica un campo como clave de ordenación, comienza en n1 y acaba en n2; los números de campo empiezan en 1. En versiones antiguas existía la opción +1, la cual indicaba a sort que debía ordenarse tomando la segunda columna de datos, usándose +2 para la tercera y así sucesivamente, (los números de campo empezaban en 0).-o salida.txt Escribir el resultado en salida.txt.
NANO | editor de texto | nano nombrefichero
wget [option]… [URL]… | Wget will simply download all the URLs specified on the command line
setxkbmap [languaje] | sets the keyboard layout for the current X session only. Exp setxkbmap es
macchanger -m [mac] | change mac
macchanger -r | random mac
whois -h HOST-p PORT -a CFHlLMmrRSVx -g SOURCE:FIRST-LAST -i ATTR -S SOURCE -T TYPE object |  query that store the registered users of an Internet resource, such as a domain name or an IP address block | Online find f.e http://whois.domaintools.com
host udemy.com | is a simple utility for performing DNS lookups. Online in web find f.e http://whois.domaintools.com



















