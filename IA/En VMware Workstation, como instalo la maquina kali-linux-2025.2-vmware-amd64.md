

Para instalar la máquina virtual **Kali Linux 2025.2 VMware (kali-linux-2025.2-vmware-amd64)** en **VMware Workstation**, sigue estos pasos detallados:

---

### ✅ **Requisitos previos**
1. **VMware Workstation Pro o Player** instalado (versión 15.5 o superior recomendada).
2. Descargar la imagen oficial:  
   🔗 [https://www.kali.org/get-kali/#kali-virtual-machines](https://www.kali.org/get-kali/#kali-virtual-machines)  
   → Selecciona **"VMware 64-Bit"** → `kali-linux-2025.2-vmware-amd64.7z`
3. Un programa para descomprimir archivos `.7z` (como **7-Zip** en Windows o **The Unarchiver** en macOS).

---

### 📥 Paso 1: Descomprimir el archivo

1. Descarga el archivo `kali-linux-2025.2-vmware-amd64.7z`.
2. Extrae el contenido con 7-Zip o similar:
   - Al descomprimir, obtendrás una carpeta que contiene:
     - `kali-linux-2025.2-vmware-amd64.vmx` (archivo de configuración de la VM)
     - Varios archivos `.vmdk` (discos duros virtuales)
     - Otros archivos como `.vmxf`, `.nvram`, etc.

> 📁 **Consejo**: Mueve toda la carpeta extraída a una ubicación segura (ej: `C:\VMs\Kali-2025.2`)

---

### ➕ Paso 2: Añadir la máquina virtual en VMware Workstation

#### Opción A: Abrir directamente el archivo `.vmx`
1. Abre **VMware Workstation**.
2. Ve a **File (Archivo) → Open (Abrir)**.
3. Navega hasta la carpeta donde extrajiste los archivos.
4. Selecciona el archivo:  
   `kali-linux-2025.2-vmware-amd64.vmx`
5. Haz clic en **Open**.

#### Opción B: Añadir a la biblioteca
- Después de abrir, la VM aparecerá en tu lista de máquinas virtuales.
- Puedes renombrarla si lo deseas (ej: "Kali Linux 2025.2").

---

### ⚙️ Paso 3: Configuración recomendada (opcional)

Antes de encender la VM, puedes ajustar algunos parámetros:

1. Haz clic derecho en la VM → **Settings (Configuración)**.
2. **Hardware recomendado**:
   - **RAM**: 4 GB (mínimo), 8 GB recomendado.
   - **Procesador**: 2 núcleos.
   - **Disco**: Ya viene con disco virtual (~50 GB), no necesitas cambiarlo.
   - **Red**: NAT (por defecto, ideal para empezar).
3. Asegúrate de que el **CD/DVD** esté desmontado (no debe estar conectado a una ISO).

---

### ▶️ Paso 4: Iniciar la máquina virtual

1. Haz clic en **Power on this virtual machine** (Encender esta máquina virtual).
2. Espera a que cargue el sistema.
3. Inicia sesión con las credenciales predeterminadas:
   - **Usuario**: `kali`
   - **Contraseña**: `kali`

> 🔐 **Importante**: Cambia la contraseña después del primer inicio:
> ```bash
> passwd
> ```

---

### 🧰 Paso 5: Instalar VMware Tools (opcional pero recomendado)

VMware Tools mejora el rendimiento: arrastre y copia de archivos, resolución de pantalla ajustable, sincronización de tiempo, etc.

1. En VMware, con la VM encendida, ve al menú:  
   **VM → Install VMware Tools**
2. En Kali, abre una terminal y ejecuta:
   ```bash
   sudo mount /dev/cdrom /mnt
   cp /mnt/VMwareTools-*.tar.gz /tmp/
   cd /tmp
   tar -xzf VMwareTools-*.tar.gz
   cd vmware-tools-distrib
   sudo ./vmware-install.pl
   ```
3. Sigue las instrucciones (presiona Enter para aceptar opciones por defecto).
4. Reinicia la VM:
   ```bash
   sudo reboot
   ```

> ✅ Nota: En versiones recientes de Kali, a veces ya viene `open-vm-tools` instalado (equivalente open-source). Si es así, no necesitas instalar VMware Tools manualmente.

---

### 🎉 ¡Listo!

Tu Kali Linux 2025.2 ya está funcionando en VMware Workstation.

---

### 💡 Consejos adicionales
- Haz una **instantánea (snapshot)** después de la instalación limpia, para poder restaurarla si algo falla.
- Actualiza el sistema:
  ```bash
  sudo apt update && sudo apt full-upgrade -y
  ```
- Cambia el teclado a tu idioma si es necesario:
  ```bash
  sudo dpkg-reconfigure keyboard-configuration
  ```

---

Si tienes problemas al arrancar (como pantalla negra), asegúrate de que la VM esté configurada en modo **BIOS** (no UEFI) o verifica que la GPU virtual no tenga problemas (prueba desactivar 3D acceleration en Settings → Display).

¿Quieres que te ayude a crear un snapshot o clonar la VM?