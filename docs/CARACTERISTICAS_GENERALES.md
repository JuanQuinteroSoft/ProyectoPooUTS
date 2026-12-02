# Gestor de Inventario — Características Generales del Proyecto

**Asignatura:** Programación Orientada a Objetos — Unidades Tecnológicas de Santander (UTS)
**Repositorio:** https://github.com/JuanQuinteroSoft/ProyectoPooUTS

---

## 1. Descripción general

El **Gestor de Inventario** es una aplicación de escritorio desarrollada en **Java (Swing)** que permite a un pequeño negocio o tienda controlar sus productos, categorías, proveedores, compras y ventas. El sistema exige **inicio de sesión**, y cada usuario tiene un **rol** que determina qué módulos puede ver y modificar.

La información se guarda en una base de datos **SQLite** local (un solo archivo, `data/inventario.db`), que la aplicación crea automáticamente con datos de prueba la primera vez que se ejecuta. No es necesario instalar un servidor de base de datos.

## 2. Objetivos

**Objetivo general**
Desarrollar una aplicación de escritorio que gestione el inventario de un negocio, aplicando los principios de la Programación Orientada a Objetos y la persistencia en una base de datos relacional.

**Objetivos específicos**
- Registrar, consultar, modificar y eliminar productos, categorías, proveedores y usuarios (CRUD).
- Registrar compras y ventas, actualizando el stock automáticamente.
- Generar alertas de productos con stock bajo y de productos perecederos próximos a vencer.
- Controlar el acceso a la información mediante usuarios, contraseñas cifradas y roles.
- Aplicar herencia, polimorfismo, encapsulamiento, abstracción y manejo de excepciones.

## 3. Requerimientos funcionales

| Código | Requerimiento | Módulo |
|---|---|---|
| RF01 | Gestionar productos (crear, listar, buscar, editar, eliminar) | Productos |
| RF02 | Gestionar categorías de productos | Categorías |
| RF03 | Gestionar proveedores (nombre, NIT, teléfono, correo, dirección) | Proveedores |
| RF04 | Iniciar y cerrar sesión con usuario y contraseña | Login |
| RF05 | Gestionar usuarios y asignarles un rol | Usuarios |
| RF06 | Registrar compras (aumentan el stock) | Compras y ventas |
| RF07 | Registrar ventas (disminuyen el stock; no permite stock negativo) | Compras y ventas |
| RF08 | Alertar los productos que están en o por debajo del stock mínimo | Reportes y alertas |
| RF09 | Generar reportes: inventario valorizado e historial de movimientos | Reportes y alertas |
| RF10 | Diferenciar productos perecederos (fecha de vencimiento) y no perecederos (meses de garantía) | Productos |

## 4. Requerimientos no funcionales

- **Seguridad:** las contraseñas se guardan como `SHA-256(sal + contraseña)`, nunca en texto plano. Los permisos se validan en la capa de controlador, no solo ocultando botones.
- **Integridad de datos:** llaves foráneas activas (`PRAGMA foreign_keys = ON`), restricciones `CHECK` (precios y stock no negativos, tipos válidos) y campos `UNIQUE` (código de producto, NIT, nombre de usuario).
- **Consistencia:** cada compra o venta se registra junto con la actualización del stock en **una sola transacción**; si una venta deja el stock negativo, no se guarda nada.
- **Portabilidad:** funciona en Windows, Linux y macOS con Java 17 o superior; la base de datos es un archivo local.
- **Usabilidad:** interfaz Swing con aspecto Nimbus, menú lateral, tablas con búsqueda, mensajes de error claros y montos en pesos colombianos (`$ 11.500`).

## 5. Usuarios, roles y permisos

| Módulo | ADMINISTRADOR | ALMACENISTA | VENDEDOR |
|---|---|---|---|
| Usuarios | completo | — | — |
| Productos | completo | completo | solo consulta |
| Categorías | completo | completo | — |
| Proveedores | completo | completo | — |
| Compras y ventas | completo | completo | solo ventas |
| Reportes y alertas | consulta | consulta | consulta |

Reglas adicionales:
- No se puede eliminar ni desactivar al último administrador activo, ni al usuario que tiene la sesión abierta.
- Un usuario inactivo no puede iniciar sesión.
- Cada movimiento guarda el usuario que lo registró.

Usuarios de prueba: `admin / Admin123`, `almacen / Almacen123`, `vendedor / Vendedor123`.

## 6. Módulos de la aplicación

1. **Inicio de sesión:** valida usuario, contraseña y estado activo; registra el último acceso.
2. **Menú principal:** logo, saludo al usuario, rol, accesos disponibles y estado de la conexión a la base de datos. Cada rol solo ve los módulos que puede usar.
3. **Usuarios:** CRUD de usuarios, asignación de rol, activación/desactivación y cambio de contraseña.
4. **Productos:** CRUD con búsqueda; según el tipo pide fecha de vencimiento (perecedero) o meses de garantía (no perecedero).
5. **Categorías** y **Proveedores:** CRUD con validación de datos obligatorios y duplicados.
6. **Compras y ventas:** registro de movimientos con producto, cantidad, precio unitario y observación; historial con fecha y usuario.
7. **Reportes y alertas:**
   - Productos con stock bajo.
   - Perecederos vencidos o que vencen en los próximos 30 días.
   - Inventario valorizado (precio × stock y total general).
   - Historial de movimientos.
8. **Salir:** confirma el cierre de sesión antes de cerrar la aplicación.

## 7. Arquitectura

El proyecto sigue una arquitectura por capas inspirada en **MVC + DAO**:

```text
vista (Swing)  →  controlador (reglas y permisos)  →  persistencia (DAO + JDBC)  →  SQLite
        ↘                    ↓                               ↓
                     modelo (entidades del dominio)
```

| Paquete | Responsabilidad | Clases principales |
|---|---|---|
| `inventario.modelo` | Entidades del dominio y reglas propias | `Producto` (abstracta), `ProductoPerecedero`, `ProductoNoPerecedero`, `Categoria`, `Proveedor`, `Movimiento`, `Usuario`, `Rol`, `Permisos`, `Sesion`, `Modulo`, `InventarioException` |
| `inventario.persistencia` | Acceso a datos con JDBC | `ConexionBD`, `ProductoDAO`, `CategoriaDAO`, `ProveedorDAO`, `MovimientoDAO`, `UsuarioDAO`, `RolDAO` |
| `inventario.controlador` | Validaciones, reglas de negocio, autenticación y autorización | `AuthController`, `Autorizacion`, `SeguridadUtil`, `ProductoController`, `CategoriaController`, `ProveedorController`, `MovimientoController`, `UsuarioController` |
| `inventario.vista` | Interfaz gráfica | `LoginFrame`, `MenuPrincipal`, `PanelCrudBase`, `PanelProductos`, `PanelCategorias`, `PanelProveedores`, `PanelUsuarios`, `PanelMovimientos`, `PanelReportes` |

## 8. Conceptos de POO aplicados

| Concepto | Dónde se aplica |
|---|---|
| **Abstracción** | `Producto` es una clase abstracta con los métodos `getTipo()`, `getDetalleEspecial()` y `validarReglas()`. `PanelCrudBase` es la base común de las pantallas CRUD. |
| **Herencia** | `ProductoPerecedero` y `ProductoNoPerecedero` heredan de `Producto`; los paneles heredan de `PanelCrudBase` / `JPanel`; `InventarioException` hereda de `Exception`. |
| **Polimorfismo** | Las listas de `Producto` se recorren sin importar el tipo concreto: cada subclase responde a su manera a `validarReglas()` y `getDetalleEspecial()`. |
| **Encapsulamiento** | Atributos `private` con *getters* y *setters*; la sesión activa solo se consulta mediante `Sesion`. |
| **Interfaces** | `Recargable` permite que el menú actualice cualquier pantalla al mostrarla. |
| **Enumeraciones** | `Modulo`, `Permisos.Nivel` y `Movimiento.Tipo`. |
| **Manejo de excepciones** | `InventarioException` traduce errores de SQL y de validación a mensajes comprensibles para el usuario. |

## 9. Base de datos

- **Motor:** SQLite 3 (driver `sqlite-jdbc 3.46.1.3`).
- **Script:** [`sql/inventario_db_sqlite.sql`](../sql/inventario_db_sqlite.sql) (la aplicación ejecuta una copia, `src/inventario/recursos/inventario_sqlite.sql`, al crear la base).
- **Diagrama entidad-relación:** [`docs/diagrama_ER.png`](diagrama_ER.png).

| Tabla / Vista | Descripción |
|---|---|
| `rol` | Roles del sistema (ADMINISTRADOR, ALMACENISTA, VENDEDOR). |
| `usuario` | Usuarios con sal, hash de contraseña, rol, estado activo y último acceso. |
| `categoria` | Categorías de productos. |
| `proveedor` | Proveedores con NIT único. |
| `producto` | Productos con precio, stock, stock mínimo, tipo y dato especial (vencimiento o garantía). |
| `movimiento` | Compras y ventas, con el producto, el usuario, la cantidad, el precio y la fecha. |
| `pedido`, `detalle_pedido` | Pedidos de reposición a proveedores (estructura preparada para una siguiente versión). |
| `v_productos_bajo_stock` | Vista con los productos en o por debajo del stock mínimo. |

Relaciones principales: un **rol** tiene muchos **usuarios**; una **categoría** y un **proveedor** tienen muchos **productos**; un **producto** y un **usuario** tienen muchos **movimientos**; un **pedido** pertenece a un **proveedor** y tiene muchos **detalles**.

## 10. Tecnologías

- Java 17+ y Swing (aspecto Nimbus).
- JDBC con `sqlite-jdbc 3.46.1.3` y SQLite 3.
- NetBeans con proyecto Apache Ant.
- Git y GitHub para el control de versiones.
- Graphviz para el diagrama entidad-relación.

## 11. Alcance y mejoras futuras

Incluido en esta versión: login, roles y permisos, CRUD de usuarios, productos, categorías y proveedores, compras y ventas con control de stock, y reportes con alertas.

Mejoras futuras:
- Módulo de pedidos a proveedores (las tablas `pedido` y `detalle_pedido` ya existen).
- Edición de los permisos por rol desde la interfaz.
- Exportación de reportes a PDF o Excel.
- Pruebas automatizadas y Javadoc completo.
