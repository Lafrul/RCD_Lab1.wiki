# Laboratorio #1 Redes y Comunicación de datos
## 1. Introducción
Aunque hoy en día acceder a un sitio web puede ser tan cotidiano para muchos, no todas las personas conocen todos los procesos y protocolos que hay detrás. Sin embargo, aun sin saber el trasfondo, los servicios de streaming se han vuelto esenciales para muchas familias. Por eso, para el desarrollo de este desafío Fernando Pérez solicitó encontrar una solución para que tanto él, como sus familiares pudieran acceder acceder al sitio web de Disney+ (Disneyplus.com) desde cada una de sus casas. A partir de este planteamiento se puede afirmar que el objetivo principal de este laboratorio no solo es llegar a una solución satisfactoria al problema sino también, poder poner en práctica lo visto en clase y observar como toda la teoría se aplica en la vida real. Sin embargo, esto es posible gracias a la herramienta de Cisco Packet Tracer, la cual permite explorar todas las capas de red del modelo ISO y sus respectivos componentes. En este informe se muestra el procedimiento detallado que se llevó a cabo para cumplir con el objetivo y así mismo, se pueden ver el análisis y conclusiones tanto de aspectos técnicos del desafío, como del trabajo en equipo.

## 2. Montaje
### 2.1 Cisco Packet Tracer
### 2.2 Elementos de red
diferencia entre router y modem (por que se necesita el modem?)
### 2.3 Tipos de red
### 2.4 Tipologías de red
## 3. Configuración
### 3.1 Configuración router inalámbrico
En primer lugar, se configuraron los routers inalámbricos para darles un nombre, una contraseña y asignarles unas direcciones IP. Para esto, se empezó accediendo a la pestaña de configuración de cada uno de los routers para modificar su respectivo _display name_ a Wireless Router1 y Wireless Router2. Después, en la sección de interfaz inalámbrica, se le asigno un nombre a cada una de las redes (SSID) y se seleccionó la autenticación WPA2-PSK para configurar un contraseña. WPA2-PSK significa Acceso Protegido Wifi 2 - Clave Precompartida y es un mecanismo necesario para encriptar los mensajes que se envían a través de la red, debido a que la ondas electromagnéticas pueden ser muy fáciles de interceptar. La autenticación WPA2 utiliza el AES (Estándar de cifrado avanzado), el cual cifra mensajes en bloques de 128 bits y utiliza claves de 128, 192, o 256 bits para encriptar las señales. Además, aunque para la WPA2 existe un modo empresarial (EAP) y otro personal (PSK), el PSK es el más utilizado a nivel doméstico, ya que utiliza una misma contraseña para que todos los usuarios se puedan conectar a la red Wifi. [1][2][3]

Consecuentemente, en la pestaña GUI se activó el servidor DHCP (Protocolo de configuración dinámica de host) y se le asignó el DNS estático del servidor de Disneyplus.com a cada uno de los routers inalámbricos. Debido a que para este diseño se trabajó con el protocolo TCP/IP y el modelo OSI, fue necesario que cada elemento de red tuviera su propia dirección IP única, una máscara de subred y una puerta de enlace predeterminada. En una red, DHCP permite que estas tres direcciones sean asignadas automáticamente, lo cual es más eficiente y evita que se repitan las direcciones IP, ya que este protocolo consta de un grupo de IPs disponibles que va asignando a los elementos cuando es necesario [4]. El resultado de la configuración de los routers inalámbricos fue el siguiente: 

### 3.2 Configuración computadores, laptops y celulares
### 3.3 Configuración servidores
web y DNS
## 4. Verificación y simulación
## 5. Resultados y análisis
## 6. Conclusiones
desafios y trabajo en equipo
## 7. Referencias
[1] “Packet Tracer – Create a Simple Network Using Packet Tracer”. Accedido el 17 de agosto de 2024. [En línea]. Disponible: https://community.cisco.com/t5/switching/packet-tracer-help-what-am-i-missing-new-to-packet-tracer/td-p/3230890?attachment-id=173542

[2] “¿Qué es WEP, WPA, WPA2 y WPA3 y cuáles son sus diferencias?” Accedido el 18 de agosto de 2024. [En línea]. Disponible: https://latam.kaspersky.com/resource-center/definitions/wep-vs-wpa

[3] National Institute of Standards and Technology, “FIPS 197, Advanced Encryption Standard (Aes)”, noviembre de 2001. Accedido el 18 de agosto de 2024. [En línea]. Disponible: https://doi.org/10.6028/NIST.FIPS.197

[4] “Protocolo de configuración dinámica de host (DHCP)”. Microsoft Learn: Build skills that open doors in your career. Accedido el 18 de agosto de 2024. [En línea]. Disponible: https://learn.microsoft.com/es-es/windows-server/networking/technologies/dhcp/dhcp-top