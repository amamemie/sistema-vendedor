# MarketPlace Paceño

Tienda en línea donde se compra a varias tiendas de La Paz en un solo carrito. Proyecto universitario de la materia Taller Técnico Superior, liderado por [@amamemie](https://github.com/amamemie).

[Demo](https://amamemie.github.io/sistema-vendedor/) (backend simulado, los cambios no se guardan) · [English](README.md)

![Portada de la tienda](docs/capturas/portada.png)

## Funciones

- **Comprador:** catálogo, carrito, pago simulado, seguimiento de pedidos, reseñas y chat con las tiendas.
- **Vendedor:** productos, stock, pedidos, análisis de ventas y reportes.
- **Administrador:** usuarios, vendedores, aprobaciones, comisiones y reportes en PDF o Excel.

## Tecnologías

React, Vite, PHP 8, MySQL / MariaDB, Docker.

## Ejecutar en local

Requiere Node.js 20+ y Docker. El puerto 80 debe estar libre.

```bash
git clone https://github.com/amamemie/sistema-vendedor.git
cd sistema-vendedor
npm install
docker compose up -d --build    # API y base de datos con datos de prueba
npm run dev
```

Abre `http://localhost:5173`.

## Cuentas de prueba

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | `admin@sistema.com` | `hash_admin_123` |
| Vendedor | `vendedor1@gmail.com` | `hash_vend_1` |
| Comprador | `comprador1@hotmail.com` | `hash_comp_1` |

## Limitaciones

Proyecto académico, no está listo para producción: los pagos son simulados, las contraseñas de los compradores se guardan en texto plano y la API no usa tokens de sesión.

## Créditos

Fotos de productos de Wikimedia Commons, con [autores y licencias](backend/uploads/productos/CREDITOS.md). Iconos de [Tabler](https://tabler.io/icons) (MIT).
