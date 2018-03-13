# Breve descripción

IPv4 o Internet Protocol version 4, constituye la primera versión del protocolo que es implementada de manera extensiva para las interconexiones de redes del Internet.

<img src="https://github.com/AdrianHS/Direcciones-IP/blob/master/Imagenes/ipv4.jpeg" height="250" width="290">

# Cómo funciona IPv4

Una dirección IPv4 consiste en un número de 32 bits separados en 4 octetos, normalmente en notación decimal y separados por dos puntos. Cada octeto puede tomar 256 valores diferentes, lo que da un total de 2<sup>32</sup> combinaciones posibles, y es por eso que existe una limitante en cuanto a la cantidad de IPv4 que pueden existir, 4.3 millones de direcciones aproximadamente. Pero, muchas de estas direcciones ya están reservadas para propósitos especiales, como redes privadas o Multicast, esto reduce el número de IPv4 que se pueden utilizar y es otra de las causas que impulso a la creación del IPv6.

El esquema CIDR permite la subdivisión de redes y permite sub-asignar direcciones IP. Esto para lograr encaminamiento o routing, que es codificar información acerca de donde se ubica el dispositivo dentro de una red. Esto implica que una dirección asignada a una parte de la red no funcionaría en otra parte. 

Las IPv4 que se utilizan en redes privadas no se pueden comunicar directamente con redes públicas, pero si comunicarse a través de la NAT (Network Address Translation). Además del rango de IPs entre 127.0.0.0 al 127.255.255.255 o 127.0.0.0/8 en la notación CIDR, están reservadas para los localhost, direcciones que no deben aparecer en ninguna red, ni pública ni privada, cualquier paquete que se envié en este rango regresara a la misma máquina.


# Ejemplos

<img src="https://github.com/AdrianHS/Direcciones-IP/blob/master/Imagenes/ipv4-2.png" height="250" width="350">

~~~
201.161.1.226                            Decimal con puntos
255.0.0.0/8                              Clase A con CIDR
255.255.0.0/16                           Clase B con CIDR
255.255.255.0/24                         Clase C con CIDR
10101100.00010000.11111110.00000001      Binario con puntos
~~~

# Ventajas

* Direcciones mas cortas que la IPv6.
* Configuración manual.
* En estos momentos es la mas utilizada.
* Formato de cabecera mas grande.

# Desventajas

* La cantidad de direcciones que se agota cada vez más.
* No posee seguridad.
* Limita el crecimiento del Internet.


***

* [Anterior](https://github.com/AdrianHS/Direcciones-IP/wiki/Presentaci%C3%B3n-del-grupo) <--------> [Siguiente](https://github.com/AdrianHS/Direcciones-IP/wiki/IPv6)