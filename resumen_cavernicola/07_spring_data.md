# 07 — SPRING DATA JPA

## IDEA CENTRAL

Spring Data JPA es una capa sobre Hibernate que elimina el código repetitivo: definís **interfaces** de repositorio y Spring genera la implementación en runtime con un **proxy**. Las consultas simples se derivan del **nombre del método**; las complejas van con `@Query`.

## 7.1 QUÉ RESUELVE

- Elimina clases DAO y `SessionFactory` manuales.
- Genera CRUD por runtime.
- Deriva consultas del nombre del método.
- Abstrae la `Session`/`EntityManager`.
- Da paginación, ordenamiento y transacciones.

## 7.2 JERARQUÍA

| Interfaz | Hereda de | Aporta |
|---|---|---|
| `Repository<T, ID>` | — | Marker, sin métodos |
| `CrudRepository<T, ID>` | Repository | `save`, `findById`, `findAll`, `deleteById`, `count` |
| `PagingAndSortingRepository<T, ID>` | CrudRepository | `findAll(Pageable)`, `findAll(Sort)` |
| `JpaRepository<T, ID>` | PagingAndSorting | `flush`, `saveAndFlush`, batch, `List<T>` |

## 7.3 PROXY DINÁMICO

Al arrancar, Spring:

1. Escanea interfaces que heredan de `Repository`.
2. Genera una implementación concreta.
3. La registra como Bean.
4. Intercepta las llamadas y decide: CRUD, Query Method, `@Query`, transacción.

## 7.4 QUERY METHODS

Se derivan del nombre:

```java
findByEmail(String email)
findByNameAndPrice(String name, Double price)
findTop3ByOrderByPriceDesc()
existsByUsername(String username)
countByStatus(Status status)
deleteByEmail(String email)
```

| Categoría | Palabras | Ejemplo |
|---|---|---|
| Prefijos | `findBy`, `readBy`, `getBy`, `queryBy` | `findByEmail` |
| Existencia | `existsBy` | `existsByUsername` |
| Conteo | `countBy` | `countByStatus` |
| Borrado | `deleteBy`, `removeBy` | `deleteByEmail` |
| Lógicos | `And`, `Or` | `findByNameAndPrice` |
| Comparación | `Is`, `Not`, `Between`, `LessThan`, `GreaterThan`, `IsNull` | `findByPriceBetween` |
| Strings | `Like`, `StartingWith`, `EndingWith`, `Containing` | `findByNameContaining` |
| Orden | `OrderBy...Asc/Desc` | `findAllByOrderByPriceAsc` |
| Límite | `First`, `TopN` | `findTop3By...` |

**Limitaciones:**

- Nombres larguísimos con muchas condiciones.
- No soportan `GROUP BY`/`HAVING`/subconsultas complejas.
- JOINs complejos no se derivan.
- Son estáticos: no arman criterios dinámicos.

## 7.5 @QUERY

Para lo que el nombre no puede:

```java
@Query("SELECT u FROM User u WHERE u.email = :email")
User findByEmail(@Param("email") String email);
```

- JPQL por defecto.
- `nativeQuery = true` para SQL del motor.
- Parámetros nombrados > posicionales.

## 7.6 PAGINACIÓN

```java
Page<User> findByStatus(Status status, Pageable pageable);
```

| Retorno | Qué hace |
|---|---|
| `Page<T>` | Ejecuta un `COUNT(*)` extra; sabe total de páginas |
| `Slice<T>` | No cuenta; solo sabe si hay siguiente |

`Page` para navegador clásico; `Slice` para scroll infinito.

## 7.7 TRANSACCIONES

- `@Transactional` en el servicio.
- `readOnly = true` en consultas.
- Rollback automático en `RuntimeException`/`Error`.
- Checked: no por defecto.

## TRAMPAS

- El nombre del método se analiza al arrancar: un typo rompe el contexto.
- `findBy` con dos atributos ambiguos puede fallar; usá `@Query`.
- `Page` hace dos consultas (datos + count).
- `deleteBy` carga entidades y las borra una por una; para volumen, `@Modifying @Query`.
- El proxy no hace magia: si la consulta es compleja, escribila.
