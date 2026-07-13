# Mi repositorio de fuentes LNReader

Repositorio mínimo con 2 fuentes en español:

- **NOVA** (novelasligeras.net) — versión corregida: la búsqueda por texto ya no
  falla con `JSON Parse error: Unexpected character: <`. Antes el plugin
  intentaba parsear como JSON cualquier respuesta del endpoint de búsqueda
  (`wp-admin/admin-ajax.php`), y si el servidor devolvía una página de error o
  un challenge de Cloudflare (HTML), la app se rompía. Ahora, si la respuesta
  no es JSON válido, la búsqueda simplemente devuelve 0 resultados en vez de
  fallar.
- **SkyNovels** (skynovels.net) — sin cambios respecto al original.

## Cómo publicarlo en GitHub

1. Crea un repositorio nuevo en GitHub (puede ser público), por ejemplo
   `mis-fuentes-lnreader`.
2. Sube todo el contenido de esta carpeta a la raíz de ese repositorio
   (arrastrando los archivos en la web de GitHub, o con `git push` si usas
   línea de comandos).
3. Confirma que la rama principal se llama `main` (si se llama `master`,
   cambia `main` por `master` en las URLs del paso siguiente).
4. Abre `index.json` en tu repositorio ya subido y reemplaza
   `TU_USUARIO/TU_REPO` por tu usuario y el nombre real del repositorio, en
   las 4 URLs (2 `url` + 2 `iconUrl`). Guarda los cambios.

## Cómo añadirlo en LNReader

1. Abre LNReader → **Ajustes / Navegar** → **Repositorios de fuentes**
   (o el menú equivalente donde añadiste el repo original).
2. Pulsa **Añadir repositorio** y pega esta URL (con tus datos reales):

   ```
   https://raw.githubusercontent.com/TU_USUARIO/TU_REPO/main/index.json
   ```

3. Guarda. Deberían aparecer NOVA y SkyNovels como fuentes instalables.

## Notas

- Si Cloudflare sigue bloqueando NOVA para *listar* novelas (no solo buscar),
  el problema está en el servidor del sitio, no en el plugin — ahí no hay
  arreglo posible desde el código.
- Puedes añadir más plugins más adelante copiando el mismo patrón: coloca el
  archivo `.js` en `src/plugins/<idioma>/`, su icono en `icons/`, y agrega una
  entrada nueva en `index.json`.
