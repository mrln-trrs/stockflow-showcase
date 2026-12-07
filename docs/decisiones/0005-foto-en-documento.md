# 0005 · La foto del producto va como miniatura dentro del documento

- **Estado:** aceptada · diciembre de 2026

## Contexto

Guardar imágenes en Cloud Storage exige un plan de pago de Firebase.

## Decisión

La foto se reduce a 320 px, JPEG de calidad 70, y se guarda en Base64 dentro del documento del producto.

## Consecuencias

Costo cero y una sola lectura por producto. A cambio, no sirve para fotos grandes ni galerías.
