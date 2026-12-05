# 09 — REDIS

## IDEA CENTRAL

Redis es una base **clave-valor en RAM**: latencia bajísima, estructuras de datos ricas y persistencia opcional. No reemplaza a un RDBMS: lo complementa como caché, sesiones, rankings, colas y contadores.

## 9.1 REDIS VS RDBMS VS MONGODB

| | Redis | RDBMS | MongoDB |
|---|---|---|---|
| Modelo | Clave-valor | Tablas/relaciones | Documentos |
| Almacenamiento | RAM | Disco | Disco |
| Velocidad | Muy alta | Media | Alta |
| JOINs | No | Sí | `$lookup` |
| Esquema | No | Sí | No |
| Caso típico | Caché, sesiones, rankings | Transacciones | Documental |

## 9.2 TIPOS DE DATOS

| Tipo | Uso |
|---|---|
| String | Sesiones, contadores |
| Hash | Objeto clave-valor (perfil) |
| List | Cola/lista ordenada |
| Set | Sin repetidos (tags) |
| Sorted Set (ZSet) | Ranking por score |
| Stream | Eventos en tiempo real |
| JSON | Documentos |
| Geo | Coordenadas |
| Vector | Embeddings/IA |

## 9.3 COMANDOS POR TIPO

### Strings

`SET`, `GET`, `APPEND`, `DEL`, `EXISTS`, `INCR`, `INCRBY`, `DECR`, `DECRBY`, `INCRBYFLOAT`, `TYPE`.

### Claves

`KEYS *`, `KEYS patrón`, `RENAME`, `RENAMENX`, `FLUSHDB`, `TYPE`.

Patrones: `*` todo, `v*` empieza con v, `*t*` contiene t, `*age` termina en age.

### TTL

| Valor | Significado |
|---|---|
| `> 0` | Segundos restantes |
| `-1` | Existe, sin expiración |
| `-2` | No existe |

`TTL`, `EXPIRE`, `SET ... EX`, `PERSIST`.

### Listas (índice 0)

`LPUSH`, `RPUSH`, `LRANGE`, `LPOP`, `RPOP`, `LLEN`, `LINDEX`, `LINSERT`, `LSET`, `LREM`, `LTRIM`, `LPOS`, `SORT`.

### Sets

`SADD`, `SMEMBERS`, `SCARD`, `SREM`, `SPOP`, `SISMEMBER`, `SMOVE`, `SUNION`, `SUNIONSTORE`, `SINTER`, `SDIFF`.

### Sorted Sets

`ZADD`, `ZRANGE`, `ZRANGE ... WITHSCORES`, `ZRANGE ... REV`, `ZINCRBY`, `ZCARD`, `ZCOUNT`, `ZRANK`, `ZSCORE`, `ZPOPMIN`, `ZPOPMAX`, `ZREM`.

### Hashes

`HSET`, `HGET`, `HGETALL`, `HDEL`, `HLEN`, `HKEYS`, `HVALS`, `HEXISTS`, `HSTRLEN`.

### Geo

`GEOADD`, `GEOPOS`, `GEODIST`, `GEOSEARCH` (por radio/ciudad).

Unidades: `m`, `km`, `mi`, `ft`.

## 9.4 PERSISTENCIA

| | RDB (snapshot) | AOF (append only) |
|---|---|---|
| Qué guarda | Foto completa periódica | Cada escritura |
| Archivo | Chico | Más grande |
| Recuperación | Rápida | Más lenta |
| Pérdida | Entre snapshots | Menor |
| Uso | Backups | Durabilidad |

## 9.5 TRANSACCIONES

- Atomicidad de ejecución de un conjunto de comandos.
- No hay rollback como en un RDBMS: si un comando falla, los demás siguen.
- Sin aislamiento relacional entre entidades.
- En clúster puede priorizar disponibilidad.

## 9.6 CUÁNDO USAR REDIS

- Caché de consultas.
- Sesiones web.
- Carritos.
- Rankings (ZSet).
- Contadores atómicos.
- Pub/Sub.
- Tokens con TTL.
- Búsqueda vectorial/embeddings.

## TRAMPAS

- RAM limitada y cara: no es almacenamiento masivo.
- Sin persistencia, una caída puede borrar todo.
- `KEYS *` bloquea en producción; usá `SCAN`.
- Las listas arrancan en índice 0.
- Un ZSet ordena por score, no por inserción.
- `FLUSHDB` borra la base actual sin preguntar.
