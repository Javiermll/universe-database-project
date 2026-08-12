# Universe Database

Proyecto certificado: SQL and PostgreSQL — freeCodeCamp

## Descripción

Diseño e implementación de una base de datos relacional en PostgreSQL que modela el universo: galaxias, estrellas, planetas, lunas y agujeros negros. El proyecto cubre desde la creación del esquema hasta la carga de datos, con claves primarias autoincrementales, claves foráneas encadenadas y restricciones de integridad (`NOT NULL`, `UNIQUE`).

## 📦 Repositorio

Este repositorio contiene el dump completo de la base de datos (`universe.sql`), generado con `pg_dump`.

## 🛠️ Stack Tecnológico

- PostgreSQL (psql)
- SQL estándar — sin dependencias externas

## 🗂️ Estructura del proyecto

```
universe-database-project/
└── universe.sql   # Dump completo: creación de la BD, tablas, relaciones y datos
```

## ✨ Funcionalidades

- Base de datos relacional con 5 entidades: `galaxy`, `star`, `planet`, `moon` y `black_hole`.
- Claves foráneas encadenadas: `star` → `galaxy`, `planet` → `star`, `moon` → `planet`, `black_hole` → `galaxy`.
- Claves primarias autoincrementales (`SERIAL`) con nomenclatura `tabla_id`.
- Restricciones de integridad: `NOT NULL` y `UNIQUE` en al menos dos columnas por tabla.
- Variedad de tipos de datos: `VARCHAR`, `TEXT`, `INT`, `NUMERIC` y `BOOLEAN`.
- Datos de prueba cargados en todas las tablas, respetando los mínimos de filas requeridos.

## ▶️ Cómo ejecutar

```bash
psql -U postgres < universe.sql
```

Esto reconstruye la base de datos `universe` completa, con su esquema y todos los datos.
