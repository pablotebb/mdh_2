
[[01 Reconocimiento, Escaneo, Enumeración]]


El comando:

```bash
arp-scan -I ens33 --localnet
```

es una herramienta de escaneo de red que utiliza el protocolo **ARP (Address Resolution Protocol)** para descubrir dispositivos activos en una red local. A continuación, te explico cada parte del comando y su funcionamiento:

---

### 🔹 `arp-scan`
Es una herramienta de línea de comandos que envía solicitudes ARP a dispositivos en una red local y muestra las respuestas. Es muy eficaz para descubrir hosts porque ARP opera en la capa de enlace (nivel 2 del modelo OSI), lo que lo hace difícil de filtrar con firewalls comunes.

---

### 🔹 `-I ens33`
- `-I` significa **interface** (interfaz de red).
- `ens33` es el nombre de la interfaz de red que se va a usar para el escaneo.

> 🔎 Nota: `ens33` es un nombre típico de interfaz en sistemas Linux (especialmente en máquinas virtuales con VMware o VirtualBox). Puede variar (por ejemplo, `eth0`, `enp0s3`, etc.). Puedes ver tus interfaces con `ip a` o `ifconfig`.

Este parámetro indica que el escaneo se realizará a través de la interfaz `ens33`.

---

### 🔹 `--localnet`
Este flag le dice a `arp-scan` que escanee **toda la red local** a la que está conectada la interfaz especificada (`ens33`).

- Detecta automáticamente la dirección IP y la máscara de subred de la interfaz.
- Genera y envía solicitudes ARP a todas las direcciones IP dentro del rango de la subred.
  - Por ejemplo, si `ens33` tiene la IP `192.168.1.10/24`, escaneará desde `192.168.1.1` hasta `192.168.1.254`.

---

### ✅ ¿Qué hace el comando en resumen?
Envía **solicitudes ARP** a todos los dispositivos en la misma subred que la interfaz `ens33`. Cualquier dispositivo que esté activo y responda a ARP aparecerá en la salida con:
- Su dirección IP
- Su dirección MAC
- (Opcionalmente) el fabricante basado en el OUI (primeros 3 bytes de la MAC)

---

### 📋 Ejemplo de salida:
```text
Interface: ens33, datalink type: EN10MB (Ethernet)
Starting arp-scan 1.9.7 with 256 hosts (https://github.com/royhills/arp-scan)
192.168.1.1    00:11:22:33:44:55    TP-LINK TECHNOLOGIES CO. LTD.
192.168.1.10   aa:bb:cc:dd:ee:ff    Dell Inc.
192.168.1.15   00:0c:29:1a:2b:3c    VMware, Inc.

3 packets received by filter, 0 packets dropped by kernel.
Ending arp-scan 1.9.7: 256 hosts scanned in 1.80 seconds (142.22 hosts/sec). 3 responded
```

---

### ⚠️ Requisitos y consideraciones
- Necesitas **permisos de root** o ejecutarlo con `sudo`, ya que envía tramas a nivel de red:
  ```bash
  sudo arp-scan -I ens33 --localnet
  ```
- Solo funciona en redes **locales (misma subred)**.
- No escanea hosts que tengan firewalls ARP bloqueando respuestas (poco común).
- Muy útil en pentesting, auditorías de red o inventario de dispositivos.

---

### ✅ Uso común
- Descubrir qué dispositivos están conectados a una red.
- Detectar dispositivos desconocidos (posibles intrusos).
- Verificar asignaciones de IP/MAC.
- Auditoría de red interna.

---

¿Quieres que te muestre cómo instalar `arp-scan` o cómo filtrar resultados?