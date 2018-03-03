¡Bienvenido a la wiki de **PythonSoundcloudParser**! A continuación analizaremos el código atendiendo a sus funcionalidades.
Al igual que SoundcloudParser, este script nació de la necesidad de parsear los nombres de las canciones descargadas de Soundcloud, el cuál añade un identificador único a cada canción con un guión bajo seguido de 9 dígitos numéricos (**__123456789_**).
## import
En esta sección hablaremos de las librerias de python importadas al inicio del script y de su por qué. 
* La libreria **os** añade funcionalidades para ejecutar comandos a nivel del sistema operativo, con un simple `os.system([comando])` podemos ejecutar desde el script dicho comando.
* La libreria **colorama** añade funcionalidades para colorear la interfaz de la consola de comandos. Podemos editar:
* * El color de la letra: `print(Fore.[COLOR] + cadena)`
* * El color del fondo del texto: `print(Back.[COLOR] + cadena)`
* * El estilo de la letra: `print(Style.[ESTILO] + cadena)`

