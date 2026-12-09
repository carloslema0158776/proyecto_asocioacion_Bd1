# Sistema de gestión para una asociación de agricultores

**Asignatura:** Base de Datos I  
**Tipo de proyecto:** Proyecto académico de modelado e implementación de base de datos, acompañado de una aplicación de escritorio.

## Descripción

Este proyecto modela y gestiona información de una asociación de agricultores. La base de datos permite representar miembros, proveedores, insumos, maquinaria, capacitaciones, membresías, pagos, cultivos, productos, contratos y convenios, entre otras entidades relacionadas.

Incluye una aplicación de escritorio en Java Swing conectada a PostgreSQL que ofrece operaciones de registro y consulta, además de reportes.

## Funcionalidades implementadas

- Registro de miembros y búsqueda por cédula.
- Registro o simulación de pagos de membresías.
- Importación de información desde Excel.
- Consulta de miembros por beneficio y contratos por monto.
- Funciones SQL, vistas y triggers para operaciones y reglas en la base de datos.

## Tecnologías

- **PostgreSQL** y **SQL:** tablas relacionadas, claves primarias y foráneas, funciones, vistas y triggers.
- **Java** y **Swing:** interfaz de escritorio.
- **JDBC:** comunicación con la base de datos.
- **Maven:** dependencias de la aplicación, incluidas Apache POI y OpenCSV.

## Organización

- [`sql/`](sql/): scripts de creación de tablas, funciones, vistas y triggers.
- [`app/`](app/): proyecto Maven de la aplicación Java y sus recursos.

## Ejecución local (orientativa)

1. Instalar PostgreSQL, JDK 11 o posterior y Maven.
2. Crear en PostgreSQL una base de datos llamada `proyecto_bd1`.
3. Ejecutar el script `sql/Creacion de Tablas.sql` y las funciones, vistas y triggers necesarios de `sql/`. Revisar el orden de dependencias antes de ejecutarlos.
4. Definir la contraseña de PostgreSQL mediante la variable de entorno `BD1_DB_PASSWORD`. Opcionalmente definir `BD1_DB_USER` y `BD1_DB_URL`.
5. Abrir la carpeta `app/` como proyecto Maven en IntelliJ IDEA y ejecutar `org.asociacion.App`.

> **Nota:** La aplicación requiere que la base PostgreSQL esté configurada y que existan las funciones que invoca. El procedimiento no ha sido probado de extremo a extremo en este paquete.

## Alcance del repositorio público

Se comparten el código fuente de la aplicación y los scripts SQL correspondientes a **Base de Datos I**. No se incluyen hojas de cálculo de datos originales, documentos administrativos ni archivos compilados, para evitar divulgar información potencialmente personal o innecesaria. Las credenciales de conexión se configuran localmente y no deben publicarse en GitHub.

## Notas de publicación y verificación

- Para esta versión pública se reemplazó el fondo fotográfico local de la ventana principal por un degradado dibujado con Java Swing; así no depende de una imagen adicional.
- Se retiró la contraseña incrustada en el código original. Se requiere definir `BD1_DB_PASSWORD` antes de iniciar la aplicación.
- La vista `vw_ventas_por_agricultor` en `sql/vistas.sql` utiliza `dv.subtotal`, pero esa columna no está definida en `DetalleVenta` dentro del script de tablas. Esa vista debe revisarse antes de ejecutarla.
- El proyecto se comparte para documentación académica y no ha sido sometido a una prueba integral de ejecución con PostgreSQL en este entorno.


## Capturas de ejecución

Aplicación Swing compilada con Maven y ejecutada con una base PostgreSQL temporal. El reporte por monto consultó dos contratos sintéticos. La prueba usó los scripts de tablas y funciones.

![Pantalla principal de la asociación](screenshots/pantalla-principal.jpg)

![Reporte por monto con dos contratos sintéticos](screenshots/reporte-contratos.jpg)


### Vistas adicionales

- [Importar desde Excel](screenshots/importar-excel.png)
- [Registrar miembro](screenshots/registrar-miembro.png)
- [Consultar miembro para simular un pago](screenshots/pagar-membresia.png)
- [Reporte por beneficio](screenshots/reporte-beneficios.png)
