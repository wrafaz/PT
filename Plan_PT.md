# Plan de Aprendizaje de Pentesting (Redes y Sistemas)
## Hoja de Ruta para Perfiles Senior / Developers

Este documento contiene un plan estructurado de 7 días diseñado para desarrolladores experimentados que desean realizar la transición conceptual hacia la seguridad de redes e intrusión de sistemas, aprovechando un entorno nativo Linux Mint.

---

## 📅 Resumen del Cronograma

| Día | Fase | Objetivo Principal | Herramientas Clave |
| :--- | :--- | :--- | :--- |
| **Día 1** | Configuración de Entorno | Establecer canal seguro y legal de ataque | openvpn, TryHackMe |
| **Días 2-3**| Reconocimiento y Enumeración | Cambiar el chip a atacante (Fase Pasiva/Activa) | nmap |
| **Días 4-5**| Análisis de Tráfico de Red | Visualizar y comprender los protocolos a bajo nivel | wireshark, tcpdump |
| **Días 6-7**| Primera Explotación Manual | Lanzar exploits y gestionar conexiones remotas | msfconsole, netcat |

---

## 🛠️ Requisitos Previos (Consola de Linux Mint)

Antes de comenzar, asegúrate de tener el arsenal básico instalado en tu terminal ejecutando:

```
sudo apt update && sudo apt install -y nmap netcat-traditional metasploit-framework wireshark tcpdump openvpn
```

---

## 🚀 Detalle del Plan de Acción (7 Días)

### 🔹 Día 1: Configuración del Entorno de Laboratorio
El pentesting real requiere objetivos reales pero controlados. Nunca lances herramientas contra activos de internet sin autorización explícita.

1. **Registro:** Crea una cuenta gratuita en TryHackMe (https://tryhackme.com/).
2. **Descarga de credenciales:** Ve a tu perfil, sección Access, y descarga tu archivo de configuración de OpenVPN (ej. tu_usuario.ovpn).
3. **Conexión por Terminal:** Abre una pestaña dedicada de la terminal y arranca el túnel:
   sudo openvpn tu_usuario.ovpn
   *Nota: Mantén esta pestaña abierta. El laboratorio te asignará una IP virtual privada en una interfaz comúnmente llamada tun0.*

---

### 🔹 Días 2 y 3: Bautismo de Fuego (Reconocimiento y Enumeración)
Como desarrollador buscas el flujo correcto (Happy Path); aquí buscarás el comportamiento inesperado.

* **Ruta Guiada:** Inicia el Learning Path llamado "Pre-Security" o "Intro to Cyber Security" en TryHackMe.
* **Práctica con Nmap:** Aprende el comando fundamental para descubrir servicios y versiones:
  nmap -sV -sC -O <IP_OBJETIVO>
  * -sV: Determina la versión del servicio que corre en el puerto.
  * -sC: Ejecuta scripts por defecto de Nmap (NSE) para detectar fallos comunes.
  * -O: Intenta identificar el Sistema Operativo subyacente.

---

### 🔹 Días 4 y 5: Análisis de Tráfico (Ver la red "en crudo")
Para entender el ataque, debes ver los bytes moviéndose por el cable virtual.

1. Abre el analizador de tráfico gráfico desde tu terminal:
   sudo wireshark
2. Selecciona la interfaz tun0 (la de tu VPN).
3. En otra terminal, lanza un escaneo nmap hacia tu objetivo.
4. **Análisis:** Observa cómo se materializan los paquetes SYN, ACK y RST. Comprender el handshake de tres vías de TCP a nivel de red te dará la misma claridad que leer código fuente.

---

### 🔹 Días 6 y 7: Tu Primera Explotación Dirigida
El momento de comprometer el sistema informático de manera controlada.

* **Objetivo:** Busca salas guiadas gratuitas basadas en vulnerabilidades históricas y didácticas (ej. la sala "Blue" orientada al fallo EternalBlue / MS17-010 en el protocolo SMB).
* **Flujo en Metasploit:**
  1. Inicia la consola: msfconsole
  2. Busca el exploit correspondiente: search eternalblue
  3. Selecciona el módulo: use exploit/windows/smb/ms17_010_eternalblue
  4. Configura los parámetros (Tu IP de escucha LHOST y la IP de la víctima RHOST).
  5. Ejecuta: exploit o run
* **Meta:** Conseguir una Reverse Shell (línea de comandos interactiva) con privilegios máximos (NT AUTHORITY\SYSTEM o root).

---

## 🧠 Mentalidad "Senior" para el Éxito

* **El Debugging del Atacante:** En desarrollo, un error de compilación te da un stack trace. En pentesting, un exploit que falla suele mantener un silencio sepulcral. Si algo no funciona, investiga restricciones de red, firewalls intermedios o sutiles diferencias en los service packs del software objetivo.
* **Aprovecha tu trasfondo en .NET:** Cuando ganes acceso a un sistema Windows en fases posteriores, recuerda que saber interactuar con PowerShell y la API nativa te permitirá evadir defensas mucho mejor que cualquier herramienta automatizada prefabricada.