# 01 — ORM, JPA E HIBERNATE

## IDEA CENTRAL

Un **ORM** traduce entre el mundo de objetos (clases, referencias, herencia) y el mundo relacional (tablas, filas, FK). Resuelve la **diferencia de impedancia**: los dos modelos no piensan igual. **JPA** es el contrato; **Hibernate** es quien lo implementa.

## 1.1 EL PROBLEMA

Persistir con JDBC puro obliga a:

- Escribir SQL a mano dentro del código (contaminación y mantenimiento).
- Mapear `ResultSet` fila por fila.
- Gestionar identidad y jerarquía de objetos a mano.
- Resolver la carga de grafos (lazy loading) sin ayuda.

## 1.2 JDBC vs ORM

| Aspecto | JDBC puro | ORM (Hibernate/JPA) |
|---|---|---|
| Consultas | SQL en strings | JPQL/HQL o métodos de repositorio |
| Mapeo | Manual fila → objeto | Automático por metadatos |
| Herencia | No nativa | `SINGLE_TABLE`, `JOINED`, `TABLE_PER_CLASS` |
| Relaciones | JOINs explícitos | Navegación por referencias |
| Carga de grafos | Manual | `LAZY`/`EAGER`, `JOIN FETCH` |
| Cambios | `UPDATE` explícito | Dirty Checking + flush |
| Portabilidad | Atada al dialecto | El ORM traduce al dialecto |

## 1.3 JPA vs HIBERNATE

| | JPA | Hibernate |
|---|---|---|
| Tipo | Especificación | Implementación |
| Define | Interfaces, anotaciones, reglas | Código que ejecuta |
| Genera SQL | No | Sí |
| Persistence Context | Define el contrato | Lo gestiona con `Session` |
| Anotaciones | Estándar | Estándar + propias (`@SQLDelete`, `@Where`) |

JPA dice **qué**; Hibernate hace el trabajo. Se puede usar Hibernate sin JPA (existía antes), pero no al revés.

## 1.4 SESSIONFACTORY

Objeto **inmutable**, caro de crear, pensado para vivir toda la aplicación. Implementa **Factory** y **Singleton**.

Guarda los mapeos compilados y administra:

- Second Level Cache.
- Thread-safety.
- Conexiones (pool).
- Metadatos de mapeo.

## 1.5 OPEN SESSION VS GET CURRENT SESSION

| | `openSession()` | `getCurrentSession()` |
|---|---|---|
| Qué hace | Abre una sesión nueva siempre | Usa la del contexto o crea una |
| Ciclo | Lo maneja el desarrollador | Atado a la transacción |
| Cierre | `session.close()` obligatorio | Automático al terminar la transacción |
| Riesgo | Fugas si te olvidás | Menos control manual |

En Spring, la sesión se gestiona por el `EntityManager` y el proxy transaccional.

## TRAMPAS

- JPA no ejecuta nada por sí solo: necesita un proveedor.
- `SessionFactory` es pesada: una por aplicación, no una por request.
- `openSession()` sin `close()` = fuga de conexiones.
- Hibernate puede usar anotaciones JPA y propias; el examen suele pedir la diferencia.
