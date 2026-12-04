# Gestion Inmobiliaria, Propiedades, Contratos y Pagos en SQL (3FN)

Este repositorio contiene el script **SQL (DDL y DML)** desarrollado a partir del modelo relacional normalizado en **Tercera Forma Normal (3FN)** aplicado a una administracion de alquileres e inmuebles que gestiona propietarios, propiedades, empleados, inquilinos, contratos y pagos.

## En Que Consiste el Trabajo

El trabajo consiste en implementar el esquema relacional en **3FN** en SQL para estructurar la base de datos y ejecutar operaciones de carga, consulta, actualizacion y eliminacion sobre los registros del sistema:

- **Definicion de estructura (DDL):** Creacion de la base de datos `administracion_alquileres_3fn` y de sus 6 tablas (`Propietario`, `Propiedad`, `Empleado`, `Inquilino`, `Contrato` y `Pago`), definiendo claves primarias (`PK`), claves foraneas (`FK`), restricciones `UNIQUE` y `NOT NULL`, y reglas `ON UPDATE` y `ON DELETE` para resguardar la integridad referencial.
- **Carga de registros (INSERT):** Insercion de datos iniciales respetando el orden de dependencia entre tablas y las relaciones entre duenos de inmuebles, propiedades catastrales, agentes responsables, locatarios, contratos vigentes y pagos efectuados.
- **Consultas, filtros y ordenamientos (`SELECT`, `WHERE`, `DISTINCT`, `ORDER BY`):** Recuperacion de registros con seleccion de columnas, alias (`AS`), valores unicos (`DISTINCT`), condiciones logicas (`AND`), busqueda por patrones (`LIKE`), comprobacion de nulos (`IS NOT NULL`) y ordenamiento ascendente (`ASC`) y descendente (`DESC`).
- **Actualizacion y eliminacion de datos (`UPDATE`, `DELETE`):** Modificacion controlada de montos mensuales de contrato y recargos por demora en pagos, y eliminacion puntual de registros en `Pago` manteniendo la coherencia del modelo.

<img width="387" height="83" alt="Captura de pantalla 2026-12-04 130925" src="https://github.com/user-attachments/assets/d32bc6a8-f7a2-458e-85c9-e3b21d2b2a68" />
