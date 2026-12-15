# Yukis Kikis · La Doble K

Página de pedidos de **Yukis Kikis** (crepas, waffles, fresas con crema y Yukis en Monterrey) y su **panel de administración**.

Es un sitio estático: HTML, CSS y JavaScript sin paso de compilación. Se publica con GitHub Pages en
<https://jesus0132a.github.io/La-Doble-K/>.

## Estructura

```
.
├── index.html               Página pública (debe quedarse en la raíz para GitHub Pages)
├── panel.html               Solo redirige a admin/ (para accesos directos viejos)
│
├── data/
│   └── puestos.js           Puestos del mercado: días, horarios y ubicación.
│                            Lo usan la página y el panel.
│
├── assets/                  Recursos de la página pública
│   ├── css/styles.css
│   ├── js/app.js            Lógica de la página: menú, armado de pedido, carrito, envío
│   ├── img/
│   │   ├── brand/           Logo, ícono, imagen para compartir (og-image) y foto de respaldo del hero
│   │   ├── menu/            Foto de cada tarjeta del menú (<producto>.webp)
│   │   └── posters/         Fotos del personalizador (<producto>.webp)
│   └── video/               Videos del hero (<nombre>.mp4 y <nombre>-cel.mp4 para celular)
│
└── admin/                   Panel de administración (app instalable / PWA)
    ├── index.html
    ├── manifest.webmanifest
    ├── sw.js                Service worker: red primero, caché como respaldo sin conexión
    ├── css/admin.css
    ├── js/
    │   ├── admin.js         Lógica del panel (Firebase: login, pedidos, puestos, precios, stats)
    │   └── catalog.js       Catálogo y reglas de precio que usa el panel
    └── icons/               Íconos de la app del panel
```

### Reglas para que siga ordenado

- **Página pública** → todo en `assets/`, separado por tipo (`css`, `js`, `img`, `video`).
- **Panel** → todo dentro de `admin/`. Nada del panel en la raíz.
- **Datos que comparten página y panel** → `data/`.
- **Nombres de archivo** en minúsculas y con guiones: `menu/crepa.webp`, `video/yuki-cel.mp4`.
  La carpeta ya dice qué es, así que no hace falta repetirlo en el nombre (`menu/crepa.webp`, no `menu/menu-crepa.webp`).
- Las rutas dentro de los `.js` son relativas **a la página HTML que los carga**, no al archivo `.js`.
  Por ejemplo, en `assets/js/app.js` una foto se escribe `./assets/img/menu/crepa.webp`.

## Tareas comunes

| Quiero…                                   | Archivo                                    |
|-------------------------------------------|--------------------------------------------|
| Cambiar puestos, horarios o ubicación     | `data/puestos.js`                          |
| Agregar o cambiar un producto del menú    | `assets/js/app.js` (constante `MENU`) y `admin/js/catalog.js` |
| Cambiar toppings, sabores o precios base  | `assets/js/app.js` **y** `admin/js/catalog.js` (deben coincidir) |
| Cambiar una foto del menú                 | Reemplaza el archivo en `assets/img/menu/` con el mismo nombre |
| Cambiar los videos del inicio             | `assets/video/` (versión normal y `-cel`)  |
| Cambiar colores o estilos de la página    | `assets/css/styles.css`                    |
| Cambiar el panel                          | `admin/`                                   |

### Después de cambiar CSS o JS

Los archivos se cargan con `?v=N` para que los navegadores no usen una copia vieja.
Al cambiar uno, sube ese número en el HTML que lo carga:

- Página: `index.html` → `styles.css?v=`, `puestos.js?v=`, `app.js?v=`
- Panel: `admin/index.html` → `admin.css?v=`, `catalog.js?v=`, `admin.js?v=`, y la constante `CACHE` en `admin/sw.js`

### Imagen al compartir el link

`og:image` en `index.html` usa la dirección completa
(`https://jesus0132a.github.io/La-Doble-K/assets/img/brand/og-image.jpg`) porque WhatsApp y Facebook
no aceptan rutas relativas. Si cambia el dominio, actualízala.

## Probar en tu computadora

Los videos y el service worker no funcionan abriendo el archivo con doble clic. Usa un servidor local desde la raíz:

```bash
npx serve .
# o
python -m http.server 8080
```

Página: <http://localhost:8080/> · Panel: <http://localhost:8080/admin/>
