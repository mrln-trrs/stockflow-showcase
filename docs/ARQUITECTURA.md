# StockFlow · Arquitectura

Documentación de arquitectura sin código fuente. Diagramas tomados del informe técnico del proyecto.

## Despliegue

La app corre en el celular (Android 7.0 o superior) y habla con Firebase y con la API del proveedor.

![Despliegue](../img/arquitectura/despliegue.png)

## Capas (MVVM)

Pantallas Compose → ViewModel → Repository → fuentes de datos (Firestore, Room, DataStore, Retrofit). Las reglas
del kardex y del GTIN viven en un módulo de Kotlin puro, sin dependencias de Android, cubierto por pruebas unitarias.

![Arquitectura MVVM](../img/arquitectura/arquitectura-mvvm.png)

## Modelo de datos

Colecciones planas en Cloud Firestore; cada movimiento guarda el saldo, el valor y el costo promedio después de
aplicarse, de modo que el kardex se lee sin recalcular y sirve de auditoría.

![Modelo de datos](../img/arquitectura/modelo-datos.png)

## Casos de uso y permisos

Dos roles: el almacenero registra; el administrador además gestiona almacenes y anula movimientos. Las reglas de
Firestore repiten esos permisos en el servidor.

![Casos de uso](../img/arquitectura/casos-de-uso.png)

![Permisos](../img/arquitectura/flujo-permisos.png)

## Registro de un movimiento

Una transacción lee el producto, aplica el kardex, crea el movimiento y actualiza stock y costo promedio. Si la
salida supera el stock, se rechaza.

![Flujo del movimiento](../img/arquitectura/flujo-movimiento.png)

![Estados del movimiento](../img/arquitectura/estados-movimiento.png)

## Trabajo sin conexión

Sin red, el movimiento queda como borrador en Room; al volver la conexión se confirma una sola vez.

![Flujo del borrador](../img/arquitectura/flujo-borrador.png)

## Decisiones

| Decisión | Motivo |
|---|---|
| Un movimiento no se edita: se anula con un contramovimiento | El kardex es un registro de auditoría |
| Transacciones de Firestore para cada movimiento | Dos usuarios a la vez no pueden dejar un saldo inconsistente |
| Foto como miniatura en el documento | Evita depender de un servicio de almacenamiento de pago |
| Dominio en Kotlin puro | Las reglas de negocio se prueban en segundos, sin emulador |

Cada decisión, con su contexto y sus consecuencias: [decisiones/](decisiones/).
