# Lab Redes 2 topologia router on a stick con uso de vlans 


### Protocolo y Tipología:
·   	Para realizar el montaje, se usó un Router Cisco 2811, tres Switch Cisco Seria 2960 y seis PCs. Todo se unió por medio de una Protocolo STP, es decir Spanning Tree Protocol, que se define según Marcelo en CCNA Desde Cero cómo un protocolo que “permite a las redes LAN Ethernet tener enlaces redundantes en una LAN mientras soluciona los problemas conocidos cuando se agregan enlaces extras” [1], dentro de lo cual se usa una tipología Router on Stick, definidito como “un tipo de configuración de router en la cual una única interfaz física enruta el tráfico entre varias VLAN en una red. Como puede verse en la ilustración, el router está conectado al switch S1 mediante una única conexión de red física (un enlace troncal).” [2] Cableado que se puede observar en la Figura 1, 2 y 3.

Proceso, resultados y verificaciones:
·   	Se comenzó utilizando en cada PC el comando: >ipconfig con el fin de verificar la IP asignada a cada PC y de esta forma asegurarnos de que coincida con la tabla de direccionamiento red LAN asignada, como se puede ver la figura 4. Luego, se configuraron las VLANs de acuerdo con el procedimiento desarrollado en clase y según la asignación y se verificó con el comando >show vlan brief, como se ve en la Figura 5 y 6. Posteriormente con el comando >ping se generó la conectivida entre PCs pertenecientes a la misma VLAN, como se ve en la figura 7.Ahora, verificamos que el protocolo STP este configurado con el comando >show spanning-tree vlan <vlan-id> y también se verificó el Switch puente raíz con el comando >show spanning-tree, como se ve en la figura 8 y 9. Finalmente, se anilizó el tráfico generado en la LAN al verificar la conectividad de un PC a otro y de un PC al Gateway, esto se muestra en las figuras 10, 11 y 12. Dándonos como resultado lo que se observa en la imagen 13 y 14.


### ¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué?
·   	Sí, los PCs tienen conectividad con su puerta de enlace. El comando ping muestra que los paquetes se envían y reciben sin pérdida entre la PC1 con IP 172.20.30.7 y la PC4 con dirección 172.20.30.12, confirmando la conectividad.

### ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué?
·   	Sí, hay conectividad entre PCs en VLAN distintas porque el router está configurado para realizar enrutamiento entre VLANs, lo cual permite la comunicación entre diferentes subredes.
 
Ej: PC1 (VLAN 30) y PC2 (VLAN 15)


### Conclusión:
·   	Para concluir el segundo laboratorio sobre Configuración y Simulación de Redes LAN podemos decir que se logró configurar VLAN, comprobar la conexión entre PC y utilizar correctamente el protocolo STP, obteniendo así los resultados que se pueden apreciar en cada una de las figuras. Igualmente, aunque se logró obtener el resultado, para obtener una mejor comprensión de la red y sus posibles mejoras, se sugiere realizar pruebas adicionales en PC dentro de diferentes VLAN, también con el fin de cerciorarse de los resultados obtenidos.


### anexos
![image](https://github.com/Simon-Montoya/Router-on-stick-network---with-Vlans/assets/159563090/201d0d2d-6e7f-4c07-9ecc-24dd05c69359)
_figura1_


![image](https://github.com/Simon-Montoya/Router-on-stick-network---with-Vlans/assets/159563090/eceafc62-a3ca-4c5e-8e4b-099cabd708dd)
_figura 2_


![image](https://github.com/Simon-Montoya/Router-on-stick-network---with-Vlans/assets/159563090/73e70901-6299-4d40-8dcc-0cdfafaadbb3)
_figura 3_


![image](https://github.com/Simon-Montoya/Router-on-stick-network---with-Vlans/assets/159563090/8e1dbdec-369d-4c4d-bceb-b3bd7eee10d4)
_figura4_


![image](https://github.com/Simon-Montoya/Router-on-stick-network---with-Vlans/assets/159563090/56f09823-542e-470b-a2e2-44cdbf89b223)
_figura 5_


![image](https://github.com/Simon-Montoya/Router-on-stick-network---with-Vlans/assets/159563090/cfdb03ab-6853-4956-8016-60c0359993e8)
_figura6_


![image](https://github.com/Simon-Montoya/Router-on-stick-network---with-Vlans/assets/159563090/2a3db4c5-4692-48db-b502-674d29758ae1)
_figura7_


![image](https://github.com/Simon-Montoya/Router-on-stick-network---with-Vlans/assets/159563090/836280fe-cc11-48a6-841a-551829060bd4)
_figura 8_


![image](https://github.com/Simon-Montoya/Router-on-stick-network---with-Vlans/assets/159563090/4e224926-9e03-4ceb-9ee4-0c5e13eb37c4)
_figura 9_


![image](https://github.com/Simon-Montoya/Router-on-stick-network---with-Vlans/assets/159563090/12c7f650-1d98-4fe0-b7a2-e0eb5b049600)
_figura 10_


![image](https://github.com/Simon-Montoya/Router-on-stick-network---with-Vlans/assets/159563090/3df69479-50c9-4b6d-ab0a-d30f59d660ed)
_figura 11_


![image](https://github.com/Simon-Montoya/Router-on-stick-network---with-Vlans/assets/159563090/a604de0e-fd1b-4030-a0f0-ce5a3b6b9c18)
_figura 12_


REFERENCIAS
[1] Marcelo, “¿Qué es STP y Para que Sirve STP?”, CCNA Desde Cero, 01-abr-2019. [En línea]. Disponible en:[ https://ccnadesdecero.com/curso/stp/](https://ccnadesdecero.com/curso/stp/)
[2] “5.1.1.3 Routing entre VLAN con router-on-a-stick”, Sapalomera.cat. [En línea]. Disponible en:[ https://www.sapalomera.cat/moodlecf/RS/2/course/module5/5.1.1.3/5.1.1.3.html](https://www.sapalomera.cat/moodlecf/RS/2/course/module5/5.1.1.3/5.1.1.3.html)


### Video 
https://www.youtube.com/watch?v=sA95R89l3Ns&feature=youtu.be