# Cigarros Alexander

Este repositorio conserva la aplicación original en `index.html` y añade:

- **Aplicación web/PWA:** abre `index.html` desde un sitio HTTPS y permite instalarla desde el navegador compatible.
- **Emulador visual:** abre `emulador.html` para probar la web dentro de un marco de teléfono.
- **APK Android:** GitHub Actions compila un APK de depuración automáticamente al subir cambios o manualmente desde Actions → Construir APK Android → Run workflow. Descarga el artefacto `Cigarros-Alexander-APK` cuando termine.

La APK de depuración sirve para pruebas e instalación manual. Para distribuirla formalmente se requiere firma release.
