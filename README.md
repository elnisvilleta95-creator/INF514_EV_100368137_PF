# Sakila ORM/CRUD – Java + JDBC

Proyecto Maven para el caso final INF514

## Requisitos del PDF cubiertos
- `iDatapost<T>` con operaciones Post/Get/Put/Delete.
- `DataContext<T>` abstracto con CRUD `final` no sobrescribible.
- Gestores MVC por tabla para las 15 tablas estándar de Sakila.
- Colecciones `ArrayList` internas y búsquedas/paginación.
- Borrado lógico mediante `deleted_records` (no ejecuta DELETE físico).
- Consola para listar, buscar por PK y marcar registros como inactivos.
- Exportación genérica CSV y JSON.
- Reportes SQL: inventario por película, películas por actor, rentas por tienda/cliente y pagos por cliente.
- Diagrama UML PlantUML.

## Tablas incluidas
actor, address, category, city, country, customer, film, film_actor, film_category,
inventory, language, payment, rental, staff, store.

Cada tabla tiene una clase modelo, un gestor `XManager` y comparte el CRUD de `DataContext`.
`Staff`, `Inventory` y `Rental` incluyen métodos de resolución de sus FK a objetos de modelo
mediante gestores (agregación/composición navegable). Los IDs FK se conservan en el registro
para que las operaciones JDBC sigan respetando las columnas reales de Sakila.

## Configuración
1. Instala MySQL Server y Workbench.
2. Importa la base de datos de ejemplo Sakila.
3. Ejecuta `database/01_deleted_records.sql` dentro del esquema `sakila`.
4. Edita `src/main/resources/db.properties` y cambia `db.password`.
   Alternativamente configura `SAKILA_DB_URL`, `SAKILA_DB_USER`, `SAKILA_DB_PASSWORD`.
5. Necesitas Java 17+ y Maven 3.9+.

## Compilar y ejecutar
```bash
mvn clean package
java -jar target/sakila-orm-1.0.0.jar
```

## Exportaciones
```bash
java -jar target/sakila-orm-1.0.0.jar export film csv exports/film.csv
java -jar target/sakila-orm-1.0.0.jar export rental json exports/rental.json
```
Crea antes la carpeta `exports`.

## Reportes
Las consultas se encuentran en `StatisticsService`. Para invocarlas desde otra clase:
```java
var stats = StatisticsService.rentalsByStore();
System.out.println(stats);
```

## Límites y decisiones técnicas
- El PDF pide estadísticas por ciudad y país y aging de cuentas por cobrar. El esquema Sakila
  estándar no tiene una tabla de cuentas por cobrar independiente; el proyecto incluye métricas
  de pagos/rentas y deja esas ampliaciones documentadas para no inventar reglas contables.
- La consola implementa listado, búsqueda por ID y borrado lógico de forma genérica para todas
  las tablas. Las altas y modificaciones se exponen mediante los gestores Java; puede ampliarse
  el menú con formularios por entidad.
- Para las tablas con columnas obligatorias sin default (por ejemplo Rental/Payment), hay que
  construir el modelo con todos los campos obligatorios antes de llamar `post`.
- La selección dinámica de columnas hace que `put` actualice las columnas incluidas en el objeto.
  No se deben pasar entidades parciales para actualizar campos no deseados.
- Los nombres de columnas de búsqueda se validan como identificadores SQL, pero la capa de
  presentación debe limitar al usuario a columnas conocidas del esquema.
- No se probó contra un servidor MySQL en este entorno. Ejecuta el proyecto en tu instalación
  Sakila y valida con los datos locales.

## Video de máximo cinco minutos
Guion sugerido:
1. 0:00–0:40: mostrar el esquema Sakila y la tabla `deleted_records`.
2. 0:40–1:30: explicar `iDatapost` y `DataContext` y por qué CRUD es `final`.
3. 1:30–2:30: mostrar `Staff`, `Inventory`, `Rental` y resolver sus relaciones.
4. 2:30–3:30: ejecutar consola, búsqueda y borrado lógico.
5. 3:30–4:30: exportar CSV/JSON y mostrar estadísticas.
6. 4:30–5:00: mostrar UML y estructura Maven.
