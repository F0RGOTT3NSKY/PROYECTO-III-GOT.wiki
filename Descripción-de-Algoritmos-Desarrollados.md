## Algoritmo de Huffman ##

El algoritmo de Huffman es un algoritmo de compresión usado para reducir el tamaño de un archivo.Para hacer esto busca identifica todos los caracteres y la frecuencia de cada uno, luego crea un árbol binario en base a la frecuencia de cada carácter, empezando por el que tenga menor frecuencia, Por ultimo devuelve un binario en base a las hojas del árbol .
En este proyecto el algoritmo de Huffman se usa para comprimir los datos de los archivos antes de ser enviados al repositorio. Esto para que sea más fácil de enviar por el tamaño del archivo y para que sea más fácil de almacenar en la base de datos ya que sera un solo código binario.

## MD5 ##

El MD5  es un algoritmo hash que se usa para codificar y encriptar una archivo, esto se hace para asegurarse que este no sea modificado. Para poder hacer esto se crea un código exadecimal de 32 caracteres en base a la información del archivo, cualquier cambio que se realice al archivo devolverá un código completamente diferente, por lo cual si se llega a alterar el archivo este tendrá un código que no coincidirá con el código original. 
En este proyecto se uso para comprobar que la información que se enviara fuera la misma que se recibiera al ser enviado por el API. Ademas sirve para comprobar que la información no se vio alterada por la decodificacion. 
