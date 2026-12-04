# Compilar Leonida Open World Mobile 0.2 desde el celular

Este paquete sigue siendo el proyecto Godot 4.2; no es todavía una APK.
Incluye un flujo de GitHub Actions para intentar compilar la APK en la nube.

## Pasos desde Android

1. Descarga este ZIP y extráelo con Files de Google.
2. En el navegador, entra a https://github.com/ y crea una cuenta o inicia sesión.
3. Crea un repositorio nuevo, por ejemplo `LeonidaOpenWorldMobile`.
4. Sube el contenido de la carpeta del proyecto al repositorio. Asegúrate de subir también la carpeta oculta `.github` y su archivo `workflows/build-android.yml`.
5. En el repositorio, abre la pestaña **Actions**.
6. Selecciona **Build Leonida Android APK** y pulsa **Run workflow**.
7. Espera a que termine. Si finaliza correctamente, abre la ejecución y descarga el artefacto **LeonidaOpenWorldMobile-APK**.
8. Extrae el artefacto descargado. Dentro estará `LeonidaOpenWorldMobile.apk`. Ábrelo desde Files de Google para iniciar la instalación.

## Importante

- La compilación depende de que la imagen `barichello/godot-ci:4.2.2` incluya las plantillas Android y el SDK necesarios. Si el trabajo falla, abre los registros de Actions; el error indicará qué falta.
- La APK generada por este flujo es una compilación de depuración para pruebas, no una publicación final de Play Store.
- Android puede pedir permiso para instalar aplicaciones desde el navegador o Files. Solo instala APKs que tú mismo hayas generado y cuya ejecución de Actions haya terminado correctamente.
- El flujo no garantiza que el juego compile sin errores ni que funcione en todos los teléfonos; hace falta probarlo en el dispositivo.
