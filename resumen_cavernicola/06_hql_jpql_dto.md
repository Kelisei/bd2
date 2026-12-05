# 06 — HQL, JPQL Y DTOs

## IDEA CENTRAL

**JPQL** es el lenguaje de consultas estándar de JPA: consulta **clases y atributos**, no tablas y columnas. **HQL** es el de Hibernate, un superconjunto de JPQL. El ORM traduce ambos al SQL del motor.

## 6.1 SQL VS JPQL/HQL

| | SQL nativo | JPQL/HQL |
|---|---|---|
| Consulta | Tablas y columnas | Clases y atributos |
| Resultado | Filas planas | Objetos managed |
| Herencia | JOIN/UNION manual | La entiende |
| Asociaciones | JOIN explícito | Navegación con punto (`p.user.name`) |
| Colecciones | No las conoce | `JOIN` sobre el atributo |
| Tipos | Tipos del motor | Tipos Java |
| Portabilidad | Baja | Alta |

## 6.2 HQL VS JPQL

| | JPQL | HQL |
|---|---|---|
| Origen | Estándar JPA | Hibernate |
| Portabilidad | Cualquier implementación JPA | Solo Hibernate |
| Alcance | Solo lo estándar | Superconjunto con extras |
| Uso en `@Query` | Lenguaje por defecto | Solo lo compatible |

## 6.3 PARÁMETROS

**Nombrados (recomendado):**

```java
@Query("SELECT u FROM User u WHERE u.email = :email")
User findByEmail(@Param("email") String email);
```

**Posicionales:**

```java
@Query("SELECT u FROM User u WHERE u.email = ?1 AND u.name = ?2")
User findUser(String email, String name);
```

| | Posicionales | Nombrados |
|---|---|---|
| Legibilidad | Baja | Alta |
| Mantenimiento | Frágil | Seguro |
| Orden | Importa | No importa |
| SQL injection | OK si se usan parámetros | OK si se usan parámetros |

Nunca concatenes strings: usá parámetros.

## 6.4 FETCHING

- `JOIN FETCH` trae la relación en la misma consulta y evita `LazyInitializationException` y N+1.
- `EntityGraph` es la alternativa declarativa.
- `DISTINCT` evita duplicados cuando el JOIN sobre una colección multiplica filas.

```java
SELECT DISTINCT p.user FROM Purchase p JOIN FETCH p.items
```

## 6.5 FUNCIONES Y AGREGADOS

- `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`.
- `SIZE(colección)`: cantidad de elementos sin cargarla.
- `LIKE`, `BETWEEN`, `IN`, `IS NULL`.
- Funciones de fecha/string según el dialecto.

## 6.6 DTOs

En vez de devolver la entidad completa:

```java
SELECT new com.paquete.MiDTO(p.id, p.name) FROM Purchase p
```

Ventajas: menos datos, sin ciclos de serialización, sin exponer el modelo.

**¿Por qué no devolver entidades?**

- Restricciones transaccionales (fuera de sesión).
- Seguridad/encapsulamiento.
- Acoplamiento con la UI.
- Ciclos bidireccionales al serializar a JSON.

## 6.7 SQL NATIVO

Solo cuando JPQL no alcanza:

- Funciones propietarias (`DATE_FORMAT`).
- Updates/deletes masivos sin cargar entidades.
- Hints/índices específicos.

```java
@Query(value = "SELECT * FROM users WHERE ...", nativeQuery = true)
```

## 6.8 BORRADO LÓGICO

- Campo booleano `deleted` + `@SQLDelete` + `@Where(clause = "deleted = false")`.
- Campo `deletedAt` + `@Where(clause = "deleted_at IS NULL")`, más auditoría.

El dato queda en la tabla, pero las consultas ordinarias lo ignoran.

## TRAMPAS

- JPQL no consulta tablas: consulta entidades.
- `JOIN` vs `JOIN FETCH`: el primero filtra, el segundo además carga.
- Sin `DISTINCT`, un JOIN sobre colección duplica el padre.
- `SIZE()` evita cargar la colección solo para contar.
- SQL nativo rompe portabilidad.
- Un DTO no es una entidad: no tiene ciclo de vida.
