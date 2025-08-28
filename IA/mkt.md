
[[01 Reconocimiento, Escaneo, Enumeración]]


La utilidad que estás viendo en la imagen es una **función personalizada llamada `mkt`**, definida en el archivo de configuración de Zsh (`~/.zshrc`). Esta función crea automáticamente tres directorios comunes en pruebas de penetración: `nmap`, `content`, y `exploits`.

---

### ✅ Función `mkt`
```bash
mkt() {
    mkdir {nmap,content,exploits}
}
```

Esta función permite ejecutar simplemente:
```bash
mkt
```
Y se crearán los siguientes directorios en la carpeta actual:
- `nmap/`
- `content/`
- `exploits/`

---

### 🔧 Cómo definirla en tu `~/.zshrc`

1. Abre el archivo `.zshrc` con un editor de texto (por ejemplo, `nano`, `vim`, o `code`):

   ```bash
   nano ~/.zshrc
   ```

2. Agrega la función al final del archivo:

   ```bash
   mkt() {
       mkdir {nmap,content,exploits}
   }
   ```

3. Guarda y cierra el archivo.

4. Aplica los cambios ejecutando:

   ```bash
   source ~/.zshrc
   ```

   O abre una nueva terminal.

5. Prueba la función:

   ```bash
   mkt
   ll
   ```

   Deberías ver los tres directorios creados.

---

### 📝 Notas adicionales

- El uso de `{nmap,content,exploits}` es una forma de expansión de comillas curvas en Bash/Zsh, que equivale a escribir cada nombre individualmente.
- La función es útil para organizar rápidamente un entorno de pentesting.
- Puedes personalizarla si necesitas otros nombres de carpetas.

---

### 💡 Sugerencia: Mejorar la función

Si quieres que solo cree los directorios si no existen, puedes usar:

```bash
mkt() {
    mkdir -p nmap content exploits
}
```

El flag `-p` evita errores si ya existen.

---

¿Quieres que te ayude a agregar más funciones útiles como esta? 😊