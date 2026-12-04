# PagoFlash PWA — prototipo para probar desde iPhone

Esta versión es una aplicación web progresiva (PWA). Se puede abrir desde Safari y agregar a la pantalla de inicio del iPhone. También puede funcionar en Android.

## Incluye
- Inicio con marca PagoFlash.
- Categorías de electricidad, agua, gas e internet.
- Escáner de QR con cámara usando HTML5.
- Muestra el contenido leído para inspección.

## Limitaciones
- No consulta facturas ni saldos.
- No reconoce automáticamente todos los formatos de facturas.
- No procesa pagos ni transferencias.
- No debe usarse para ingresar datos bancarios.
- La cámara requiere una web publicada bajo HTTPS y permiso del usuario.
- El escáner usa la librería html5-qrcode desde un CDN, por lo que necesita conexión a internet.

## Publicarla gratis con GitHub Pages desde el iPhone
1. En Safari, entrá a https://github.com y creá una cuenta o iniciá sesión.
2. Creá un repositorio nuevo llamado `pagoflash`.
3. Subí `index.html`, `manifest.json` y `sw.js` desde este ZIP (descomprimilo primero con Archivos).
4. En el repositorio, entrá a Settings → Pages.
5. En Build and deployment, elegí Deploy from a branch, rama `main`, carpeta `/ (root)` y guardá.
6. Esperá a que GitHub Pages publique la página. La dirección será similar a `https://TU-USUARIO.github.io/pagoflash/`.
7. Abrí esa dirección en Safari. Tocá Compartir → Añadir a pantalla de inicio.

La dirección exacta depende del nombre de usuario de GitHub y del repositorio.

## Próximos pasos de desarrollo
1. Probar el escáner con facturas reales, sin publicar datos personales.
2. Catalogar los formatos QR/códigos de barras por empresa.
3. Conseguir acceso de prueba (sandbox) a un proveedor de recaudación.
4. Crear backend seguro para consulta de deuda y conciliación de pagos.
5. Recién después habilitar pagos reales y preparar revisión legal/regulatoria.
