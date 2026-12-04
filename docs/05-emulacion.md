# Entornos de emulación

### 4.2 Repositorio principal Fogg

- URL: https://github.com/MiguelDLM/Fogg.git
- Clone local: `%USERPROFILE%\Aurafit-Lab\repos\Fogg`
- HEAD registrado antes de modificaciones locales: `87bc1cda3` (`Publish Mascota in the app store`).
- Autor/proyecto de referencia: MiguelDLM/Fogg. Consultar README, documentación y código del checkout local antes de cambiar dependencias o API.
- Repo **ya no está limpio**: se agregaron ejemplos locales y se cambiaron archivos de GUI para compilar un ejecutable diagnóstico separado. No usar `git reset --hard`, `git clean -fdx` ni actualizar a ciegas. Conservar los scripts y respaldos de los archivos fuente.

Estructura útil del repo:

```text
Fogg/
  comp_decomp.py                       # codificación/decodificación de esferas
  dial-designer/                       # diseñador visual
  dial-designer/public/comp_decomp.py
  dial-sender/                         # app Android
  docs/DIAL_FORMAT_GUIDE.md
  docs/protocols/05-WATCHFACE-DIAL.md
  docs/protocols/06-OTA-FIRMWARE.md
  docs/protocols/08-DATA-SYNC.md
  docs/ui_packages/README.md
  firmware/docs/01-flash-memory-and-config.md
  firmware/docs/03-watchfaces.md
  firmware/docs/07-ota-and-updates.md
  firmware/docs/08-ui-and-windows.md
  firmware/docs/09-backup-and-modding-guide.md
  firmware/docs/10-other-models.md
  firmware/tools/jl_ufw.py
  firmware/patches/index.json
  firmware/patches/thunder_v006/es-en.fpatch
  firmware/patches/thunder_v006/intl.fpatch
  firmware/sdk-build/setup-toolchain.sh
  firmware/sdk-build/toolchain/pi32v2/bin/    # SDK nativo Windows instalado aquí
  firmware/customizer/Cargo.toml
  firmware/customizer/Cargo.lock
  firmware/customizer/crates/jlufw/src/fw_ui.rs
  firmware/customizer/crates/jlufw/src/uipack.rs
  firmware/customizer/crates/jlufw/src/dial.rs
  firmware/customizer/crates/jlufw-emu/src/dis.rs
  firmware/customizer/crates/jlufw-emu/src/watch.rs
  firmware/customizer/crates/jlufw-emu/src/render.rs
  firmware/customizer/crates/jlufw-emu/tests/patches.rs
  firmware/customizer/crates/jlufw-emu/examples/play.rs
  firmware/customizer/crates/jlufw-emu/examples/ui_map.rs
  firmware/customizer/crates/jlufw-emu/examples/missing.rs
  firmware/customizer/crates/jlufw-gui/src/main.rs
  firmware/customizer/crates/jlufw-gui/src/emu_view.rs
  firmware/customizer/crates/jlufw-gui/src/pack_view.rs
  firmware/customizer/crates/jlufw-ble/src/ops.rs
  firmware/customizer/crates/jlufw-mods/src/lib.rs
  firmware/customizer/target/release/jlufw.exe
  firmware/customizer/target/release/jlufw-gui.exe
  firmware/customizer/target/release/jlufw-gui-diagnostic.exe
```

Crates relevantes: `jlufw` (contenedores, extracción, codecs y UI), `jlufw-cli` (herramienta CLI), `jlufw-ble` (comunicación BLE), `jlufw-mods` (compilación de mods), `jlufw-emu` (intérprete pi32v2 y periféricos virtuales), `jlufw-gui` (Fogg Watch Studio, editor, simulador y asistente de proyecto).

Construcción Windows registrada:

```powershell
$r=Join-Path $HOME 'Aurafit-Lab'
$env:Path="$HOME\.cargo\bin;$env:Path"
Set-Location "$r\repos\Fogg\firmware\customizer"
cargo build --locked --release --bin jlufw --bin jlufw-gui
cargo test --locked --release -p jlufw --lib
```

Build inicial tardó 3m10s; `jlufw.exe` 3.055.616 B y `jlufw-gui.exe` 8.189.440 B. Tests 15 aprobados, 0 fallidos. Una prueba opcional dependiente de recursos pudo omitirse internamente; no interpretar el resultado como cobertura visual completa. Logs: `logs/fogg-build.log`, `logs/fogg-core-tests.log`.


## 10. Emulador: Linux histórico y Windows actual

### 10.1 Linux: instalación realizada, no volver a duplicarla

Por seguir `setup-toolchain.sh` del repo se instaló WSL3.0.5.0, kernel 6.18.58.1-1, Ubuntu 26.04.1 LTS x86_64 WSL2. El usuario Linux por defecto quedó root por instalación `--no-launch`. No es necesaria una reinstalación para el flujo actual. Se instalaron `build-essential curl ca-certificates git python3 python3-venv pkg-config libssl-dev libdbus-1-dev xz-utils file`, Rust/Cargo 1.93.1 vía apt. Logs `setup-wsl*.log`, `setup-ubuntu.log`, `setup-linux-deps.log`, `setup-linux-rust.log`.

Toolchain Linux oficial `https://pkgman.jieliapp.com/s/linux-toolchain`, archivo `tools/jieli-linux-toolchain.tar.xz` 26.027.508 B, SHA-256 `a1545cddbc451a06bac43eb5cd96d831470c42a97c5c0b1f98879a20fc7647bd` coincide con hash fijado en script Fogg. Extraído a `/opt/aurafit-toolchain/jieli-linux-toolchains-20260730.1/pi32v2/bin`. LLVM/Clang 4.0.1, objdump registra `pi32`, `pi32v2`, `q32s`. El primer chequeo esperaba `llvm-objdump`, pero el nombre Linux válido fue `objdump`.

Se creó copia Linux-native mediante `git archive` de carpetas `firmware/customizer`, `firmware/mods`, `firmware/patches`, `firmware/sdk-build`. Tar `transfer/fogg-linux-source.tar`. Extracción `/opt/aurafit-fogg`, OEM copiado a ruta esperada por tests; symlink de SDK bajo `firmware/sdk-build/toolchain/jieli-linux-toolchains-20260730.1`. Scripts Windows `scripts/install-jieli.sh`, `scripts/test-fogg-linux.sh`, `scripts/launch-fogg-linux.sh`. El Linux repo/copia es histórico, no tiene los últimos cambios de la GUI diagnóstica Windows.

Prueba efectuada:

```bash
cd /opt/aurafit-fogg/firmware/customizer
cargo test --locked --release -p jlufw-emu --test patches -- --nocapture
```

Resultado real: `1 passed; 0 failed; 0 ignored`, runtime test 6,55 s, build 2m30s. No hubo omisión del test principal. Se verificaron ES-EN e intl:

| Variante | Direcciones de parche vigiladas | Ejecutadas durante boot + 60 s | MEM 07F4 | bloque 07F1 |
|---|---:|---:|---:|---:|
| es-en | 18.288 | 0 | 3.028 B | 2.936 B |
| intl | 8.823 | 0 | 3.028 B | 2.936 B |

El test comprueba reconstrucción del patch, hash/CRC, arranque, 60 s virtuales, lectura RAM `07F0` (4 B), capacidades `07FE`, consulta app store `07F4` y prueba de imagen/bloque `07F1`. Instalación `notas.fapp` **omitida** porque `/opt/aurafit-fogg/firmware/apps/notas/build/notas.fapp` no estaba compilada. No afirmar test de instalación de apps aprobado. Log `logs/fogg-linux-emulation.log`. No es una validación de compatibilidad con el Explorer.

GUI Linux: `cargo build --locked --release -p jlufw-gui --features eframe/x11,eframe/wayland`, 6m07s, `GUI_BUILD_OK` y ventana WSLg detectada `Fogg Watch Studio (Ubuntu)`. Variables `DISPLAY=:0`, `WAYLAND_DISPLAY=wayland-0`. Advertencias:

```text
libEGL warning: failed to get driver name for fd -1
libEGL warning: MESA-LOADER: failed to retrieve device information
MESA: error: ZINK: failed to choose pdev
libEGL warning: egl: failed to create dri2 screen
```

La ventana sí se abrió; no confundir esas advertencias con la ausencia de gráficos del firmware. Segundo arranque por software inicialmente falló por `Library libxkbcommon-x11.so could not be loaded`. Se instaló `libxkbcommon-x11-0` y `libxcb-xkb1`. Se ejecutó con `env -u WAYLAND_DISPLAY LIBGL_ALWAYS_SOFTWARE=1 GALLIUM_DRIVER=llvmpipe MESA_LOADER_DRIVER_OVERRIDE=swrast ...`. El explorador de archivos de la GUI Linux fallaba porque `rfd` usa `xdg-portal`; se instalaron `xdg-desktop-portal` 1.21.1+ds-1ubuntu3.1 y `xdg-desktop-portal-gtk` 1.15.3-2ubuntu1, ambos servicios comprobados activos. No hace falta seguir resolviendo WSLg para el objetivo actual. Logs `setup-linux-gui.log`, `setup-linux-xkb.log`, `fogg-linux-gui.log`, `fogg-linux-gui-software.log`.

### 10.2 Windows: corrección importante y resultado actual

El error de planificación fue instalar Ubuntu antes de validar el SDK nativo. El usuario se quejó con razón por el tiempo y el disco. Al revisar `crates/jlufw-emu/src/dis.rs` y `crates/jlufw-mods/src/lib.rs`, se confirmó que Fogg contempla `objdump.exe`, `clang.exe` y `ld.exe`. `find_toolchain` busca binarios en ruta directa, `hint/pi32v2/bin` y subdirectorios. `Dis::new` acepta `objdump`/`objdump.exe`; ejecuta `-d -mcpu=r3` sobre ELF temporal construido a partir de bytes de app.

Descarga oficial Windows:
https://pkgman.jieliapp.com/s/win-toolchain

Archivo descargado en `tools/jieli-windows-toolchain.download`, 52.860.672 B; SHA-256 `399bd518a28e47a7a0394506cebd5bf658748a58cd6b7c02512e24b4b88c5a5e`. Es un PE Inno Setup x86, versión instalador 2.5.3.0, producto `JL toolchain`, fecha de compilación PE 2018-06-14. No es la misma distribución que el Linux 20260730.1. El instalador muestra dos diálogos en chino: instalación para usuario actual, abrir/cerrar Code::Blocks antes, y Code::Blocks no encontrado en el registro. **No se instaló Code::Blocks**. Se extrajo el contenido del instalador públicamente disponible con `innoextract` en el WSL ya instalado, sin ejecutar sus pasos de instalación. Esto fue una extracción de archivo, no una modificación de autenticación ni del registro de la app.

Se instaló innoextract y sus pequeñas dependencias Boost (4 paquetes apt). Script `scripts/extract-jieli-windows.sh` original se detuvo en la canalización `grep | head` bajo `set -euo pipefail`, antes de crear carpeta de salida; se corrigió ejecutando extracción directamente. Comando final registrado:

```powershell
wsl -d Ubuntu -- innoextract --extract --quiet --output-dir /mnt/c/Users/<usuario-local>/Aurafit-Lab/tools/jieli-windows-extracted /mnt/c/Users/<usuario-local>/Aurafit-Lab/tools/jieli-windows-toolchain.download
```

Exit 0, extracción 39,91 s. Inventario `logs/jieli-windows-contents.log`; registro inicial `logs/jieli-windows-extract.log`. Binarios correctos:

```text
%USERPROFILE%\Aurafit-Lab\tools\jieli-windows-extracted\C$\JL\pi32\bin\llvm-objdump.exe
%USERPROFILE%\Aurafit-Lab\tools\jieli-windows-extracted\C$\JL\pi32\bin\clang.exe
%USERPROFILE%\Aurafit-Lab\tools\jieli-windows-extracted\C$\JL\pi32\bin\pi32v2-ld.exe
```

No utilizar `mc/or32-uclinux/bin/objdump.exe`, es de otra arquitectura. Se copiaron los archivos de `pi32/bin` a la ubicación Fogg `repos/Fogg/firmware/sdk-build/toolchain/pi32v2/bin`. Se copiaron `llvm-objdump.exe` como `objdump.exe`, y `pi32v2-ld.exe` como `ld.exe` para el nombre esperado. Verificación directa:

```text
LLVM version 4.0.1 (DEBUG build)
Default target: i686-pc-windows-msvc
Registered Targets: f59, f95, pi32, pi32v2, q32s
clang version 4.0.1
GNU ld 2.26.51.20160621
```

El resultado decisivo fue abrir Fogg Windows, cargar ES-EN y ver en captura de pantalla del usuario `Ejecutando app.bin - ventana 0x1520ec`, `Comportamiento real, comprobado`, chip JL701N y panel de Simular. Luego se ejecutó con éxito el ejemplo de diagnóstico gráfico nativo (sección 11). La compilación de mods C completa usando el linker Windows y la suite de parches completa en Windows no se ha repetido todavía; no confundir desensamblado validado con compatibilidad total de compilación SDK. Puede mantenerse Ubuntu como respaldo hasta comprobarlo, pero la emulación gráfica ya funciona sin él.
