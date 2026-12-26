# AVORA Joyería — sitio estático

Proyecto en HTML5, CSS3 y JavaScript puro. No requiere base de datos ni servidor de pago.

## Archivos
- `index.html`: estructura de la tienda.
- `style.css`: identidad visual adaptable a móvil y escritorio.
- `script.js`: buscador, filtros, visor de imágenes y WhatsApp.
- `products.json`: datos del catálogo cargado.
- `assets/`: logotipo vectorial y fotografías recortadas del PDF original.

## Antes de publicar
El WhatsApp comercial ya está configurado en `script.js` con el indicativo colombiano: `573243078787`.

## Catálogo y alcance de esta versión
El PDF recibido tiene 37 páginas y el contenido visible corresponde a Oro Laminado. No se encontró una sección Plata 925 en el archivo recibido. Por esa razón, Plata 925 queda como categoría preparada, sin productos ficticios.

Esta primera versión incorpora 12 productos con referencia y precio al detal identificables con suficiente claridad en las páginas 2, 3 y 19. Las fotos son recortes de las fotografías originales del catálogo, sin alterar el diseño de las joyas. No se debe considerar el catálogo completo: las otras páginas requieren extracción y verificación individual antes de publicar el inventario total. Los precios se tomaron del segundo valor que aparece como precio al detal.

## Cómo probar localmente
No abras `index.html` directamente con doble clic, porque el navegador puede bloquear la lectura de `products.json`. En la carpeta del proyecto ejecuta:

```bash
python -m http.server 8000
```

Luego visita `http://localhost:8000`.

## Publicar gratis con GitHub Pages
1. Crea una cuenta en GitHub si no tienes una.
2. Crea un repositorio público llamado `joyeria-avora`.
3. Sube todos los archivos y carpetas de este proyecto conservando la estructura.
4. En el repositorio entra a **Settings → Pages**.
5. En **Build and deployment**, selecciona **Deploy from a branch**.
6. Selecciona la rama `main` y la carpeta `/ (root)`, luego guarda.
7. GitHub generará una dirección pública similar a `https://TU-USUARIO.github.io/joyeria-avora/`.

La tienda seguirá publicada aunque tu computador esté apagado. Para actualizar productos, modifica `products.json`, añade las fotografías a `assets/products/` y vuelve a subir los cambios.

## Agregar productos
Cada objeto en `products.json` usa:
- `id`, `name`, `ref`, `category`, `material`, `price`, `image`, `page`.
- `price` debe ser un número entero en pesos colombianos y representar únicamente el precio al detal.
- `image` debe apuntar a una imagen local dentro de `assets/products/`.

No publiques un producto si no puedes confirmar su precio de venta o su fotografía.
