# Cronología y criterios de evidencia

## 1. Objetivos, decisiones y criterios de evidencia

### 1.1 Objetivo general

Ingeniería inversa del AURAFIT Explorer V102 para entender su plataforma, protocolos BLE, distribución de flash, recursos, firmware y posibilidades de personalización. Obtener un respaldo real sin abrir el reloj ni extraer físicamente la memoria, y desarrollar una base modificable con Fogg. La personalización de esferas fue una línea inicial de investigación. El idioma español debe conservarse; se seleccionó ES-EN para la base Fogg.

### 1.2 Decisión sobre la base

El usuario considera validado previamente que su Explorer utiliza el mismo procesador JL701N que Kronos Thunder y solicita tomar ese dato como referencia de trabajo. El UFW Thunder confirma literalmente `chip=JL701N`. La evidencia primaria recuperada del Explorer demuestra plataforma `JL`, modelo interno `AM05`, SDK RCSP tipo 9, firmware 1.0.2 e identidad G6, pero **en los informes recuperados no aparece una lectura directa del identificador de silicio JL701N del Explorer**. No volver a cuestionar gratuitamente la decisión del usuario: conservar el JL701N como supuesto de trabajo ya establecido y la distinción de evidencia cuando se evalúe una escritura física. La coincidencia del procesador no demuestra por sí sola que la PCB, la pantalla, los sensores, las particiones o los recursos sean idénticos.

El usuario insistió repetidamente en que se use el UFW Kronos, no una nueva búsqueda de Explorer. Se exploró la posibilidad de crossflash, pero no se ha efectuado. Fogg tiene comprobaciones de identidad del firmware y del dispositivo; deben mantenerse. El usuario acepta que hay riesgo, lo cual no equivale a que se haya demostrado la compatibilidad ni a que exista un rollback.

### 1.3 Clasificación de resultados

- **Evidencia directa:** resultado de herramientas, archivos originales de diagnóstico, lectura del código o comprobación de hashes.
- **Referencia Thunder:** mapa o comportamiento del firmware Kronos, procedente de Fogg y/o de su emulador. No atribuirlo automáticamente al Explorer.
- **Reconstrucción:** datos generados para pruebas, no recursos OEM recuperados.
- **Pendiente:** afirmación, diagnóstico o resultado aún no comprobado directamente.

## 2. Cronología del trabajo (del inicio recuperable al corte)

| Etapa | Trabajo efectuado | Resultado |
|---|---|---|
| Inicio, investigación del Explorer | Identidad BLE, análisis de esferas y firmware, app CO-FIT, Fogg, API del fabricante | Plataforma JL/AM05/G6; se busca stock V102 y copia de memoria |
| 1 dic. 2026 | Capturas HCI de Android y PCAPdroid, análisis de APK y catálogos | Dos HCI originales conservados; no se obtuvo stock V102 |
| Diagnósticos iterativos V6–V10 | SMA, autenticación normal RCSP E1, INFO, almacenamiento, capacidades, GPS | Versiones y flags identificados; no se obtuvo lectura de flash |
| Reparación oficial / investigación de paquetes | Consultas de firmware y recursos con identidad propia, reparación oficial y reset de ajustes autorizado | Servidor no ofreció firmware del Explorer; no existe respaldo restaurable verificado |
| Migración al PC Windows | Desktop Commander, Git, Rust, herramientas, ADB y copia de archivos desde el teléfono | PC conectado, repositorio Fogg compilado, ADB funcional |
| 3 dic. | Descarga Thunder OEM, extracción, aplicación de parche ES-EN y comprobación de integridad | UFW original y parcheado reproducibles; 15 pruebas del núcleo aprobadas |
| Barrido REA del Explorer | GATT, 13 consultas SMA, RCSP, HCI preliminar y backup oficial Fogg | Identidad confirmada; mem-read ausente; backup de 0 bytes; mapa físico sin recuperar |
| Preparación de emulación Linux | WSL2, Ubuntu, Rust, toolchain Linux oficial, prueba de parches | Emulación ES-EN e intl superó pruebas de arranque y consultas Fogg |
| GUI Linux | Compilación Fogg, WSLg, errores Mesa/ZINK, software llvmpipe, dependencias X11 y portal de archivos | GUI funcional, pero gráficos magenta por ausencia de UI pack. El selector fallaba por falta de portal y se instaló |
| Corrección de estrategia | Se confirmó SDK Windows existente, se descargó instalador y se extrajo sin instalar Code::Blocks | `objdump.exe`, `clang.exe` y `ld.exe` funcionales en Windows, pi32v2 reconocido |
| Emulación Windows | Apertura de Fogg con UFW ES-EN; captura de usuario de Simular | Firmware en ejecución, 0 de 2.039 recursos gráficos externos disponibles |
| Extracción de recursos | Exportación de imágenes incrustadas en app.bin y revisión del APK | 21 PNG internos, 2.039 descriptores externos, 133 ventanas; UFL candidato del APK no validado |
| Reconstrucción diagnóstica | Esfera de 466×466 con números del UFW, fondo negro generado, formato .bin de Thunder | 68.696 bytes, emulación nativa produjo 10 fotogramas y cero imágenes faltantes en esa esfera |
| Última acción | Nueva compilación GUI Windows diagnóstica, arranque automático con esfera | `jlufw-gui-diagnostic.exe`, PID 7776, título visible confirmado. Original intacto. Falta captura visual de esa nueva ventana |

Los errores de estrategia importantes están detallados en la sección 12. No repetirlos.


## Actualización posterior

El mantenedor informó que Fogg v0.9 incluye el parche genérico de idiomas y mem-read. Esto reabre la búsqueda dirigida del UFW original y la investigación de la lógica OTA del APK. La decisión previa de no repetir búsquedas genéricas no excluye esta nueva vía. Ver [07](07-fogg-v09.md).
