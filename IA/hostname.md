
[[01 Reconocimiento, Escaneo, Enumeración]]

El comando:

```bash
hostname -I
```

se utiliza en sistemas Linux para **mostrar todas las direcciones IP asignadas a la máquina actual** (es decir, las direcciones IPv4 y, en algunos casos, IPv6, aunque por defecto muestra principalmente IPv4).

### Desglose del comando:

- `hostname`: es un comando que muestra o establece el nombre del sistema (hostname).
- `-I`: es una opción específica que **muestra todas las direcciones IP del host**, excluyendo los bucles locales (como `127.0.0.1`) a menos que no haya otras direcciones disponibles.

---

### Ejemplo de salida:

```bash
192.168.1.100 10.0.0.5
```

Esto significa que la máquina tiene dos interfaces de red activas con las direcciones IP `192.168.1.100` y `10.0.0.5`.

---

### Usos comunes:

- Ver rápidamente la IP local del sistema en una red.
- Usarlo en scripts para obtener la IP automáticamente.
- Diagnosticar problemas de red.

---

### Diferencia con otros comandos similares:

| Comando               | Descripción |
|-----------------------|-----------|
| `hostname`            | Muestra solo el nombre del host. |
| `hostname -i`         | Muestra la dirección IP asociada al nombre del host (puede incluir `127.0.0.1` si no hay resolución correcta). |
| `hostname -I`         | Muestra **todas** las direcciones IP de las interfaces de red (más útil y precisa). |

> 🔹 **Importante**: `-I` (mayúscula i) muestra todas las IPs, mientras que `-i` (minúscula) puede dar resultados inexactos por usar resolución DNS.

---

### Alternativas modernas:

En sistemas con `ip` (parte de `iproute2`), también puedes usar:

```bash
ip a
```

o para solo direcciones IPv4:

```bash
ip -4 addr show scope global
```

Pero `hostname -I` es más simple y directo para obtener rápidamente las IPs.

---

✅ En resumen:  
**`hostname -I` es una forma rápida y confiable de ver todas las direcciones IP asignadas a tu máquina en la red.**