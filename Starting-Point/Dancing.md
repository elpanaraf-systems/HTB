# Write-up: Dancing (Starting Point - Tier 0)

**Fecha:** 13 de abril de 2026
**Plataforma:** Hack The Box
**Dificultad:** Very Easy
**Objetivo:** Aprender a enumerar y acceder a recursos compartidos mediante el protocolo **SMB** (Server Message Block).

---

## 1. Enumeración (Reconocimiento)

El primer paso consiste en identificar los puertos abiertos y los servicios que se están ejecutando en la dirección IP del objetivo.

# Escaneo de servicios y versiones para identificar el protocolo SMB
nmap -sV 10.129.110.153

Hallazgos técnicos:

    Puerto 445/tcp: Servicio microsoft-ds. Esto confirma que el objetivo usa SMB, el protocolo de Windows para compartir archivos.

## 2. Explotación (Enumeración de SMB)

Para interactuar con el servicio SMB desde mi terminal de Kali Linux, utilizo smbclient. El objetivo es listar los recursos
compartidos (shares) disponibles sin proporcionar una contraseña (acceso anónimo).

# Listar recursos compartidos (-L) con sesión nula o anónima (-N)
smbclient -L 10.129.110.153

Análisis de resultados:
El comando devuelve una lista de recursos. El recurso llamado WorkShares destaca como un objetivo potencial
de configuración personalizada, ya que los demás son administrativos por defecto.
## 3. Acceso y Obtención de la Flag

Una vez identificado el recurso compartido vulnerable, procedo a conectarme para explorar su contenido.

    Conexión al recurso compartido:

smbclient //10.129.110.153/WorkShares

Navegación y Descarga:
Dentro de la consola de SMB, navego por las carpetas de los usuarios hasta encontrar la flag.

    smb> ls
    smb> cd James.P
    smb> get flag.txt

Finalmente, verifico el contenido del archivo descargado en mi terminal de Kali:

cat flag.txt

Lecciones Aprendidas

    SMB Null Sessions: Permitir que usuarios externos listen o accedan a recursos 
    compartidos sin autenticación es un error de configuración crítico.

    Uso de smbclient: Herramienta fundamental para la fase de enumeración en entornos Windows/Samba.

    Seguridad: Los recursos compartidos deben estar protegidos por contraseña y seguir 
    el principio de menor privilegio.
