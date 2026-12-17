# Panel de Lash Glow AS

Sitio de **Lash Glow** publicado en **https://lashglow.pages.dev** con editor propio de textos, servicios y precios.

- Página pública: https://lashglow.pages.dev
- **Editor de la página: https://lashglow.pages.dev/panel**
- **Panel de turnos: https://lashglow.pages.dev/admin** (misma clave del Google Sheet de siempre). Arriba tiene un acceso directo **Editar precios y servicios** que lleva a `/panel`.

## Qué se puede editar en `/panel`

- **Textos y contacto**: la frase debajo del título (hero), el número de WhatsApp (actualiza los links `wa.me`, el texto de contacto y el footer) y el usuario de Instagram (opcional).
- **Servicios y precios**: nombre, descripción, precio en ARS y visibilidad de cada servicio.
  - El precio se usa en las tarjetas de **Precios** y en el mensaje de WhatsApp ("Valor de lista").
  - Precio vacío o 0 = **«A consultar»**: no aparece en las tarjetas de precios y el mensaje no muestra precio.
  - Se pueden agregar servicios nuevos, editar y eliminar. Los servicios con tarjeta en la sección **Servicios** actualizan su descripción; si se oculta o elimina el servicio, la tarjeta también se oculta.
  - Las etiquetas de las tarjetas de precios se mantienen: Combo completo (Lifting + laminado + perfilado), Solo pestañas (Lifting solo), Mirada con volumen (Extensiones de pestañas), Combo Cejas (Perfilado y laminado) y Mantenimiento (Quitar extensiones). Un servicio nuevo con precio aparece al final con la etiqueta «Servicio».
- **Restablecer contenido original**: vuelve a los textos, servicios y precios originales (queda como borrador hasta publicar).
- **Turnos y agenda**: no se tocaron. Siguen funcionando con el Google Apps Script / Google Sheet de siempre (la agenda se muestra en la página y se administra en `/admin`).

## Cómo se publican los cambios (importante)

La página pública lee el archivo **`site-config.json`** que está en la raíz del sitio. El recorrido es:

1. En `/panel`, editás textos, servicios o precios.
2. Tocás **«Guardar cambios»**. Eso guarda un **borrador** en el `localStorage` de ese navegador (clave `lashglow_site_v1`). En ese navegador ya ves el borrador en la página, pero los visitantes todavía no.
3. En la tarjeta **«Publicar cambios»** elegís una de las dos opciones:
   - **Opción 1 · Publicar directo desde acá**: pegás una sola vez tu token de GitHub y tocás **«Publicar en GitHub»**. El panel sube `site-config.json` a `agustinsadobe77/lash-glow` (rama `main`) usando la API de GitHub. El token se guarda solo en ese navegador (`lashglow_github_v1`). La página se actualiza en 1 o 2 minutos.
   - **Opción 2 · Descargar y subir a mano**: tocás **«Descargar site-config.json»**, entrás a GitHub y subís ese archivo a la raíz del repositorio reemplazando el que está.
4. El indicador de la tarjeta muestra el estado: **Publicado**, **Cambios sin publicar**, **Cambios sin guardar** o **No se pudo verificar**.

El panel tiene un candado de seguridad antes de publicar: verifica por la API de GitHub que el `index.html` del repositorio ya lea `site-config.json`. Si el repositorio todavía tiene la versión vieja de la página, **no deja publicar** y pide subir primero los archivos actualizados, para no pisar la versión nueva de Cloudflare con una página vieja.

### Primera vez: subir el sitio actualizado a GitHub

El repositorio `agustinsadobe77/lash-glow` tiene que tener en la raíz estos archivos actualizados (todos sueltos, sin carpetas):

```
index.html          página pública (lee site-config.json y mantiene fotos embebidas, turnos y WhatsApp)
panel.html          editor de la página (/panel) con publicación
admin.html          panel de turnos (/admin) con acceso al editor
site-config.json    textos, servicios y precios publicados
```

Las fotos `trabajo-1.jpg`, `trabajo-2.jpg` y `trabajo-3.jpg` ya están en el repositorio y además siguen embebidas dentro de `index.html`, así que no hace falta volver a subirlas.

Pasos: GitHub → repositorio `lash-glow` → **Add file → Upload files** → seleccionar los 4 archivos → **Commit changes**. Cloudflare Pages está conectado a ese repositorio y despliega solo en 1 o 2 minutos. Después de esa carga inicial, para cambiar precios o servicios alcanza con publicar `site-config.json` desde `/panel`.

### Token de GitHub (para la Opción 1)

Se crea en GitHub: **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.

- **Repository access**: Only select repositories → `lash-glow`.
- **Permissions → Repository permissions → Contents**: Read and write.
- Copiar el token (`github_pat_…`) y pegarlo en `/panel` → Publicar cambios.

El token queda solo en el navegador donde lo pegás. No está escrito en ningún archivo del sitio. Si se filtra, se revoca en GitHub.

## Cómo funciona la configuración

- **`site-config.json`** (publicado, global): lo lee `index.html` al cargar con `fetch('site-config.json?v=…', { cache: 'no-store' })`. Es la versión que ven todos los visitantes.
- **`localStorage['lashglow_site_v1']`** (borrador local): si existe en el navegador, tiene prioridad sobre `site-config.json` para permitir la vista previa desde `/panel`. Los visitantes normales no tienen ese borrador, así que ven `site-config.json`.
- Si `site-config.json` no existe, falla o es inválido, la página usa `DEFAULT_SITE` (el contenido original) sin romperse.
- `/panel` también lee `site-config.json` al abrir: si no hay borrador local, arranca desde la versión publicada, así se puede editar desde cualquier dispositivo.
- Estructura de `site-config.json`:

```json
{
  "heroCopy": "…",
  "whatsapp": "5492266467982",
  "instagram": "lashglow_as",
  "services": [
    { "id": "lifting", "name": "Lifting solo", "description": "…", "priceArs": 13000, "active": true }
  ]
}
```

- Se mantienen la agenda (`AGENDA_URL`), los días (lunes a sábado, hasta el 31 de diciembre), los horarios (09 a 12 y 15 a 19), los turnos de 2 horas, el lightbox, el pedido de teléfono y el envío obligatorio por WhatsApp.

## Archivos del proyecto

```
lashglow-panel/
├─ README.md
└─ site/
   ├─ index.html          página pública
   ├─ panel.html          editor de la página (/panel)
   ├─ admin.html          panel de turnos (/admin)
   ├─ site-config.json    configuración publicada (valores originales por defecto)
   ├─ trabajo-1.jpg       fotos de Trabajos (también embebidas en index.html)
   ├─ trabajo-2.jpg
   └─ trabajo-3.jpg
```

## Cómo republicar el código del sitio (para desarrollo)

```powershell
# con las credenciales de Cloudflare cargadas (CLOUDFLARE_API_TOKEN y CLOUDFLARE_ACCOUNT_ID)
npx wrangler pages deploy site --project-name lashglow --branch=main --commit-dirty=true
```

El proyecto de Cloudflare Pages `lashglow` está conectado por GitHub a `agustinsadobe77/lash-glow` (rama `main`). Un despliegue manual con Wrangler actualiza producción al instante, pero un commit posterior en GitHub vuelve a desplegar lo que esté en el repositorio: por eso el repo tiene que quedar sincronizado con esta carpeta.
