# Creczuk-ADMRedes-6to2026
 Administración de Redes

Nombre: Gustavo Creczuk

Curso: 6° Año 2 DIV

Ciclo lectivo: 2026

Trabajo Práctico de Redes - Packet Tracer: Servidores, Subredes y Servicios
Objetivo del Trabajo Práctico
Diseñar, configurar y probar una topología de red en Cisco Packet Tracer que integre:
● Redes cableadas e inalámbricas
● Direccionamiento IP estático y dinámico
● Implementación de distintos tipos de servidores (DNS, FTP, SMTP y Web)
● Configuración de servicios de red esenciales en un entorno empresarial
La red simulará la infraestructura tecnológica de una clínica médica, organizada en áreas
funcionales distribuidas entre varios switches, con requerimientos de segmentación, acceso
diferenciado y servicios de comunicación interna y externa.
El objetivo es que el estudiante pueda aplicar los conocimientos adquiridos sobre modelado de
redes, configuración de dispositivos, gestión de servicios, asignación de roles y resolución de
nombres, en un entorno que represente una situación real y escalable.

Organización Física y Lógica en Packet Tracer
Además del diseño lógico de la red, se deberá replicar su representación física utilizando las
herramientas de Packet Tracer, para simular un entorno profesional de redes empresariales.

Distribución por Edificio y Piso
La clínica está dividida en dos edificios (Sucursal 1 y Sucursal 2), cada uno con dos pisos
funcionales, que contienen las distintas redes conectadas a sus respectivos switches.

Sucursal Piso Switch Nombre sugerido
Sucursal 1 Planta Baja SW1 Sw_Pb_Suc1
Sucursal 1 Primer Piso SW2 Sw_1ro_Suc1
Sucursal 2 Planta Baja SW3 Sw_Pb_Suc2
Sucursal 2 Primer Piso SW4 Sw_1ro_Suc2

Capa Física – Requisitos
1. Edificios y pisos:
o Cada switch debe estar ubicado en el piso correspondiente del edificio
asignado.
o Utilizar los elementos de Packet Tracer para representar pisos y edificios
(pueden usar etiquetas, textos o agrupaciones visuales).

Trabajar con versión de PacketTracer 8.2.2

Trabajo Práctico de Redes - Packet Tracer: Servidores, Subredes y Servicios
2. Racks:
o Todos los dispositivos de red (Switches, Access Points, Servidores) deben estar
montados en racks bien organizados.
o Usar racks separados para los Access Points, para mejorar la cobertura
inalámbrica (max 60 de radio de cobertura por AP).

3. Cableado:
o Utilizar diferentes colores de cables por red o subred para facilitar la lectura.
o Los cables deben estar ordenados, sin cruces innecesarios, y bien distribuidos
dentro del rack.
o Usar cableado estructural con rosetas y pacheras para la conexión de los rack
con los dispositivos finales o comunicación entre racks.

Capa Lógica – Organización
1. Clusters:
o En la vista lógica, agrupar mediante Clusters lo siguiente:
▪ Cada Sucursal completa (SW1+SW2 o SW3+SW4 con sus PCs).
▪ Cada Switch con sus PCs en un subcluster dentro de su sucursal.
▪ Asignar colores distintos a cada cluster para facilitar la comprensión
visual.
2. Nombre de dispositivos:
o Todos los dispositivos deben estar correctamente nombrados, siguiendo el
formato:

Topología General de Toda la Red:
● 4 switches SW1 (principal), SW2(seccional), SW3 (principal), SW4(seccional).
● switch (seccionales) gestiona 3 redes cableadas distintas en cada cede:
o Las primeras 10 interfaces (FastEthernet 0/1 a 0/10) para la Red A (RRHH).
o Las siguientes 10 interfaces (FastEthernet 0/11 a 0/20) para la Red B
(Medicos).
o 4 interfaces (FastEthernet 0/21 a 0/24) para la Red C (WiFi).

Trabajar con versión de PacketTracer 8.2.2

Trabajo Práctico de Redes - Packet Tracer: Servidores, Subredes y Servicios
o Los puertos GigabitEthernet se utilizarán para contactar SW1 con SW2 y SW3
con SW4
o En lo posible usar los GigabitEthernet restante para conectar servidores
priorizando la conexión en el SW (principal), en caso de no poder, usar los
últimos puertos libres FastEthernet 0/24 a 0/20

● Cada switch seccional gestiona 2 AP para rede inalámbrica por sucursal:
o Cada AP se conecta a una de las bocas disponibles de la red correspondiente.
o 1 sola subRed inalámbrica para ambos pisos compartida por todas las redes
cableadas de SW1- SW2, otra para el SW3-SW4
o Conectar dos Access Point por switch todos configurados para la misma red
Wifi por sucursal.

Redes de SW1 y SW2 (Clase A - IP):

Estructura:
● 2 switch (conectados entre sí en cascada (trunk) ), con:
o 2 PCs cableadas por Red (redes A, B y WiFi)
o 2 Access Point por Switch (de una sucursal mismo SSID).
● Cada Switch seccional dividir en partes necesarias sus interfaces de red para tener 2
subRedes cableadas + la una wifi (AP)
● Total, de quipos por sucursal:
o 2 switch
o 4 AccesPoint
o 4 PC cableadas
o 8 notebook
● Switch principal
o conectado 5 servidores dedicados
o 2 Access point (cubren toda PB)

Trabajar con versión de PacketTracer 8.2.2

Trabajo Práctico de Redes - Packet Tracer: Servidores, Subredes y Servicios

Direccionamiento:
● Deberá trabajar con esta red base y SubNetear lo necesario: 172.16.1.0/16
● Reservar la 1° IP de host disponible de cada red como Puerta de Enlace.
● Asignar direcciones IP estáticas a la red A, B y WiFI.
● Hacer el cálculo de SubNeting para 3 subRedes de igual tamaño (wifi, médicos, rrhh)
● Colocar una etiqueta en cada red con los datos calculados (la subred y la PC)
o Ejemplo de etiquetas:
▪ Subred_1 (rrhh): 172.17.0.0 /19
▪ IP: 172.17.0.2

● Todas los Servidores configurados con IP Estáticas
● Reservar las primeras IPs de la subred servidores para:
o 1° para el servidor SMTP
o 2° para el servidor FTP
o 3° para el servidor DNS
o 4° y 5° ° para los servidores web
● Configurar máscara, puerta de enlace y DNS en todas las PC y Servidores.

Red WiFi compartida:
● Una subred (wifi) inalámbrica compartida para toda la sucursal.
● Configurar los Access Points para usar la misma SSID y Password.
● La cobertura de red debe ser solo la mitad del piso por AP.
● Deben tener usuario FTP y SMTP configurado igual que las PCs cableadas.
● Las PCs inalámbricas deben conectarse mediante los AP configurados en cada switch.

Servidores web (por red):
En esta sucursal, se acedera a los servidores web por su DNS
Este conjunto de 3 redes debe tener 2 servidores web configurados con nombres y
contenido diferenciados:
Servidor Web Nombre DNS Funcionalidad
Página
Institucional

web-clinica.org

Sitio institucional de la clínica (información general,
contacto, misión/visión).

Panel de Médicos

medicos.clinica.
org

Login con autenticación, acceso a historias clínicas,
turnos, recetas.

Trabajar con versión de PacketTracer 8.2.2

Trabajo Práctico de Redes - Packet Tracer: Servidores, Subredes y Servicios
Servidor SMTP:
● Este servidor se encargará del envío de correos internos entre las PCs del mismo
bloque (SW1 y SW2).
● Debe configurarse para permitir envío entre usuarios configurados en las PCs.
● Todas las PC de las 3 redes deben quedar configuradas para envió/recepción de email
● El dominio es clínica.org
● Cada usuario creado debe tener:
o Nombre de usuario
o Contraseña
o Buzón de correo asociado
o Ejemplo:

Servidor FTP:
● El servidor FTP debe permitir subir y descargar archivos por parte de las PCs
conectadas.
● Debe contener al menos un archivo compartido con archivos de prueba.
● Cada usuario debe tener una cuenta con:
o Nombre de usuario
o Contraseña
o Permisos de lectura y escritura
Rol Permisos Descripción
RRHH

Lectura / Eliminar /
Listar

Acceso a carpetas de personal, altas/bajas, contratos, etc.

Trabajar con versión de PacketTracer 8.2.2
Dispositivo Usuario SMTP Name PC
PC1 rrhh1 RRHH
PC2 rrhh2 RRHH
PC3 medico1 Médico
PC4 medico2 Médico
Laptop1 (WiFi) wifi1 Wifi
Laptop2 (WiFi) wifi2 Wifi

Trabajo Práctico de Redes - Packet Tracer: Servidores, Subredes y Servicios
Rol Permisos Descripción
Wifi

Lectura / Escritura /
Listar

Acceso a informes generales, estratégicos, y documentos de
gestión.

Médico Solo Lectura / Listar Acceso a fichas médicas, recetas, historial clínico, etc.

Servidores:

Servidor DNS:
● Debe poder resolver nombres de todos los servicios internos de la clínica (de las 3
redes de los SW1 SW2).
● Configurar zonas directas para los siguientes nombres:
o web-clinica.org
o medicos.clinica.org
o IPs internas de servidores FTP/SMTP/DHCP/DNS

Servidores Web – Características por función:
Cada servidor debe estar instalado en una máquina distinta. Las funciones son:

Servidor Web Nombre DNS Funcionalidad
Página
Institución

web-clinica.org Página institucional de acceso libre (público)

Panel de
Médicos

medicos.clinica.org

Login con autenticación, vista médica (consultas,
pacientes)

Desarrollo de Sitios Web (HTML + CSS) – Servidores Web
Se solicita que para cada servidor web implementado, los estudiantes diseñen e integren un
pequeño sitio web, utilizando únicamente HTML y CSS (compatible con el servidor HTTP de
Packet Tracer).
Requisitos generales:
● Los archivos deben estar ubicados en el directorio del servidor web correspondiente
dentro de Packet Tracer.
● Deben tener al menos:

Trabajar con versión de PacketTracer 8.2.2

Trabajo Práctico de Redes - Packet Tracer: Servidores, Subredes y Servicios
o Un archivo index.html
o Un archivo style.css
● Todo el contenido debe estar bien vinculado (rutas relativas).
● No se requiere JS ni formularios funcionales (pero sí simulación visual de
login/paneles).
● Se puede usar imágenes livianas (formato .jpg, .png, .gif), siempre embebidas
correctamente.

Estructura de los sitios web requeridos

Servidor Web Nombre DNS Contenido mínimo requerido
Página
institucional

web-clinica.org

Página de inicio con información general de la clínica,
presentación de servicios, imágenes, misión y datos de
contacto.

Panel Médicos

medicos.clinica.
org

Login visual + redirección a un panel donde se muestren
pacientes en tabla (nombre, DNI, diagnóstico).
Identificación clara del sector ("Panel Médico").

Panel RRHH rrhh.clinica. org

Login visual + redirección a un panel con tabla completa
del personal (nombre, puesto, sector, legajo). Título claro
"Panel de Recursos Humanos".

Redes de SW3 y SW4 (Clase B - IP Dinámica DHCP):

Estructura:
● 2 switch seccionales (conectados entre sí en cascada), con:
● o 2 PCs cableadas por subRedes
● o 1 Access Point por subRedes (AP) (de una sucursal mismo SSID).
● o 1 notebook por subredes
Cada Switch seccional dividir en partes necesarias sus interfaces de red para tener 2
subRedes cableadas + la una wifi (AP)
Total, de quipos por sucursal:
● o 2 switch
● o 4 AccesPoint
● o 8 PC cableadas

Trabajar con versión de PacketTracer 8.2.2

Trabajo Práctico de Redes - Packet Tracer: Servidores, Subredes y Servicios
● o 4 notebook

Direccionamiento:
Cada alumno deberá ver que red le toco de clase B para trabajar.
Reservar la 1° IP de host disponible de cada red como Puerta de Enlace.

Direccionamiento entregado automáticamente por servidor DHCP a todas las PC
SubNetear en 6 subRedes de igual tamaño (wifi, servidores, médicos, rrhh, directivos,
enfermería)
Colocar una etiqueta en cada red con los datos calculados (la subred y la PC)
o Ejemplo de etiquetas:
Subred_1 (rrhh): 172.17.0.0 /19
IP: 172.17.0.2

Todas las PC y Servidores configurarlas en una sola subred (en la subred de Servidores)
Armar los 6 pool de DHCP en el servidor
Reservar las primeras IPs estáticas de la subred servidores para:
o 1° para el servidor DNS
o 2° para el servidor DHCP
o 3°, 4° y 5° para los servidores web
Configurar máscara, puerta de enlace y DNS.

Red WiFi compartida:
Una subred (wifi) inalámbrica compartida para toda la sucursal.
Configurar los Access Points para usar la misma SSID y Password.
La cobertura de red debe ser solo la mitad del piso por AP.
Deben tener usuario FTP y SMTP configurado igual que las PCs cableadas.

Servidores:
Servidor DHCP (Centralizado):
Un único servidor DHCP para todas las redes de esta sucursal.

Trabajar con versión de PacketTracer 8.2.2

Trabajo Práctico de Redes - Packet Tracer: Servidores, Subredes y Servicios
● 6 scopes (uno por subRed) que deben incluir:
● o Rango válido de IPs para las PCs (con reserva de primeras IP no disponibles)
● o Gateway
● o Mascara
● o apuntar al servidor DNS (aunque este en otra red de otra sucursal)
● o pool con cantidad de host correspondientes establecidas
● El servidor DHCP también debe manejar las IPs de la red WiFi compartida.

Servidor DNS (Interno):
Debe poder resolver nombres de todos los servicios internos de la clínica (de las 5
redes de los SW1 SW2 SW3 SW4).
Configurar zonas directas para los siguientes nombres:
● o web-clinica.org
● o medicos.clinica.org
● o directivos.clinica.org
● o IPs internas de servidores FTP/SMTP/DHCP/DNS

Servidores Web – Características por función:
Cada servidor debe estar instalado en una máquina distinta. Las funciones son:

Servidor Web Nombre DNS Funcionalidad
Página Institución web-clinica.org Página institucional de
acceso libre (público)
Panel de Médicos medicos.clinica.org Login con autenticación,
vista médica (consultas,
pacientes)

Panel Directivo directivos.clinica.org Login con autenticación,
vista de reportes y gestión
de personal

Trabajar con versión de PacketTracer 8.2.2

Trabajo Práctico de Redes - Packet Tracer: Servidores, Subredes y Servicios
Desarrollo de Sitios Web (HTML + CSS) – Servidores Web
Se solicita que para cada servidor web implementado, los estudiantes diseñen e integren un
pequeño sitio web funcional, utilizando únicamente HTML y CSS (compatible con el servidor
HTTP de Packet Tracer).
Requisitos generales:
Los archivos deben estar ubicados en el directorio del servidor web correspondiente
dentro de Packet Tracer.
Deben tener al menos:
o Un archivo index.html
o Un archivo style.css
Todo el contenido debe estar bien vinculado (rutas relativas).
No se requiere JS ni formularios funcionales (pero sí simulación visual de
login/paneles).
Se puede usar imágenes livianas (formato .jpg, .png, .gif), siempre embebidas
correctamente.

Estructura de los sitios web requeridos

Servidor Web Nombre DNS Contenido mínimo requerido
Página
institucional

web-clinica.org Página de inicio con información general de la clínica,
presentación de servicios, imágenes, misión y datos de
contacto.

Panel Médicos medicos.clinica.org Login visual + redirección a un panel donde se muestren
pacientes en tabla (nombre, DNI, diagnóstico).
Identificación clara del sector ("Panel Médico").
Panel RRHH rrhh.clinica. org Login visual + redirección a un panel con tabla completa
del personal (nombre, puesto, sector, legajo). Título claro
"Panel de Recursos Humanos".

Trabajar con versión de PacketTracer 8.2.2

Trabajo Práctico de Redes - Packet Tracer: Servidores, Subredes y Servicios

Panel Directivos directivos.clinica.org Login visual + redirección a un panel con sección de
finanzas (puede incluir tablas con gastos por sucursal,

Entrega:
● Nombre del archivo: TP4_Redes_Clinica_[Apellido].pkt
● Entregar en repocitorio INDIVIDUAL de GITHUB de la materia, en una nueva BRANCH
llamada TP4.
● Entregar el Link/URL de la Branch en la tarea del ClassRoom
● Incluir un breve documento PDF con:
o Esquema de subredes utilizadas
o Rango de IPs por red
o IPs asignadas a servidores
o Usuarios y contraseñas creados para SMTP/FTP
o Screenshots de pruebas de conectividad y accesibilidad a servicios
▪ Usando la herramienta de PING gráfica
▪ PING por consola lleno a la PC → Desktop → Command Prompt →
ping [IP o DNS ]
▪ Saltos de paquetes usando el comando Command Prompt →
tracert [IP o DNS] )
▪ Prueba de envío de correos (SMTP)
▪ Prueba de acceso a FTP
▪ Prueba de navegación web

Ejemplo de Tabla de Documentación para el TP
Tabla 1: Configuración de Servidores

Trabajar con versión de PacketTracer 8.2.2

Trabajo Práctico de Redes - Packet Tracer: Servidores, Subredes y Servicios

Servidor IP Asignada Sucursal Switch/Floor Rol / Función

Acceso desde
qué red

DNS 172.16.0.1 2 SW3 - Piso PB

Resolución de nombres
para toda la red

Todas

DHCP 172.16.0.2 2 SW3 - Piso PB

Asignación de IPs
dinámicas

SW3 / SW4

Web
Institucional

10.0.0.10 1 SW1 - Piso PB

Página pública de la
clínica

Todas

Tabla 2: Usuarios SMTP / FTP
PC / Laptop Usuario Rol Email Usuario FTP Contraseña
PC1_RedA_Suc1 rrhh_user1 RRHH rrhh1@clinica.com rrhh1 rrhh123
PC2_RedA_Suc1 medico_user1 Médico medico1@clinica.com medico1 med123

Tabla 3: Subredes utilizadas (Ejemplo clase A /26)
Subred
Dirección
de red

Máscara

Rango de
hosts válidos

Broadcast Gateway Uso

Subred
A
10.0.0.0

255.255.255.192
(/26)

10.0.0.1 –
10.0.0.62

10.0.0.63 10.0.0.1

Red cableada
SW1 – Red A

Subred
B
10.0.0.64 255.255.255.192

10.0.0.65 –
10.0.0.126

10.0.0.127 10.0.0.65

Red cableada
SW1 – Red B
