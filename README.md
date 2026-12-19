# torogallo-menu · Sitio público de clientes

Parte del sistema **TORO GALLO Restaurante** (4 repositorios):

| Repositorio | Qué contiene |
|---|---|
| `torogallo-core` | API (`api/`), lógica PHP (`src/`), configuración, base de datos, imágenes y Leaflet compartidos, `.htaccess` |
| **`torogallo-menu`** (este) | Sitio de clientes: catálogo, carrito, checkout, seguimiento, PWA |
| `torogallo-administrador` | Panel `/admin/` |
| `torogallo-transporte` | Panel de repartidores `/transporte/` |

## Archivos que debe contener este repositorio
Cópialos desde la carpeta del sistema en tu XAMPP (versión actual, 1.1.14), respetando las rutas:

```
index.php
manifest.webmanifest
sw.js
favicon.ico
assets/css/app.css
assets/js/app.js
```

## Despliegue
- Se sube por FTP a la **raíz** del hosting (`/htdocs/` en InfinityFree) con GitHub Actions en cada push a `main`.
- **Orden:** despliega primero `torogallo-core` (aporta la API, `assets/img`, `assets/vendor/leaflet` y `.htaccess`).
- Secretos del repositorio (Settings > Secrets and variables > Actions): `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`.
- El flujo usa su propio archivo de estado (`.ftp-deploy-sync-state-menu.json`) para no chocar con los demás repositorios.

## Nunca subir aquí
`config/config.php`, `CREDENCIALES.md`, archivos `.sql`, claves o contraseñas. Están en `.gitignore`.
