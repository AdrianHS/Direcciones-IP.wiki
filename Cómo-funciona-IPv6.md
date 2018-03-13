Protocolo de internet que surgió con el fin de luchar contra las limitaciones de IPv4, como su falta de direcciones que se hará evidente con el tiempo. Un proyecto creado por IETF (Internet Engineering Task Force).
<img src="https://github.com/AdrianHS/Direcciones-IP/blob/master/Imagenes/IPv6.jpg" height="200" width="100%">


## ¿Cómo funciona?

Este tipo de direccionamiento no trajo grandes mejoras al IPv4, pero trajo con sigo prácticamente un espacio de direcciones infinito al utilizar 128 bits, es decir este protocolo cuenta con 340.282.366.920.938.463.463.374.607.431.768.211.456 direcciones. El IPv6 se representa de la siguiente manera x : x : x : x : x : x : x : x, en donde cada una de las x, representa  16 bits, por lo tanto las direcciones IPv6 van desde 0000:0000:0000:0000:0000:0000:0000:0000 a f f f f : f f f f : f f f f : f f f f : f f f f : f f f f : f f f f : f f f f. Pero además de este formato existen 2 posibles abreviaciones que se pueden hacer como por ejemplo:
* Eliminar los ceros a la izquierda, por ejemplo, la dirección 2765:0000:0032:0000:0005:0300:300c:326b se puede escribir como 2765:0:32:0:5:300:300c:326b.
* Se puede usar el signo “::” en lugar una serie de 0, por ejemplo, la dirección 4306:f:0:0:0:0:0:3c3 se puede escribir de la siguiente manera; 4306:f::3c3

El IPv6 se divide en 3 categorías.La dirección de difusión simple es cuando cada dispositivo tiene una dirección única, tienen como prefijo fe80::/10, y son para uso local. La direccion de difusion indiferente son un conjunto de interfaces, que pueden o no estar ubicadas en lugares diferentes pero comparten la misma dirección, cuando un paquete es enviado solo el miembro más cercano al grupo lo recibe. La dirección de difusión múltiple, esta es un conjunto de interfaces ubicadas en distintos lugares, utiliza el prefijo ff, cuando se envía un paquete, cada miembro del grupo recibe una copia de este.

## Ejemplos

~~~
2607 : f0d0 : 4545 : 0463 : 7200 : f8ff : fe21 : 67cf 
6564: 6: 23: f0ff: f532:5:21:f4
3::f432
~~~
## Ventajas
1. Gran cantidad de direcciones, así poder abastecer a todos los dispositivos de IoT
2. Eliminación de la NAT
3. Mejor comunicación entre dispositivos de punto a punto
4. Se siguen utilizando las capas de transporte TCP, UDP.
5. Configuración IP más sencilla

## Desventajas
1. El cambio de IPv4 a IPv6 puede ser algo costoso para los proveedores.
2. La asignación de direcciones aún esta en sus primeras etapas. 
3. La filtración de paquetes en IPv6 
* [Anterior](https://github.com/AdrianHS/Direcciones-IP/wiki/C%C3%B3mo-funciona-IPv4) <--------> [Siguiente](https://github.com/AdrianHS/Direcciones-IP/wiki/Ejemplo-de-IPv4-y-IPv6)