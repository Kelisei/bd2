# 02 — SESIONES Y CICLO DE VIDA

## IDEA CENTRAL

Una entidad vive en cuatro estados: **transient**, **managed**, **detached** y **removed**. El **Persistence Context** (cache de primer nivel) es el que decide si Hibernate “ve” los cambios. Mientras la entidad está managed, el **Dirty Checking** detecta modificaciones y las sincroniza en el flush/commit.

## 2.1 LOS CUATRO ESTADOS

| Estado | Tiene ID | Está en la sesión | Qué pasa al commit |
|---|---|---|---|
| **Transient** | No | No | Nada; no se guarda |
| **Managed / Persistent** | Sí | Sí | Dirty Checking → INSERT/UPDATE |
| **Detached** | Sí | No | Nada hasta `merge()` |
| **Removed** | Sí | Sí (marcada) | DELETE |

### Transient

Objeto creado con `new`, sin ID ni sesión. No representa ninguna fila.

### Managed

Tiene ID y está asociado a la `Session`. Hibernate guarda un **snapshot** y compara al hacer flush: si cambió, genera el `UPDATE`.

**Cómo llegar a managed:**

- `persist()`, `save()`.
- Persistencia por alcance (si hay cascada).
- Recuperarlo con `get()`, `load()` o una consulta.
- `merge()` desde detached.

### Detached

Tiene ID pero la sesión se cerró/limpió. Los cambios **no** se guardan hasta reincorporarlo con `merge()`.

**Cómo se detacha:** `close()`, `clear()`, `detach()`, `evict()`, fin de transacción.

### Removed

Está marcada para borrar. El `DELETE` se ejecuta en el flush/commit. Puede llegar por `remove()`, `delete()`, cascada `REMOVE` u `orphanRemoval`.

## 2.2 PERSISTENCE CONTEXT

Es la **cache de primer nivel** (L1), por sesión. Garantiza:

- Identidad: una fila = una instancia por sesión.
- Dirty Checking.
- Lazy loading.
- Orden de escritura (flush).

El **flush** sincroniza el estado en memoria con la BD; puede ser manual (`flush()`) o automático (antes de una consulta o al commit).

## 2.3 DIRTY CHECKING

Hibernate compara el estado actual con el snapshot. Si cambió, genera el `UPDATE` **sin que escribas SQL**.

Con `@Transactional(readOnly = true)` se desactiva el Dirty Checking y se evitan snapshots: menos memoria y menos trabajo.

## 2.4 CICLO COMPLETO

```text
new → transient
persist/save → managed
close/clear/detach → detached
merge → managed (copia)
remove → removed
commit/flush → DELETE
```

## TRAMPAS

- `merge()` **no** convierte el objeto original en managed: devuelve una copia managed.
- Un objeto detached con cambios no se guarda solo.
- `session.clear()` detacha **todo** el contexto.
- Dirty Checking solo funciona en managed.
- `flush()` no hace commit: escribe, pero la transacción sigue abierta.
