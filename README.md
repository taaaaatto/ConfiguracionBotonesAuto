# Tecla Lanzador

App pequeña para radios Android viejas (Android 4.4 o superior). Detecta un botón físico
(volante o panel de la radio) y abre la app que tú elijas, por ejemplo Headunit Revived.

**Importante:** esta app solo funciona si el botón llega a Android como una tecla.
Muchas radios manejan los botones del volante por dentro y no se los pasan a Android.
La pantalla principal tiene un registro que lo muestra: si al pulsar un botón no aparece
nada en "Últimas teclas detectadas", ese botón no se puede usar con ninguna app.

No consume la tecla: la radio sigue haciendo lo suyo además de abrir la app.
No usa internet ni pide permisos de red.

## 1. Conseguir el APK (no se puede compilar en el chat)

### Opción A: GitHub (no necesitas instalar nada)
1. Crea una cuenta en github.com y un repositorio nuevo (privado está bien).
2. Sube todo el contenido de esta carpeta (botón "Add file" > "Upload files").
   Debe quedar la carpeta oculta `.github` con `workflows/build.yml` dentro.
3. Ve a la pestaña **Actions**, abre "Compilar APK" y pulsa **Run workflow**.
4. Cuando termine (3 a 6 minutos), entra a la ejecución y descarga **TeclaLanzador-apk**.
   Dentro hay `app-debug.apk`.

### Opción B: Android Studio (en una PC)
Abre la carpeta como proyecto y elige Build > Build APK(s).
El archivo queda en `app/build/outputs/apk/debug/app-debug.apk`.

Si la compilación falla, copia el mensaje de error y envíalo para corregirlo.

## 2. Instalar en la radio
1. Copia `app-debug.apk` a un USB.
2. Instálalo desde el explorador de archivos de la radio, igual que Headunit Revived.
   Prueba con el carro detenido. Si la radio se reinicia al instalar, esta app no es
   compatible con tu firmware y no insistas.

## 3. Configurar
1. Abre **Tecla Lanzador** (desde tu lanzador oculto).
2. Botón 1: abre Accesibilidad. Activa **Tecla Lanzador** y acepta el aviso.
3. Pulsa botones del volante y mira la lista "Últimas teclas detectadas".
   Si aparecen, sigue. Si no aparece nada, para aquí: esos botones no llegan a Android.
4. Botón 2 "Aprender tecla": pulsa el botón que quieres usar.
5. Botón 3: elige pulsación larga (1 segundo), doble o triple pulsación.
6. Botón 4: elige la app (por defecto Headunit Revived).
7. "Probar" abre la app sin usar el volante.

Una combinación de dos botones distintos a la vez no está soportada. Usa pulsación
larga, doble o triple de un solo botón.

## Si la radio no tiene la pantalla de Accesibilidad
Algunas radios la quitan. Si tienes un adaptador ADB, activa el servicio con:

    adb shell settings put secure enabled_accessibility_services com.cs15.teclalanzador/com.cs15.teclalanzador.KeyService
    adb shell settings put secure accessibility_enabled 1

## Desinstalar
Ajustes > Aplicaciones > Tecla Lanzador > Desinstalar. No deja nada más en el sistema.

## Estado
Código escrito sin poder compilarlo ni probarlo en una radio real. Puede necesitar ajustes.
