


El comando:

```bash
netstat -nat
```

es una herramienta de red común en sistemas Unix/Linux que muestra información sobre las conexiones de red, tablas de enrutamiento, estadísticas de interfaz, etc. Vamos a desglosar lo que hace cada opción:

### Descripción de las opciones:
- **`-n`**: Muestra direcciones y puertos en formato numérico (no intenta resolver nombres de hosts o servicios).  
  Ejemplo: en lugar de mostrar `http`, muestra `80`.

- **`-a`**: Muestra todas las conexiones activas y los puertos en escucha (tanto TCP como UDP), incluyendo aquellos que están esperando conexiones (estado `LISTEN`).

- **`-t`**: Filtra para mostrar **solo conexiones TCP**.

> Nota: Aunque `-t` filtra por TCP, como también usamos `-a`, se mostrarán tanto conexiones TCP activas como los puertos TCP en escucha.

---

### ¿Qué muestra exactamente `netstat -nat`?

Este comando muestra una lista de todas las conexiones TCP activas y los puertos TCP en escucha, con direcciones IP y números de puerto en formato numérico (sin resolución de nombres).

#### Ejemplo de salida:
```bash
Proto  Recv-Q Send-Q Local Address           Foreign Address         State      
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN     
tcp        0      0 192.168.1.10:22         203.0.113.5:54321       ESTABLISHED
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN     
tcp        0      0 127.0.0.1:3306          0.0.0.0:*               LISTEN     
```

#### Explicación de columnas:
- **Proto**: Protocolo (TCP en este caso).
- **Recv-Q / Send-Q**: Datos pendientes de recibir/enviar.
- **Local Address**: Dirección IP y puerto local (el servidor o servicio local).
- **Foreign Address**: Dirección IP y puerto remoto (el cliente o servidor remoto).
- **State**: Estado de la conexión (ej. `LISTEN`, `ESTABLISHED`, `TIME_WAIT`, etc.).

---

### Casos de uso comunes:
1. **Ver qué puertos están abiertos y en escucha** (servicios activos).
2. **Detectar conexiones activas entrantes/salientes**.
3. **Diagnosticar problemas de red o servicios que no responden**.
4. **Buscar conexiones sospechosas** (posible intrusión).

---

### Alternativa moderna:
`netstat` está considerado obsoleto en muchas distribuciones modernas. Se recomienda usar `ss` como reemplazo:

```bash
ss -tuln
```

Donde:
- `-t`: TCP
- `-u`: UDP (opcional)
- `-l`: Mostrar solo puertos en escucha
- `-n`: No resolver nombres

Para replicar `netstat -nat`, puedes usar:
```bash
ss -tln   # solo TCP en escucha
ss -tan   # todas las conexiones TCP (similar a netstat -nat)
```

---

✅ En resumen:  
`netstat -nat` muestra **todas las conexiones TCP activas y puertos en escucha**, con **direcciones y puertos en formato numérico**, útil para diagnóstico de red.