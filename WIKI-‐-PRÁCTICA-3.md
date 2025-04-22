# CHAT APP - DOCUMENTACIÓN

![captura del chat](https://github.com/carlosgomezcasar/LTAW-Practicas/blob/main/P3/capturachat.png)
***


## ÍNDICE

* [Introducción](https://github.com/carlosgomezcasar/LTAW-Practicas/wiki/WIKI-%E2%80%90-PR%C3%81CTICA-3#introducción)
* [Manual de Usuario](https://github.com/carlosgomezcasar/LTAW-Practicas/wiki/WIKI-%E2%80%90-PR%C3%81CTICA-3#manual-de-usuario)
* [Funcionamiento](https://github.com/carlosgomezcasar/LTAW-Practicas/wiki/WIKI-%E2%80%90-PR%C3%81CTICA-3#funcionamiento)
* [Mejoras](https://github.com/carlosgomezcasar/LTAW-Practicas/wiki/WIKI-%E2%80%90-PR%C3%81CTICA-3#mejoras)


## INTRODUCCIÓN

Se trata de una aplicación Web de Chat, en el que múltiples usuarios puedan hablar entre sí a través del Navegador. La aplicación consiste en un programa servidor hecho en nodejs, al que se conectan los clientes desde los navegadores. Para el intercambio de datos entre los clientes y el servidor se utiliza la biblioteca socket.io. Además, la aplicación web se desarrolla utilizando el paquete express de Node.


## MANUAL DE USUARIO

Para poner en marcha la aplicación, deberás seguir los siguientes pasos:

1.  Instalar Node.js en el ordenador
2.  Descargar la carpeta [P3](https://github.com/jvelles/LTAW-Practicas/tree/main/P3) del repositorio
3.  Abrir un terminal en la carpeta descargada y ejecutar los siguientes comandos:

* `npm install`
* `npm i express`
* `npm i http`
* `npm i socket.io`

4. Iniciar el servidor ejecutando node server.js
5. Abrir un navegador y acceder a `http://localhost:8081`


## FUNCIONAMIENTO

VÍDEO DEMOSTRATIVO:
![Vídeo demostrativo](https://github.com/carlosgomezcasar/LTAW-Practicas/blob/main/P3/p3_video.gif)


### Back-end
**SERVIDOR WEB:**

El servidor utiliza Node.js y la biblioteca socket.io para el intercambio de datos en tiempo real entre los clientes y el servidor. El servidor está configurado para escuchar en el puerto 8081. Las dependencias necesarias incluyen socket.io, http y express.
El servidor ofrece funcionalidades especiales accesibles a través de comandos que comienzan con /:

* `/help:` Muestra una lista de todos los comandos soportados
* `/list:` Devuelve el número de usuarios conectados
* `/hello:` Envía un saludo desde el servidor
* `/date:` Muestra la fecha actual
* `/hour:` Muestra la hora actual

Los mensajes que no comienzan con / se envían a todos los usuarios conectados.


**CLIENTE:** 

En el lado del cliente, se manejan las interacciones del usuario y los mensajes. Las principales variables incluyen username para el nombre de usuario y msg_entry para gestionar los mensajes ingresados. Al enviar un mensaje, este se muestra en pantalla y luego se limpia el campo de entrada permitiendo al usuario escribir el siguiente mensaje.

A modo de mejora se implementa una función de audio que reproduce un sonido cada vez que se envía un mensaje. 

### Front-end
En cuanto al front, encontramos un panel lateral donde se muestra una lista con los usuarios conectados, el resto de la pantalla está destinado al chat. Se ha utilizado _HTML_ y _CSS_ para estructurar la página web.


## MEJORAS

* Sonido de notificación al recibir mensajes
* Permitir que los usuarios tengan nicknames
* Mostrar los usuarios que están conectados
* Mensaje de desconexión de los usuariors
* Scroll automático para ver los mensajes más recientes


***

![licencia](https://github.com/carlosgomezcasar/LTAW-Practicas/blob/main/P0/wiki/licencia.png?raw=true)