# 🚀 Guía de Instalación Rápida

## Antes de Instalar

1. **Agregar Iconos**: Antes de instalar la extensión, necesitas agregar los iconos:
   - Ve a la carpeta `icons/`
   - Agrega las imágenes: icon-16.png, icon-32.png, icon-48.png, icon-128.png
   - O puedes usar un generador online como: https://realfavicongenerator.net/

2. **Verificar Archivos**: Asegúrate de que todos estos archivos estén presentes:
   ```
   hackbar-extension/
   ├── manifest.json
   ├── background.js
   ├── config/
   │   └── payloads.js
   ├── utils/
   │   └── encoding.js
   ├── popup/
   │   ├── popup.html
   │   ├── popup.css
   │   └── popup.js
   └── icons/
       ├── icon-16.png
       ├── icon-32.png
       ├── icon-48.png
       └── icon-128.png
   ```

## Instalación en Firefox

1. Abre Firefox
2. Escribe en la barra de direcciones: `about:debugging#/runtime/this-firefox`
3. Click en "Load Temporary Add-on..."
4. Navega a la carpeta de HackBar
5. Selecciona el archivo `manifest.json`
6. ¡Listo! Verás el icono de HackBar en tu barra de herramientas

## Instalación en Chrome/Edge

1. Abre Chrome o Edge
2. Ve a `chrome://extensions/` o `edge://extensions/`
3. Activa "Developer mode" (esquina superior derecha)
4. Click en "Load unpacked"
5. Selecciona la carpeta completa de HackBar
6. ¡Listo! La extensión está instalada

## Primer Uso

1. Click en el icono de HackBar (o presiona Ctrl+Shift+H / Cmd+Shift+H)
2. Click en "Load URL" para cargar la URL actual
3. Explora las diferentes tabs: Encoding, SQL, XSS, Other
4. Selecciona texto en el textarea y aplica payloads
5. Click en "Execute" para navegar a la URL modificada

## Solución de Problemas

### La extensión no carga
- Verifica que todos los archivos estén en su lugar
- Revisa la consola del navegador (F12) para ver errores
- Asegúrate de tener los iconos en la carpeta `icons/`

### Los payloads no funcionan
- Abre la consola del navegador (F12)
- Ve a la tab "Console" o "Background"
- Busca mensajes de error con el prefijo [HackBar]

### No veo el icono
- Verifica que los iconos estén en formato PNG
- Asegúrate de que los nombres de archivo coincidan exactamente
- Recarga la extensión (desinstalar y volver a instalar)

## Desinstalación

### Firefox
1. Ve a `about:addons`
2. Busca "HackBar"
3. Click en los tres puntos (...) y selecciona "Remove"

### Chrome/Edge
1. Ve a `chrome://extensions/` o `edge://extensions/`
2. Busca "HackBar"
3. Click en "Remove"

## Siguientes Pasos

- Lee el README.md para documentación completa
- Revisa CUSTOM_PAYLOADS_EXAMPLE.js para agregar tus propios payloads
- Únete a la comunidad y contribuye al proyecto

## Recursos Útiles

- Generador de iconos: https://realfavicongenerator.net/
- Documentación de WebExtensions: https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions
- Payloads Database: https://github.com/swisskyrepo/PayloadsAllTheThings

## Soporte

Si encuentras problemas:
1. Revisa la sección "Solución de Problemas" arriba
2. Abre un issue en GitHub con:
   - Descripción del problema
   - Navegador y versión
   - Pasos para reproducir
   - Screenshots si es posible

---

¡Disfruta usando HackBar! 🔧🔒
