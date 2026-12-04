# Reproducción e inventario local

Las rutas de esta sección son relativas a una carpeta de laboratorio `Aurafit-Lab` bajo el directorio de usuario. Los archivos enumerados como locales no se incluyen en esta publicación.

## 13. Inventario y localización de resultados

### 13.1 Archivos locales prioritarios del PC

| Ruta relativa a `%USERPROFILE%\Aurafit-Lab` | Uso |
|---|---|
| `firmware/original/1719889918330_Kronos_Thunder_V006_CC1165W_ota_release_2406261037.ufw` | OEM referencia inalterado |
| `firmware/patched/Thunder-V006-Fogg-es-en.ufw` | Base de desarrollo ES-EN |
| `firmware/unpacked/Thunder-V006/` | Extracción UFW original |
| `firmware/unpacked/Thunder-UI-extracted/` | 21 PNG y mapa CSV |
| `firmware/unpacked/Thunder-diagnostic/` | Dial diagnóstico, PNG estático y emulado |
| `firmware/unpacked/APK-fonts/` | Fuentes candidatas, no validadas |
| `backups/Explorer-V102-stock-20261203/` | Backup fallido, no restaurable |
| `backups/fogg-gui-before-diagnostic/` | Fuentes GUI previas al cambio |
| `docs/REA-Explorer-V102-20261203.md` | Informe de lecturas reales |
| `docs/explorer-hci-metadata.json` | Metadata HCI preliminar |
| `scripts/hci-metadata.py` | Parser preliminar |
| `scripts/thunder-diagnostic.ps1` | Generar esfera y validar emulador nativo |
| `scripts/fogg-diagnostic-gui.ps1` | Build/lanzamiento GUI diagnóstico |
| `scripts/test-fogg-linux.sh` | Test parches Linux histórico |
| `scripts/launch-fogg-linux.sh` | GUI Linux histórica |
| `scripts/install-jieli.sh` | Extracción SDK Linux histórica |
| `scripts/extract-jieli-windows.sh` | Primera extracción, con error de pipeline anotado |
| `tools/jieli-windows-toolchain.download` | Instalador oficial Windows guardado |
| `tools/jieli-windows-extracted/` | Contenido extraído del instalador |
| `tools/jieli-linux-toolchain.tar.xz` | SDK Linux guardado |
| `transfer/fogg-linux-source.tar` | Copia histórica de fuente Linux |
| `repos/Fogg/firmware/sdk-build/toolchain/pi32v2/bin/` | Toolchain nativo requerido por Fogg |
| `repos/Fogg/firmware/customizer/target/release/jlufw.exe` | CLI nativa |
| `repos/Fogg/firmware/customizer/target/release/jlufw-gui.exe` | GUI original Windows |
| `repos/Fogg/firmware/customizer/target/release/jlufw-gui-diagnostic.exe` | GUI diagnóstica con variable de entorno |
| `repos/Fogg/firmware/customizer/crates/jlufw-ble/examples/explorer_rea.rs` | Barrido real de Explorer |
| `repos/Fogg/firmware/customizer/crates/jlufw-cli/examples/extract_ui_assets.rs` | Extracción gráfica original |
| `repos/Fogg/firmware/customizer/crates/jlufw-emu/examples/thunder_diagnostic_dial.rs` | Generación y prueba de esfera |

### 13.2 Logs

```text
explorer-pc-ble-info.log
explorer-rea-build.log
explorer-rea-live.log             # fiable
explorer-rea-rcsp.log
explorer-rea-sma.log              # pasada incorrecta, descartar resultados
explorer-stock-backup.log
fogg-build.log
fogg-core-tests.log
setup-windows.log
setup-wsl-feature.log
setup-wsl-package.log
setup-wsl.log
setup-ubuntu.log
setup-linux-deps.log
setup-linux-rust.log
setup-jieli-toolchain.log
fogg-linux-emulation.log
setup-linux-gui.log
setup-linux-xkb.log
fogg-linux-gui.log
fogg-linux-gui-software.log
jieli-windows-contents.log
jieli-windows-extract.log
extract-thunder-ui.log
thunder-diagnostic-dial.log
fogg-diagnostic-gui-build.log
```

Todos bajo `logs/`. Algunas rutas/archivos se crearon en pasos previos y pueden haber cambiado después de la última lectura. Verificar existencia y timestamp si se necesitan. Los archivos RCSP/HCI/PCAP pueden incluir identificadores y datos de sesión; no adjuntar contenidos completos a una conversación o servicio externo sin necesidad.


## Límites

Los ejemplos Rust locales y los PNG generados permanecen en el PC de laboratorio. No se han recuperado de nuevo para esta publicación porque el conector Desktop Commander estaba desconectado en el último intento. Los comandos documentados dependen de los ejemplos descritos. No se incluyen binarios propietarios.

## 16. Fuentes y alcance de esta transferencia

**Fuentes primarias accesibles:** conversación reciente (ejecuciones Desktop Commander, inspección de código Fogg y resultados de procesos), capturas de pantalla del usuario, seis archivos TXT de diagnóstico reabiertos durante la creación de este documento, BAT de inicio y `REA-Explorer-V102-20261203.md` leído nuevamente desde el PC. Los hashes OEM/parche y resultados de pruebas corresponden a comprobaciones previas registradas; el SHA original OEM se volvió a verificar al final de la etapa de GUI. Se incluye el historial técnico previo conservado, pero no se dispone de una transcripción íntegra palabra por palabra de las etapas antiguas ni de todas las respuestas HTTP capturadas. Para verificar un dato antiguo usar los archivos fuente enumerados y leerlos directamente. Los datos históricos no verificables se distinguen donde corresponde.
