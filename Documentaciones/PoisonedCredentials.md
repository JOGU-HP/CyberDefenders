# CyberDefenders PoisonedCredentials Lab
# Resolucion

En este nuevo laboratorio de CyberDefenders, se trabajara con lo que son protocolos LLMNR y con NBT

# Escenario

Your organization's security team has detected a surge in suspicious network activity. There are concerns that LLMNR (Link-Local Multicast Name Resolution) and NBT-NS (NetBIOS Name Service) poisoning attacks may be occurring within your network. These attacks are known for exploiting these protocols to intercept network traffic and potentially compromise user credentials. Your task is to investigate the network logs and examine captured network traffic.

# Conocimientos Previos

Tanto LLMNR como NBT son protocolos que resuelven nombres de dominio en una misma red local cuando no hay servicio DNS o esta deshabilitado, por asi decirlo, pregunta a los equipos de una red si alguien la conoce, de ser asi, responde debido a su falta de autenticacion

En seguridad si un atacante está en la misma red local, puede responder de forma falsa a una consulta LLMNR (por ejemplo, cuando alguien escribe mal el nombre de una carpeta compartida) y hacerse pasar por el recurso solicitado, aunque ya no es tan comun verlo, hay algunos casos donde se puede observar este protocolo activo, sobretodo en sistemas Windows antiguos

Poisoning Attacks

Son los metodos de que los ciberdelincuentes utilizan para alterar, corromper o falsificar informacion en una red o sistema

# Resolucion y explicacion

**Q1**

**In the context of the incident described in the scenario, the attacker initiated their actions by taking advantage of benign network traffic from legitimate machines. Can you identify the specific mistyped query made by the machine with the IP address 192.168.232.162?**

En este primer ejercicio, se solicita encontrar cual fue el error que cometio el usuario legitimo del equipo, lo cual aprovecho el atacante para responder, en este tipo de trabajos, se debe ser bastante observador, con el comando
ip.addr == 192.168.232.162 se puede observar todo el trafico que realizo el atacante, observar el error en SHAARE, se identifica facilmente ya que el Protocolo es NBNS

![imagenerror](https://github.com/JOGU-HP/CyberDefenders/blob/2ef9576df571be4c944e52912b25640a5ecf8f6a/Images/PoisonedCredentials/imagenerror.png)

**Q2**

**We are investigating a network security incident. To conduct a thorough investigation, We need to determine the IP address of the rogue machine. What is the IP address of the machine acting as the rogue entity?**

Para responder la segunda pregunta, investigando el incidente se requiere daber la direccion IP del equipo no autorizado

Continuando con el filtrado en Wireshark ahora se usa ip.dst, este filtro de Wireshark muestra los paquetes que coincidan con la direccion IP especificada, en la captura, se muestra especificamente el mensaje de destino en el protocolo NBNS con Name query response, lo que significa que un equipo respondio devolviendo la direccion IP

Traducido, esto hace que los paquetes que lleguen a la direccion IP que se hace pasar por el equipo no autorizado puede interceptar las credenciales de quienes lleguen a escribirlas

![identificacion de queryresponse](https://github.com/JOGU-HP/CyberDefenders/blob/2ef9576df571be4c944e52912b25640a5ecf8f6a/Images/PoisonedCredentials/identificacion%20de%20queryresponse.png)

**Q3**

**As part of our investigation, identifying all affected machines is essential. What is the IP address of the second machine that received poisoned responses from the rogue machine?**

Para la tercer pregunta, se requiere saber los equipos comprometidos y que han sido afectados por este ataque, se aplica un nuevo filtro nbns.addr==IP

Este filtrado en Wireshark busca la dirección IP dentro de la carga útil (payload) del mensaje NBNS, el filtro muestra hacia que otros equipos ha llegado el ataque, mirando el contenido interno del protocolo

Se muestra que solo ha afectado a un equipo, internamente, la maquina maliciosa intenta resolverles el nombre del DNS que es falso creadas para engañar a las maquinas legitimas para que interactuen con la maquina atacante 

![2do equipo infectado](https://github.com/JOGU-HP/CyberDefenders/blob/2ef9576df571be4c944e52912b25640a5ecf8f6a/Images/PoisonedCredentials/2do%20equipo%20afectado.png)

**Q4**

**We suspect that user accounts may have been compromised. To assess this, we must determine the username associated with the compromised account. What is the username of the account that the attacker compromised?**

Ahora, se desea saber que credenciales fueron comprometidas, aplicando el filtro ip.dst==IP se aisla solamente el trafico que va hacia esa direccion, centrandonos unicamente en este equipo malicioso

SMB2 SESSION_SETUP Response es un paquete que confirma el acceso a servidores mediante el cliente SMB (Server Message Block) si la autenticacion fue exitosa y entregar los parametros de seguridad que regiran en la conexion

En ciberseguridad es fundamental conocer este paquete, ya que ayuda a los SOC a registrar accesos al servidor, movimientos laterales y captura de credenciales

En la imagen, se puede observar con que credenciales se tuvo acceso y mostrando que efectivamente usa el protocolo SMB2 (Service Message Block version 2)

![Credenciales de acceso](https://github.com/JOGU-HP/CyberDefenders/blob/2ef9576df571be4c944e52912b25640a5ecf8f6a/Images/PoisonedCredentials/credenciales%20de%20acceso.png)

**Q5**

**As part of our investigation, we aim to understand the extent of the attacker's activities. What is the hostname of the machine that the attacker accessed via SMB?**

Para la ultima tarea en este laboratorio, se requiere conocer el nombre del host de la maquina a la que accedio el atacante via SMB

Utilizando el filtro ip.dst==IP and smb2 se filtra la IP y los paquetes smb que sucedieron en el trafico del ataque, el paquete muestra informacion detallada del ataque, dentro de Target Info

Mostrando lo que mas importa, el nombre del host de la maquina atacante y el dominio, accediendo a la maquina llamada AccountingPC

![imagen deteccion del host](https://github.com/JOGU-HP/CyberDefenders/blob/2ef9576df571be4c944e52912b25640a5ecf8f6a/Images/PoisonedCredentials/imagendeteccion%20del%20host.png)

# Aprendizajes adquiridos

Durante la realizacion de este nuevo laboratorio se comprendieron nuevos aprendizajes, reforzamiento de temas y nuevos terminos, protocolos y tecnicas de deteccion de atacantes en una red mediante Wireshark

Primero, se aprendieron nuevos temas como PoisoningCredentials

Protocolos como LLMNR y NBT, protocolos de resolucion de nombres de dominio y como al ser vulnerables debido a su falta de autenticacion pueden comprometer un sistema y credenciales

La aplicacion de filtros en Wireshark tambien es una de los principales temas que se deben reforzar, puesto que se deben conocer el filtrado de una IP como destino y como origen, aplicacion de protocolos e identicacion de versiones, hosts y nombres de maquinas de acceso

Ser mas observador e investigador con la informacion, investigar mas a fondo lo que se muestra en el panel de Wireshark y no frustrarse con el proceso

# Recomendaciones

Para mitigar estos ataques y evitar que vuelvan a suceder en el futuro, se debe deshabilitar LLMNR y NBT-NS mediante políticas de grupo GPO, o habilitar SMB Signing.
