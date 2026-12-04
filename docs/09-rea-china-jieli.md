# REA-China 01–05 — JieLi JL701N y Explorer V102

Fecha: 2026-12-04. Investigación de documentación china, evidencia BLE y contraste con Thunder. No se inició OTA ni se modificó el firmware físico.

## 01 — Arquitectura y fuentes del fabricante

- [Guía JL701N, sección 3.4.2](https://doc.zh-jieli.com/KDocs/master/屏融合应用方案入口汇总/穿戴手表JL701N-入门到进阶开发指导/): describe una configuración con 2 MiB internos y, como ejemplo, 16 MiB externos. Las particiones dependen de la placa y configuración de compilación.
- [NOR flash](https://doc.zh-jieli.com/KDocs/master/手表穿戴技术应用文档入口汇总/norflash相关/): JL701N mapea flash externa en [0x04000000,0x06000000) e interna en [0x06000000,0x08000000). Ventanas virtuales, no capacidades instaladas. Las señales SFC de hardware no son arbitrariamente intercambiables.
- [Lista de periféricos validados](https://doc.zh-jieli.com/KDocs/master/屏融合应用方案入口汇总/JL701N穿戴客述问题FAQ/701N_707N_WATCH_外设推荐.html): ejemplos de NOR 128 Mbit incluyen PY25Q128HA-WXH-IR, BY25Q128ASSIG, BY25Q128FSSIG, ZB25VQ128AWEG y XMC25QH128C. No se identificó el modelo instalado en Explorer.
- [FAQ JL701N](https://doc.zh-jieli.com/KDocs/master/屏融合应用方案入口汇总/JL701N穿戴客述问题FAQ/JL701N穿戴客述问题FAQ-aNhJvP/): los recursos externos se pueden excluir del paquete de programación. Refuerza la distinción entre UFW y recursos de flash externa.

## 02 — SDK y consultas

- [Android-JL_Bluetooth](https://gitee.com/Jieli-Tech/Android-JL_Bluetooth).
- [Android-JL_Health](https://github.com/Jieli-Tech/Android-JL_Health).
- [Interfaces de diagnóstico](https://doc.zh-jieli.com/SDKWiki/master/Jieli-Tech/Android-JL_Bluetooth/architecture/basic-func-custom-cmd.html).
- [Gestión de archivos y almacenamiento](https://doc.zh-jieli.com/SDKWiki/master/Jieli-Tech/Android-JL_Health/6-transfer-media/6.1-file-transfer.html).
- [WatchTestTool](https://doc.zh-jieli.com/SDKWiki/master/Jieli-Tech/Android-JL_Health/9-sample-apps/9.2-watch-test-tool.html), v0.9.0, SDK 1.14.0. Proyecto code/tool/WatchTestTool_V0.9.0_SDK_V1.14.0/, APK documentado apk/tool/WatchTestTool_V0.9.0_619_20260202-debug.apk. No se instaló ni ejecutó.
- requestDeviceInfo obtiene datos generales. getDevStorageInfo utiliza GetSysInfoCmd y los modelos DevStorageInfo/DevStorageState, relativos al almacenamiento lógico. No es un lector JEDEC ni un volcado de flash.
- getWatchResourseFileList está documentado en el SDK Health: https://doc.zh-jieli.com/Apps/Wechat/health/zh-cn/master/Development/health/interface_desc.html . No se ha comprobado soporte de esta función en Explorer; un listado de archivos tampoco constituye un volcado de firmware.

## 03 — Evidencia física

Lectura nueva del 4 de diciembre: CLI local Fogg, HEAD 87bc1cda3, jlufw ble info, exit 0, 7.02 s.
Identidad AURAFIT Explorer / JL / AM05 / G6_AURAFIT_EXPLORER_NEW / G6_AURAFIT_EXPLORER_NEW_V102.
Firmware 1.0.2, UI 0.0.1, GPS 0.0.9, batería 80%, RCSP autenticado, versión 258, SDK 9, una copia, loader requerido, sin actualización pendiente, VID/PID 0002/0081. Se omite MAC.

Evidencias históricas (no nuevas lecturas):
- explorer-v102-diagnostico.txt: RCSP SYS_INFO 07 aceptado, 24 B de datos, atributo 02 de 21 B todos cero; D6 estado 02.
- explorer-v102-v6-capacidades.txt: D9 estado 02.
- explorer-v102-v9-sma.txt: SMA 0301 219 B, buffer 1018, dial 99, 10 claves de sincronización; SDCardInfo=0, OTAFile=0, GPSFirmwareFile=1.
- explorer-v102-v10-gps.txt: GPS 0.0.9.

No se interpreta el almacenamiento cero como ausencia de flash física. Los estados 02 se registran como no aceptado sin inferir causa exacta. La herramienta adicional prevista para repetir 07 fue bloqueada antes de ejecutarse; no se intentó eludir el bloqueo. La lectura estándar sí terminó. No se obtuvieron nuevos datos de capacidad física ni se probaron comandos de escritura, actualización o borrado.

## 04 — Contraste con Thunder

| Parámetro | Thunder | Explorer |
|---|---|---|
| Familia de producto | G6 | G6 |
| Plataforma | AM05 | AM05 |
| SoC | JL701N en UFW | JL por BLE; familia JL701N respaldada por investigación OEM, variante exacta no medida |
| Flash interna | 2 MiB | Hipótesis coherente con OEM y SDK, no medida |
| Flash externa | 16 MiB | Hipótesis coherente con OEM y SDK, no medida |
| Capacidades SMA 0301 | 177 B | 219 B |
| Buffer IO | 1018 B | 1018 B |
| Dial | 99 | 99 |
| AGPS | Tipo 9, familia UC6228/CC1165W | Tipo 9, familia compatible; chip concreto no probado |
| UI | 0.0.1 | 0.0.1 |
| Drivers de pantalla, touch, óptico, IMU | Candidatos identificados en UFW | Sin identificar |

Se releyó el test capability_block_answers_0301 de crates/jlufw-emu/tests/facts.rs: verifica 177 B y firma 0903fa63 en Thunder. La longitud de Explorer procede del diagnóstico previo, no demuestra diferencias en memoria física. Los campos coincidentes tampoco demuestran layout idéntico.

Véase [mapa y drivers Thunder](04-thunder-memoria.md). Las regiones de CFG, VM, UI, recursos y zonas libres de mods no se deben trasladar a Explorer sin evidencia. El mantenedor de Fogg confirmó que el parche universal requiere UFW original y coincidencia de sectores. La ausencia de UFW y rollback continúa como bloqueo.

## 05 — Resultado y próximos pasos

Las fases de estudio y comparación se completaron con el material disponible. Fase de comprobación física parcial: lectura INFO nueva, evidencia de almacenamiento histórica, sin confirmación de geometría ni drivers. WatchTestTool y listado de recursos quedan por validar, no se reportan como ejecutados. Los archivos de diagnóstico originales permanecen locales; no se publican MAC, claves ni capturas. No se ha recuperado el UFW original.

Prioridades: comparar el APK oficial y el flujo OTA de AuraFit con las rutas legítimas del fabricante; buscar referencias exactas de placa y BOM G6/AM05; usar las funciones de información oficialmente soportadas para comprobar el almacenamiento y los recursos. No asumir que el mismo procesador garantiza compatibilidad OTA.
