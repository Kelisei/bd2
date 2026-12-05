# 04 — RELACIONES, FETCH, CASCADA Y HERENCIA

## IDEA CENTRAL

Tres decisiones definen la performance y el comportamiento de una relación:

1. **Fetch**: ¿se carga ahora (`EAGER`) o cuando se usa (`LAZY`)?
2. **Cascade**: ¿qué operaciones se propagan del padre al hijo?
3. **Herencia**: ¿cómo se representa la jerarquía en tablas?

## 4.1 LAZY VS EAGER

| | EAGER | LAZY |
|---|---|---|
| Cuándo carga | Junto con la entidad | Al acceder por primera vez |
| Memoria | Alta | Baja |
| Consulta inicial | Más lenta (JOINs) | Más rápida |
| Riesgo | Cargar medio grafo sin querer | `LazyInitializationException`, N+1 |
| Uso | Relación siempre necesaria | Default recomendado |

**Problemas típicos:**

- **N+1**: cargás N padres y, por cada uno, Hibernate lanza una consulta para el hijo. Se arregla con `JOIN FETCH`, `EntityGraph` o proyecciones.
- **LazyInitializationException**: accedés a una relación LAZY con la sesión cerrada.

**Defaults JPA:**

| Relación | Default |
|---|---|
| `@OneToMany` | LAZY |
| `@ManyToMany` | LAZY |
| `@ManyToOne` | EAGER |
| `@OneToOne` | EAGER |

> **Corrección al resumen:** el PDF dice que Hibernate suele tratar `@ManyToOne` como LAZY por defecto. **Falso**: Hibernate respeta el default JPA, que es **EAGER** para `@ManyToOne`/`@OneToOne`. Lo que suele hacerse es cambiarlo a LAZY explícitamente (`fetch = FetchType.LAZY`), y es buena práctica.

## 4.2 CASCADA

| CascadeType | Propaga | Efecto |
|---|---|---|
| `PERSIST` | Creación | Guarda hijos transitorios |
| `MERGE` | Unión | Sincroniza cambios de hijos detached |
| `REMOVE` | Borrado | Borra hijos al borrar el padre |
| `REFRESH` | Recarga | Recarga hijos desde la BD |
| `DETACH` | Desasociación | Detacha hijos |
| `ALL` | Todas | Incluye las cinco |

**`REMOVE` vs `orphanRemoval = true`:**

| | `CascadeType.REMOVE` | `orphanRemoval = true` |
|---|---|---|
| Borra hijos al borrar el padre | Sí | Sí |
| Borra hijo al quitarlo de la colección | **No** | **Sí** |
| Maneja huérfanos | No | Sí |
| Uso | Propagación de borrado | Composición fuerte |

## 4.3 HERENCIA

| | `SINGLE_TABLE` | `JOINED` | `TABLE_PER_CLASS` |
|---|---|---|---|
| Tablas | Una para toda la jerarquía | Una por clase | Una por clase concreta |
| Discriminador | Obligatorio | Opcional | No |
| Nulos | Sí en columnas de subclases | No | No |
| Consulta polimórfica | Muy rápida (1 SELECT) | Costosa (OUTER JOINs) | Muy costosa (UNION ALL) |
| Integridad | Limitada (no NOT NULL por subclase) | Alta | Alta |
| Nueva subclase | Agrega columnas | Agrega tabla | Estructura repetida |

**Uso recomendado:**

- `SINGLE_TABLE`: default performante, subclases con pocos atributos.
- `JOINED`: normalización e integridad estricta.
- `TABLE_PER_CLASS`: casi nunca consultás la superclase.

## 4.4 DAO VS REPOSITORY

| | DAO | Repository |
|---|---|---|
| Foco | Tabla/almacenamiento | Colección de objetos del dominio |
| Nivel | Adaptador a la BD | Abstracción del dominio |
| CRUD | Explícito | Recuperación/búsqueda |
| Con ORM | Suele forzar updates manuales | Aprovecha persistencia por alcance |

El DAO piensa en filas; el Repository piensa en objetos.

## TRAMPAS

- EAGER en todo = memoria y JOINs explosivos.
- `mappedBy` + cascada mal configurada = hijos huérfanos o borrados inesperados.
- `orphanRemoval` es más agresivo que `REMOVE`.
- `SINGLE_TABLE` no permite `NOT NULL` en columnas de subclase.
- `JOINED` castiga las consultas polimórficas.
