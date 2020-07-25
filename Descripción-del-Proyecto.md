## Descripción del Problema

Got es un manejador de versiones que registra los cambios efectuados en archivos de computadoras
permitiendo la colaboración entre personas.

## Aplicación de Consola
La aplicación en C++ deberá funcionar mediante comandos de consola. Estos comandos tendrán la siguiente
sintaxis:

`got <comando>`
Got no es un sistema de control de versión (VCS) distribuido como Git, sino que se comporta mediante un
esquema centralizado como SVN. Todas las funcionalidades solo están disponibles si el server es accesible.

## Comandos

Los comandos pueden tener ciertas variaciones las cuales van a ser explicadas con los comandos.

`got init <name>`:
Instancia un nuevo repositorio en el servidor y lo identifica con el nombre indicado por <name>. Además crea
cualquier estructura de datos necesaria para llevar el control del lado del cliente sobre cuáles archivos están
siendo controlados por el server y cuáles no. Debe crear un archivo llamado .gotignore que permite especificar
cuáles archivos son ignorados por el control de versiones. El servidor almacena esta información también.

`got help`:
Este comando va a mostrar en la consola la información de lo que hace cada comando en Got.

`got add [-A] [name]`:
Permite agregar todos los archivos que no estén registrados o que tengan nuevos cambios al repositorio.
Ignora los archivos que estén configurados en .gotignore. El usuario puede indicar cada archivo por agregar,
o puede usar el flag -A para agregar todos los archivos relevantes.

Cuando los archivos se agregan, se marcan como pendientes de commit.

`got commit <mensaje>`:
Envía los archivos agregados y pendientes de commit al server. Se debe especificar un mensaje a la hora de
hacer el commit. El server recibe los cambios, y cuando ha terminado de procesar los cambios, retorna un id
de commit al cliente generado con MD5.

El server debe verificar que el commit del cliente esté al día con el resto de cambios realizados por otros
usuarios. En caso que no sea así, rechaza el commit.

`got status <file>`:
Este comando nos va a mostrar cuales archivos han sido cambiados, agregados o eliminados de acuerdo al
commit anterior. Si el usuario especifica <file>, muestra el historial de cambios, recuperando el historial de
cambios desde el server.

`got rollback <file> <commit>`:
Permite regresar un archivo en el tiempo a un commit específico. Para esto, se comunica al server y recupera
el archivo hasta dicha versión.

`got reset <file>`:
Deshace cambios locales para un archivo y lo regresa al último commit.

`got sync <file>`:
Recupera los cambios para un archivo en el server y lo sincroniza con el archivo en el cliente. Si hay cambios
locales, debe permitirle de alguna forma, que el usuario haga merge de los cambios interactivamente.

## Repositorio - Servidor

El servidor expone una interfaz a través de un REST API que permite al cliente de Got, enviar los comandos y
los datos asociados. El servidor estará desarrollado en el lenguaje y tecnología de preferencia del equipo de
trabajo.

El servidor utiliza MySQL para el almacenamiento de los datos. El equipo de trabajo es responsable de diseñar
una base de datos relacional que se ajuste a las necesidades de Got. Se recomienda investigar la forma en la
que SVN u otros manejadores de versiones cliente/servidor almacenan los datos.

La primera vez que se hace el commit de un archivo nuevo, el contenido de dicho archivo es guardado en la
base de datos. Commits posteriores del mismo archivo, únicamente guardan la diferencia entre el commit
previo y el actual (investigar el comando diff de Linux) junto con un checksum del archivo. Los datos se
guardan comprimidos mediante Huffman codes.