# 0001 · Los movimientos no se editan: se anulan

- **Estado:** aceptada · diciembre de 2026

## Contexto

El kardex es la prueba de cómo cambió el stock y su costo. Editar un movimiento antiguo cambiaría en silencio todos los saldos posteriores.

## Decisión

Un movimiento registrado no se edita ni se borra. Para corregirlo, el administrador lo anula con un motivo: se crea un contramovimiento enlazado y el original queda visible como anulado.

## Consecuencias

El kardex sirve de auditoría y los saldos nunca se recalculan hacia atrás. A cambio, corregir un error cuesta dos filas en lugar de una.
