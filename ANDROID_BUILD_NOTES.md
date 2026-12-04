# Preparar una APK Android

Este proyecto todavía es código fuente, no una APK. El entorno donde se preparó este paquete no tiene Godot ni Android SDK instalados, así que no se pudo compilar ni probar una APK.

## Requisitos para exportar
- Godot 4.2 o posterior.
- Plantillas de exportación correspondientes a la misma versión de Godot.
- Android SDK y herramientas de compilación configuradas en Godot.
- Para instalar en la mayoría de teléfonos Android actuales, exportar para ARM64.

En Godot, abre `project.godot`, ve a Proyecto > Exportar, selecciona el preset Android y revisa la configuración del SDK y las plantillas. Después exporta como `LeonidaOpenWorldMobile.apk`.

No cambies la extensión del ZIP a `.apk`: no lo convertirá en una aplicación instalable.
