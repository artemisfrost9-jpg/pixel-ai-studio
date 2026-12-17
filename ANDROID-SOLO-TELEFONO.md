# Crear PIXEL AI STUDIO APK usando solo Android

Esta carpeta incluye un flujo de GitHub Actions que compila un APK de prueba en la nube. No necesitas instalar Android Studio ni Java en el teléfono.

## A. Extrae el ZIP
1. Descarga y extrae `pixel_ai_studio_android_cloud_build.zip` con la app Archivos de Android.
2. Conserva la carpeta `.github` (puede estar oculta en algunas apps de archivos). Es necesaria para la compilación automática.

## B. Crea un repositorio
1. Abre https://github.com en Chrome e inicia sesión.
2. Pulsa + y elige New repository.
3. Nombre: `pixel-ai-studio`.
4. Selecciona Private (recomendado) y pulsa Create repository.

## C. Sube los archivos
1. En el repositorio, usa Add file → Upload files.
2. Selecciona los archivos y carpetas extraídos. Si el selector no permite subir carpetas, usa la vista de escritorio de Chrome o una app de archivos que permita seleccionar varios elementos.
3. Comprueba que `package.json`, `capacitor.config.json`, `index.html`, `app.js`, `styles.css`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `server/` y `.github/workflows/android-apk.yml` están en la raíz/rutas indicadas.
4. Pulsa Commit changes.

## D. Inicia la compilación
1. Abre la pestaña Actions del repositorio.
2. Si aparece un aviso para habilitar workflows, pulsa I understand my workflows, go ahead and enable them.
3. Abre `Build PIXEL AI STUDIO APK`.
4. Pulsa Run workflow → Run workflow.
5. Espera a que termine con un icono verde. Puede tardar varios minutos.

## E. Descarga e instala
1. Abre la ejecución completada.
2. Baja a Artifacts y pulsa `PIXEL-AI-STUDIO-APK`.
3. Descarga el ZIP del artefacto y extráelo.
4. Abre `app-debug.apk` y autoriza a Chrome/Archivos a instalar apps desconocidas si Android lo solicita.
5. Pulsa Instalar.

## Importante
- Este es un APK debug para pruebas, no una versión firmada de distribución para Play Store.
- El APK empaqueta la interfaz web en una aplicación Android. No incluye los grandes pesos de Real-ESRGAN/GFPGAN ni un servidor de IA; esas funciones requieren configurar un backend remoto accesible por HTTPS, o desarrollar inferencia nativa en el dispositivo.
- La eliminación de fondo del navegador descarga su modelo desde Internet.
- GitHub Actions ofrece minutos gratuitos limitados según el tipo de cuenta y repositorio.
- No compartas contraseñas, claves privadas ni archivos de firma en el repositorio.
