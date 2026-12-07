# 0004 · Reglas de negocio en un módulo de Kotlin puro

- **Estado:** aceptada · diciembre de 2026

## Contexto

El costo promedio, la validación del GTIN y los formatos regionales son la parte que más importa que sea correcta.

## Decisión

Viven en un módulo sin dependencias de Android, con pruebas unitarias que reproducen un kardex calculado a mano.

## Consecuencias

75 pruebas corren en segundos sin emulador. La app solo llama a ese módulo; no duplica la lógica.
