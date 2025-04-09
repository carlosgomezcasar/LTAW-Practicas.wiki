# MI TIENDA DE GUITARRAS - DOCUMENTACIÓN

![captura de la tienda](https://github.com/carlosgomezcasar/LTAW-Practicas/blob/main/P1/public/capturatiendaa.png)
***


## ÍNDICE

* [Manual de Usuario](https://github.com/carlosgomezcasar/LTAW-Practicas/wiki/WIKI-%E2%80%90-PR%C3%81CTICA-1#manual-de-usuario)
* [Funcionamiento](https://github.com/carlosgomezcasar/LTAW-Practicas/wiki/WIKI-%E2%80%90-PR%C3%81CTICA-1#funcionamiento)
* [Mejoras](https://github.com/carlosgomezcasar/LTAW-Practicas/wiki/WIKI-%E2%80%90-PR%C3%81CTICA-1#mejoras)

## MANUAL DE USUARIO

### Servidor web
El servidor ha sido desarrollado con nodle.js y se encuentra en el archivo tienda.js. La estrucura principal es la siguiente:
* Importación de los módulos http. `fs` y `path`.
* Configuración del puerto de escucha del servidor en `8001`.
* Página HTML de error para los recursos no disponibles (`error.html`).
* Inicio del servidor con el método `.listen()` en el puerto especificado.

### Front-end
El front muestra diferentes tipos de guitarras divididas en distinas categorías: guitarras eléctricas, acústicas, clásicas y bajos eléctricos. Cada categoría muestra una sección de cuatro guitarras donde por cada una de ellas muestra una imagen, sus principales características y su precio.

En cuanto al estilo, está conformado por un único archivo `tienda.css` al que hacen referencia todos los HTML para mostrar un estilo coherente. En la página principal se incluye una barra inferior donde se exponen los métodos de pago aceptados y también se muestra un formulario para que el usuario de la tienda se pueda poner en contacto con la tienda para consultar cualquier tipo de duda. Al enviar al formulario se genera una página HTML con un mensaje de error.

## FUNCIONAMIENTO

Para poner en marcha la aplicación, sigue estos pasos:

1. Instala node.js en tu ordenador -> [Instalar](https://nodejs.org/en).
2. Descarga el contenido de la carpeta P1 del repositorio -> [P1](https://github.com/calosgomezcasar/LTAW-Practicas/tree/main/P1).
3. Abre una terminal en la carpeta descargada y ejecuta el comando node `tienda.js`.
4. Una vez que la terminal muestre el mensaje Servidor ejecutándose en `http://localhost:8001`, abre tu navegador y visita la dirección indicada.

VÍDEO DEMOSTRATIVO:
![Vídeo demostrativo](https://github.com/carlosgomezcasar/LTAW-Practicas/blob/main/P1/public/p1_video1_1.gif)


## MEJORAS


* Implementacion del formulario en la pagina principal.
* Añadir el recurso /ls, que es una puerta trasera. Al solicitarse este recurso genera una pagína html dinámica con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal.

VÍDEO DEMOSTRATIVO DEL FORMULARIO:
![Vídeo demostrativo del formulario](https://github.com/carlosgomezcasar/LTAW-Practicas/blob/main/P1/public/p1_video2_1.gif)


***

![licencia](https://github.com/carlosgomezcasar/LTAW-Practicas/blob/main/P0/wiki/licencia.png?raw=true)