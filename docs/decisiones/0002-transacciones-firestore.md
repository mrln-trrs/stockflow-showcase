# 0002 · Cada movimiento es una transacción de Firestore

- **Estado:** aceptada · diciembre de 2026

## Contexto

Dos almaceneros pueden despachar el mismo producto a la vez desde celulares distintos.

## Decisión

La transacción lee el producto, aplica el costo promedio, crea el movimiento y actualiza stock y costo; si otra escritura se adelanta, Firestore la reintenta con el saldo actual y, si no alcanza, rechaza la salida. Las reglas del servidor exigen que el producto solo cambie junto con su movimiento.

## Consecuencias

No puede quedar un saldo negativo ni inconsistente, ni siquiera con una app modificada. A cambio, registrar exige conexión: sin red se usa el borrador (0003).
