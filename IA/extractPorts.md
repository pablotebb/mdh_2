

[[01 Reconocimiento, Escaneo, Enumeración]]



Si ejecutaste `type extractPorts` y **no muestra nada** (o dice `bash: type: extractPorts: not found`), eso significa que **la función aún no está cargada** en tu sesión de Bash.

Vamos a solucionarlo paso a paso.

---

### 🔍 ¿Por qué no aparece?

Las causas más comunes son:

1. ❌ No has definido la función en esta terminal.
2. ❌ Añadiste la función a `~/.bashrc`, pero **no hiciste `source`**.
3. ❌ Hay un error de sintaxis en la función (y Bash no la cargó).
4. ❌ Estás en una sub-shell o entorno diferente (como `zsh`, no `bash`).

Vamos a verificar y solucionar cada una.

---

## ✅ Paso 1: Confirma que estás usando Bash

Ejecuta:
```bash
echo $SHELL
```

Debe devolver:
```
/bin/bash
```

Si ves `/bin/zsh` o `/bin/fish`, entonces estás en otra shell.  
En ese caso, tendrías que agregar la función a `~/.zshrc` en lugar de `~/.bashrc`.

Pero si usas **Kali Linux** o Ubuntu normal, lo más probable es que uses `bash`.

---

## ✅ Paso 2: Añade la función correctamente

### Opción rápida (temporal): Pégala directamente en la terminal

Copia y pega **todo esto en tu terminal**:

```bash
extractPorts() {
    ports="$(cat $1 | grep -oP '\d{1,5}/open' | awk '{print $1}' FS='/' | xargs | tr ' ' ',')"
    ip_address="$(cat $1 | grep -oP '^Host: .* \((.*)\)' | head -n 1 | awk '{print $2}')"
    echo -e "\n[*] Extracting information...\n" > extractPorts.tmp
    echo -e "\t[*] IP Address: $ip_address" >> extractPorts.tmp
    echo -e "\t[*] Open ports: $ports\n" >> extractPorts.tmp
    echo "$ports" | tr -d '\n' | xclip -sel clip
    echo -e "[*] Ports copied to clipboard\n" >> extractPorts.tmp
    batcat extractPorts.tmp
    rm extractPorts.tmp
}
```

> ⚠️ Asegúrate de que todo el código se pegue bien (sin saltos ni errores).

---

## ✅ Paso 3: Verifica si ahora existe

Ejecuta:
```bash
type extractPorts
```

Deberías ver algo como:

```bash
extractPorts is a function
extractPorts () 
{ 
    ports="$(cat $1 | grep -oP '\d{1,5}/open' | awk '{print $1}' FS='/' | xargs | tr ' ' ',')";
    ip_address="$(cat $1 | grep -oP '^Host: .* \((.*)\)' | head -n 1 | awk '{print $2}')";
    echo -e "\n[*] Extracting information...\n" > extractPorts.tmp;
    echo -e "\t[*] IP Address: $ip_address" >> extractPorts.tmp;
    echo -e "\t[*] Open ports: $ports\n" >> extractPorts.tmp;
    echo "$ports" | tr -d '\n' | xclip -sel clip;
    echo -e "[*] Ports copied to clipboard\n" >> extractPorts.tmp;
    batcat extractPorts.tmp;
    rm extractPorts.tmp
}
```

✅ ¡Listo! Ahora puedes usar:
```bash
extractPorts allPorts.gnmap
```

---

## ✅ Paso 4 (Opcional): Hazlo permanente (agrega a `~/.bashrc`)

Para no tener que pegarlo cada vez:

1. Abre el archivo:
   ```bash
   nano ~/.bashrc
   ```

2. Ve al final del archivo y pega la misma función.

3. Guarda:
   - `Ctrl + O` → Enter → `Ctrl + X`

4. Recarga:
   ```bash
   source ~/.bashrc
   ```

5. Verifica:
   ```bash
   type extractPorts
   ```

---

## 🛠️ Si aún no funciona: posibles errores

### ❌ Error 1: Falta `xclip` o `batcat`
La función puede fallar si no tienes las herramientas instaladas.

Instálalas:
```bash
sudo apt install xclip bat -y
```

> Nota: `bat` a veces se llama `batcat` en Kali. Si da error, cambia `batcat` por `bat` en la función.

---

### ❌ Error 2: La función tiene un error de sintaxis
Si hay un error, Bash no la define. Puedes verificar con:
```bash
bash -n nombre_del_archivo.sh
```

Pero como la estás pegando directamente, asegúrate de que no falte un `"` o `}`.

---

## ✅ Prueba final

Después de todo, haz:

```bash
extractPorts allPorts.gnmap
```

Y deberías ver algo como:
```
[*] Extracting information...

    [*] IP Address: 10.0.2.2
    [*] Open ports: 22,80,443

[*] Ports copied to clipboard
```

---

### ✅ Resumen

| Paso | Comando |
|------|--------|
| 1. Pegar función | Copia y pega el código completo |
| 2. Verificar | `type extractPorts` |
| 3. Usarla | `extractPorts allPorts.gnmap` |
| 4. Hacerla permanente | Añadir a `~/.bashrc` + `source` |

---

🔁 **Si después de todo esto aún no funciona**, dime:
- Qué distribución usas (Kali, Ubuntu, etc.)
- Qué muestra `echo $SHELL`
- Y qué ocurre al pegar la función

Y te ayudo paso a paso.

