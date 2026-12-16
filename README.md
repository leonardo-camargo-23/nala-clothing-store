# Nala Clothing Store

Tienda web de ropa y accesorios —prendas nuevas y de segunda mano/vintage— con envíos en Colombia y pagos en línea.

> **Estado del proyecto:** 🚧 En construcción — **Fase 0: Repositorio y entorno**[cite: 3].

---

## Características principales

* **Catálogo dual:** Productos nuevos (`/nuevo`) y prendas únicas de segunda mano (`/vintage`) sobre un mismo modelo de inventario[cite: 3].
* **Inventario consistente:** Reserva temporal de stock en el checkout y descuento atómico para evitar doble venta de piezas únicas.
* **Envíos por ciudad:** Cálculo de tarifa de envío según ciudad de destino en Colombia[cite: 3, 5].
* **Pagos extensibles:** Integración desacoplada mediante la interfaz `PaymentProvider` (Wompi como primera pasarela), con verificación de firma e idempotencia en webhooks.

---

## Stack tecnológico

* **Backend:** Java 25, Spring Boot 4.1, Maven, Spring Security, Spring Data JPA[cite: 3]
* **Base de datos:** PostgreSQL + migraciones versionadas con Flyway[cite: 1, 3]
* **Documentación API:** OpenAPI / Swagger UI (`/api/v1`)[cite: 1, 3]
* **Frontend:** Next.js con TypeScript y Tailwind CSS[cite: 3, 6]
* **Pruebas y CI:** JUnit 5, Testcontainers (PostgreSQL real) y GitHub Actions[cite: 1, 2]

---

## Estructura del repositorio

```text
nala-clothing-store/
├── backend/              # API REST en Spring Boot (monolito modular)
├── frontend/             # Aplicación web en Next.js + TypeScript
├── docs/                 # Decisiones de arquitectura (ADR) y documentación
├── docker-compose.yml    # Servicios locales (PostgreSQL)
└── .gitignore