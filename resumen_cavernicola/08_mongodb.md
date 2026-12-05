# 08 — MONGODB

## IDEA CENTRAL

MongoDB es una base **documental**: guarda documentos BSON (parecidos a JSON) en **colecciones**, sin esquema fijo. En vez de normalizar y hacer JOINs, se modela pensando en **cómo se consulta**: embeber lo que se lee junto, referenciar lo que crece o se comparte.

## 8.1 RDBMS VS MONGODB

| RDBMS | MongoDB | Diferencia |
|---|---|---|
| Base de datos | Base de datos | Equivalente |
| Tabla | Colección | Sin esquema fijo |
| Fila | Documento | Puede anidar estructuras |
| Columna | Campo | No hay definición global |
| JOIN | `$lookup` | Se intenta evitar |
| FK | Referencia `_id` | Sin integridad automática |

## 8.2 EMBEDDING VS REFERENCING

| | Embebido | Referencias |
|---|---|---|
| Cómo | Subdocumentos/arrays dentro del padre | `_id` del otro documento |
| Lectura | Una sola operación | Varias consultas o `$lookup` |
| Atomicidad | Por documento | Multi-documento (transacción) |
| Duplicación | Puede haber | Baja |
| Límite | **16 MB** por documento | Sin ese límite |
| Uso | 1:1, 1:pocos, datos que se leen juntos | 1:muchos masivos, M:N, entidades independientes |

**Regla práctica:** si los datos se consultan juntos y no crecen sin límite, embebé; si son independientes o enormes, referenciá.

## 8.3 ÍNDICES

- `_id` automático.
- Single field.
- Compound (varios campos; el orden importa).
- Geospatial.
- Embedded field.

## 8.4 VISTAS

| | Vista estándar | Vista materializada |
|---|---|---|
| Datos | Se calculan al consultar | Precalculados y guardados |
| Actualización | Siempre al día | Puede quedar vieja |
| Lectura | Más lenta | Más rápida |
| Disco | No ocupa | Sí ocupa |
| Símil SQL | VIEW | Materialized View |

## 8.5 TRANSACCIONES

- **Atomicidad por documento**: una escritura sobre un documento es indivisible.
- **Multi-documento**: desde MongoDB 4.0 hay transacciones (replica sets/sharded clusters).
- En RDBMS la unidad natural es la tabla/fila; en Mongo, el documento.

## 8.6 COMANDOS BÁSICOS

| Operación | Ejemplo |
|---|---|
| Usar/crear BD | `use tours` |
| Crear colección | `db.createCollection("recorridos")` |
| Insertar uno | `db.recorridos.insertOne({...})` |
| Insertar varios | `db.recorridos.insertMany([...])` |
| Buscar | `db.recorridos.find()` |
| Filtrar | `db.recorridos.find({ nombre: "Museum Tour" })` |
| Proyección | `db.recorridos.find({}, { nombre: 1, _id: 0 })` |
| Ordenar | `.sort({ precio: -1 })` |
| Limitar | `.limit(5)` |
| Contar | `.countDocuments()` |
| Actualizar | `updateOne` / `updateMany` |
| Borrar | `deleteOne` / `deleteMany` |

**Operadores de consulta:** `$gt`, `$gte`, `$lt`, `$lte`, `$ne`, `$or`, `$all`, `$regex`, `$size`, `$exists`.

**Operadores de actualización:** `$set`, `$inc`, `$mul`, `$push`, `$pull`.

## 8.7 AGGREGATION FRAMEWORK

Pipeline de etapas:

| Etapa | Para qué |
|---|---|
| `$match` | Filtrar (WHERE) |
| `$project` | Elegir/calcular campos |
| `$lookup` | JOIN entre colecciones |
| `$unwind` | Desarmar arrays |
| `$group` | Agrupar y calcular |
| `$sort` | Ordenar |
| `$limit` | Limitar |
| `$sample` | Aleatorio |
| `$addFields` | Campo calculado |
| `$out` | Guardar en colección nueva |
| `$count` | Contar |

**Operadores de `$group`:** `$sum`, `$avg`, `$max`, `$min`, `$first`, `$last`, `$push`, `$addToSet`.

## 8.8 TIPS PARA EJERCICIOS

| Enunciado | Pensar en |
|---|---|
| “mayor a” / “menor a” | `$gt` / `$lt` |
| “contiene X e Y” | `$all` |
| “campo no definido” | `$exists: false` |
| “mostrar solo algunos campos” | proyección |
| “agregar/quitar de lista” | `$push` / `$pull` |
| “aumentar %” / “sumar fijo” | `$mul` / `$inc` |
| “contar” / “promedio” | `$group` + `$sum`/`$avg` |
| “unir colecciones” | `$lookup` |
| “crear colección nueva” | `$out` |

## TRAMPAS

- Sin esquema no significa sin validación: validá en la app o con schema validation.
- Embeber sin límite choca con los 16 MB.
- `$lookup` no es un JOIN relacional: no hay integridad referencial.
- El orden de los campos en un índice compuesto importa.
- `$group` necesita `_id` (puede ser `null` para agrupar todo).
