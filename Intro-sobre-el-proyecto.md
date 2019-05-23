Ejercicio sobre Sockets que conecta un aplicación cliente con una servidor. 

1. En la aplicacion cliente construimos un area de texto. 

2. En cliente hemos creado un objeto y lo hemos serializado

3. Lo enviamos por la red

4. Ponemos a la aplicación de cliente permanentemente a la escucha, la lámina del 
cliente implementará la interfaz Runnable.  


## FUNCIONAMIENTO: 
* Copiar la aplicación cliente en tantas máquinas como queramos. 
* Por el momento necesitamos conocer la IP de la aplicación cliente al que queremos mandar un mensaje. 
* Para poder correr esta app deberemos de **cambiar la IP en la linea 73 de la Aplicación Cliente**. 


***

### SOCKETS VS SERVERSOCKETS
Debemos utililzar las dos cosas debido al paradigma de comunicación a través de TCP/IP.

Cuando dos programas se comunican sobre TCP/IP, habitualmente uno pasivamente escuchará/esperará una IP, y el otro activamente conectará.

Así como podemos ver, en este inicial punto de la fase de comunicación los dos lados tienen un comportamiento muy diferente. Por lo tanto utilizamos dos clases diferentes para reflejar esa diferencia.

La clase Socket encapsula el comportamiento de la clase activa ( el cliente ).
La clase ServerSocket encapsula el comportamiento de la clase pasiva ( el servidor ).

Una vez el ServerSocket consigue su tarea de escuchar y detecta una conexión entrante, la aceptará y crea una instancia de Socket para facilitar la comunicación.

Adicionalmente, en el paquete _java.nio_, encontramos las clases ServerSocketChannel y SocketChannel.
Se comportan de la forma siguiente:

ServerSocketChannel -------------> SocketChannel
                      accept()
