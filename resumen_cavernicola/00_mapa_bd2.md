# 00 — MAPA DE BD2

## HILO

La materia arranca con un problema: el modelo de objetos y el relacional no coinciden (**impedance mismatch**). Todo lo demás es la cadena de herramientas para resolverlo:

**ORM → JPA → Hibernate → Spring Data JPA → consultas → NoSQL**

- **ORM**: traduce objetos a tablas y viceversa.
- **JPA**: el estándar (interfaces y anotaciones).
- **Hibernate**: la implementación concreta.
- **Spring Data JPA**: la capa que evita escribir repositorios a mano.
- **HQL/JPQL**: consultas sobre el modelo de objetos.
- **MongoDB/Redis**: cuando el modelo relacional no es la mejor opción.

## ORDEN DE LECTURA

**01 → 02 → 03 → 04 → 05 → 06 → 07 → 08 → 09.**

Si el parcial es mañana: 01 (JPA vs Hibernate), 02 (ciclo de vida), 03 (mapeo/IDs), 04 (LAZY/EAGER, cascadas, herencia) y 06 (JPQL). Después 07 es Spring Data y 08/09 son NoSQL.

## LAS CONFUSIONES QUE MÁS SE TOMAN

| Confusión | Lo correcto |
|---|---|
| “JPA es un ORM” | JPA es una **especificación**; Hibernate es una implementación. |
| “`openSession()` y `getCurrentSession()` son iguales” | `openSession()` siempre abre una nueva; `getCurrentSession()` usa/crea la del contexto y la cierra con la transacción. |
| “`mappedBy` se pone en el lado dueño” | `mappedBy` va en el **lado inverso**; el dueño es el que tiene la FK (`@ManyToOne` + `@JoinColumn`). |
| “EAGER es más seguro” | EAGER puede explotar en memoria y JOINs. El default sano es **LAZY** + `JOIN FETCH` cuando hace falta. |
| “`CascadeType.REMOVE` y `orphanRemoval` son lo mismo” | `REMOVE` propaga el borrado del padre; `orphanRemoval` además borra hijos que se sacan de la colección. |
| “Spring Data ejecuta SQL mágico” | Genera un **proxy** que deriva la consulta del nombre del método o ejecuta el `@Query`. |
| “MongoDB no tiene transacciones” | Tiene atomicidad por documento y transacciones multi-documento (desde 4.0). |
| “Redis es solo caché” | Es una base clave-valor en RAM con estructuras (listas, sets, ZSets, hashes, streams, geo). |

## REGLA DE ORO

Si dudás dónde va algo: **el dueño de la relación es el que tiene la FK**. Si dudás qué carga: **LAZY por defecto, EAGER solo si siempre lo necesitás**. Si dudás qué consulta: **Query Method para lo simple, @Query para lo complejo**.
