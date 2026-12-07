---
id: MyL3idQTALc8xssXMcLz
title: StockFlow — almacén e inventario en Android con kardex valorizado
excerpt: App Android para pymes que registra entradas, salidas y ajustes en tiempo real con kardex por costo promedio, escáner, trabajo sin conexión y tres idiomas.
status: draft
name: StockFlow
summary: Inventario de almacén desde el celular, con kardex valorizado, escáner y trabajo sin conexión.
projectStatus: completed
stack: [Kotlin, Jetpack Compose, Firebase, Room, Retrofit, ML Kit]
repoUrl: https://github.com/mrln-trrs/stockflow-showcase
demoUrl: https://mte-portafolio.vercel.app/es/projects/stockflow/showcase
startedAt: 2026-11-30
sections: [architecture]
---

Una pyme que anota su inventario en un cuaderno no sabe cuánto tiene ni cuánto vale. **StockFlow** registra cada
entrada, salida y ajuste desde el celular, con su **kardex valorizado por costo promedio ponderado**, y sigue
funcionando sin conexión.

- **Dispositivo:** escáner de códigos, cámara, GPS, acelerómetro y notificaciones.
- **Datos:** Firestore con transacciones y reglas por rol; borradores en Room cuando no hay red.
- **Idiomas:** español, inglés y portugués con formatos regionales.
- **Calidad:** 75 pruebas unitarias del dominio y APK firmada probada en teléfonos reales.

Proyecto del curso Desarrollo de Aplicaciones Móviles (UPSJB, 2026), con Rubén Patiño
([SIX1229](https://github.com/SIX1229)). El código es privado: la
[página del proyecto](https://mrln-trrs.github.io/stockflow-showcase/) muestra capturas y la
[vitrina en GitHub](https://github.com/mrln-trrs/stockflow-showcase), la arquitectura y las decisiones.
