# Recursos y emulación gráfica

## 11. Emulación gráfica: diagnóstico, recursos y resultado funcional

### 11.1 Qué significa la pantalla magenta

Fogg Watch Studio no dibuja una animación falsa de la esfera: `jlufw-emu` ejecuta las instrucciones pi32v2 del `app.bin` y simula llamadas a periféricos. El módulo `crates/jlufw-gui/src/emu_view.rs` sincroniza firmware, packs, reloj, sensores y entradas; muestra framebuffer. `render.rs` intercepta/representa trabajos GPU del firmware. Cuando el recurso externo no está presente o no decodifica, el renderer lo registra en `Renderer::missing` y dibuja un tramado magenta, de forma deliberada. No es un fallo de la GPU del PC, del toolchain ni un render de la interfaz OEM completa.

Las capturas del usuario mostraron dos estados:

- GUI Ubuntu: pestaña Inicio, esfera analógica con áreas magenta, Toolchain pi32v2 listo, sin backup local, 27 imágenes usadas hasta ese momento no presentes. `Ejecutando app.bin - ventana 0x1520ec` y `Comportamiento real, comprobado`.
- GUI Windows: pestaña Simular, UFW `Thunder-V006-Fogg-es-en.ufw`, chip JL701N, 10 miembros, app.bin 1,5 MiB (sin espacio libre en slot según GUI), hora de sistema, controles de pulso/SpO2/pasos/batería/sueño, esfera incompleta, 18 imágenes faltantes en lo visto. Panel «Qué es exacto y qué falta»: 0 de 2.039 imágenes externas, fuente ninguna, esfera ninguna. La diferencia 27/18 refleja imágenes observadas durante distintas sesiones, no distinto número total de recursos ni reparación de nueve imágenes. Los datos de sueño, pulso, pasos, etc. de ese panel son simulados, no lecturas médicas del usuario.

Navegación en GUI: `Herramientas → Simulador interactivo (pi32v2)` o pestaña `Simular`. En izquierda se identifican menú principal (26), herramientas (4), tarjetas (9), ajustes (10) y todas las ventanas (133). Hay controles `Cargar esfera .bin`, `Fuente...`, `Emparejado`, `En marcha`. El UFW se abre por `Archivo → Abrir firmware` o como argumento de inicio. Para gráficos OEM, `Pack UI` abre un `.bin` independiente.

### 11.2 Recursos del UFW y límites demostrados

Extracción real con código Fogg, no mera suposición:

- Ejemplo local `firmware/customizer/crates/jlufw-cli/examples/extract_ui_assets.rs` usa `jlufw::fw_ui::extract_firmware_ui(&app)` y escribe imágenes RGBA como PNG con crate `image`. También genera CSV de cada referencia externa.
- Ejecutado en Windows con `cargo run --locked --release -p jlufw-cli --example extract_ui_assets -- <app.bin> <out_dir>`.
- Entrada: `app.bin` extraído de `firmware/unpacked/Thunder-V006`, localizado mediante `Get-ChildItem ... -Recurse -Filter app.bin`.
- Salida: `firmware/unpacked/Thunder-UI-extracted/`. 21 PNG, `external_descriptors.csv`. Log `logs/extract-thunder-ui.log`. Binario `target/release/examples/extract_ui_assets.exe` (441.344 B).
- Resultado: **21 imágenes internas, 2.039 descriptores externos, 133 ventanas**. El explorador de Windows fue abierto en esa carpeta.

Inventario PNG (los nombres incluyen offset en `app.bin`, no en flash externa):

| Nombre | Dimensiones | Interpretación del código |
|---|---|---|
| `embedded_0000_099bb8_48x62.png` | 48×62 | 0 |
| `embedded_0001_099bc8_48x62.png` | 48×62 | 1 |
| `embedded_0002_099bd8_48x62.png` | 48×62 | 2 |
| `embedded_0003_099be8_48x62.png` | 48×62 | 3 |
| `embedded_0004_099bf8_48x62.png` | 48×62 | 4 |
| `embedded_0005_099c08_48x62.png` | 48×62 | 5 |
| `embedded_0006_099c18_48x62.png` | 48×62 | 6 |
| `embedded_0007_099c28_48x62.png` | 48×62 | 7 |
| `embedded_0008_099c38_48x62.png` | 48×62 | 8 |
| `embedded_0009_099c48_48x62.png` | 48×62 | 9 |
| `embedded_0010_099c58_22x62.png` | 22×62 | Punto |
| `embedded_0011_099c68_22x62.png` | 22×62 | Dos puntos |
| `embedded_0012_099c78_32x62.png` | 32×62 | Barra |
| `embedded_0013_099c88_32x62.png` | 32×62 | Guion |
| `embedded_0014_099c98_33x63.png` | 33×63 | Apóstrofo |
| `embedded_0015_099ca8_32x62.png` | 32×62 | Comillas |
| `embedded_0016_099cb8_70x62.png` | 70×62 | % |
| `embedded_0017_099cc8_114x62.png` | 114×62 | am |
| `embedded_0018_099cd8_114x62.png` | 114×62 | pm |
| `embedded_0019_0ae0c0_112x157.png` | 112×157 | Imagen interna, sin interpretación visual verificada |
| `embedded_0020_0ee2f4_8x8.png` | 8×8 | Imagen interna, sin interpretación visual verificada |

`fw_ui.rs`: `EmbeddedAppImage` reconoce descriptor loc `0xFFFFFFFE`; dirección virtual se convierte a offset real con `va_to_off`, tamaño calculado por codec y `uipack::sniff` para RLE. `ExternalImageDescriptor`: loc `0xFFFFFFFF`; 16 B = loc u32, off u32, w u16, h u16, kind u8, size u24. La estructura conserva dimensión/formato/tamaño, no contiene los píxeles originales. `extract_firmware_ui`, `scan_external_descriptors`, `replace_embedded_image_inplace` y `set_external_descriptor` son APIs reales. No editar el ejecutable original como atajo para ocultar las faltantes.

Primeras filas del CSV:

```csv
index,descriptor,external_offset,width,height,codec,size
0,0ad2c0,000050,22,30,31,1172
1,0ad2d0,0004e4,22,30,31,590
2,0ad2e0,000734,22,30,31,817
3,0ad2f0,000a68,22,30,31,935
4,0ad300,000e10,22,30,31,836
```

Nota: el ejemplo Rust escribe `kind.code()` con formato `{:02x}`, por lo tanto el campo `31` del CSV está en hexadecimal. Consultar el enum `Kind` de esta versión de Fogg para su semántica exacta. Las dimensiones más repetidas incluyen 76×76 (278), 80×80 (171), 100×100 (110), 72×72 (108), 26×40 (51), 22×30 (50), 466×466 (30). Son grupos geométricos, no correspondencia semántica suficiente para reemplazar iconos.

### 11.3 UI pack Thunder de fábrica y reconstrucción

Documentación `docs/ui_packages/README.md` y `crates/jlufw/src/uipack.rs`:

- Magic `55 49 00` = `UI\0`.
- Cabecera de 0x50 B; nombre +0x03 (16 B), versión +0x13 (5 B), build +0x18 (15 B), longitud +0x38 u32 LE, CRC-16 cuerpo +0x3C.
- Codecs GPU documentados: `0x01` RGB565 raw, `0x02` RGBA5658 raw, `0x11` RGB565-RLE, `0x12` RGBA5658-RLE; usar el enum de Fogg real, que contempla valores adicionales según implementación. Raw tiene stride alineado a 4 B. RLE por filas: entrada u32 LE, offset `entry & 0x1FFFFF`, longitud `(entry >> 21) & 0x7FF`; control alto = repetición, bajo = literal, 1..127 píxeles.
- UI de fábrica del Thunder: 9.858.015 B, 2.199 imágenes indexadas documentadas. No hay archivo local del pack ni fuentes OEM.
- La GUI busca automáticamente `docs/ui_packages/downloads/G6_v0.2.2_UI.bin`, `FOXBOX_v0.0.7_UI.bin`, `AM35_v0.0.5_UI.bin`, `KW17_v0.0.3_UI.bin`; no estaban presentes en el repo ni en esa carpeta. Busca además `GoNotoCurrent_4bpp_H51_Font.bin` y `AM05_Kronos Thunder_7242.bin`. No asumir que existen por estar nombrados en el código. `git log --all --oneline -- docs/ui_packages` solo mostró commit de documentación `7a272acd9`; no se encontró pack en historial rastreado.
- `rebuild_for_firmware(wants,packs,name,version,build,strict)` construye un pack al layout esperado. Con `strict=true` deja sin datos los que no tienen match exacto (forma, tamaño, codec y secuencia según matcher), no sustituye arbitrariamente. `external_flash` usa ese modo. `RebuildReport` cuenta exact, similar, too_big, missing. Si hay similares o faltantes, es incompleto y no flashable. Un match geométrico no demuestra identidad de arte; conservar procedencia.

CLI disponible, para analizar archivos locales legítimos (no para enviar al reloj):

```text
jlufw uipack info <pack.bin>
jlufw uipack extract <pack.bin> <out_dir>
jlufw uipack map <fw.ufw|app.bin> <out_dir> <pack.bin>...
jlufw uipack build <fw.ufw|app.bin> <new.bin> <pack.bin>...
jlufw dial <dial.bin> <out.ppm>
jlufw res <pack.res> <out_dir>
jlufw view <screen.view> <out.ppm>
```

`uipack build` necesita al menos un pack de entrada; no puede recrear automáticamente recursos OEM ausentes a partir de descriptores. El usuario ordenó basar todo en Thunder; no ir a buscar modelos distintos de forma indiscriminada. Si se usa un arte reconstruido, dejar marcado como diagnóstico, separado del original.

### 11.4 Investigación secundaria del APK (no adoptada como base)

Se inspeccionó el `base.apk` de CO-FIT como ZIP sin instalar nada adicional. Encontrados en `assets/firmware_font/`:

- `arialuni_U24.bin`: 2.378.284 B. Comienza `55 46 4C 11 2C 4A 24 00 ...` (UFL, byte tipo 0x11, longitud declarada = real). Byte 13 = 116, diferente del layout de tipo 2 Thunder. No probado ni cargado como fuente compatible. Cabe por tamaño, pero eso no prueba compatibilidad.
- `korean_lane.bin`: 1.680.916 B, cabecera `01 00 02 02 09 02 00 04 00 00 00 08 03 00 20 00 ...`; no magic UFL.
- Extraídos a `firmware/unpacked/APK-fonts/`. Otros assets: OTF/TTF de app, imágenes de diales de múltiples resoluciones, `assets/ae/res.zip` (2.617.918 B), mapas/cfg. No se encontró UFW ni pack UI Thunder en el APK por la inspección realizada.
- El usuario insistió en Thunder como base, así que la esfera funcional se generó exclusivamente con recursos de su propio UFW. Los archivos de fuente del APK quedan como material secundario, no fuente adoptada ni enviada al reloj.

### 11.5 Formato de esfera personalizada de Thunder

Documentos `firmware/docs/03-watchfaces.md`, `docs/DIAL_FORMAT_GUIDE.md`, `comp_decomp.py`, `crates/jlufw/src/dial.rs`.

- 466×466, partición custom `0x4A4000..0x594000` de 983.040 B, una sola esfera personalizada por slot.
- `dial_bin_load_header` CPU `0x60551EC` carga cabecera y hasta 24 elementos de 20 B. Header 4 B: longitud PLTable u16 LE, número de elementos u8 y byte de tipo 2. Descriptores y PLTable de tamaños por frame (u32 LE), seguidos de blobs. `use_custom_dial` llama al loader, asigna índice de esfera 7 en CFG+1336, limpia faltantes de esfera anterior y redibuja.
- Tipos: preview 0x01, background 0x02, manos 0x83/84/85, horas 0x09, minutos 0x0A, segundos 0x0B, +0x80 para alpha. Modo comp 4 para imágenes comprimidas, comp 0 para manos raw. Dígitos 10 frames 0..9; `align=9` izquierda, 10 centro, 12 derecha. Consulte las diferencias de pivot doc/implementación para esfera analógica: no se usaron manos en la prueba actual.
- La compresión dial usa cabecera de skip u16 = alto×4, tabla por fila de longitud/offset acumulado y RLE continuo por filas; no confundir con el codec de pack UI. `comp_decomp.py` contiene `compress_rle_rgba_with_header` y compresión RGB, generación de descriptores cerca de línea 1750. La prueba implementó encoder simple de repeticiones que emite exactamente el ancho y genera una cabecera válida. No necesitó Pillow/NumPy; se detectó que PIL no está instalado en Python Windows y se evitó instalarlo.
- Las esferas integradas usan bloques del UI pack externo (no todos dentro de `app.bin`). Doc 03 indica 7 índices de fábrica 0..6; la GUI reciente menciona seis. Revisar comportamiento del firmware si importa ese conteo; no asumir que el texto de la GUI prevalece sobre trazas reales.

### 11.6 Esfera de diagnóstico generada y prueba nativa real

Archivo fuente local creado:
`repos/Fogg/firmware/customizer/crates/jlufw-emu/examples/thunder_diagnostic_dial.rs`

Script de lanzamiento:
`%USERPROFILE%\Aurafit-Lab\scripts\thunder-diagnostic.ps1`

Algoritmo ejecutado:

1. Abrir `Thunder-V006-Fogg-es-en.ufw` con `Firmware::open`, extraer `app.bin` y config.
2. `extract_firmware_ui` recupera los diez dígitos OEM en `0x099bb8 + n*16`, originales 48×62, escalados nearest-neighbor a 72×93. Recuperar dos puntos en `0x099c68`, escalado a 33×93.
3. Crear fondo negro RGBA 466×466, alpha 255, componer los dos puntos en (216,185). Este fondo/posición es generado para diagnóstico, no arte OEM.
4. Tres bloques: 0x02 fondo en (0,0), 0x89 horas en (72,185), 0x8A minutos en (249,185), align 9 y comp 4. Cada bloque numérico contiene 10 imágenes OEM escaladas. Encoder genera filas con RLE y cabecera dial, tabla PL y metadatos. Verificación tamaño menor que partición, `Dial::parse` correcto, tres layers, diez frames en horas.
5. Guardar archivo diagnóstico, render estático `preview.png` (10:08), y luego ejecutar firmware real: `external_flash(&app,&cfg,&[],None)`, insertar esfera en la flash **virtual** `EXT_DIAL`, `Watch::new(&app,cfg,toolchain)`, `boot(ext,true)`, `use_custom_dial()`, `tick(1000)`, `take_frames()`. Guardar último fotograma real `emulated.png`.

Reproducción:

```powershell
$r=Join-Path $HOME 'Aurafit-Lab'
$env:Path="$HOME\.cargo\bin;$env:Path"
Set-Location "$r\repos\Fogg\firmware\customizer"
cargo run --locked --release -p jlufw-emu --example thunder_diagnostic_dial -- "$r\firmware\patched\Thunder-V006-Fogg-es-en.ufw" "$r\repos\Fogg\firmware\sdk-build\toolchain\pi32v2\bin" "$r\firmware\unpacked\Thunder-diagnostic"
```

Salida real del log `logs/thunder-diagnostic-dial.log`:

```text
OEM digit 0: descriptor 099bb8 48x62
OEM digit 1: descriptor 099bc8 48x62
OEM digit 2: descriptor 099bd8 48x62
OEM digit 3: descriptor 099be8 48x62
OEM digit 4: descriptor 099bf8 48x62
OEM digit 5: descriptor 099c08 48x62
OEM digit 6: descriptor 099c18 48x62
OEM digit 7: descriptor 099c28 48x62
OEM digit 8: descriptor 099c38 48x62
OEM digit 9: descriptor 099c48 48x62
Diagnostic dial: 68696 bytes, ...\Thunder-UFW-DIAGNOSTIC-ONLY.bin
Original graphic availability: RebuildReport { exact: 0, similar: 0, too_big: 0, missing: 2039 }
Native firmware window: 1520ec; frames: 10; missing: {}
Native emulated frame saved
```

Archivos en `firmware/unpacked/Thunder-diagnostic/`:

| Archivo | Bytes | Significado |
|---|---:|---|
| `Thunder-UFW-DIAGNOSTIC-ONLY.bin` | 68.696 | Esfera construida a partir de dígitos del UFW |
| `preview.png` | 13.116 | Render estático de referencia mediante `Dial::render` |
| `emulated.png` | 13.132 | Último framebuffer generado por el intérprete real |

Se leyó y visualizó `emulated.png` desde Desktop Commander: fondo negro, números blancos `10:08` centrados, sin magenta, resolución 466×466. La hora 10:08 era la hora por defecto del struct `Clock` de prueba (`2026-01-01`, 10:08:00), no hora local a la que se hizo el test. La ejecución de 10 frames y falta de recursos vacía de esa esfera son evidencia del emulador nativo. No significa que los 2.039 recursos OEM hayan sido recuperados. La interfaz restante todavía puede mostrar magenta. No se validó aún el cambio de minuto en varios timestamps ni toda la navegación. La GUI normal alimenta `host.clock` con hora de sistema cuando está activo `live_clock`.

### 11.7 Último cambio: GUI diagnóstica de Windows, separada

Se decidió no sobrescribir el ejecutable normal. Se creó `scripts/fogg-diagnostic-gui.ps1`, que respalda y modifica **tres archivos fuente locales** de la GUI, añade un binario secundario y lo compila. Backups en:

```text
backups/fogg-gui-before-diagnostic/src_main.rs
backups/fogg-gui-before-diagnostic/src_emu_view.rs
backups/fogg-gui-before-diagnostic/Cargo.toml
```

Cambios exactos:

1. `crates/jlufw-gui/src/emu_view.rs`: el valor por defecto de `dial` ahora consulta `FOGG_DIAGNOSTIC_DIAL` y comprueba que sea archivo existente, antes de probar la esfera OEM de referencia. La búsqueda original sigue como fallback.
2. `crates/jlufw-gui/src/main.rs`: si `FOGG_DIAGNOSTIC_DIAL` está presente, al abrir el firmware selecciona `RightTab::Sim`; título de ventana `Fogg Watch Studio - Thunder diagnostico (no OTA)`. Sin variable, comportamiento habitual. **La etiqueta «no OTA» es solo identificación visual: no se implementó un bloqueo programático de OTA.** No utilizar controles de actualización para esa prueba.
3. `crates/jlufw-gui/Cargo.toml`: binario adicional:
   ```toml
   [[bin]]
   name = "jlufw-gui-diagnostic"
   path = "src/main.rs"
   ```

Compilación registrada `cargo build --locked --release -p jlufw-gui --bin jlufw-gui-diagnostic`, 26,21 s, exit 0, 8 warnings (entre ellos conversión/fallback f32; no error). Log `logs/fogg-diagnostic-gui-build.log`. El original `target/release/jlufw-gui.exe` se dejó sin recompilar en ese paso. Si se recompila en adelante, el nombre normal también incorporará los cambios fuente salvo que se restauren; el comportamiento sin variable está diseñado para mantenerse.

Arranque independiente (ya ejecutado):

```powershell
$r=Join-Path $HOME 'Aurafit-Lab'
$f="$r\repos\Fogg\firmware\customizer"
$env:FOGG_DIAGNOSTIC_DIAL="$r\firmware\unpacked\Thunder-diagnostic\Thunder-UFW-DIAGNOSTIC-ONLY.bin"
Start-Process -FilePath "$f\target\release\jlufw-gui-diagnostic.exe" -ArgumentList ('"'+$r+'\firmware\patched\Thunder-V006-Fogg-es-en.ufw"') -WorkingDirectory $f
```

Estado observado: PID 7776, `MainWindowTitle = Fogg Watch Studio - Thunder diagnostico (no OTA)`, CPU 7,109375 en comprobación. La ventana se detectó después del build. No se ha obtenido captura posterior del contenido de esa ventana diagnóstica desde el usuario, ni se ha verificado visualmente que la GUI esté mostrando la esfera automáticamente. El fotograma `emulated.png` de la prueba independiente sí fue inspeccionado. No confundir esas evidencias.

Alternativa sin recompilar GUI: abrir `jlufw-gui.exe` con UFW ES-EN, pestaña `Simular`, botón `Cargar esfera .bin`, seleccionar `Thunder-UFW-DIAGNOSTIC-ONLY.bin`. No usar `Reloj`/OTA. Esta ruta usa el loader virtual; no envía la esfera a la flash física.
