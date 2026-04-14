# Blue-EternalBlue-Walkthrough.md.
## 🎯 Máquina: Blue | IP: 192.168.1.38 | Fecha: 14/04/2026

### 🔍 Enumeración
- Red local: 192.168.1.0/24
- Kali atacante: 192.168.1.39
- Máquina detectada por ARP-scan: 192.168.1.38 (MAC: 08:00:27:1d:62:58 - VirtualBox)

### 📊 Puertos Abiertos (Nmap)
- 135/tcp (MSRPC)
- 139/tcp (NetBIOS)
- **445/tcp (SMB) - Microsoft Windows 7 - 10**
- 49152-49156/tcp (MSRPC dinámicos)

### 💥 Explotación
- **Vulnerabilidad:** EternalBlue (MS17-010)
- **Herramienta:** Metasploit (exploit/windows/smb/ms17_010_eternalblue)
- **Payload:** windows/x64/meterpreter/reverse_tcp
- **Resultado:** Shell de Meterpreter con privilegios NT AUTHORITY\SYSTEM

### 🔓 Post-Explotación y Crackeo
- **Hash NTLM de Jon:** `ffb43f0de35be4d9917ac0cc8ad57f8d`
- **Herramienta de crackeo:** John the Ripper (formato NT)
- **Diccionario:** rockyou.txt
- **Contraseña recuperada:** `alqfna22`
- **Tiempo de crackeo:** < 1 segundo

### 🧠 Lecciones Aprendidas
- Importancia del Adaptador Puente en entornos WiFi para la conectividad.
- Identificación de máquinas virtuales por prefijo MAC 08:00:27.
- Flujo completo de un ataque real: Enumeración → Explotación → Post-Explotación → Crackeo.
- Los hashes NTLM sin "salt" son extremadamente rápidos de romper con hardware moderno.
