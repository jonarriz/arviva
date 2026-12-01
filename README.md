# ARVIVA ARQUITECTOS — Web Oficial (arviva.es)

Estudio de arquitectura dirigido por **Adolfo Gracia Molina** en Plaza de la Ciudadela 3, 01001 Vitoria-Gasteiz (Álava).

## Publicación rápida en GitHub Pages

1. Crea un repositorio público en GitHub (ej. `arviva-web`).
2. Sube todo el contenido descomprimido de este ZIP a la raíz del repositorio (`index.html`, `CNAME` y `.nojekyll` deben quedar en el primer nivel).
3. Entra en **Settings → Pages**:
   - En **Source**, selecciona `Deploy from a branch`.
   - Elige la rama `main` y carpeta `/ (root)`, y pulsa **Save**.
4. Configura los registros DNS de `arviva.es` en tu proveedor de dominio:
   - `A` (`@`) → `185.199.108.153`
   - `A` (`@`) → `185.199.109.153`
   - `A` (`@`) → `185.199.110.153`
   - `A` (`@`) → `185.199.111.153`
   - `CNAME` (`www`) → `<tu-usuario-github>.github.io`
5. Activa la casilla **Enforce HTTPS** en GitHub Pages tras propagarse el DNS.
