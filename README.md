# Aeri Metro 2.6 para Lumia

Versión de prueba para Windows 10 Mobile ARM desde la compilación 14393. Se instala junto a 2.5 y mantiene una biblioteca independiente.

1. Descarga e instala el [certificado de Aeri Metro 2.6](https://raw.githubusercontent.com/noahxsu777/hype-studios-downloads/aeri-lumia-2.6/Aeri-Metro-Lumia-2.6.cer) si confías en el editor.
2. Instala [Aeri Metro 2.6](https://raw.githubusercontent.com/noahxsu777/hype-studios-downloads/aeri-lumia-2.6/Aeri-Metro-Lumia-2.6.appx) con la instalación de aplicaciones externas habilitada.
3. Abre **Aeri Metro 2.6** y entra en **Ajustes → Diagnóstico de audio**. Prueba el tono local y luego la prueba por internet. Ambas reproducen el mismo tono breve a través del reproductor de Windows.

## Reproducción

La app comprueba el audio recibido, prepara M4A compatible a partir de AAC fragmentado con una sola pista y reintenta con un archivo temporal si Windows rechaza el flujo en memoria. El inicio puede tardar mientras se recibe el archivo. Conserva la reproducción local y la interfaz Metro.

Si falla una pista, abre **… → Diagnóstico de audio** antes de cambiar de canción. Un 403 indica que el servicio denegó el acceso y un 404 indica que el recurso no estaba disponible en esa ruta. El catálogo y el audio dependen de servicios externos. La disponibilidad puede variar.

Firma y bloques del APPX verificados. Pruebas con un tono sintético y simulación de las API de Windows. Pendiente de validación en un Lumia físico.

## SHA-256

- APPX `f6c6082e70335c87cfdb69f1159d4a62fe75a4ae2832893a20da9dddf574a688`
- CER `f7c1aa8c1c448738b702e61f07274522f4f2a6d58e9517a5235591608238c1f1`
