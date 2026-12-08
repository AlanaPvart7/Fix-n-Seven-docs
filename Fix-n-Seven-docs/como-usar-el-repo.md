# 🛠️ Cómo usar estos repositorios

El proyecto vive en dos repositorios:

| Repositorio | Contenido |
|---|---|
| [Fix-n-Seven](https://github.com/AlanaPvart7/Fix-n-Seven) | El código (backend, frontend, Docker, CI) |
| Este repositorio | La documentación por fases |

[⬅️ Volver al índice](./README.md)

## Levantar el proyecto en otra computadora

Solo necesitas **Git** y **Docker Desktop**:

```bash
git clone https://github.com/AlanaPvart7/Fix-n-Seven.git
cd Fix-n-Seven
docker compose up --build
```

Abre http://localhost:8080 (web) y http://localhost:5093/scalar/v1 (documentación de la API).

## Editar esta documentación

Toda la documentación está escrita en **Markdown** (`.md`). GitHub la muestra con formato, tablas, imágenes y diagramas.

### Opción A: desde la página de GitHub (sin instalar nada)

1. Entra a este repositorio en GitHub.
2. Abre el archivo que quieres cambiar y pulsa el **lápiz ✏️** (*Edit this file*).
3. Escribe. La pestaña **Preview** muestra cómo se verá.
4. Pulsa **Commit changes…**, escribe un mensaje corto (por ejemplo `docs: agrega capturas a la fase 3`) y confirma.

Para **subir una imagen**: abre la carpeta `img/`, pulsa **Add file → Upload files**, arrastra la imagen y haz commit. Luego úsala en un `.md` así:

```markdown
![Pantalla de órdenes](../img/ordenes.png)
```

### Opción B: desde tu computadora con Git

```bash
git pull                                   # traer lo último
# ...editar los archivos en VS Code...
git add .
git commit -m "docs: explica el flujo del certificado"
git push
```

## Diagramas

Los diagramas de esta documentación están escritos en **Mermaid** dentro de los `.md` (GitHub los dibuja solo). Ejemplo:

````markdown
```mermaid
flowchart LR
    A[Recibida] --> B[En proceso] --> C[Cerrada]
```
````

El diagrama entidad-relación también está como imagen en [`img/diagrama-er.png`](./img/diagrama-er.png), y su código en [`img/er.mmd`](./img/er.mmd).

## Convención de commits

| Prefijo | Para qué |
|---|---|
| `feat:` | Una funcionalidad nueva |
| `fix:` | Arreglar un error |
| `docs:` | Cambios en la documentación |
| `ci:` | Cambios en GitHub Actions o el despliegue |
