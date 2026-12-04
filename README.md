# AuraFit Explorer V102: investigación de compatibilidad con Fogg

Proyecto independiente de investigación sobre un reloj propio. Referencia técnica: [MiguelDLM/Fogg](https://github.com/MiguelDLM/Fogg). No es una distribución oficial de Fogg ni de AuraFit. La documentación está preparada para revisión por el mantenedor de Fogg. Corte: 4 de diciembre de 2026.

## Estado y objetivo

El objetivo es obtener el UFW original de Mobula/AuraFit Explorer V102, evaluar el parche de liberación de idiomas y mem-read de Fogg, conseguir un volcado verificable, y habilitar la personalización del dispositivo. Kronos Thunder V006 sigue siendo la base de emulación y comparación, no un firmware cuya compatibilidad física esté probada.

| Área | Estado |
|---|---|
| Identidad del Explorer | JL / AM05 / G6_AURAFIT_EXPLORER_NEW_V102; firmware 1.0.2, UI 0.0.1, GPS 0.0.9 |
| UFW original Explorer | No recuperado; API conocida devuelve `data:null` |
| Mem-read en stock | 07F0 y 07FE sin datos; intento de backup falló; salida de 0 bytes |
| Thunder V006 | UFW original y ES-EN verificados por SHA-256; chip JL701N en el UFW |
| Emulación | Pruebas del núcleo y Linux superadas; arranque y esfera diagnóstica probados en Windows |
| Gráficos Thunder | 21 imágenes internas, 2.039 referencias externas sin sus píxeles, 133 ventanas |
| Fogg 0.9 | Mantenedor informa parche genérico condicionado a coincidencia de sectores. No se ha probado en Explorer |
| OTA física | No realizada; no hay rollback original verificado |

## Documentación

- [01. Cronología y contexto](docs/01-cronologia.md)
- [02. API OEM y firmware](docs/02-firmware-api.md)
- [03. Evidencia BLE y diagnóstico](docs/03-ble-backup.md)
- [04. Thunder, estructura UFW y mapa de memoria](docs/04-thunder-memoria.md)
- [05. Entorno y emulación Windows/Linux](docs/05-emulacion.md)
- [06. Recursos gráficos y esfera de diagnóstico](docs/06-recursos-graficos.md)
- [07. Conversación técnica con el mantenedor y siguientes pasos](docs/07-fogg-v09.md)
- [08. Reproducción y archivos pendientes](docs/08-reproduccion.md)
- [Inventario verificable de adjuntos](evidence/inventario.json)
- [Hallazgos y solicitudes de revisión](ISSUES.md)

## Preguntas para Miguel

1. ¿Qué script y parámetros exactos recomienda para resolver el UFW de `G6_AURAFIT_EXPLORER_NEW_V102`? ¿Conoce rutas alternativas a `ble_firmware_version/latest`?
2. ¿Fogg 0.9 necesita el UFW original como entrada del parche genérico, o tiene un método de detección de sectores en el reloj stock antes de instalar mem-read?
3. ¿Qué invariantes y firmas comprueba el parche de idiomas? ¿Hay modo de solo análisis que reporte coincidencias y motivos de incompatibilidad?
4. ¿Podemos documentar las diferencias del mapa de memoria, drivers y recursos del Explorer sin asumir que la referencia Thunder es idéntica?

## Alcance y privacidad

Los resultados históricos se extraen del expediente técnico consolidado, los registros de prueba descritos allí y los mensajes recientes del usuario. No se adjuntan los logs originales del PC, los binarios OEM, APK, volcados, capturas de red, identificadores individuales ni material TLS. No se afirma que esos archivos estén publicados aquí. El inventario de adjuntos identifica archivos por nombre, tamaño y SHA-256, no incluye sus contenidos. No se ha realizado una auditoría nueva del código de v0.9. Las notas del mantenedor son comunicaciones reportadas por el usuario y no una certificación de compatibilidad. Mantener las comprobaciones de identidad y no efectuar escrituras físicas sin validación y autorización.
