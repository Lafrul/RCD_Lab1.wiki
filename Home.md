# Laboratorio #1 Redes y Comunicación de datos
## 1. Introducción
Aunque hoy en día acceder a un sitio web puede ser tan cotidiano para muchos, no todas las personas conocen todos los procesos y protocolos que hay detrás. Sin embargo, aun sin saber el trasfondo, los servicios de streaming se han vuelto esenciales para muchas familias. Por eso, para el desarrollo de este desafío Fernando Pérez solicitó encontrar una solución para que tanto él, como sus familiares pudieran acceder acceder al sitio web de Disney+ (disneyplus.com) desde cada una de sus casas. A partir de este planteamiento se puede afirmar que el objetivo principal de este laboratorio no solo es llegar a una solución satisfactoria al problema sino también, poder poner en práctica lo visto en clase y observar como toda la teoría se aplica en la vida real. Sin embargo, esto es posible gracias a la herramienta de Cisco Packet Tracer, la cual permite explorar todas las capas de red del modelo ISO y sus respectivos componentes. En este informe se muestra el procedimiento detallado que se llevó a cabo para cumplir con el objetivo y así mismo, se pueden ver el análisis y conclusiones tanto de aspectos técnicos del desafío, como del trabajo en equipo.

## 2. Montaje
### 2.1 Cisco Packet Tracer
En este laboratorio se va a usar el programa Cisco Packet Tracer, el cual ayudará a simular la red que se desea hacer sin necesidad de tener un equipo físico, además de ser una herramienta útil y conveniente, ya que con esta se tiene disponibilidad de varios tipos de dispositivos a los cuales puede ser difícil acceder de manera física ya sea por el costo, tiempo o cualquier otro factor. El uso de esta herramienta también facilitará el tiempo en configuración de los dispositivos, y la obtención y análisis de datos de manera mas rápida y eficaz.

### 2.2 Elementos de red
Los elementos que se usaron para poder desarrollar la red son dos routers inalámbricos y dos _cable modem_ para las redes WLAN de la casa, aparte de los dispositivos que se conectan a la red que son entre celulares, computadores de mesa y laptops. Ahora, para la parte del proveedor de servicio de streaming Disneyplus, se usó un Servidor y para conectar las tres redes se usó una nube (PT-Cloud) que en este caso simularía la red de internet. [1]

Ahora, ¿Por que se utilizó un router inalámbrico y un _cable modem_? y ¿Cuál es la diferencia entre estos dos? El router se utilizó para como tal crear la red WLAN, y el _cable modem_ se utilizó para dar la conexión entre el router inalámbrico y la red de internet, es decir para poder formar o acceder a la red WAN [2]. Entonces, en resumidas cuentas, la función del router es la de crear una red entre los equipos, mientras que la función del _cable modem_ es conectar esa red a internet.

Los laptops y celulares se conectaron de manera inalámbrica al router, lo cuál se explicará posteriormente en esta wiki, en cuanto al desktop, este se conecta por medio de un cable de cobre directo desde el puerto de _FastetEhernet _a cualquiera de los puertos de Gigaethernet disponible del router. Para conectar el router con el _cable modem_ se usó un cable de cobre directo que se conectó en el puerto de internet en el router, y al puerto 1 de _cable modem_, aunque tambien se puede conectar estos dos dispositivos por cable UTP o también llamado cable trenzado. 

Ahora, para conectar los _cable modem_ con la nube primero que todo, se tuvo que agregar un puerto más a la nube, ya que se estaban conectando dos redes WLAN a la nube, como se podrá ver explicado en la sección 3.3 Configuración PT-Cloud. Después de agregar el puerto, procedimos a conectar cada _cable modem_ a la nube, con un cable coaxial conectando el cable al _cable modem_ en su único puerto coaxial y a la nube en alguno de los puertos coaxiales disponibles. Finalmente, para conectar el servidor con la nube lo se hizo por medio de un cable de cobre directo, el cual se conectó en el puerto de _FastEthernet_ del servidor y el otro extremo al puerto _FastEthernet_ de la nube.

### 2.3 Tipos de red

Los tipos de red que se aplicaron en este laboratorio fueron dos redes WLAN, que son respectivamente Casa del hijo de Fernando Pérez, y Casa de Fernando Pérez, esposa e hija, y una red LAN que es la del servidor de Disneyplus, también cabe recalcar que en la red de Casa del hijo de Fernando Pérez, no todos los dispositivos están conectados de manera inalámbrica, de hecho el computador de mesa es el único conectado por medio de cable ethernet, siendo ese el único dispositivo en esa red conectado de manera LAN aparte del servidor. Además, las redes de cada una de las casas funcionan como una red SOHO (Small Office Home Office).

![image](https://github.com/user-attachments/assets/40238651-bc82-4f17-8056-0a2c4f344b05)

_Figura 1. Tipología de red_

### 2.4 Tipologías de red

La topología de red que se usó es la topología de estrella, tanto para las redes WLAN, como para la red WAN, tomando como centro, en las redes WLAN, el router inalámbrico de cada casa, y en la red WAN, la nube.

## 3. Configuración
### 3.1 Configuración router inalámbrico
En primer lugar, se configuraron los routers inalámbricos para darles un nombre, una contraseña y asignarles unas direcciones IP. Para esto, se empezó accediendo a la pestaña de configuración de cada uno de los routers para modificar su respectivo _display name_ a Wireless Router1 y Wireless Router2. Después, en la sección de interfaz inalámbrica, se le asigno un nombre a cada una de las redes (SSID) y se seleccionó la autenticación WPA2-PSK en la pestaña wireless para configurar un contraseña. WPA2-PSK significa Acceso Protegido Wifi 2 - Clave Precompartida y es un mecanismo necesario para encriptar los mensajes que se envían a través de la red, debido a que la ondas electromagnéticas pueden ser muy fáciles de interceptar. La autenticación WPA2 utiliza el AES (Estándar de cifrado avanzado), el cual cifra mensajes en bloques de 128 bits y utiliza claves de 128, 192, o 256 bits para encriptar las señales. Además, aunque para la WPA2 existe un modo empresarial (EAP) y otro personal (PSK), el PSK es el más utilizado a nivel doméstico, ya que utiliza una misma contraseña para que todos los usuarios se puedan conectar a la red Wifi. [2][3][4]

Consecuentemente, en la pestaña GUI se activó el servidor DHCP (Protocolo de configuración dinámica de host) y se le asignó el DNS estático del servidor de disneyplus.com a cada uno de los routers inalámbricos. Debido a que para este diseño se trabajó con el protocolo TCP/IP y el modelo OSI, fue necesario que cada elemento de red tuviera su propia dirección IP única, una máscara de subred y una puerta de enlace predeterminada. En una red, DHCP permite que estas tres direcciones sean asignadas automáticamente, lo cual es más eficiente y evita que se repitan las direcciones IP, ya que este protocolo consta de un grupo de direcciones IP disponibles que va asignando a los elementos cuando es necesario [5]. El resultado de la configuración de los routers inalámbricos fue el siguiente: 

![image](https://github.com/user-attachments/assets/035e5de5-ecea-455d-b307-533dffe5fea1)

_Figura 2. Configuración routers inalámbricos_

### 3.2 Configuración computadores, laptops y celulares
Para configurar los computadores, laptops y celulares se comenzó por cambiar los nombres de cada uno de los dispositivos, y después, se conectaron a la red y se les asignaron direcciones IP. Primero que todo, para conectar los computadores por cable a sus respectivos routers inalámbricos, simplemente se activó el DHCP para que automáticamente se le asignara su dirección IP, una máscara de subred, una puerta de enlace predeterminada y la dirección de servidor DNS. Vale la pena aclarar que, debido a que el DNS estático del servidor de disneyplus.com se asignó en los routers inalámbricos, al utilizar DHCP, esta misma dirección se asigna en cada uno de los nodos finales. En el caso de las laptops, para conectarlas inalámbricamente primero fue necesario ponerle el módulo WPC300N. Con el módulo puesto y el dispositivo encendido, en la ventana _PC Wireless_ de la pestaña de escritorio, cada laptop se conectó a la red de la casa respectiva seleccionando esta misma e ingresando la clave. A las laptops, nuevamente se les activó el DHCP en configuración para la asignación de las direcciones IP. Por último, para configurar los celulares, también se activo el DHCP de la misma manera, y en la sección _Wireless0_ de configuración, se seleccionó la autenticación WPA2-PSK y se ingreso tanto el nombre de la red como la contraseña para conectarlos a la red inalámbrica. [2]

![image](https://github.com/user-attachments/assets/ba655ff8-2b20-44a3-b222-952e8ef300c6)

_Figura 3. Configuración computadores, laptops y celulares_

### 3.3 Configuración PT-Cloud
Para el desarrollo de este desafío se utilizó un PT-Cloud para simular el Internet, así que la primera configuración que se le hizo fue cambiar su nombre a Internet. Después, debido a que se crearon dos redes LAN conectadas a la nube con cable coaxial y un servidor conectado con cable de cobre, se le añadió un módulo PT-CLOUD-NM-1CX para que hubieran los puertos indicados para esto. Posteriormente, en la pestaña _config_ se configuró el puerto al cual se conecto el servidor (Ethernet6) para que funcionara con cable. Finalmente, en la sección _Cable_ se declaró que las señales se iban a mover entre los puertos Coaxial7 y Ethernet6, y entre los puertos Coaxial8 y Ethernet6 para que la información pudiera pasar de un lado a otro. [1]

### 3.4 Configuración servidor
La configuración del servidor fue una parte fundamental para que existiera el sitio de disneyplus.com y se pudiera acceder desde todos los dispositivos en la casa de Fernando y en la casa de su hijo. Para que esto fuera posible, primero se configuró y añadió un DHCP en la pestaña de servicios con las siguientes características: 

![image](https://github.com/user-attachments/assets/301e8ea8-0516-4a73-8b3c-614fbc6b5a58) [1]

_Figura 4. Configuración DHCP del servidor_

Por otra parte, también se encendió el servicio DNS y se añadió uno nuevo. Para esto, se le asignó el nombre disneyplus.com y la dirección 192.168.200.200, es decir la misma dirección de servidor DNS que anteriormente se había ingresado en los demas elementos de red. El servicio de nombres de dominio o DNS, como se ha venido mencionando a lo largo de todo este informe, es un traductor que convierte los nombres de los sitios web que están hechos para que los humanos los entiendan fácilmente (como disneyplus.com) en direcciones IP que puedan leer las maquinas (como 192.168.200.200) [1][6]. 

Consecuentemente, se encendieron los servicios HTTP y HTTPS en la sección _HTTP_. En el mismo lugar, se editó archivo index.html para que, al abrir el sitio disneyplus.com desde alguno de los computadores o celulares, se pudiera ver una interfaz básica relacionada con el servicio de streaming. A continuación se puede observar el html utilizado. [7]

![image](https://github.com/user-attachments/assets/8e89d7d9-ec6a-4353-9a74-0a89717fc320)

_Figura 5. index.html del sitio web disneyplus.com_

Luego, en la pestaña _Config_ se configuraron los ajustes globales para que la puerta de enlace predeterminada y el número de servidor DNS fueran estáticos, es decir que se pudieran ingresar manualmente. Tanto a la puerta de enlace con al DNS se les asigno la misma IP 192.168.200.200. Finalmente, en la misma pestaña se configuró el puerto _FastEthernet0_ en donde se le asignó la dirección IPv4 192.168.200.200 y la máscara de subred 255.255.255.0. [1]

## 4. Verificación y simulación
Para verificar las conexiones y la comunicación de datos entre dos elementos, se utilizaron dos metodologías. La primera fue ingresar al _Command Prompt_ en el escritorio de alguno de los nodos finales y utilizar el comando _ping_ con la dirección IP de otro de los nodos finales. Por ejemplo, desde el _Command Prompt_ del computador PCHijo escribir "ping 192.168.200.200". Si no hay ningún problema con la comunicación de datos las perdidas serían del 0% el la respuesta sería la siguiente:

![image](https://github.com/user-attachments/assets/1d4302cd-e32c-41d9-aa82-32f38279e878)

_Figura 6. Ping al servidor desde PCHijo_

La segunda metodología fue hacer uso de las PDUs simples. Con esta función de Cisco Packet Tracer, el usuario puede hacer click en el dibujo de un sobre y después seleccionar dos dispositivos de la red. Esto hace que el programa envíe un paquete de un nodo a otro y al finalizar muestra el procedimiento y si este fue exitoso o no.

En el modelo OSI, a medida que un mensaje avanza en la red, este también esta avanzando a través de las 7 capas: física, enlace de datos, red, transporte, sesión, presentación y aplicación. En cada capa, se crean grupos de datos que tienen información importante tanto de la capa actual, como de la anterior para que puedan pasar a la siguiente. Estos paquetes de información son denominados Unidad de datos de protocolo o PDU y son lo que le permite a las capas comunicarse entre sí. Como se explicó anteriormente, para el desarrollo de este laboratorio se usaron PDUs simples para enviar información de un nodo a otro y verificar su conectividad, sin embargo, Cisco Packet Tracer también cuenta con PDUs complejos y con el modo de simulación, lo cual muestra información más detallada acerca de como se mueven los datos en la red. En modo simulación, el programa hace que datos empiecen a circular por la red en un tiempo que el usuario puede controlar y a medida que los datos me mueven el programa va mostrando los PDUs como se puede ver en la siguiente imagen. [8][9]

![image](https://github.com/user-attachments/assets/063eede7-1954-4060-a990-14b621905181)

_Figura 7. Simulación en Cisco Packet tracer_

Como se puede observar en la imagen, la simulación muestra el momento de la PDU, el dispositivo anterior y el actual, y el tipo de protocolo, pero también, al dar click en uno de las PDUs se muestran las capas en las que se esta moviendo la información que entra al dispositivo actual y la información que sale del dispositivo. Además, se puede dar click a cada una de las capas activas y observar los procesos exactos que están ocurriendo en la capa como se ve a continuación.

![image](https://github.com/user-attachments/assets/7199cbc0-addf-4a9a-8797-790cf4e9fbbc)

_Figura 8. Información de la PDU en SmartphoneEsposa_

Debido a que este procedimiento se puede hacer para cada uno de los elementos de red, facilitó el cumplimiento del objetivo de este desafío, ya que nos permitió explorar todos los protocolos y servicios que ocurren en cada capa del modelo OSI y observar en que momento es que la información pasa por cada una de ellas.

## 5. Resultados y análisis
Como se dijo anteriormente, efectivamente los dispositivos pudieron acceder al servidor y se logró exitosamente conectar todas las redes WLAN y LAN entre sí a través del internet para formar una red WAN. Al mismo tiempo, al enviar una PDU entre dispositivos, también se pudo ver que está llegando la PDU al dispositivo correcto y el paquete llega hasta la 7 capa como se dijo anteriormente. A continuación se muestra como una PDU se envió desde el dispositivo LaptopHijo en la red WLAN "Casa del hijo de Fernando Pérez", hasta el servido de dineyplus.

![image](https://github.com/user-attachments/assets/3ac45d8f-41b8-436e-8665-308a054ad1eb)

_Figura 9. Inicio PDU de LaptopHijo al servidor Disneyplus.com_

![image](https://github.com/user-attachments/assets/7198ec4d-c5b8-45ba-860f-7c9ea7eeee32)

_Figura 10. Fin PDU de LaptopHijo al servidor Disneyplus.com_

Como se pudo observar el PDU primero es entregado hasta el router inalámbrico de la casa, el cual va a enviar el PDU a todos los dispositivos de la red y también al cable modem. Como se puede apreciar en la _Figura 10_ el paquete que se envió a los dispositivos dentro de la red es rechazado ya que no es el lugar de destino y este paquete solo alcanza a llegar hasta la capa 2 en ambos dispositivos como se puede apreciar en la _Figura 11.

![image](https://github.com/user-attachments/assets/9bf77d82-89fb-4c4b-bf35-53bb185428b3)

_Figura 11. Capa dispositivos en la red_

Una vez que el paquete llega al cable modem el cable modem direcciona el paquete a la nube nombrada en este proyecto como Internet, una vez que llega a internet la PDU será direccionado al servidor (_Figura 12_) y en este caso la PDU llega hasta la capa 3 lo que significa que la IP de destino es la correcta como se muestra en la _Figura 13_.

![image](https://github.com/user-attachments/assets/c6382e1b-c6e6-4a98-ae4e-7f38c3a90b1e)

_Figura 12. PDU en servidor_

![image](https://github.com/user-attachments/assets/e575d96b-1391-4bcd-94a5-e4f6285c4364)

_Figura 13. Capa Servidor_

Una vez que el servidor recibió la PDU, el lo devolverá de nuevo a Internet, y Internet enviara la PDU a las dos redes WLAN que están conectadas a él como se puede apreciar en la _Figura 14_.

![image](https://github.com/user-attachments/assets/3cb41d48-074a-411b-a53e-b6d02e75a9ef)

_Figura 14. PDU a las dos redes WLAN_

Una vez que la PDU es enviada al cable modem de las dos redes, el cable modem redirigirá el paquete al router inalámbrico, una vez que la PDU llega a los router se pudo observar el como en la red WLAN "Casa de Fernando Pérez, esposa e hija" el PDU no envió la PDU a los dispositivos de la red, debido a que la MAC no coincide con la MAC a la cual se quiere llegar (Figura 15)

![image](https://github.com/user-attachments/assets/9aa8f6ae-82bd-4683-ba7f-769d18ef7e67)

_Figura 15. Capa Router_

Como el MAC si coincide en la red WLAN "Casa del hijo de Fernando Pérez" entonces la PDU puede pasar y el router redirigirá el PDU a todos los dispositivos en la red, para comprobar cual de todos los dispositivos es el destinatario, y como se puede apreciar en la _Figura 16._, la PDU alcanzó su destinatario siendo este la LaptopHijo, finalizando satisfactoriamente el propósito de comprobar la comunicación entre laptopHijo y el servidor.

![image](https://github.com/user-attachments/assets/74a7e8ec-8251-4bb0-8f17-816a06c11061)

_Figura 16. PDU Alcanza su destino_ 

## 6. Conclusiones
Como se menciono anteriormente se pudo comunicar exitosamente LaptopHijo con el servidor, esto también implica que si los dispositivos están correctamente conectados a la red también deberían poder acceder a la información del servidor.

Algunos desafíos que se presentaron en la medida de la realización de este trabajo fue el como conectar las redes WLAN al servidor, esto debido a que el servidor no estaba configurado y tampoco se tenia conocimiento de como configurarlo, para atacar este problema se indago en algunos foros de internet y en algunos documentos de actividades guiadas de cisco hasta que finalmente se hayo el como configurar el servidor y aparte también el como configurar el DNS (Domain Name System), el cual sirve para traducir una IP a un nombre de un sitio web y viceversa, que es lo que se requería para cambiar el nombre del dominio al cual se quería que acceder desde los dispositivos.

Pero en la sección 3. Configuracion, más específicamente en la sección 3.4 Configuración de servidor se muestra el como se atacó este problema.

Los retos asignados en el equipo fueron cumplidos con algunos retos técnicos de por medio pero se cumplieron de manera satisfactoria los retos asignados.

## 7. Referencias
[1] “Packet Tracer – Create a Simple Network Using Packet Tracer”. Accedido el 17 de agosto de 2024. [En línea]. Disponible: https://community.cisco.com/t5/switching/packet-tracer-help-what-am-i-missing-new-to-packet-tracer/td-p/3230890?attachment-id=173542

[2] “¿Cuál es la diferencia entre un módem y un router o enrutador?” Laptop-Computer, Desktops, Drucker, Tinte und Toner | HP® Deutschland. Accedido el 19 de agosto de 2024. [En línea]. Disponible: https://www.hp.com/pe-es/shop/tech-takes/cual-es-la-diferencia-entre-un-modem-y-un-router-o-enrutador#:~:text=Un%20módem%20lleva%20el%20servicio,WiFi%20o%20un%20cable%20Ethernet.](https://www.hp.com/pe-es/shop/tech-takes/cual-es-la-diferencia-entre-un-modem-y-un-router-o-enrutador#:~:text=Un%20m%C3%B3dem%20lleva%20el%20servicio,WiFi%20o%20un%20cable%20Ethernet.

“¿Qué es WEP, WPA, WPA2 y WPA3 y cuáles son sus diferencias?” Accedido el 18 de agosto de 2024. [En línea]. Disponible: https://latam.kaspersky.com/resource-center/definitions/wep-vs-wpa

[3] “¿Qué es WEP, WPA, WPA2 y WPA3 y cuáles son sus diferencias?” Accedido el 18 de agosto de 2024. [En línea]. Disponible: https://latam.kaspersky.com/resource-center/definitions/wep-vs-wpaNational Institute of Standards and Technology, “FIPS 197, Advanced Encryption Standard (Aes)”, noviembre de 2001. Accedido el 18 de agosto de 2024. [En línea]. Disponible: https://doi.org/10.6028/NIST.FIPS.197

[4] National Institute of Standards and Technology, “FIPS 197, Advanced Encryption Standard (Aes)”, noviembre de 2001. Accedido el 18 de agosto de 2024. [En línea]. Disponible: https://doi.org/10.6028/NIST.FIPS.197“Protocolo de configuración dinámica de host (DHCP)”. Microsoft Learn: Build skills that open doors in your career. Accedido el 18 de agosto de 2024. [En línea]. Disponible: https://learn.microsoft.com/es-es/windows-server/networking/technologies/dhcp/dhcp-top

[5] “Protocolo de configuración dinámica de host (DHCP)”. Microsoft Learn: Build skills that open doors in your career. Accedido el 18 de agosto de 2024. [En línea]. Disponible: https://learn.microsoft.com/es-es/windows-server/networking/technologies/dhcp/dhcp-top“¿Qué es DNS? – Introducción a DNS - AWS”. Amazon Web Services, Inc. Accedido el 18 de agosto de 2024. [En línea]. Disponible: https://aws.amazon.com/es/route53/what-is-dns/

[6] “¿Qué es DNS? – Introducción a DNS - AWS”. Amazon Web Services, Inc. Accedido el 18 de agosto de 2024. [En línea]. Disponible: https://aws.amazon.com/es/route53/what-is-dns/El Profe Tech. Configurar SERVIDOR DNS Y WEB EN PACKET TRACER | Configurar servidor dns y http packet tracer. (27 de marzo de 2023). Accedido el 18 de agosto de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=GKQszQ4ZGwY

[7] El Profe Tech. Configurar SERVIDOR DNS Y WEB EN PACKET TRACER | Configurar servidor dns y http packet tracer. (27 de marzo de 2023). Accedido el 18 de agosto de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=GKQszQ4ZGwYJ. J. S. Chavez. “¿Qué es el Modelo OSI? Cómo Funciona, Capas y Utilidad”. Servicios de Ciberseguridad Para MÃ©xico y Latam | Delta Protect. Accedido el 18 de agosto de 2024. [En línea]. Disponible: https://www.deltaprotect.com/blog/modelo-osi

[8] J. J. S. Chavez. “¿Qué es el Modelo OSI? Cómo Funciona, Capas y Utilidad”. Servicios de Ciberseguridad Para MÃ©xico y Latam | Delta Protect. Accedido el 18 de agosto de 2024. [En línea]. Disponible: https://www.deltaprotect.com/blog/modelo-osi

[9] Cisco Systems, "7.3.1.2 Packet Tracer Simulation - Exploration of TCP and UDP Instructions" Cisco Networking Academy, 2014. Accedido el 18 de agosto de 2024. [En línea]. Disponible: /mnt/data/7.3.1.2 Packet Tracer Simulation - Exploration of TCP and UDP Instructions.pdf.