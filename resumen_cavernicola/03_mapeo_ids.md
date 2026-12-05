# 03 — MAPEO, ANOTACIONES E IDs

## IDEA CENTRAL

Mapear es decirle a JPA qué clase es una tabla, qué atributo es la PK y cómo se relacionan las entidades. Las anotaciones son opcionales salvo `@Entity` e `@Id`; el resto sigue **convención sobre configuración**.

## 3.1 ANOTACIONES CLAVE

| Anotación | Para qué | ¿Obligatoria? |
|---|---|---|
| `@Entity` | Marca la clase como entidad persistente | **Sí** |
| `@Id` | Define la PK | **Sí** |
| `@GeneratedValue` | Genera el ID automáticamente | No |
| `@Table` | Nombre de tabla/restricciones | No |
| `@Column` | Nombre, `nullable`, longitud | No |
| `@Transient` | No persistir el atributo | No |
| `@ManyToOne` | Muchos a uno (lado dueño típico) | No |
| `@OneToMany` | Uno a muchos (lado inverso con `mappedBy`) | No |
| `@ManyToMany` | Muchos a muchos (tabla intermedia) | No |
| `@OneToOne` | Uno a uno | No |
| `@JoinColumn` | Nombre de la FK | No |
| `@JoinTable` | Tabla intermedia de M:N | No |
| `@Inheritance` | Estrategia de jerarquía | No |
| `@DiscriminatorColumn` | Columna de tipo en `SINGLE_TABLE` | No |
| `@DiscriminatorValue` | Valor de tipo por subclase | No |
| `@Version` | Concurrencia optimista | No |
| `@SQLDelete` | Reemplaza DELETE por UPDATE (soft delete) | Hibernate |
| `@Where` | Filtro global de consultas | Hibernate |

## 3.2 REGLAS DEL POJO

- **Constructor sin argumentos** obligatorio (Hibernate instancia por reflexión).
- La clase y los métodos persistentes **no** deben ser `final`.
- `@Table`/`@Column` son opcionales: por convención, tabla = nombre de clase, columna = nombre de atributo.
- Conviene acompañar `@Id` con `@GeneratedValue`.
- Usar `equals`/`hashCode` consistentes si la entidad va en colecciones.

## 3.3 MAPEDBY Y LADO DUEÑO

En una relación bidireccional:

- **Dueño**: tiene la FK física. Típicamente `@ManyToOne` + `@JoinColumn`.
- **Inverso**: `@OneToMany(mappedBy = "campoDelDueño")`; no genera columna, solo navega en Java.

Si omitís `mappedBy` en ambos lados, JPA cree que son **dos relaciones independientes** y puede crear una tabla intermedia innecesaria.

> Regla: la FK vive del lado **Muchos**. `mappedBy` se pone del lado **Uno** (el inverso).

## 3.4 PERSISTENCIA POR ALCANCE

Todo objeto alcanzable desde una entidad managed debería volverse persistente… **si hay cascada**. Sin cascada, persistir un padre que referencia a un transient lanza excepción.

- Con cascada `PERSIST`: el hijo se guarda solo.
- Sin cascada: error al commitear.

## 3.5 ESTRATEGIAS DE ID

| | IDENTITY | SEQUENCE | TABLE |
|---|---|---|---|
| Generación | La BD con auto-increment | Secuencia de la BD | Tabla que simula secuencia |
| Momento | **Después** del INSERT | **Antes** del INSERT | Antes del INSERT |
| Batching | **No** (lo desactiva) | Sí | Sí |
| Portabilidad | Alta (MySQL, SQL Server) | Media (Oracle, PostgreSQL) | Máxima |
| Rendimiento | Medio | Excelente | Bajo |
| Bloqueo | Por tabla/página | Optimizado por el motor | Fila de la tabla |

**AUTO** deja que el proveedor elija según el dialecto.

## TRAMPAS

- `@Entity` sin `@Id` no es una entidad válida.
- `mappedBy` mal puesto duplica relaciones o columnas.
- `IDENTITY` mata el batching de inserciones.
- `TABLE` es portable pero lento por el bloqueo de la fila.
- `@Transient` no persiste, pero tampoco se hidrata desde la BD.
