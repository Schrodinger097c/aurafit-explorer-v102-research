# Actualización: consulta al mantenedor de Fogg

Fecha: 4 de diciembre de 2026. Fuente: mensajes compartidos por el propietario del Explorer. Se resumen para uso técnico; no se publican datos de contacto ni capturas privadas.

| Mensaje técnico comunicado | Implicación | Verificación pendiente |
|---|---|---|
| El fabricante es el mismo y los relojes se revenden con diferentes marcas | Justifica investigar parentesco de hardware y software | No confirma PCB, periféricos, sectores ni compatibilidad OTA exacta |
| Primero aplicar el parche que libera espacio y habilita lectura de memorias y mods | mem-read es requisito del flujo Fogg | Identificar entrada y procedimiento concreto |
| v0.9 incorpora las novedades de mods y un parche genérico | Revisar versión actual, no asumir comportamiento de v0.8.2 | No se ha descargado, instalado ni inspeccionado v0.9 en el equipo durante esta etapa |
| El parche añade funciones y elimina idiomas si encuentra sectores exactamente iguales; si no, requiere localizar los sectores correctos | La coincidencia de patrones es condición de compatibilidad | Firmas, validaciones, salida y modo de detección de la versión exacta |
| Usar el script del repositorio para pedir el UFW al fabricante | Comparar con las consultas ya realizadas | Obtener nombre/ruta exacta del script y validar sus parámetros |
| Si el firmware no aparece, puede faltar en el servidor, tener otro nombre o usar otro endpoint | Hipótesis aún abiertas | Rastrear el camino OTA completo desde el APK |
| Descompilar el APK AuraFit para identificar otro endpoint | Próxima investigación dirigida | Confirmar si el paquete AuraFit es el mismo CO-FIT ya analizado o uno distinto |

## Plan actualizado

1. Registrar tag/commit de Fogg v0.9 y revisar cambios respecto de `87bc1cda3`, manteniendo los cambios locales en una rama independiente.
2. Inspeccionar la implementación genérica y su procedimiento de detección, sin escribir en el reloj. Determinar si requiere UFW original, un archivo descargado o algún otro mecanismo de lectura oficial.
3. Revisar el APK de la aplicación que realmente empareja el Explorer y localizar el flujo OTA completo, incluyendo endpoints y parámetros legítimos. Registrar clase/método, versión y evidencia.
4. Si se obtiene UFW Explorer, preservar copia SHA-256, inspeccionar modelo, estructura, CRC y firmas del parche. Comparar offline contra Thunder; no relajar coincidencias para obtener un resultado artificial.
5. Si las comprobaciones no coinciden, identificar diferencias en el firmware original y preparar análisis de portabilidad. No flashear a ciegas el UFW Thunder.
6. Solo con procedimiento confirmado, compatibilidad suficiente y autorización concreta, evaluar instalación y posterior backup. Un backup posterior al parche no restituye los bytes originales sobrescritos.

La emulación Thunder nativa de Windows sigue disponible como referencia y se mantiene independiente del reloj físico.
