<div align="center">

# StockFlow

**Aplicación Android para la gestión de almacén e inventario con kardex valorizado**

Kotlin · Jetpack Compose · Material 3 · Firebase · Room · Retrofit · ML Kit

[Ver la página del proyecto](https://mrln-trrs.github.io/stockflow-showcase/) ·
[Portafolio](https://mte-portafolio.vercel.app/es/projects)

</div>

> Este repositorio es una **vitrina**: muestra qué hace la aplicación y cómo se ve. El código fuente es privado.

## Qué resuelve

Una pyme distribuidora que anota su inventario en un cuaderno o en una hoja de cálculo no sabe cuánto tiene ni
cuánto vale: el saldo no coincide con el físico, los quiebres de stock se descubren tarde y las mermas no se
registran. StockFlow registra entradas, salidas y ajustes desde el celular, en tiempo real, con un **kardex
valorizado por costo promedio ponderado** (NIC 2), y sigue funcionando sin conexión.

## Funciones

| Área | Qué hace |
|---|---|
| Inventario | Catálogo de productos con foto, SKU y GTIN validado por dígito de control GS1; vista en lista o cuadrícula |
| Kardex | Entradas, salidas y ajustes con costo promedio ponderado; un movimiento no se edita: se anula con un contramovimiento |
| Sin conexión | Sin red, el movimiento queda como borrador local y se confirma al volver la conexión, sin duplicados |
| Dispositivo | Escáner de códigos (EAN, UPC, QR) con pitido, cámara y galería, GPS (distancia al almacén), acelerómetro (agitar para escanear), notificaciones de stock bajo y push |
| Proveedor | Catálogo externo consumido con Retrofit: búsqueda y orden de reposición (GET, POST, PUT, DELETE) |
| Seguridad | Inicio de sesión con correo o Google, roles administrador y almacenero, reglas de Firestore que validan el saldo en el servidor |
| Idiomas | Español, inglés y portugués con formatos regionales de moneda, números y fechas; cambio en vivo; tema claro u oscuro |

## Capturas

| Inicio de sesión | Menú | Productos | Detalle y kardex |
|---|---|---|---|
| ![Inicio de sesión](img/login.jpg) | ![Menú con indicadores](img/menu.jpg) | ![Lista de productos](img/productos.jpg) | ![Detalle del producto](img/producto_detalle.jpg) |

| Registrar movimiento | Detalle del movimiento | Borradores sin conexión | Escáner |
|---|---|---|---|
| ![Registrar movimiento](img/movimiento.jpg) | ![Detalle del movimiento](img/movimiento_detalle.jpg) | ![Borradores](img/borradores.jpg) | ![Escáner](img/escaner.jpg) |

| Español | English | Português | Orden al proveedor |
|---|---|---|---|
| ![Kardex en español](img/kardex_es.jpg) | ![Kardex en inglés](img/kardex_en.jpg) | ![Kardex en portugués](img/kardex_pt.jpg) | ![Orden de reposición](img/proveedor_orden.jpg) |

![Notificación de stock bajo](img/notificacion.jpg)

## Arquitectura

Diagramas de despliegue, capas, modelo de datos y flujos: [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md). Decisiones: [docs/decisiones/](docs/decisiones/).

- **MVVM:** pantallas Compose → ViewModel → Repository; las pantallas nunca tocan la base de datos.
- **Firebase:** Auth, Cloud Firestore con transacciones y reglas por rol, Cloud Messaging.
- **Room y DataStore:** borradores de movimientos sin conexión y preferencias.
- **Módulo de dominio en Kotlin puro:** kardex, GTIN y formatos regionales, cubiertos por 75 pruebas unitarias.
- **APK release firmada**, Android 7.0 o superior, probada en teléfonos reales.

## Autores

Proyecto del curso Desarrollo de Aplicaciones Móviles (Ingeniería de Sistemas, UPSJB, 2026).

- Marlon Torres Espinoza ([mrln-trrs](https://github.com/mrln-trrs))
- Rubén Patiño Bendezú ([SIX1229](https://github.com/SIX1229))

El código fuente, la APK, el informe técnico y la presentación están disponibles a pedido.

© 2026 Marlon Torres Espinoza y Rubén Patiño Bendezú. Todos los derechos reservados.
