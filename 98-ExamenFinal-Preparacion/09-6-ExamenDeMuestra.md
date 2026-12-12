# Examen de Muestra: CCNA Cybersecurity Operations (CyberOps)

**Aula Mentor / Cisco Networking Academy**  
**Asignatura:** Ciberseguridad y Operaciones de Red (CyberOps Associate)  
**Modalidad:** Prueba de Evaluación Final de muestra con Solucionario (Modelo v0)
**Profesor:** Paco Aldarias
**Fecha:** 6-12-2026

---

## DATOS DEL ALUMNO
- **Nombre:** _______________________________________
- **Apellidos:** _____________________________________
- **DNI/NIE:** ______________________________________
- **Nombre del Aula Mentor:** _______________________________________
- **Fecha:** ____ / ____ / ________

---

## INSTRUCCIONES DEL EXAMEN
1. **Duración:** 1 hora y 15 minutos (75 minutos).
2. **Condiciones:** El examen se realizará **sin materiales de apoyo** ni acceso a Internet.
3. **Estructura y Puntuación:** El examen consta de **10 preguntas**, ponderadas a **10 puntos cada una** (Total: 100 puntos).
4. **Criterio de Aprobación (APTO):** Se requiere obtener una calificación igual o superior al **70% (70 puntos sobre 100)**.
5. **Organización del Documento:**
   - **PARTE I: ENUNCIADO DEL EXAMEN** (10 preguntas directas de evaluación).
   - **PARTE II: SOLUCIONARIO DETALLADO** (Respuestas completas, comandos exactos y justificación técnica).

---

# PARTE I: ENUNCIADO DEL EXAMEN

### Pregunta 1: Sysinternals de Windows y Gestión de Procesos (10 Puntos)
Explique el propósito general de la suite **Sysinternals de Windows** en el ámbito de la ciberseguridad. A continuación, describa la función legítima de los procesos del sistema `lsass.exe`, `services.exe` y `svchost.exe`, indicando su ubicación estándar en el sistema de archivos (`C:\Windows\System32\`) y qué riesgo de seguridad representa detectar su ejecución desde una ruta diferente.

---

### Pregunta 2: Administración de Linux y Permisos de Archivos (10 Puntos)
Analice la siguiente salida del comando `ls -l` obtenida en la máquina virtual CyberOps Workstation:

```text
-rw-r--r-- 1 analyst analyst 2871 Apr 28 11:27 cyops.mn
drwxr-xr-x 2 analyst analyst 4096 Jun 13 09:55 net_configuration_files
brw-rw---- 1 root    disk    8, 0 Jan 21 21:50 /dev/sda
```

a) Indique el valor numérico en **formato octal** de los permisos actuales del archivo `cyops.mn`. *(3 Puntos)*  
b) Escriba el comando Linux exacto para cambiar el propietario del archivo `cyops.mn` al usuario `pedro`. *(3 Puntos)*  
c) Escriba el comando Linux exacto para añadir permiso de escritura al grupo de "otros" (`others`) en el archivo `cyops.mn`. *(4 Puntos)*

---

### Pregunta 3: Protocolos de Red y Suplantación ARP (10 Puntos)
Razone la veracidad o falsedad de la siguiente afirmación:  
*"Una organización en la cual las direcciones IP han sido asignadas de forma estrictamente estática no puede verse afectada por un ataque de suplantación ARP (ARP Spoofing)."*  
Justifique su respuesta explicando el funcionamiento del protocolo ARP y la relación entre las direcciones IP (Capa 3) y las direcciones MAC (Capa 2).

---

### Pregunta 4: Servicios de Red y Puertos Estándar (10 Puntos)
Describa brevemente la función principal de los siguientes servicios de red e indique para cada uno su protocolo de la capa de transporte (TCP o UDP) y su número de puerto estándar:  
1. **DHCP**  
2. **DNS**  
3. **FTP**  
4. **TFTP**  
5. **SSH**  
6. **SMTP**  
7. **HTTP**  
8. **HTTPS**

---

### Pregunta 5: Criptografía Asimétrica y Firma Digital (10 Puntos)
Raquel y Pedro quieren comunicarse a través de un canal inseguro cumpliendo tres requisitos fundamentales de seguridad: **confidencialidad**, **autenticación** e **integridad**. Explique de forma práctica cómo deben utilizar las claves públicas y privadas en un esquema de criptografía asimétrica y firma digital para enviar un mensaje seguro de Raquel a Pedro.

---

### Pregunta 6: Herramientas de Monitorización de Red (10 Puntos)
Asocie cada una de las siguientes 5 herramientas de monitorización (**SIEM**, **Wireshark**, **tcpdump**, **SNMP**, **NetFlow**) con la definición técnica que le corresponde *(2 puntos por acierto)*:  

1. Solicita y recibe información de estado y parámetros de gestión sobre el funcionamiento de los dispositivos de red.  
2. Captura tramas en tiempo real y permite examinar en detalle encabezados y cargas útiles mediante una interfaz gráfica (GUI).  
3. Captura paquetes desde la línea de comandos en sistemas Linux con opciones avanzadas de filtrado.  
4. Agrupa y correlaciona eventos de múltiples fuentes, proporcionando informes en tiempo real y análisis de seguridad a largo plazo.  
5. Recopila y analiza datos estadísticos sobre flujos de tráfico IP (IPs de origen/destino, puertos, protocolo y contadores).

---

### Pregunta 7: Ataques Man-in-the-Middle y Certificados Cifrados (10 Puntos)
Explique en qué consiste un ataque de tipo **Man-in-the-Middle (MITM)** en tráfico cifrado HTTPS mediante el uso de un proxy de inspección. Describa cómo se puede detectar la presencia de este ataque comparando la **huella digital (*fingerprint*)** del certificado digital obtenido en el cliente frente al certificado real del servidor.

---

### Pregunta 8: Inspección de Tráfico y Reglas de Firewall (Wireshark e iptables) (10 Puntos)
En un escenario de análisis con la topología CyberOps, se detecta que el servidor web `209.165.202.133:6666` aloja y distribuye el archivo ejecutable malicioso `W32.Nimda.Amm.exe`.  
a) Explique el procedimiento paso a paso en **Wireshark** para extraer y guardar en disco dicho archivo ejecutable desde una captura de tráfico `.pcap`. *(5 Puntos)*  
b) Escriba la regla de **iptables** exacta que se debe añadir a la cadena `FORWARD` del router `R1` para bloquear todo el tráfico TCP destinado a esa dirección IP y puerto. *(5 Puntos)*

---

### Pregunta 9: Análisis de Logs, Integridad HASH e Inyección SQL (10 Puntos)
a) Explique el impacto de un ataque de **Inyección SQL (SQLi)** sobre una base de datos web y describa qué propiedad de los algoritmos **HASH** (como SHA-256) permite verificar que un archivo descargado no ha sido alterado. *(5 Puntos)*  
b) Explique la diferencia práctica de uso entre los comandos de lectura de logs `cat` y `tail -f` en un entorno de monitorización Linux. *(5 Puntos)*

---

### Pregunta 10: Sandboxing y Respuesta ante Incidentes NIST (10 Puntos)
a) Explique en qué consiste la técnica de **Sandboxing** en el análisis de ciberseguridad y por qué se aplica en entornos aislados. *(5 Puntos)*  
b) Enumere y describa brevemente las cuatro fases principales del ciclo de vida de gestión de incidentes de seguridad según la guía **NIST SP 800-61r2**. *(5 Puntos)*

---


ewpage

# PARTE II: SOLUCIONARIO DETALLADO

---

### Criterios Generales de Corrección
- Cada pregunta se evalúa sobre **10 Puntos**.
- Puntuación máxima total: **100 Puntos**.
- Mínimo para obtener APTO: **70 Puntos (70%)**.

---

### Solución Pregunta 1: Sysinternals de Windows y Gestión de Procesos
**Puntuación: 10 Puntos**

- **Propósito de Sysinternals:** Es un conjunto de utilidades avanzadas de administración y diagnóstico desarrolladas por Microsoft (Mark Russinovich) que permiten inspeccionar, monitorizar y resolver problemas del sistema operativo Windows a bajo nivel. En ciberseguridad se utilizan para analizar procesos activos (`Process Explorer`), conexiones de red (`TCPView`), claves de inicio automático (`Autoruns`) y actividad del sistema de archivos y registro (`Process Monitor`).
- **Procesos del Sistema:**
  - `lsass.exe` (*Local Security Authority Subsystem Service*): Encargado de la autenticación de usuarios, generación de tokens de seguridad y verificación de contraseñas.
  - `services.exe` (*Service Control Manager*): Responsable de iniciar, detener e interactuar con los servicios en segundo plano de Windows.
  - `svchost.exe` (*Service Host*): Proceso contenedor genérico que ejecuta librerías DLL de servicios del sistema.
- **Ubicación Legítima y Riesgo de Seguridad:** Todos estos ejecutables legítimos deben ubicarse exclusivamente en la ruta `C:\Windows\System32\`. Si alguno de estos nombres se ejecuta desde directorios como `C:\Users\Public\` o `C:\Windows\Temp\`, se trata con alta probabilidad de **malware** que utiliza técnicas de camuflaje (*masquerading*) o suplantación de nombres para evadir la detección.

---

### Solución Pregunta 2: Administración de Linux y Permisos de Archivos
**Puntuación: 10 Puntos**

a) **Permiso numérico en octal (3 Puntos):**  
La cadena de permisos `-rw-r--r--` se descompone en tres grupos de 3 bits:
- Propietario (`rw-`): $4 + 2 + 0 = 6$
- Grupo (`r--`): $4 + 0 + 0 = 4$
- Otros (`r--`): $4 + 0 + 0 = 4$  
El valor octal numérico es **`644`**.

b) **Comando para cambiar el propietario a `pedro` (3 Puntos):**
```bash
sudo chown pedro cyops.mn
```

c) **Comando para añadir permiso de escritura a "otros" (4 Puntos):**
```bash
chmod o+w cyops.mn
```
*(También se acepta `chmod 646 cyops.mn`)*.

---

### Solución Pregunta 3: Protocolos de Red y Suplantación ARP
**Puntuación: 10 Puntos**

- **Evaluación de la afirmación:** La afirmación es **FALSA**.
- **Justificación Técnica:**
  El protocolo **ARP (Address Resolution Protocol)** opera en la capa de enlace de datos (Capa 2) para asociar direcciones IP conocidas (Capa 3) con direcciones MAC físicas (Capa 2). ARP es un protocolo **sin estado** y carece de mecanismos de autenticación nativos; los dispositivos aceptan y actualizan sus tablas ARP mediante respuestas ARP no solicitadas (*gratuitous ARP*).
  Aunque las direcciones IP estén asignadas de forma estática en los equipos host, si un atacante envía tramas ARP falsificadas (*ARP Poisoning*) asociando la IP de la puerta de enlace predeterminada (*Default Gateway*) con su propia dirección MAC física, las máquinas víctimas actualizarán su tabla ARP y redirigirán todo su tráfico al atacante. Por tanto, el direccionamiento estático IP **no previene** los ataques de suplantación ARP.

---

### Solución Pregunta 4: Servicios de Red y Puertos Estándar
**Puntuación: 10 Puntos** *(1.25 Puntos por servicio bien descrito)*

1. **DHCP:** Asigna dinámicamente direcciones IP y parámetros de red a los clientes. **UDP / Puertos 67 (Servidor) y 68 (Cliente)**.
2. **DNS:** Traduce nombres de dominio legibles (`www.cisco.com`) en direcciones IP numéricas. **UDP (y TCP) / Puerto 53**.
3. **FTP:** Transfiere archivos entre cliente y servidor con autenticación. **TCP / Puertos 20 (Datos) y 21 (Control)**.
4. **TFTP:** Protocolo simplificado y sin conexión para transferencia rápida de archivos pequeños (p. ej., imágenes de firmware). **UDP / Puerto 69**.
5. **SSH:** Proporciona un canal de administración remota cifrado y seguro por línea de comandos. **TCP / Puerto 22**.
6. **SMTP:** Transfiere y envía correos electrónicos entre servidores de mensajería. **TCP / Puerto 25**.
7. **HTTP:** Transfiere hipertexto y páginas web en texto plano sin cifrar. **TCP / Puerto 80**.
8. **HTTPS:** Transfiere páginas web cifradas de forma segura mediante TLS/SSL. **TCP / Puerto 443**.

---

### Solución Pregunta 5: Criptografía Asimétrica y Firma Digital
**Puntuación: 10 Puntos**

Para lograr confidencialidad, autenticación e integridad en el envío de un mensaje de Raquel a Pedro, se aplican las claves públicas y privadas de la siguiente manera:

1. **Garantizar Autenticación e Integridad (Firma Digital por Raquel):**
   - Raquel genera un resumen numérico (*hash*) del mensaje original mediante una función como SHA-256.
   - Raquel cifra este hash utilizando su propia **clave privada de Raquel**. El resultado es la **firma digital**.
   - Raquel envía el mensaje original junto con la firma digital.
   - Al recibirlo, Pedro descifra la firma digital utilizando la **clave pública de Raquel**. Si se descifra correctamente, se confirma la **autenticación** (solo Raquel posee su clave privada). Pedro calcula el hash del mensaje recibido; si coincide con el hash descifrado, se garantiza la **integridad**.

2. **Garantizar Confidencialidad (Cifrado del Mensaje):**
   - Raquel cifra el mensaje (o la clave simétrica que lo protege) utilizando la **clave pública de Pedro**.
   - Solamente Pedro puede descifrar el contenido utilizando su **clave privada de Pedro**, garantizando que ningún tercero en el canal pueda leerlo (**confidencialidad**).

---

### Solución Pregunta 6: Herramientas de Monitorización de Red
**Puntuación: 10 Puntos** *(2 Puntos por cada coincidencia correcta)*

1. **SNMP** (*Simple Network Management Protocol*): Solicita y recibe información de estado y parámetros de gestión sobre el funcionamiento de los dispositivos de red.
2. **Wireshark**: Captura tramas en tiempo real y permite examinar en detalle encabezados y cargas útiles mediante una interfaz gráfica (GUI).
3. **tcpdump**: Captura paquetes desde la línea de comandos en sistemas Linux con opciones avanzadas de filtrado.
4. **SIEM** (*Security Information and Event Management*): Agrupa y correlaciona eventos de múltiples fuentes, proporcionando informes en tiempo real y análisis de seguridad a largo plazo.
5. **NetFlow**: Recopila y analiza datos estadísticos sobre flujos de tráfico IP (IPs de origen/destino, puertos, protocolo y contadores).

---

### Solución Pregunta 7: Ataques Man-in-the-Middle y Certificados Cifrados
**Puntuación: 10 Puntos**

- **Concepto del Ataque MITM con Proxy HTTPS:** Un atacante o un equipo proxy de inspección se interpone entre el cliente y el servidor web de destino. Cuando el cliente inicia la conexión HTTPS hacia `https://sitio.com`, el proxy intercepta la petición, establece una sesión SSL propia con el servidor real y genera un certificado SSL falso al vuelo para el cliente, firmado por una Autoridad de Certificación (CA) del proxy. Si el cliente confía en esa CA, se establece el canal cifrado con el proxy, permitiendo al atacante descifrar, leer y modificar todo el tráfico en texto plano.
- **Detección mediante Huella Digital (*Fingerprint*):** La huella digital de un certificado es un valor HASH único (SHA-1 o SHA-256) calculado sobre todo el certificado digital oficial del sitio web. Para detectar un ataque MITM, el analista calcula o consulta la huella digital del certificado que está recibiendo el navegador del cliente y la compara con la huella digital oficial del servidor web. Si las huellas **no coinciden**, confirma que un dispositivo intermedio ha sustituido el certificado original y está realizando una interceptación Man-in-the-Middle.

---

### Solución Pregunta 8: Inspección de Tráfico y Reglas de Firewall
**Puntuación: 10 Puntos**

a) **Extracción de un ejecutable en Wireshark (5 Puntos):**
1. Abrir la captura `.pcap` en Wireshark (`wireshark nimda.download.pcap &`).
2. Seleccionar la transacción HTTP correspondiente a la descarga del archivo malicioso.
3. Ir al menú superior: **File > Export Objects > HTTP...**
4. En la lista de objetos HTTP detectados, seleccionar el archivo `W32.Nimda.Amm.exe`.
5. Hacer clic en **Save As** (Guardar como) y seleccionar el directorio de destino (p. ej. `/home/analyst/`).

b) **Regla de iptables en el router R1 (5 Puntos):**
```bash
sudo iptables -I FORWARD -p tcp -d 209.165.202.133 --dport 6666 -j DROP
```
*Explicación de parámetros:*
- `-I FORWARD`: Inserta la regla al inicio de la cadena `FORWARD` (tráfico que atraviesa el router).
- `-p tcp`: Especifica el protocolo de transporte TCP.
- `-d 209.165.202.133`: Especifica la dirección IP de destino a bloquear.
- `--dport 6666`: Especifica el puerto de destino 6666.
- `-j DROP`: Descarta los paquetes sin enviar respuesta de rechazo.

---

### Solución Pregunta 9: Análisis de Logs, Integridad HASH e Inyección SQL
**Puntuación: 10 Puntos**

a) **Inyección SQL e Integridad HASH (5 Puntos):**
- **Inyección SQL (SQLi):** Ocurre cuando una aplicación web no valida ni sanitiza las entradas del usuario, permitiendo que un atacante inyecte sentencias SQL (ej. `' OR 1=1 --`) a través de formularios o parámetros URL. Esto permite eludir mecanismos de autenticación, extraer tablas completas de la base de datos (nombres de usuario, contraseñas, PII) o modificar datos.
- **Integridad HASH:** Las funciones hash criptográficas son de **una sola vía** y poseen la propiedad del **efecto avalancha** (cualquier cambio mínimo en los datos de entrada altera completamente el hash resultante). Si el valor `sha256sum` calculado tras la descarga coincide exactamente con el valor hash oficial publicado por el autor, se garantiza que el archivo no ha sido alterado ni infectado durante la transmisión.

b) **Uso de `cat` vs. `tail -f` (5 Puntos):**
- `cat`: Imprime en pantalla todo el contenido de un archivo de texto de principio a fin y finaliza inmediatamente la ejecución devolviendo el control al shell. No es práctico para archivos de registro de gran tamaño.
- `tail -f`: Muestra las últimas 10 líneas de un archivo de texto y mantiene el proceso abierto en primer plano, mostrando de forma continua y en **tiempo real** las nuevas líneas que las aplicaciones van escribiendo en el log. Es la herramienta fundamental para el monitoreo activo de eventos.

---

### Solución Pregunta 10: Sandboxing y Respuesta ante Incidentes NIST
**Puntuación: 10 Puntos**

a) **Técnica de Sandboxing (5 Puntos):**
- El *Sandboxing* es una técnica de análisis de seguridad que consiste en ejecutar código no confiable, archivos sospechosos o malware dentro de un entorno virtualizado estrictamente aislado y controlado (la "caja de arena").
- Permite a los analistas observar y registrar el comportamiento dinámico del malware en tiempo real (modificaciones en el Registro de Windows, creación de procesos, archivos creados y conexiones de red C2) sin poner en riesgo la red de producción ni el sistema operativo anfitrión.

b) **Fases del Ciclo de Vida de Incidentes según NIST SP 800-61r2 (5 Puntos):**
1. **Preparación (*Preparation*):** Establecimiento de políticas, herramientas de seguridad, formación del personal y creación del equipo CSIRT antes de que ocurra un incidente.
2. **Detección y Análisis (*Detection and Analysis*):** Identificación de indicadores de compromiso (IoC), validación de alertas generadas por IDS/SIEM y determinación del alcance y prioridad del incidente.
3. **Contención, Erradicación y Recuperación (*Containment, Eradication, and Recovery*):**
   - *Contención:* Aislamiento de los sistemas afectados para evitar la propagación del ataque.
   - *Erradicación:* Eliminación del malware y cierre de las vulnerabilidades explotadas.
   - *Recuperación:* Restablecimiento seguro de los sistemas y servicios a la producción normal.
4. **Actividad Post-Incidente (*Post-Incident Activity / Lessons Learned*):** Reunión de lecciones aprendidas para analizar qué ocurrió, documentar el informe final e implementar mejoras en los controles para prevenir incidentes similares.