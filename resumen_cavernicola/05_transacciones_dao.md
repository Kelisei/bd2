# 05 — TRANSACCIONES Y PATRONES DE ACCESO

## IDEA CENTRAL

Una transacción es una **unidad de trabajo** que cumple ACID. Se gestiona en la **capa de servicio**, no en el repositorio: el negocio decide qué operaciones forman una unidad; el repositorio solo accede a datos.

## 5.1 ACID

| Propiedad | Qué garantiza |
|---|---|
| **A**tomicidad | Todo o nada |
| **C**onsistencia | De un estado válido a otro |
| **A**islamiento | Las transacciones no se pisan |
| **D**urabilidad | Lo confirmado sobrevive |

En Hibernate: `begin()`, `commit()`, `rollback()`.

## 5.2 DÓNDE VA LA TRANSACCIÓN

En la **capa de servicio**:

- La unidad de trabajo es de negocio, no de acceso a datos.
- El repositorio debe ser reutilizable y simple.
- Varias operaciones de repositorio pueden formar una sola transacción.

## 5.3 @TRANSACTIONAL

- `@Transactional` envuelve el método en una transacción.
- `readOnly = true`: solo lectura; desactiva Dirty Checking y snapshots.
- **Rollback por defecto:** `RuntimeException` y `Error` sí; excepciones checked **no**.
- Se puede configurar `rollbackFor` para incluir checked.

| Excepción | ¿Rollback? |
|---|---|
| `RuntimeException` | Sí |
| `Error` | Sí |
| `Exception` (checked) | No |
| Propias que heredan de `Exception` | No |

## 5.4 OPTIMIZACIONES DE READONLY

- No mantiene snapshots.
- No hace Dirty Checking.
- Evita flush automático.
- Algunos drivers usan transacciones más livianas.

## 5.5 DAO VS REPOSITORY (RECORDAR)

- **DAO**: encapsula acceso a una tabla; piensa en filas.
- **Repository**: simula una colección de objetos de dominio; piensa en agregados.

Con ORM, el Repository aprovecha la persistencia por alcance y evita updates manuales.

## 5.6 CONCURRENCIA

- **Optimista**: `@Version`; se detecta el conflicto al commit y se lanza excepción.
- **Pesimista**: locks de BD (`SELECT ... FOR UPDATE`); bloquea de entrada.

## TRAMPAS

- Poner `@Transactional` en el repositorio suele ser demasiado fino.
- `readOnly = true` en un método que escribe = cambios perdidos.
- Checked exceptions no hacen rollback por defecto.
- Una transacción larga = locks y memoria.
- `flush()` no es commit.
