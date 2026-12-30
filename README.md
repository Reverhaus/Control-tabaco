# Reparto de tabaco

PWA local para controlar la entrega de cigarros a residentes de una residencia.
Sin servidor, sin cuentas y sin dependencias externas: los datos se guardan
solo en el dispositivo (`localStorage`).

## Cómo funciona

- **Cupo:** 5 cigarros al día, uno por tramo horario
  (15:30, 16:30, 17:30, 18:30 y 19:30).
- Si un residente no recoge el de su tramo, **se le acumula** para el siguiente.
- El contador **se reinicia solo al cambiar el día**, también con la app abierta.
- La lista se ordena sola: primero quien tiene algo por recoger, después quien
  está al día y al final quien completó el cupo.
- Al abrir por primera vez no hay residentes de ejemplo: se añade la lista
  directamente, nombre a nombre, sin cerrar el formulario entre uno y otro.
- Botón **Editar** para renombrar o eliminar residentes (con confirmación).
- **Exportar/Importar copia** (JSON) para cambiar de móvil o de navegador sin
  perder la lista. Ojo: los datos viven en el origen donde se usa la app, así
  que al pasar de un archivo local a GitHub Pages hay que importar la copia.

## Archivos

| Archivo | Para qué |
|---|---|
| `index.html` | La app entera (HTML + CSS + JS, sin librerías) |
| `manifest.webmanifest` | Instalación como app en la pantalla de inicio |
| `sw.js` | Funcionamiento sin conexión |
| `icon.svg` | Icono |

## Uso

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)`.
  La app quedará en `https://<usuario>.github.io/Control-tabaco/` y se podrá
  instalar desde el navegador del móvil.
- **Archivo suelto:** `index.html` funciona por sí solo; sin HTTPS no hay
  instalación ni modo offline, pero todo lo demás sí.

## Cambiar cupo u horarios

Al principio del `<script>` de `index.html` están `MAX_DAILY` y `SLOTS`.
