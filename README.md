# PIXEL AI STUDIO

Aplicación web progresiva (PWA) adaptable a móvil y escritorio. Puede instalarse en Android desde el navegador compatible mediante **Instalar aplicación / Añadir a pantalla de inicio**.

## Ejecutar localmente
Por seguridad, los módulos y el service worker requieren un servidor HTTP:
```bash
python -m http.server 8080
```
Abre `http://localhost:8080`.

## Publicar
Sube el contenido de esta carpeta a un hosting estático con HTTPS (por ejemplo, GitHub Pages, Cloudflare Pages o Netlify). Después abre la URL en Chrome para Android y selecciona **Instalar aplicación**.

## Funciones
- Carga JPG, PNG y WEBP.
- Eliminación de fondo con `@imgly/background-removal` en el navegador. La descarga del modelo requiere conexión a internet la primera vez. El rendimiento depende del dispositivo.
- Ajustes básicos de contraste, saturación y nitidez.
- Exportación PNG, JPG y WEBP; transparencia conservada al exportar PNG.
- Escalado por interpolación hasta un lado mayor de 8192 px. **No equivale a superresolución neuronal 8K**: para reconstruir detalle real se debe integrar un modelo específico de superresolución.
- Tema claro/oscuro.

## Transparencia sobre "gratis"
El código no requiere suscripción ni clave API. El modelo de eliminación de fondo se descarga desde CDN y su disponibilidad depende de terceros, conexión, memoria y compatibilidad del navegador. Revisa las condiciones de licencia de `@imgly/background-removal` y del modelo antes de uso comercial. No se promete funcionamiento sin fallos en todos los dispositivos.

## Android APK
Esta entrega es una PWA instalable, no un APK firmado. Para distribuir un APK nativo se puede empaquetar la PWA con Bubblewrap/TWA después de publicarla con HTTPS y verificar el dominio. Requiere Android SDK y firma de lanzamiento.


## IA avanzada (versión 2)
Incluye backend opcional en `server/` para Real-ESRGAN, GFPGAN y rembg/U²-Net. Consulta `server/README.md` para instalar dependencias, pesos oficiales y activar la API. Sin backend, la app conserva la eliminación de fondo desde navegador y las mejoras básicas.
