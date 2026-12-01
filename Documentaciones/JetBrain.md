# JetBrains Lab
# Laboratorio JetBrain

Para la resolución del primer laboratorio en la plataforma CyberDefenders JetBrains el escenario es el siguiente:

During a recent security incident, an attacker successfully exploited a vulnerability in our web server, allowing them to upload webshells and gain full control over the system. The attacker utilized the compromised web server as a launch point for further malicious activities, including data manipulation. 

As part of the investigation, You are provided with a packet capture (PCAP) of the network traffic during the attack to piece together the attack timeline and identify the methods used by the attacker. The goal is to determine the initial entry point, the attacker's tools and techniques, and the compromise's extent.

De manera general y resumida, un atacante pudo entrar al servidor web por una vulnerabiidad en el servidor permitiendo cargar webshells y obtener el control del sistema incluida la manipulación de datos

Lo que se tiene para poder resolver la máquina es un archivo PCAP en el servidor

Un archivo PCAP (Packet Capture) que guarda los registros en una red ya sea por Wi-Fi o Ethernet, estos archivos muestran todo el tráfico que hubo, incluyendo direcciones IP, tiempos, protocolos y contenido

Al conectarse al sistema y encontrar el archivo PCAP se opera mediante Wireshark que es la herramienta donde se pueden evaluar todo tipo de parámetros que hubo en el tráfico de una red

Se pide contestar algunas preguntas con las cuales se practican habilidades del tráfico en la red

Q1
Identifying the attacker's IP address helps trace the source and stop further attacks. What is the attacker's IP address?

Para la primer pregunta, se abre el archivo PCAP en el administrador de ficheros y al abrirlo, se procede a aplicar un filtro http ya que es el medio por donde entro el atacante, se selecciona la opción Stadistics y Endpoints para poder ver la información sobre las direcciones IPv4

![EndPoints](https://github.com/JOGU-HP/CyberDefenders/blob/20abe636e20bf6706acd5e8d535cb480302bd1db/Images/JetBrains/Archivo%20PCAP.png)
![](https://github.com/JOGU-HP/CyberDefenders/blob/44241865298e905930c9628bfbb950545a1c20cc/Images/JetBrains/Screenshot%202026-11-30%20182616.png)

Q2
To identify potential vulnerability exploitation, what version of our web server service is running?

Para poder indentificar la versión de la vulnerabilidad por donde entro el atacante, se realiza una inspección siguiendo la conversación del atacante, es decir, se selecciona el paquete que coincida la dirección IP del atacante, seguido de la opcion Follow TCP STREAM

Al ingresar se verá una interfaz como la siguiente

![imagen tpc](https://github.com/JOGU-HP/CyberDefenders/blob/20abe636e20bf6706acd5e8d535cb480302bd1db/Images/JetBrains/TCP.png)

Y como se observa, al escribir la palabra version en el buscador de texto, se encuentra la versión de la vulnerabilidad del servidor web

Q3
After identifying the version of our web server service, what CVE number corresponds to the vulnerability the attacker exploited?

Dentro de la vulnerabilidad, esta fué arreglada una versión posterior a la de la vulnerabilidad, como dicha vulnerabilidad fue en la version 2023.11.3, la corrección fué en la versión 2023.11.4, buscando el CVE se puede encontrar en la plataforma Fixed Security Issues en la plataforma JetBrains, seleccionando la opción del Producto Team City y con la versión 2023.11.4 se encuentran los CVE que corresponde a Authenticatin bypass

![imagen fixed](https://github.com/JOGU-HP/CyberDefenders/blob/fdd9778672760713f029e7eefc1975c51308b8cb/Images/JetBrains/Fixed%20Security%20Issues.png)

Q4

What username and password did the attacker use to successfully authenticate to the TeamCity server using HTTP Basic Authentication?

Dentro del archivo de texto de donde se obtuvo la versión del servidor web, para encontrar al usuario basta con escribir la palabra user en el campo de texto y automáticamente encontrará el usuario seguido de la contraseña que el atacante utilizó para poder acceder

![imagen username](https://github.com/JOGU-HP/CyberDefenders/blob/fdd9778672760713f029e7eefc1975c51308b8cb/Images/JetBrains/username.png)


Q5
The attacker uploaded a webshell to ensure his access to the system. What is the name of the file that the attacker uploaded?

Para saber que tipo de archivo subió el atacante, es necesario escribir en el buscador de texto algún tipo de extensión de archivos, al escribir .zip se encontró el archivo que subió

![zip](https://github.com/JOGU-HP/CyberDefenders/blob/fdd9778672760713f029e7eefc1975c51308b8cb/Images/JetBrains/archivo%20subido.png)

Q6
When did the attacker execute their first command via the web shell?

En esta pregunta, se requiere saber cuando el atacante ejecutó el primer comando malicioso, se puede encontrar simplemente navegando en la información encontrando la fecha la cual se muestra en la siguiente imagen

![fecha](https://github.com/JOGU-HP/CyberDefenders/blob/fdd9778672760713f029e7eefc1975c51308b8cb/Images/JetBrains/fecha%20primer%20comando.png)

Q7
The attacker tampered with a text file that contained the credentials of the admin user of the webserver. What new username and password did the attacker write in the file?

Ahora, se solicitan credenciales de usuario, estas, son credenciales del usuario adminitrador del servidor, para dar con esta información en los filtros de escribe http "cmd=" para poder dar con el usuario, de igual manera se sigue la conversación HTTP y se encuentran las credenciales del usuario administrador con el que se tuvo acceso

![2n user](https://github.com/JOGU-HP/CyberDefenders/blob/fdd9778672760713f029e7eefc1975c51308b8cb/Images/JetBrains/2nd%20user.png)

Q8
Q7 showed the attacker writing false credentials into Creds.txt. Which MITRE ATT&CK sub-technique (Data Manipulation family) describes that specific file-write action?

Para conocer el MITRE, correspondiente a la manipulación de datos, se encuentra que la tecnica tiene como acción la T1565.001

Immediately after gaining a shell, the attacker executed a docker command that mounted the host filesystem and chrooted into it — providing full host access. What was that exact command? (Do NOT include the cmd= prefix seen in the HTTP body.)

Finalmente, el atacante usó docker para salir del sistema hacia el sistema anfitrión, el comando que usó fue el siguiente

docker run --rm -it -v /:/host ubuntu chroot /host

![docker](https://github.com/JOGU-HP/CyberDefenders/blob/fdd9778672760713f029e7eefc1975c51308b8cb/Images/JetBrains/docker.png)

# Aprendizajes Obtenidos

Mediante la realización de este laboratorio, se obtuvieron nuevos concimientos en el uso de herramientas como wireshark, una de las herramientas que se debe manejar para conocer que sucede en el tráfico de una red, con esto, se aprendieron a identificar IPs, protocolos, analizar información dentro de archivos http, verificar usuarios, versiones, parches de seguridad, MITRE y contenedores, pero recalcando un poco más wireshark y la aplicación de filtros para dar con la IP del atacante y que realizó al momento de ingresar de manera maliciosa dentro del servidor.


