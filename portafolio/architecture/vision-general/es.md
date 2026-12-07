---
id: RxR5g5Q4gffj3KAelqxO
title: Visión general de la arquitectura
excerpt: Despliegue, capas MVVM, modelo de datos y cómo se registra un movimiento, incluso sin conexión.
status: draft
order: 1
tags: [arquitectura, android, firebase]
---

## Despliegue

La app habla con Firebase (Auth, Firestore, Cloud Messaging) y con la API del proveedor por Retrofit.

![Despliegue](https://mrln-trrs.github.io/stockflow-showcase/img/arquitectura/despliegue.png)

## Capas

Pantallas Compose → ViewModel → Repository → Firestore, Room, DataStore y Retrofit. Las reglas del kardex y del GTIN
viven en un módulo de Kotlin puro con 75 pruebas unitarias.

![Capas MVVM](https://mrln-trrs.github.io/stockflow-showcase/img/arquitectura/arquitectura-mvvm.png)

## Modelo de datos

![Modelo de datos](https://mrln-trrs.github.io/stockflow-showcase/img/arquitectura/modelo-datos.png)

## Un movimiento, con o sin red

Con red, una transacción aplica el costo promedio y actualiza el producto; sin red, el movimiento queda como borrador
y se confirma después.

![Trabajo sin conexión](https://mrln-trrs.github.io/stockflow-showcase/img/arquitectura/flujo-borrador.png)

## Decisiones

Anular en lugar de editar, transacciones para cada movimiento, borradores locales, dominio en Kotlin puro y foto
como miniatura: [registro de decisiones](https://github.com/mrln-trrs/stockflow-showcase/tree/main/docs/decisiones).
