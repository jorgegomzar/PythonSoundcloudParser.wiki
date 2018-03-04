¡Bienvenido a la wiki de **PythonSoundcloudParser**! A continuación analizaremos el código atendiendo a sus funcionalidades.
Al igual que SoundcloudParser, este script nació de la necesidad de parsear los nombres de las canciones descargadas de Soundcloud, el cuál añade un identificador único a cada canción con un guión bajo seguido de 9 dígitos numéricos (**__123456789_**).
## import
En esta sección hablaremos de las librerias de python importadas al inicio del script y de su por qué. 
* La libreria **os** añade funcionalidades para ejecutar comandos a nivel del sistema operativo, con un simple `os.system([comando])` podemos ejecutar desde el script dicho comando.
* La libreria **colorama** añade funcionalidades para colorear la interfaz de la consola de comandos. Podemos editar:
  * El color de la letra: `print(Fore.[COLOR] + cadena)`
  * El color del fondo del texto: `print(Back.[COLOR] + cadena)`
  * El estilo de la letra: `print(Style.[ESTILO] + cadena)`

## Primera parte
`os.system('dir /b "' + ruta + '" > archivos.txt')`
`archivo = open('archivos.txt', 'r')`
`for x in range(1, 100):`
`	linea = archivo.readline()`
`	if linea == '':`
`		break`
`	listado.insert((x-1), linea.rstrip('\n'))`
`archivo.close()`
`os.system('del archivos.txt')`
Primero pedimos al usuario que introduzca la ruta completa de la ubicación de las canciones. Con la ruta ejecutamos el siguiente comando de Windows: `os.system('dir /b "' + ruta + '" > archivos.txt')` que nos permite exportar en un fichero llamado **archivos.txt** todos los nombres de los ficheros en dicha ruta.
A continuación leemos el fichero **archivos.txt** y guardamos en una lista cada línea del fichero. Cuando ya se han almacenado todos los nombres en la lista cerramos el fichero.

## Segunda parte
`for x in range(0, len(listado)):
	nuevaLinea = ''
	posible = 0
	spam = ''
	linea = listado[x]
	for i in linea:
		if i == '_':
			break
		if i == '(':
			posible = 1
		if posible == 1:
			spam = spam + i
		nuevaLinea = (nuevaLinea + i)
		if i == ')':
			if 'FREE' in spam:
				print(nuevaLinea)
				nuevaLinea = nuevaLinea.strip(spam)
				print(nuevaLinea)
				print(spam)
			if 'OUT NOW' in spam:
				nuevaLinea = nuevaLinea.strip(spam)
			posible = 0
			spam = ''
	nuevaLinea = (nuevaLinea + '.mp3')
	print('+', nuevaLinea)
	nuevoListado.insert((x), nuevaLinea)`

Ahora modificamos los nombres de la lista para eliminar el identificador de Soundcloud. Por cada nombre, concatenamos en **nuevaLinea** cada letra del nombre hasta el inicio del identificador '_'. Concatenamos también en la misma cadena lo que pone tras el identificador (_en la versión parser2vic.py esto último no se hace_). **Edit:** añadido código para eliminar contenidos como _(OUT NOW)_ o _(FREE DOWNLOAD)_.

## Tercera parte
`for x in range(0, len(nuevoListado)):
	os.system('rename "' + ruta + '\\' + listado[x] + '" "' + nuevoListado[x] + '"')`
En esta parte simplemente tenemos que formar el comando para que Windows cambie el nombre anterior por el nuevo parseado.


### Disclaimer tardío:
Obviamente está mal descargar temas de Soundcloud sin el consentimiento de los dueños, no incito a que la gente se sume al carro pero para los que lo hagan y conozcan lo tedioso que es estar media hora corrigiendo nombres ésta es una solución. Personalmente opino que si se cuenta con el dinero suficiente para permitirse comprar canciones ésta debería ser la única opción, pero por desgracia el mundo no es justo y la música es uno de los pocos placeres anestésicos al alcance de casi todos.