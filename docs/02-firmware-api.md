# Obtención del firmware original

## 5. Investigación del firmware original Explorer (etapa agotada)

Se estudió la aplicación CO-FIT, su código descompilado, catálogos de equipos, tráfico de red y mecanismos de reparación. El objetivo era obtener un firmware OEM antes de cualquier modificación. Se intentaron versiones de APK 2.0.9.4, 2.0.9.5, 2.0.9.9, 2.1.1.6 y 2.1.3.9, con certificados coincidentes según el contexto anterior. No apareció stock V102. Esta etapa se registra para evitar repetirla.

API documentada por Fogg en `docs/protocols/06-OTA-FIRMWARE.md`, sección 13:

```text
POST https://api.iot-solution.net/kotlinweb/ble_firmware_version/latest
Content-Type: application/x-www-form-urlencoded
```

La app usa `bleName`, `flag`, `version`, `macAddress`, `androidVersion`, `appPlatform`, `projectId`, `uiPackVersion`, `valid`. Para reparación oficial se utiliza versión `0`, `valid=N`; para actualización, la versión del dispositivo. En referencia Thunder se documenta `projectId=2`, `appPlatform=0`, y el fabricante devuelve `fileName`, `fileSize`, `fileUrl`, `version`. El campo MAC podía ir vacío en la consulta documentada del Thunder; no hace falta reproducir identidades de otros dispositivos. Un flag desconocido puede retornar código 3004. La consulta del Explorer debe conservar su identidad verdadera. No iniciar OTA ni falsear una identidad de dispositivo para forzar aceptación.

Resultados anteriores para Explorer (resumen del trabajo preservado):

- `ble_firmware_version/latest`: respuesta `code:0`, `data:null`.
- `ble_extra_pack_version/latest_ui`, `latest_font` y `latest_agps`: respuestas `code:0`, `data:[]`.
- Catálogo: ID 1955 `G6_AURAFIT_EXPLORER`, ID 3008 `G6_AURAFIT_EXPLORER_NEW`, AM05/JL/466×466. Nota del modelo NEW `刘峻飞-兼容心率` (compatibilidad de frecuencia cardíaca); no prueba de cambio exacto de hardware. Listados de versiones total 0.
- Proyecto 84: no se encontró paquete OEM disponible. Variantes de servicio HTTP: principal 204, USA 403, OSS 200 TLS, según contexto antiguo; no interpretar códigos de conexión como existencia de archivo.
- Reparación oficial CO-FIT fue aceptada como operación y se reportó reset de ajustes, pero no se obtuvo descarga de firmware. Código de reparación omitido.
- `pair.resource` 146.201 B: caché/recursos PNG, modelos `caffemodel`/`prototxt`, no firmware ejecutable.
- AGPS recuperado 113.421 B, SHA-256 `75b086af62f6e63c514a6a68d2a5cb68266150cb4c8eafa93bbd86d015f6478e`: datos de asistencia GPS, no firmware del procesador principal.
- Fogg documenta también lista vacía de `latest_ui` y `latest_font` del Thunder. El desarrollador obtiene sus recursos OEM originales mediante backup de la flash externa de un reloj Thunder, no del UFW.

Fuente de los datos de esta sección: contexto técnico de las fases anteriores y documentación local de Fogg leída directamente para Thunder. No se ha recuperado cada respuesta HTTP original como evidencia primaria en este documento. La búsqueda anterior no produjo el UFW. La revisión dirigida de la ruta OTA del APK se reabre por recomendación del mantenedor.

## APK y capturas

### 9.1 Transferencia ADB

```powershell
$r=Join-Path $HOME 'Aurafit-Lab'
adb pull /sdcard/Download/AuraFit_MOD "$r\apk"
adb pull /sdcard/Download/AuraFitHCI "$r\captures\hci"
```

Se recuperaron `base.apk` (244.934.104 B), `split_config.arm64_v8a.apk` (32.424.106 B), split xxhdpi (641.520 B en el PC, no necesariamente adjunto al chat), script `apk/AuraFit_MOD/firmware/fetch_explorer.mjs` (2.158 B) y las dos capturas HCI. Verificar ubicaciones con `Get-ChildItem` si el nesting de `adb pull` difiere.

### 9.2 HCI

| Archivo | Bytes | Registros | ACL |
|---|---:|---:|---:|
| `btsnoop_hci_20261201_055501.log` | 861.813 | 7.161 | 3.268 |
| `btsnoop_hci_20261201_091240.log` | 1.486.109 | 14.387 | 8.689 |
| Total | 2.347.922 | 21.548 | 11.957 |

El SHA-256 de la primera captura reportado anteriormente fue `bdb9e38f60958a5a64dffe1a733162573f703d7d815e7660eff1ae429e7f7b75`. El inventario al final de este documento calcula hashes directamente sobre los adjuntos disponibles ahora. Son capturas de **todos los dispositivos**, no solo Explorer.

Parser preliminar: `scripts/hci-metadata.py`, resultado `docs/explorer-hci-metadata.json`. DLT 1002/H4, magic `btsnoop\0`; reensamblado ACL PB no produjo CIDs L2CAP fiables (muchos `xxff`), posiblemente filtrado Android o error del parser. Un MTU 512 apareció pero no se atribuyó al reloj. No hay inferencia fiable de mapa de memoria a partir de esas capturas. Próximo análisis opcional: identificar conexión LE por eventos de conexión y handles/duración, separar solo el reloj y respetar filtrado. No extraer datos de salud/ubicación innecesarios. No instalar Wireshark/tshark sin comprobar si es imprescindible; al corte anterior no estaba en PATH. Un intento previo de control de captura PCAPdroid desde ADB fue bloqueado por la herramienta; no buscar atajos para eludirlo.

Capturas PCAPdroid existentes en los adjuntos, ver inventario del final. Los `.keylog` contienen material sensible de sesión TLS: no incluir sus contenidos, no publicar ni enviar a servicios externos. El objetivo técnico no requiere duplicarlos en el Markdown.

## Siguiente análisis (no ejecutado)

Descompilar el APK base y sus splits con JADX. Seguir la ruta de la actualización desde el modelo y la versión reportados hasta el cliente HTTP, la URL efectiva, los interceptores, la selección de región/proyecto y la respuesta que contiene el enlace de descarga. Revisar manifiesto, recursos, configuraciones remotas y bibliotecas nativas si la ruta Java/Kotlin delega en ellas. Registrar clase, método, firma, versión de APK y referencia reproducible; contrastar con las capturas locales del propio dispositivo. No repetir llamadas sin evidencia de un endpoint o parámetro diferente; no enviar identificadores, tokens ni capturas a terceros. La inspección previa no demostró que se hayan rastreado todos los caminos OTA.
