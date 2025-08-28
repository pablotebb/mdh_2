(de la tarjeta)



```
Cuando hago: rp-scan -I eth0 --localnet Interface: eth0, type: EN10MB, MAC: 08:00:27:d1:f8:5d, IPv4: 10.0.2.15 Starting arp-scan 1.10.0 with 256 hosts (

https://github.com/royhills/arp-scan

) 10.0.2.2 52:54:00:12:35:02 QEMU 10.0.2.3 52:54:00:12:35:03 QEMU 10.0.2.4 52:54:00:12:35:04 QEMU 3 packets received by filter, 0 packets dropped by kernel Ending arp-scan 1.10.0: 256 hosts scanned in 2.025 seconds (126.42 hosts/sec). 3 responded 

desde una maquina virtual (Kali) para detectar la otra máquina virtual, no me detecta el OUI Vmware
```


Tu pregunta es muy interesante y tiene que ver con cómo se identifican las direcciones MAC en redes virtuales y cómo herramientas como `arp-scan` interpretan el fabricante (OUI) de una tarjeta de red.

Vamos a desglosar lo que estás viendo:

---

### 📌 ¿Qué estás haciendo?

Ejecutas:

```bash
arp-scan -I eth0 --localnet
```

(Aunque probablemente quisiste decir `arp-scan`, no `rp-scan` — puede ser un error tipográfico.)

Este comando realiza un escaneo ARP en la red local usando la interfaz `eth0`. Detecta hosts activos enviando solicitudes ARP y mostrando sus direcciones IP y MAC, además intenta identificar el fabricante basado en el OUI (Organizationally Unique Identifier) de la MAC.

---

### 📌 Resultado obtenido:

```
10.0.2.2        52:54:00:12:35:02       QEMU
10.0.2.3        52:54:00:12:35:03       QEMU
10.0.2.4        52:54:00:12:35:04       QEMU
```

Esto es **totalmente esperado**, incluso si la máquina virtual está corriendo en **VMware**.

---

### ❓ ¿Por qué aparece "QEMU" y no "VMware"?

#### 🔹 Respuesta corta:
**Las direcciones MAC que ves (`52:54:00:...`) pertenecen al rango reservado por QEMU/KVM, no a VMware.**

Pero si estás usando **VMware**, ¿cómo es posible?

---

### 🔍 Explicación detallada

#### 1. **Rango de MAC `52:54:00:xx:xx:xx` → QEMU/KVM**
- El prefijo `52:54:00` está oficialmente asignado a **QEMU** (emulador de máquinas).
- Este rango es ampliamente usado por:
  - QEMU
  - KVM
  - libvirt
  - VirtualBox (en algunos casos, aunque normalmente usa `08:00:27`)
  - **Incluso VMware, en ciertas configuraciones o entornos anidados**

> ✅ **¡Sí, VMware puede asignar direcciones MAC del rango QEMU en algunos escenarios!**

#### 2. **¿Por qué VMware usaría MACs de QEMU?**
No es común, pero puede pasar si:

- Estás en un entorno de laboratorio o nube donde las VMs se gestionan mediante herramientas que usan libvirt o QEMU internamente.
- La VM fue clonada o importada desde un entorno QEMU/KVM.
- La configuración de la VM (`.vmx`) tiene una MAC manualmente definida en ese rango.
- Estás usando una versión de VMware que permite reutilizar rangos comunes para compatibilidad.

#### 3. **¿Cómo identifica `arp-scan` el fabricante?**
`arp-scan` usa una base de datos interna de OUI (basada en la lista oficial de IEEE) para mapear los primeros 3 octetos de la MAC al fabricante.

Por ejemplo:
- `52:54:00` → QEMU
- `00:0C:29` → VMware, Inc.
- `00:50:56` → VMware, Inc.
- `08:00:27` → Cadmus Computer Systems (usado por VirtualBox)

Entonces, si la MAC empieza en `52:54:00`, **no importa si la máquina corre en VMware**, `arp-scan` dirá "QEMU".

---

### ✅ ¿Cómo verificar si realmente es una VM de VMware?

Puedes hacer lo siguiente:

#### 1. **Verifica la MAC en el hipervisor**
- Abre la configuración de la VM en VMware.
- Revisa la dirección MAC de la interfaz de red.
- Si es `52:54:00:...`, entonces fue configurada así manualmente o por un script.

#### 2. **Busca huellas de VMware en el sistema**
Dentro de la máquina virtual objetivo, ejecuta:

```bash
dmidecode -s system-manufacturer
```

Debería devolver:
```
VMware, Inc.
```

También puedes ver:
```bash
dmesg | grep -i vmware
lspci | grep -i vmware
```

Esto confirmará que estás en una VM de VMware, aunque la MAC diga QEMU.

---

### 🔚 Conclusión

> ❌ No detectas el OUI de VMware porque **la dirección MAC no pertenece al rango de VMware**, aunque la máquina virtual sí esté corriendo en VMware.

> ✅ `arp-scan` está funcionando correctamente: está leyendo el OUI (`52:54:00`) y asociándolo a **QEMU**, que es lo correcto según la base de datos de IEEE.

---

### 🛠 Recomendación

Si necesitas identificar correctamente el hipervisor, **no confíes solo en la MAC**. Usa una combinación de:

- `arp-scan` (para descubrir hosts)
- `nmap -O` (detección de sistema operativo y hardware)
- Inspección directa con `dmidecode`, `dmesg`, `lshw`, etc., en las máquinas objetivo.

---

¿Quieres que te ayude a forzar una MAC de VMware en una VM para pruebas? Puedo guiarte paso a paso.






Claro el del vídeo, que estoy siguiendo usa VMWare, yo uso VirtualBox


¡Perfecto! Gracias por aclararlo. Ahora tiene todo el sentido del mundo 😊

### 🔍 Entonces, ¿qué está pasando?

Estás siguiendo un **tutorial o vídeo donde el instructor usa VMware**, y cuando él ejecuta `arp-scan`, detecta máquinas con direcciones MAC que probablemente empiezan en `00:0C:29` o `00:50:56` → **rangos oficiales de VMware**.

Pero tú estás usando **VirtualBox**, y eso explica por qué **tus máquinas virtuales tienen direcciones MAC diferentes**, incluso si `arp-scan` muestra `QEMU` en lugar de `VirtualBox` o `Oracle`.

---

### 🧩 ¿Por qué ves "QEMU" si estás en VirtualBox?

Aunque estés en **VirtualBox**, es posible que veas `QEMU` en el resultado de `arp-scan` por estos motivos:

#### 1. **VirtualBox usa rangos de MAC comunes**
- Por defecto, VirtualBox asigna direcciones MAC que empiezan en: `08:00:27` (asignado a **Cadmus**).
- Pero **`52:54:00`** es un rango muy común en virtualización (QEMU/KVM), y algunas configuraciones o plantillas pueden usarlo.
- Si el tutorial usa una VM exportada o configurada manualmente, podría tener una MAC de QEMU aunque corra en VMware (raro, pero posible).
- O bien, tú estás usando una **máquina base o snapshot** que fue creada con QEMU/KVM y luego importada.

#### 2. **La base de datos de OUI de `arp-scan` no conoce "VirtualBox" como fabricante**
- `arp-scan` no dice "VirtualBox", dice el fabricante basado en el OUI oficial.
- Como `08:00:27` pertenece a **Cadmus Computer Systems**, muchas veces aparece como **"Cadmus"**, no como "VirtualBox".
- Y si por alguna razón la MAC es `52:54:00:xx:xx:xx`, entonces aparecerá como **QEMU**, **incluso si la VM corre en VirtualBox**.

---

### ✅ Ejemplo de MACs por hipervisor

| Hipervisor  | Rango MAC común         | OUI (primeros 3 octetos) | Aparece como en arp-scan |
|------------|-------------------------|--------------------------|---------------------------|
| VMware     | `00:0C:29`, `00:50:56`  | `00:0C:29`               | VMware, Inc.              |
| VirtualBox | `08:00:27`              | `08:00:27`               | Cadmus                    |
| QEMU/KVM   | `52:54:00`              | `52:54:00`               | QEMU                      |

👉 Por eso, si tú ves `52:54:00` → dice **QEMU**, aunque estés en **VirtualBox**.

---

### 🛠 Solución: Usa una MAC "típica de VirtualBox"

Si quieres que tu entorno se comporte más como el del vídeo (aunque no necesario), puedes:

#### 1. **Forzar una MAC de VirtualBox en tu VM**
En VirtualBox, selecciona tu VM → Configuración → Red → Adaptador → Avanzado → Dirección MAC.

Cambia la MAC a algo como:
```
080027A1B2C3
```
(Es decir: `08:00:27:xx:xx:xx`)

> ✅ Así, `arp-scan` mostrará **"Cadmus"** (que es lo esperado para VirtualBox).

#### 2. **O simplemente ignóralo**
Porque:
- El hecho de que diga "QEMU" **no afecta el funcionamiento**.
- Puedes tener una VM en VirtualBox con MAC de QEMU y todo funcionará igual.
- Es solo una etiqueta basada en el estándar IEEE.

---

### 🎯 Conclusión

> 🔹 **No hay ningún problema**: estás usando **VirtualBox**, pero `arp-scan` muestra "QEMU" porque la MAC asignada (`52:54:00`) pertenece a ese rango.

> 🔹 El instructor del vídeo probablemente usa **VMware con MACs oficiales de VMware** (`00:0C:29`), por eso él ve algo distinto.

> 🔹 **Ambos escenarios son válidos**. La diferencia es solo en la dirección MAC asignada por el hipervisor.

---

### ✅ Recomendación final

Si estás aprendiendo pentesting o redes:
- **No te preocupes por el nombre que aparece** (QEMU, Cadmus, VMware).
- Fíjate en:
  - Las IPs activas.
  - Los patrones de red.
  - Cómo se descubren hosts.
- Usa `arp-scan`, `nmap`, `netdiscover`, etc., para practicar.

Y si quieres que tu entorno se parezca más al del vídeo, simplemente configura tus VMs con MACs del rango de VMware (aunque no es necesario ni recomendado para entornos reales).

---

¿Quieres que te dé un comando para cambiar la MAC de tu interfaz en Kali (temporalmente) o en la VM objetivo? Puedo ayudarte.