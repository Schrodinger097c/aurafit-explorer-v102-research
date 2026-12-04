# Solicitudes de revisión técnica

## A. UFW Explorer V102 no disponible (bloqueante)

Reproducción histórica: consulta de firmware con los identificadores Explorer original y NEW, versión 1.0.2. Respuesta `code:0, data:null`; catálogos 1955 y 3008 sin versiones. Revisar la ruta OTA real y el script oficial recomendado por el mantenedor. Ver [API](docs/02-firmware-api.md).

## B. Entrada del parche genérico de Fogg v0.9

El mantenedor indicó detección de sectores coincidentes. Se necesita confirmar en código si la entrada es un UFW, y si hay un reporte previo de firmas y coincidencias sin modificación. No se ha ejecutado v0.9.

## C. Mem-read y backup stock

`07F0` y `07FE` vacíos. Backup oficial falla por ausencia del mod; archivo interno 0 B. No existe mapa físico del Explorer ni rollback. Ver [BLE](docs/03-ble-backup.md).

## D. Recursos gráficos Thunder

La emulación nativa funciona y la esfera diagnóstica tiene cero recursos faltantes, pero el UFW no incluye el pack UI externo. 2.039 descriptores no equivalen a 2.039 bitmaps recuperados. Solicitar documentación o un método legítimo para obtener los packs correspondientes. Ver [UI](docs/06-recursos-graficos.md).

## E. Diferencias de plataforma y validación

Comparar mapa, drivers, tamaño de flash, identidad, configuración y recursos. El origen común no garantiza compatibilidad binaria. Registrar pruebas offline antes de cualquier OTA.
