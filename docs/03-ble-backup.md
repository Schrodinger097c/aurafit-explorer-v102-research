# Evidencia de comunicación y copia de seguridad

## 6. Identidad y comunicación del Explorer: resultados directos

### 6.1 Identidad

| Campo | Resultado |
|---|---|
| Nombre BLE | AURAFIT Explorer |
| Familia/proveedor | JL |
| Plataforma | AM05 |
| Flag | `G6_AURAFIT_EXPLORER_NEW` |
| Identidad firmware | `G6_AURAFIT_EXPLORER_NEW_V102` |
| Firmware reportado | 1.0.2 (`01 00 02`) |
| UI | 0.0.1 (`00 00 01`) |
| GPS | 0.0.9 (`00 00 09`) |
| Idioma SMA | `020F=05`, español según decodificación de referencia |
| SDK RCSP | 9 |
| RCSP version | `0x0102` (258) |
| VID/PID RCSP | `0x0002` / `0x0081` |
| Banco de actualización | Single copy; no doble banco; requiere loader |
| Update obligatorio | No |
| Batería último REA | 100% |
| RSSI último REA | −52 dBm |
| Manufacturer company ID BLE | 1494 (`0x05D6`) |

La dirección BLE está en los registros locales de sesión; el resumen público omite el valor completo para evitar duplicar identificadores. Obtenerla por escaneo del dispositivo real propio en el siguiente chat. En este proyecto se conocía una MAC concreta, ver `logs/explorer-rea-live.log` o `explorer-pc-ble-info.log`.

### 6.2 GATT

Servicios visibles durante escaneo Windows: tres servicios, cinco características.

| Servicio | Característica | Propiedad |
|---|---|---|
| `00001800-0000-1000-8000-00805f9b34fb` | `2A00` | READ / WRITE |
| `0000ae00-0000-1000-8000-00805f9b34fb` | `AE01` | WRITE_WITHOUT_RESPONSE |
| mismo AE00 | `AE02` | NOTIFY, CCCD 2902 |
| `6e400001-b5a3-f393-e0a9-e50e24dcca9e` | `6e400002-b5a3-f393-e0a9-e50e24dcca9e` | WRITE / WRITE_WITHOUT_RESPONSE |
| mismo Nordic UART | `6e400003-b5a3-f393-e0a9-e50e24dcca9e` | NOTIFY, CCCD 2902 |

SMA en canal Nordic y RCSP en AE00. No se expuso una característica de lectura directa de flash. Se comprobó autenticación mutua E1 normal con el reloj propio y consulta INFO `0x03`. No se reprodujeron secretos ni se eludió autenticación.

### 6.3 Diagnósticos previos V6–V10 (archivos originales reabiertos)

- `explorer-v102-diagnostico.txt`: `RCSP INFO 0x03` aceptado; consulta SYS_INFO `0x07` de almacenamiento devuelve atributo 0x02 con 21 bytes a cero. No equivale a capacidad real cero. Consulta flash externa `0xD6`: estado `0x02`, no aceptada. No se leyó flash interna.
- `explorer-v102-v6-capacidades.txt`: `0xD9` estado `0x02`, consulta de configuración de capacidades no aceptada.
- `explorer-v102-v7-sma.txt`: `0301 READ` respuesta de 228 bytes incluyendo sobre SMA; bloque capacidades 219 bytes, parser V1 inicial no reconoció lista.
- `explorer-v102-v8-sma.txt`: mapa binario; marcadores nombre en offset 26, JL en 61, AM05 en 64 y flag NEW en 69; falla de parsing en offset 24.
- `explorer-v102-v9-sma.txt`: parser corregido reconoce prefijo FF de Explorer. 10 claves de sincronización `05FF 0502 0503 0504 050D 0507 0505 050E 0509 050B`. Buffer IO 1018 B, dial formato 99, claves de archivo conocidas ninguna anunciada. Inicio flags B offset 156, 63 B restantes. `MusicTransfer=0`, `EbookTransfer=0`, `SDCardInfo=0`, `OTAFile=0`, `GPSFirmwareFile=1`, `AudioBooks=0`, `AppStore=0`.
- `explorer-v102-v10-gps.txt`: `0264 READ` GPS 0.0.9, `0204 READ` firmware 1.0.2, `0217 READ` UI 0.0.1. Esto identifica versiones, no bytes de ejecutable.

Ejemplos de tramas de lectura que aparecen en informes originales:

```text
SMA 0204: TX AB 01 00 03 CC A2 02 04 10
          RX AB 11 00 06 E3 24 02 04 10 01 00 02
SMA 0217: TX AB 01 00 03 FC AF 02 17 10
          RX AB 11 00 06 E1 B0 02 17 10 00 00 01
SMA 0264: TX AB 01 00 03 CC 8A 02 64 10
          RX AB 11 00 06 EC B4 02 64 10 00 00 09
SMA 0301: TX AB 01 00 03 5C F0 03 01 10
          RX 228 B total, 219 B de datos
```

El paquete RCSP INFO decodificado reporta 0x08 (modo single copy/loader), 0x09 (no mandatory), 0x0A VID/PID, 0x0D bytes `01 10 02 1c`, 0x13 `90 04`, 0x15 `00000000`. El parser mostró texto extraño al interpretar tipo 2 como nombre cuando contenía bytes de dirección. No usar ese valor como nombre de producto. Atributo 21=0 se relacionó con soporte de transferencia externa en código SDK revisado anteriormente; no es una lectura de tamaño de flash. Cualquier semántica adicional debe sustentarse en el código exacto, no en suposiciones.

### 6.4 REA Windows del 3 de diciembre

Ejemplo local creado: `repos/Fogg/firmware/customizer/crates/jlufw-ble/examples/explorer_rea.rs`. Compilado con `cargo build --locked --release -p jlufw-ble --example explorer_rea`. Binario `target/release/examples/explorer_rea.exe`. Ejecutó escaneo GATT (6 s), conectó al dispositivo propio, descubrió servicios/características, desconectó, y abrió sesión Fogg normal para `ops::info` y 13 lecturas SMA conocidas. Exit 0, 27,61 s. Sin escritura de flash, reset, activación de loader ni modificación de pairing.

| Clave hex | Resultado |
|---|---|
| 0301 | 219 bytes de capacidades |
| 020F | 05 |
| 0204 | 010002 |
| 0217 | 000001 |
| 0264 | 000009 |
| 07FE | vacío |
| 0208 | 0A |
| 0260 | 02 |
| 0241 | BE00000000000000 |
| 0211 | 00 |
| 021D | 00 |
| 020E | 01 |
| 021E | 02 |

`0301` Thunder documentado de 177 B frente a 219 B Explorer: diferencia 42 B; puede incluir distinta longitud de nombres y flags. No prueba de diferente tamaño de flash. Interpretar AOD (`0241`) y fecha (`021E`) con cuidado, porque sus formatos no coinciden con las versiones simplificadas de Thunder.

**Error corregido:** primera pasada CLI guardada en `logs/explorer-rea-sma.log` usó claves sin prefijo interpretadas en decimal y algunas inválidas; descartar sus resultados. El ejemplo Rust usa claves hex correctas. Informe autoritativo del REA: `docs/REA-Explorer-V102-20261203.md`; logs `logs/explorer-rea-live.log`, `logs/explorer-rea-rcsp.log`, `logs/explorer-rea-build.log`.

## 7. Backup: estado real y límites

Se intentó el comando documentado `jlufw ble backup` para el propio reloj, con autorización del usuario, usando la carpeta `backups/Explorer-V102-stock-20261203`. Respuesta literal del CLI:

```text
error: el reloj no lleva el mod «mem-read» (contesta vacío a 07F0)
```

Exit 1. Se creó `internal_flash_2mb.bin` de **0 bytes**. No hay backup válido. No atribuir al Explorer los 2 MiB indicados por el nombre de salida. `07FE` también vacío. El módulo mem-read funciona en Fogg Thunder emulado, no en stock Explorer. Documentación Fogg 09 y 10: mem-read se integra en el firmware. El mantenedor indicó después que v0.9 incluye un parche genérico condicionado a coincidencias de sectores; falta verificar si necesita un UFW local o puede operar sobre el reloj. Ver la actualización del 4 de diciembre.

La ruta normal `jlufw ble update` valida el producto mediante `ufw::check` y marca de modelo. No desactivar comprobaciones, ni usar identificadores falsos, ni hacer fuerza bruta de opcodes. No hay rollback OEM verificado para Explorer. Un backup tras reemplazar la flash no recupera los bytes originales que se sobrescribieron.

Operaciones a evitar durante lectura/diagnóstico: `ble crashdump` / `0706` (borra DEBUG después de leer), reset `0101`/`0609`, shutdown `0222`, escritura de dirección `024C`, operaciones de alta/baja pairing en `0301`, transferencia/escritura `07xx`, activación OTA no autorizada. Establecer sesión normal de lectura mediante `0302`/INFO no implica volver a emparejar. Usar únicamente los comandos documentados pertinentes.
