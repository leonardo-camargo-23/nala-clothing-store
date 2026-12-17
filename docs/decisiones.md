# Registro de decisiones técnicas (ADR)

Proyecto: **Nala Clothing Store**  
Última actualización: Diciembre 2026

---

## ADR-001: Arquitectura de monolito modular en monorepo
* **Estado:** Aceptada
* **Contexto:** Se requiere avanzar rápido sin la complejidad operativa de microservicios.
* **Decisión:** Mantener un solo repositorio con `/backend`, `/frontend` y `/docs`. El backend en Spring Boot se organiza en paquetes por dominio (`catalog`, `inventory`, `order`, `payment`, `shipping`, `user`) comunicados por interfaces de servicio, nunca cruzando repositorios directamente.

## ADR-002: Valores monetarios en COP como tipos exactos
* **Estado:** Aceptada
* **Contexto:** Los tipos de punto flotante (`FLOAT`, `DOUBLE`) introducen errores de redondeo inaceptables en cobros.
* **Decisión:** Todo precio, subtotal, tarifa de envío y total en pesos colombianos (COP) se almacena como `BIGINT` o `NUMERIC(12, 2)` en PostgreSQL y `Long`/`BigDecimal` en Java.

## ADR-003: Gestión estricta de esquema con Flyway
* **Estado:** Aceptada
* **Contexto:** Evitar desincronización entre entornos locales, pruebas y producción.
* **Decisión:** Ningún cambio de esquema se realiza manualmente en pgAdmin. Todo queda versionado en `backend/src/main/resources/db/migration/` (`V1__init_schema.sql`, `V2__seed_data.sql`, etc.).

## ADR-004: Lógica de negocio en Java en lugar de triggers SQL
* **Estado:** Aceptada
* **Contexto:** Mantener la base de datos limpia, predecible y fácil de depurar/testear.
* **Decisión:** La base de datos garantiza integridad estructural (`ON DELETE RESTRICT`, `CHECK`, índices únicos parciales y `ENUM`s). Las reglas de inventario (`reserved_stock`), transiciones de estado y validación de pagos viven en los servicios de Spring Boot.

## ADR-005: Pasarelas de pago extensibles
* **Estado:** Aceptada
* **Contexto:** Se usará Wompi inicialmente, además de pagos manuales locales en Colombia.
* **Decisión:** Toda integración de pago se abstrae detrás de la interfaz `PaymentProvider`, incluyendo soporte para proveedor `MANUAL` (Nequi/Daviplata/transferencia) y `WOMPI`.

## ADR-006: Stack de entorno local
* **Estado:** Aceptada
* **Contexto:** Se actualizó la versión respecto al borrador inicial.
* **Decisión:** Java 25, Spring Boot 4.1.3, Hibernate 7, Flyway y PostgreSQL 18.