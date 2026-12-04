# Thunder: UFW y mapa de memoria de referencia

### 4.3 Archivos del firmware original y modificado

| Archivo | Tamaño | SHA-256 |
|---|---:|---|
| `firmware/original/1719889918330_Kronos_Thunder_V006_CC1165W_ota_release_2406261037.ufw` | 2.003.744 B | `a99d72f1f53ea804c0cc86fa059585f0ac703384dd74d025d2480ea8415200ee` |
| `firmware/patched/Thunder-V006-Fogg-es-en.ufw` | 2.003.744 B | `b2c81eb7d63aa238d0aa2de8cf8b9138b8d6ceba494fe94fbdf84f3ab101700a` |

URL OEM del Thunder:
https://api-oss.iot-solution.net/firmwareVersion/1719889918330_Kronos_Thunder_V006_CC1165W_ota_release_2406261037.ufw

Se confirmó el SHA original nuevamente después de compilar la GUI diagnóstica. El parche Fogg ES-EN está en `firmware/patches/thunder_v006/es-en.fpatch` relativo al repo; original/result hash concuerdan con `firmware/patches/index.json`. Resultado de `fpatch info`: 9.746 operaciones y 36.291 B de literales, `app.bin` 1.612.596 B.

Procedimiento reproducible (ya ejecutado, no necesario repetir salvo verificar):

```powershell
$r=Join-Path $HOME 'Aurafit-Lab'
$f="$r\repos\Fogg\firmware"
$oem="$r\firmware\original\1719889918330_Kronos_Thunder_V006_CC1165W_ota_release_2406261037.ufw"
$p="$f\patches\thunder_v006\es-en.fpatch"
Set-Location "$f\customizer"
.\target\release\jlufw.exe info $oem
.\target\release\jlufw.exe fpatch info $p
# Aplicación reproducible en un archivo de salida nuevo, no en el original:
.\target\release\jlufw.exe fpatch apply $oem $p "$r\firmware\patched\Thunder-V006-Fogg-es-en.ufw"
.\target\release\jlufw.exe info "$r\firmware\patched\Thunder-V006-Fogg-es-en.ufw"
.\target\release\jlufw.exe diff $oem "$r\firmware\patched\Thunder-V006-Fogg-es-en.ufw"
# Extracción independiente, ya realizada:
python "$f\tools\jl_ufw.py" unpack $oem "$r\firmware\unpacked\Thunder-V006"
```

Resultados: cabecera y lista CRC correctas; 10/10 miembros UFW correctos. CRC de `app.bin` OEM `0x7182`, parcheado `0x67fd`; solo `flash.bin`/`app.bin` cambiaron. Los nueve miembros restantes, tamaños, offsets y `cfg_tool.bin` coinciden. `uboot.boot` presenta mismatch también en el OEM (`0x22e7` almacenado, `0x9c2b` calculado según parser anterior). No fue causado por el parche; no se ha resuelto si es particularidad del parser o del formato/archivo. No marcarlo como verificado correcto.

### 4.4 UFW desempaquetado, estructura exacta

Resultado directo de `jlufw info` sobre el original: `chip=JL701N`, `total_len=0x1e9320`, 10 miembros, `chipkey=0xb165`. El chipkey es un parámetro de formato del UFW, no prueba de identidad del reloj físico.

| Miembro UFW | Tipo | Offset | Bytes |
|---|---|---|---:|
| flash.bin | 0x00 | 0x0000400 | 1.765.376 |
| info.log | 0x02 | 0x01af400 | 0 |
| uboot.version | 0x37 | 0x01af400 | 32 |
| isd_config.ini | 0x34 | 0x01af420 | 1.083 |
| v_ota.bin | 0x38 | 0x01af860 | 64 |
| ota.bin | 0x64 | 0x01af8a0 | 235.857 |
| script.ver | 0xfb | 0x01e9200 | 27 |
| farg.cfg | 0xfb | 0x01e9220 | 5 |
| blimit.bin | 0xa1 | 0x01e9240 | 144 |
| tail.bin | 0xff | 0x01e92e0 | 64 |

`flash.bin` contiene `uboot.boot` (3.908 B, offset 0xc0), `isd_config.ini` interno (171 B, 0x1004), `app_dir_head` (0x7000), `user_api.bin` (22.888 B, 0x10af) y referencia `key_mac` (0x1ff000, 4096 B). En área app: `app.bin` (1.612.596 B, offset 0x120), `cfg_tool.bin` (935 B, 0x189c54), entradas VM/PRCT/DEBUG/BTIF/EXIF. El tamaño completo del UFW es aproximadamente 2 MB; **no es una imagen de toda la flash externa de 16 MiB**.


## 8. Mapa de memoria Thunder de referencia y riesgos de compatibilidad

Estos datos proceden del Thunder y Fogg; **NO es el mapa físico leído del Explorer**. La meta pendiente es verificar equivalencia donde sea posible sin alterar el reloj.

### 8.1 Interna y RAM

| Región | Dirección/offset | Tamaño/notas |
|---|---|---|
| Flash interna Thunder | 0x000000–0x1FFFFF | 2 MiB |
| app area flash | 0x7000 | Inicio del directorio app |
| app entry CPU | 0x06000120 | XIP, base CPU 0x06000000 |
| VM | 0x1AF000 | 315.392 B |
| DEBUG | 0x1FC000 | 4 KiB |
| BTIF | 0x1FD000 | 4 KiB |
| EXIF | 0x1FE000 | 4 KiB |
| key_mac | 0x1FF000 | 4 KiB |
| `.data` RAM | 0x148040 | app.bin[0x16E51C..0x17E310] |
| Código en RAM | 0x1710E0 | app.bin[0x17E310..0x189B34] |
| SYS | 0x1518B0 | estructura del sistema |
| CFG | 0x158058 | 8.732 B |
| GUI | 0x15BBF0 | según mapa anterior; doc 08 muestra otra base 0x15BFF0 en su texto. Ver constantes del código y corregir discrepancia antes de usar offsets absolutos |

### 8.2 Flash externa Thunder (16 MiB, no cifrada según documentación)

| Inicio | Área | Notas |
|---|---|---|
| 0x000000 | Contactos | 16 KiB |
| 0x004000 | Tracks GPS | 8 sectores |
| 0x018000 | CFG | 16 KiB reservados |
| 0x022000–0x041FFF | Históricos | Ring buffers |
| 0x043000 | AGPS | 512 KiB |
| 0x0C3000 | Firmware GPS | 344 KiB |
| 0x119000 | Branding | 80 KiB |
| 0x12D000 | Fuentes UFL | Capacidad 0x377000 = 3.633.152 B; pack original 3.623.801 B |
| 0x4A4000 | Esfera personalizada | 983.040 B (0xF0000) |
| 0x594000 | UI pack | Capacidad 10.928.128 B; pack original 9.858.015 B, 2.199 imágenes indexadas según documentación |
| 0xEFABDF–0xFFFFFF | Cola libre OEM | 1.070.113 B; comprobada en Thunder, no Explorer |
| 0xF00000–0xF80000 | Imagen estática Fogg | Región elegida por mods |
| 0xF80000–0xF81000 | Icono menú Fogg | Región elegida por mods |
| 0xF81000–0xFE0000 | App store Fogg | Región elegida por mods |
| 0xFE0000–0xFE1000 | XIP probe Fogg | Región de prueba |

Importante: el conteo de 2.039 descriptores en `app.bin` y el de 2.199 imágenes indexadas en el pack de fábrica corresponden a cosas diferentes. El segundo proviene de la documentación, no de un pack presente en el PC.

### 8.3 Comprobaciones de arranque Thunder

- CFG persistente se guarda en 0x018000 cuando `GUI+876` indica cambios. Si falta `GLOBAL_CACHE` en +0 o marca `G6_NEW_Kronos_Thunder` en +7212, `0x6006514` restablece valores y borra historial de salud. Esto está documentado en `firmware/docs/01-flash-memory-and-config.md` y es un riesgo para datos de otro modelo. Aún falta ejecutar una prueba aislada propia con CFG ajeno sintético y registrar escrituras de flash, sin tocar el reloj.
- `ui_pack_validate` (`0x6037F98` en doc) revisa magic `UI\0`, nombre y coincidencia de versión/build en `config.dat`; build Thunder de referencia `0.0.1_20240330_172129`. Una diferencia deja las imágenes deshabilitadas. UI 0.0.1 común entre ambos modelos no demuestra que el pack sea idéntico.
- Fuente original tipo 2 (`UFL`, bit 7 del byte 3), cabecera 40 B, longitud total en +4, 3 secciones según referencia. La ausencia/magic inválido deja la fuente deshabilitada. No falsear cabeceras para hacer pasar un archivo incompatible como OEM.
- Los mods Fogg utilizan la cola libre de Thunder; no asumir que esas direcciones están libres en Explorer.
- Drivers identificados en referencia Thunder: pantalla SH8601A y NA3311; touch CST816S, CHS5816, BL6133; acelerómetro SC7A20, DA267, KX022; óptico VC30F/VC30FX; GPS UC6228 y CC1165W; magnetómetro MMC5603 y QMC6309. Cadenas en firmware no prueban qué componente está montado en el Explorer. `AM05` aparece alrededor de offset decimal 970137; marca `G6_NEW_Kronos_Thunder` en 986182; no se encontró marca Explorer. El usuario sostiene que el hardware es igual, pero aún no se han verificado periféricos ni layout completo.
