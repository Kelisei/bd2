<p align="center">
  <img src="assets/orm-math.gif" width="330" alt="Yo tratando de mapear objetos a tablas">
</p>

<h1 align="center">BD2 · Resumen Cavernícola</h1>

<p align="center">
  <b>ORM, JPA, Hibernate, Spring Data, Mongo y Redis en modo cavernícola: bullets, tablas y cero poesía.</b>
</p>

<p align="center">
  <i>«Es solo un ManyToOne» — yo, antes del LazyInitializationException.</i>
</p>

---

## ¿Qué es esto?

Resumen de **Bases de Datos 2** armado a partir del “Resumen para Parcial” (42 páginas), condensado y ordenado por tema. La idea es la misma que DSSD y SO: leer esto la noche anterior y no abrir cuarenta slides.

- **9 temas** + mapa.
- **PDF compilado** para imprimir.
- Correcciones marcadas donde el resumen original simplificaba de más.

## El PDF

📄 **[Resumen_Cavernicola_BD2.pdf](Resumen_Cavernicola_BD2.pdf)**

## Índice

| # | Tema | Leer |
|---:|---|---|
| 00 | Mapa de la materia y confusiones típicas | [00_mapa_bd2.md](00_mapa_bd2.md) |
| 01 | ORM, JPA e Hibernate | [01_orm_jpa.md](01_orm_jpa.md) |
| 02 | Sesiones y ciclo de vida | [02_sesiones_ciclo_vida.md](02_sesiones_ciclo_vida.md) |
| 03 | Mapeo, anotaciones e IDs | [03_mapeo_ids.md](03_mapeo_ids.md) |
| 04 | Relaciones, fetch, cascada y herencia | [04_relaciones_fetch.md](04_relaciones_fetch.md) |
| 05 | Transacciones y patrones de acceso | [05_transacciones_dao.md](05_transacciones_dao.md) |
| 06 | HQL, JPQL y DTOs | [06_hql_jpql_dto.md](06_hql_jpql_dto.md) |
| 07 | Spring Data JPA | [07_spring_data.md](07_spring_data.md) |
| 08 | MongoDB | [08_mongodb.md](08_mongodb.md) |
| 09 | Redis | [09_redis.md](09_redis.md) |

## Cómo estudiar esto

1. Empezá por el **00**: te ubica y te avisa de las confusiones que más se toman.
2. Seguí 01 → 07: es la cadena ORM → JPA → Hibernate → Spring Data → consultas.
3. 08 y 09 son NoSQL: MongoDB para documentos, Redis para clave-valor en RAM.
4. Antes del final, repasá las tablas de **fetch**, **cascada**, **herencia** e **IDs**: son las que más se preguntan.

## Una corrección importante

El resumen original dice que Hibernate trata `@ManyToOne` como LAZY por defecto. **No**: el default JPA es **EAGER** para `@ManyToOne`/`@OneToOne`, y **LAZY** para colecciones. Lo recomendable es poner `fetch = FetchType.LAZY` explícito y usar `JOIN FETCH` cuando haga falta.

---

Parte del [índice de la facultad](https://github.com/Kelisei/facultad) · [bd2](https://github.com/Kelisei/bd2).

<p align="center">
  <sub>Hecho con apuntes, mate y una cantidad discutible de cafeína.</sub>
</p>
