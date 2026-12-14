# Simulador 2.3 Tsukishima — versión instalable (PWA)

## Publicar en GitHub Pages
1. Crea un repositorio público en GitHub (por ejemplo, `tsukishima-simulador`).
2. Descomprime este ZIP. Abre la carpeta `tsukishima_pwa` y sube **todo lo que hay dentro** al nivel principal del repositorio. Deben quedar `index.html`, `app.js`, `styles.css`, `manifest.json`, `service-worker.js` y la carpeta `icons/` en la raíz. No subas solamente el ZIP.
3. En GitHub abre **Settings → Pages**. En **Build and deployment**, elige **Deploy from a branch**, rama `main` y carpeta `/(root)`. Guarda.
4. Espera a que GitHub Pages publique el sitio y abre la URL que aparece en Settings → Pages. Debe ser una dirección `https://...github.io/...`.

## Instalar en Android
1. Abre la URL publicada con Google Chrome en tu celular.
2. Espera a que cargue por completo y, si hace falta, vuelve a abrirla una vez con internet.
3. En el menú ⋮ de Chrome toca **Instalar aplicación** o **Añadir a pantalla de inicio** (el texto puede variar).
4. Confirma. Aparecerá un icono de Tsukishima en la pantalla de inicio.

## Uso sin conexión
Después de abrir la página publicada al menos una vez con internet y de que el Service Worker termine de instalarse, los archivos principales quedan en caché. El chat sigue usando respuestas locales y no necesita internet.

## Qué incluye esta versión
- Manifiesto PWA, iconos y modo de visualización independiente.
- Caché offline mediante Service Worker.
- Rutas relativas compatibles con repositorios de proyecto de GitHub Pages.
- Simulador original con interacciones locales.

## Nota sobre IA
El chat continúa usando respuestas programadas. No es un modelo de IA conectado. No incluyas claves API secretas en archivos JavaScript públicos.
