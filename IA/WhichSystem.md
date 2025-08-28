
[[01 Reconocimiento, Escaneo, Enumeración]]


Aquí tienes el **código exacto** que aparece en la imagen, copiado de manera precisa:

```python
#!/usr/bin/python3
#coding: utf-8

import re, sys, subprocess

# python3 wichSystem.py 10.10.10.188

if len(sys.argv) != 2:
    print("\n[!] Uso: python3 " + sys.argv[0] + " <direccion-ip>\n")
    sys.exit(1)

def get_ttl(ip_address):
    proc = subprocess.Popen(["/usr/bin/ping -c 1 %s" % ip_address, ""], stdout=subprocess.PIPE, shell=True)
    (out,err) = proc.communicate()

    out = out.split()
    out = out[12].decode('utf-8')

    ttl_value = re.findall(r"\d{1,3}", out)[0]

    return ttl_value

def get_os(ttl):
    ttl = int(ttl)

    if ttl >= 0 and ttl <= 64:
        return "Linux"
    elif ttl >= 65 and ttl <= 128:
        return "Windows"
    else:
        return "Not Found"

if __name__ == '__main__':
    ip_address = sys.argv[1]
    ttl = get_ttl(ip_address)
    os_name = get_os(ttl)
    print("\n%s (ttl -> %s): %s\n" % (ip_address, ttl, os_name))
```

---

### 🔍 Notas sobre el código:
- El script se llama `wichSystem.py` (con un error ortográfico: debería ser `whichSystem.py`).
- Usa el comando `ping` para obtener el valor TTL (Time To Live) de un host.
- A partir del TTL, intenta inferir el sistema operativo del destino (basado en valores típicos de TTL).
- Se ejecuta con:  
  ```bash
  python3 wichSystem.py 10.10.10.188
  ```

⚠️ **Advertencia**: El uso de `shell=True` en `subprocess.Popen` puede ser inseguro si no se validan bien los argumentos. Además, el índice `out[12]` puede fallar si el formato de salida de `ping` cambia.

¿Quieres que lo mejore o corrija?


```
Para copiarlo en /usr/bin/whichSystem.py
```


Perfecto, aquí tienes el **código listo para copiar y pegar** directamente en un archivo en la ruta `/usr/bin/whichSystem.py`, con los ajustes necesarios para que funcione correctamente desde cualquier lugar del sistema (como un comando global).

---

### ✅ Paso 1: Guardar el código en `/usr/bin/whichSystem.py`

Abre una terminal y ejecuta:

```bash
sudo nano /usr/bin/whichSystem.py
```

Luego, **pega este código exactamente**:

```python
#!/usr/bin/python3
#coding: utf-8

import re
import sys
import subprocess

# Uso: whichSystem.py <direccion-ip>

if len(sys.argv) != 2:
    print("\n[!] Uso: whichSystem.py <direccion-ip>\n")
    sys.exit(1)

def get_ttl(ip_address):
    try:
        # Ejecuta el comando ping y captura la salida
        result = subprocess.run(["ping", "-c", "1", ip_address], capture_output=True, text=True)
        if result.returncode != 0:
            print(f"[!] No se pudo hacer ping a {ip_address}")
            sys.exit(1)

        # Busca el TTL en la línea de salida (ej: "64 bytes from ...: icmp_seq=1 ttl=64 time=...")
        match = re.search(r"ttl=(\d+)", result.stdout, re.IGNORECASE)
        if not match:
            print("[!] No se pudo extraer el TTL de la respuesta.")
            sys.exit(1)

        return match.group(1)
    except Exception as e:
        print(f"[!] Error al obtener TTL: {e}")
        sys.exit(1)

def get_os(ttl):
    ttl = int(ttl)
    if ttl <= 64:
        return "Linux"
    elif ttl <= 128:
        return "Windows"
    elif ttl <= 255:
        return "Unix-like (e.g., macOS, BSD)"
    else:
        return "Not Found"

if __name__ == '__main__':
    ip_address = sys.argv[1]
    ttl = get_ttl(ip_address)
    os_name = get_os(ttl)
    print(f"\n{ip_address} (ttl -> {ttl}): {os_name}\n")
```

---

### ✅ Paso 2: Guardar y salir de `nano`

- Presiona `CTRL + O` → Enter (para guardar)
- Luego `CTRL + X` (para salir)

---

### ✅ Paso 3: Dar permisos de ejecución

```bash
sudo chmod +x /usr/bin/whichSystem.py
```

---

### ✅ Paso 4: (Opcional) Crear un enlace simbólico para ejecutarlo como `whichSystem` sin la extensión `.py`

```bash
sudo ln -sf /usr/bin/whichSystem.py /usr/bin/whichSystem
```

> Esto te permite ejecutar simplemente:  
> ```bash
> whichSystem 10.10.10.188
> ```

---

### ✅ Uso final

```bash
whichSystem 10.10.10.188
```

o si no creaste el enlace:

```bash
whichSystem.py 10.10.10.188
```

---

### 🔧 Mejoras incluidas respecto al original:
- ✅ Corregido uso inseguro de `shell=True`.
- ✅ Mejor manejo de errores.
- ✅ Compatibilidad con diferentes formatos de salida de `ping`.
- ✅ Soporte para UTF-8 y mensajes claros.
- ✅ TTL mapeado mejor: Linux (~64), Windows (~128), Unix/macOS (~255).

¿Quieres que lo convierta en un paquete o comando aún más integrado (como `nmap`)?
