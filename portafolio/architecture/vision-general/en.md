---
id: RxR5g5Q4gffj3KAelqxO
title: Architecture overview
excerpt: Deployment, MVVM layers, data model and how a stock movement is recorded, even offline.
status: draft
order: 1
tags: [arquitectura, android, firebase]
---

## Deployment

The app talks to Firebase (Auth, Firestore, Cloud Messaging) and to the supplier API through Retrofit.

![Deployment](https://mrln-trrs.github.io/stockflow-showcase/img/arquitectura/despliegue.png)

## Layers

Compose screens → ViewModel → Repository → Firestore, Room, DataStore and Retrofit. Ledger and GTIN rules live in a
pure Kotlin module with 75 unit tests.

![MVVM layers](https://mrln-trrs.github.io/stockflow-showcase/img/arquitectura/arquitectura-mvvm.png)

## Data model

![Data model](https://mrln-trrs.github.io/stockflow-showcase/img/arquitectura/modelo-datos.png)

## A movement, online or offline

Online, a transaction applies the weighted average and updates the product; offline, the movement is saved as a
draft and confirmed later.

![Offline work](https://mrln-trrs.github.io/stockflow-showcase/img/arquitectura/flujo-borrador.png)

## Decisions

Void instead of edit, one transaction per movement, local drafts, a pure Kotlin domain and thumbnail photos:
[decision log](https://github.com/mrln-trrs/stockflow-showcase/tree/main/docs/decisiones).
