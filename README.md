# Continental Pro 1.2

Marcador offline de Continental para 2–6 jugadores. Esta carpeta contiene el proyecto Android fuente completo; no incluye un APK ya compilado.

## Novedades 1.2

- Ejemplos con cartas para las siete combinaciones, y un desplegable para consultar todas las rondas.
- Modo mesa con nombres y campos de puntuación más grandes.
- Modo oscuro, con preferencia guardada en el dispositivo.
- Resumen final y clasificación al completar la séptima ronda.
- Compartir el resultado desde el menú nativo de Android.
- Estadísticas para los jugadores actuales basadas en el historial: partidas, victorias, media y mejor puntuación.
- Deshacer la última acción relevante (puntuación, edición, cambio de jugadores o nueva partida).
- Actualización de responsable y contacto en la política de privacidad.

## Compatibilidad con datos existentes

Se conserva la clave de almacenamiento local `continental-pro-v1` y el formato anterior del historial. Las partidas guardadas en la versión anterior se mantienen al actualizar la app. Aun así, antes de instalar una compilación de prueba sobre la versión que usas a diario, es prudente conservar una copia de seguridad del dispositivo.

## Compilar un APK en un ordenador

Requisitos: Android Studio, JDK 17, Android SDK Platform 36 y Gradle 8.11.1.

1. Descomprime este proyecto en una carpeta.
2. Abre esa carpeta raíz desde Android Studio con **Open**.
3. Configura Android SDK Platform 36 y un JDK 17 para Gradle.
4. Sincroniza el proyecto y ejecuta la tarea `assembleDebug`.
5. El APK de prueba quedará en `app/build/outputs/apk/debug/app-debug.apk`.

También se conserva el workflow `.github/workflows/build-apk.yml`, que permite generar el APK mediante GitHub Actions. La compilación de un AAB firmado para Google Play requiere configurar la clave de subida y sus secretos por separado.

**Nota de esta entrega:** este entorno de trabajo no dispone de Android SDK ni de Gradle y no tiene acceso de red para descargarlos. Por eso he podido actualizar y probar la lógica del proyecto, pero no compilar aquí un APK Android. No se presenta el ZIP fuente como si fuera un APK.

## Datos técnicos

- `applicationId`: `es.continentalpro.app`
- `versionCode`: `3`
- `versionName`: `1.2`
- `minSdk`: `23`
- `compileSdk` / `targetSdk`: `36`
- Android Gradle Plugin: `8.10.1`
- Gradle: `8.11.1`
- Java: `17`

## Privacidad y publicación

La política incluida en `docs/privacy-policy.html` y dentro de los assets de Android contiene el nombre y correo de contacto indicados por el desarrollador. Esos datos se mostrarán públicamente en la aplicación/página de privacidad. Antes de publicar, revisa también las declaraciones de Seguridad de los datos de Google Play.

No se incluyen anuncios ni analítica. El precio no queda fijado en el código; se ha valorado 0,10 € como pago único, pero sigue pendiente de decisión.
