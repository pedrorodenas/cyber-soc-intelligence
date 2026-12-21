# Cyber SOC Intelligence (Kup Consultores)

Dashboard OSINT global, estático y publicable en GitHub Pages.

## Fuentes de datos
- **CISA KEV**: catálogo oficial de vulnerabilidades explotadas conocidas. Se muestra el total del catálogo, no como número de ataques en curso.
- **NVD CVE API 2.0**: vulnerabilidades publicadas durante el periodo seleccionado y su CVSS cuando está disponible.
- **GDELT DOC API**: noticias globales relacionadas con ciberseguridad.
- **OpenStreetMap**: cartografía base.

## Qué significan los indicadores
- La criticidad de CVE se basa en CVSS publicado por NVD.
- La etiqueta de criticidad en noticias es heurística y no equivale a una clasificación técnica validada.
- El mapa agrega por `sourcecountry` de GDELT (país de origen editorial de la publicación). No geolocaliza atacantes, víctimas ni infraestructuras.
- Los datos son OSINT y pueden incluir duplicados, retrasos, ruido o cobertura incompleta.
- La actualización automática está configurada cada 15 minutos. NVD y las fuentes pueden aplicar límites o estar temporalmente indisponibles.

## Publicación en GitHub Pages
1. Crea un repositorio público llamado `cyber-soc-intelligence` en tu cuenta de GitHub.
2. Descomprime este paquete y sube **todo el contenido** a la raíz del repositorio (incluida la carpeta `.github`).
3. En GitHub, abre **Settings → Pages** y selecciona **GitHub Actions** como origen si no queda seleccionado automáticamente.
4. En **Actions**, comprueba el flujo `Deploy static dashboard to GitHub Pages`. Cuando termine correctamente, GitHub mostrará la URL pública en **Settings → Pages**.
5. La URL tendrá este formato: `https://TU-USUARIO.github.io/cyber-soc-intelligence/`.

## Ejecución local
Abre `index.html` con un navegador moderno y conexión a Internet. Para evitar restricciones locales del navegador, también puedes ejecutar un servidor estático desde esta carpeta:
`python -m http.server 8000`
Después visita `http://localhost:8000`.

## Seguridad y privacidad
El dashboard no contiene claves API ni recopila datos del visitante. Las consultas se realizan desde el navegador del usuario a los proveedores públicos. Al ser GitHub Pages una web pública, no publiques información interna, credenciales ni datos de incidentes privados.
