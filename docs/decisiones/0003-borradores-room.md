# 0003 · Sin conexión, borradores locales que se confirman

- **Estado:** aceptada · diciembre de 2026

## Contexto

En un almacén la señal falla, y una transacción de Firestore no se puede completar sin red.

## Decisión

Si la transacción falla por falta de red, el movimiento se guarda como borrador en Room. Al volver la conexión, el usuario lo confirma y se ejecuta la transacción normal; si ya no hay stock, el borrador queda con el error visible.

## Consecuencias

No se pierden movimientos ni se duplican (probado en modo avión). El costo promedio se calcula al confirmar, no al guardar el borrador.
