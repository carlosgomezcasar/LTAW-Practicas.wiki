# HOME CHAT SERVER - DOCUMENTACIÓN

![captura del chat](https://github.com/carlosgomezcasar/LTAW-Practicas/blob/main/P4/capturachat.png)
***


## ÍNDICE

* [Introducción](https://github.com/carlosgomezcasar/LTAW-Practicas/wiki/WIKI-%E2%80%90-PR%C3%81CTICA-3#introducción)
* [Manual de Usuario](https://github.com/carlosgomezcasar/LTAW-Practicas/wiki/WIKI-%E2%80%90-PR%C3%81CTICA-3#manual-de-usuario)
* [Funcionamiento](https://github.com/carlosgomezcasar/LTAW-Practicas/wiki/WIKI-%E2%80%90-PR%C3%81CTICA-3#funcionamiento)
* [Mejoras](https://github.com/carlosgomezcasar/LTAW-Practicas/wiki/WIKI-%E2%80%90-PR%C3%81CTICA-3#mejoras)


## INTRODUCCIÓN

Esta práctica implementada mediante _electron_ consiste en convertir el servidor de chat de la práctica 3 en una aplicación nativa. La idea será que personas sin muchos conocimientos puedan descargarse esta app para sus plataformas, ejecutarla y ya tendrán el chat disponible para conectarse desde los dispositivos de su red privada: móviles, portátiles, tablets... y chatear entre ellos en su casa.


## MANUAL DE USUARIO

Para poner en marcha la aplicación, deberás seguir los siguientes pasos:

1.  Instalar Node.js en el ordenador
2.  Descargar la carpeta [P4](https://github.com/jvelles/LTAW-Practicas/tree/main/P4) del repositorio
3.  Abrir un terminal en la carpeta descargada y ejecutar los siguientes comandos:

* `npm install`
* `npm i express`
* `npm i http`
* `npm i socket.io`
* `npm i electron`
* `npm i qrcode`

4. Iniciar la aplicación ejecutando en un terminal en la carpeta descargada `npm start`.

Esto abrirá directamente la aplicación de Electron. Para acceder al chat como usuario, basta con hacer click sobre la dirección IP mostrada, o bien copiarla y pegarla en cualquier navegador.

MEJORA: Otra forma de acceder, es escaneando el código QR.


## FUNCIONAMIENTO

VÍDEO DEMOSTRATIVO:
![Vídeo demostrativo](https://github.com/carlosgomezcasar/LTAW-Practicas/blob/main/P4/videodemostrativo.gif)



## MEJORAS

* Acceso al chat mediante el escaneo de un código QR.


***

![licencia](https://github.com/carlosgomezcasar/LTAW-Practicas/blob/main/P0/wiki/licencia.png?raw=true)