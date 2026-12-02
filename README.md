# 📦 Gestor de Inventario — Proyecto POO

Aplicación de escritorio en Java (Swing) con **inicio de sesión, usuarios y roles**, base de datos **SQLite** y proyecto de NetBeans (Ant) listo para ejecutar.

Proyecto final de **Programación Orientada a Objetos — UTS**.

## 📎 Entregables

| Entregable | Ubicación |
|---|---|
| Repositorio (fuentes del proyecto) | https://github.com/JuanQuinteroSoft/ProyectoPooUTS — código en [`src/`](src/) |
| Documento de características generales | [`docs/CARACTERISTICAS_GENERALES.md`](docs/CARACTERISTICAS_GENERALES.md) |
| Base de datos (script) | [`sql/inventario_db_sqlite.sql`](sql/inventario_db_sqlite.sql) |
| Diagrama entidad-relación | [`docs/diagrama_ER.png`](docs/diagrama_ER.png) |
| Presentación (diapositivas) | [`docs/Presentacion_Gestor_Inventario.pptx`](docs/Presentacion_Gestor_Inventario.pptx) |

## ✨ Funcionalidades

- **Inicio de sesión** con usuario y contraseña cifrada (SHA-256 con sal).
- **Menú principal** con logo; cada rol ve solo los módulos que puede usar.
- **CRUD con búsqueda** de usuarios, productos, categorías y proveedores.
- **Productos perecederos** (fecha de vencimiento) y **no perecederos** (meses de garantía), modelados con herencia y polimorfismo.
- **Compras y ventas** que actualizan el stock en una transacción; una venta sin stock suficiente se rechaza.
- **Reportes y alertas:** stock bajo, perecederos vencidos o por vencer (30 días), inventario valorizado e historial de movimientos.
- **Salir** con confirmación de cierre de sesión.

## 📥 Obtener el proyecto

```bash
git clone https://github.com/JuanQuinteroSoft/ProyectoPooUTS.git
```

También puedes descargarlo desde GitHub con **Code → Download ZIP** y descomprimirlo.

## 🚀 Cómo ejecutarlo en NetBeans

### 1. Abrir el proyecto
1. Abre NetBeans.
2. Ve a **File → Open Project**.
3. Selecciona la carpeta del proyecto (`ProyectoPooUTS`) que contiene `build.xml`, `src` y `nbproject`.
4. Haz clic en **Open Project**.

### 2. Configurar el JDK
1. Ve a **Tools → Java Platforms**.
2. Verifica que aparezca un JDK versión 17 o superior.
3. Si no aparece, instala un JDK compatible y agrégalo mediante **Add Platform**.
4. Haz clic derecho sobre el proyecto y selecciona **Properties**.
5. Entra en **Libraries** y selecciona el JDK 17 o superior en **Java Platform**, si la opción está disponible.
6. Haz clic en **OK**.

### 3. Verificar la librería SQLite
1. Haz clic derecho sobre el proyecto y selecciona **Properties**.
2. Entra en **Libraries**.
3. Verifica que esté incluida la librería `lib/sqlite-jdbc-3.46.1.3.jar`.
4. Si no aparece, pulsa **Add JAR/Folder**, busca el archivo dentro de la carpeta `lib` del proyecto y selecciónalo.
5. Haz clic en **OK**.

### 4. Compilar y ejecutar
1. Haz clic derecho sobre el proyecto y selecciona **Clean and Build**.
2. Espera a que termine y comprueba que aparezca el mensaje `BUILD SUCCESSFUL`.
3. Haz clic derecho sobre el proyecto y selecciona **Run**.
4. Si NetBeans solicita la clase principal, selecciona `inventario.InventarioPOO`.
5. Espera a que aparezca la ventana de inicio de sesión.

### 5. Iniciar sesión

Utiliza las siguientes credenciales:

| Usuario | Contraseña | Rol |
|---|---|---|
| `admin` | `Admin123` | ADMINISTRADOR |
| `almacen` | `Almacen123` | ALMACENISTA |
| `vendedor` | `Vendedor123` | VENDEDOR |

La base de datos **se crea automáticamente** la primera vez que se ejecuta la aplicación: el archivo `data/inventario.db` se genera dentro de la carpeta del proyecto con las tablas y los datos de prueba (la ruta se configura en `src/db.properties`).

El driver de SQLite está incluido en `lib/sqlite-jdbc-3.46.1.3.jar`. No se necesita instalar un servidor de base de datos ni configurar una contraseña para SQLite.

Para volver a los datos de prueba, cierra la aplicación y elimina `data/inventario.db`. Esta acción también elimina los datos guardados localmente.

## 🗄️ Base de datos

El script [`sql/inventario_db_sqlite.sql`](sql/inventario_db_sqlite.sql) crea las tablas `rol`, `usuario`, `categoria`, `proveedor`, `producto`, `movimiento`, `pedido` y `detalle_pedido`, la vista `v_productos_bajo_stock` y los datos de prueba.

- **Automático:** la aplicación ejecuta el script al crear `data/inventario.db`.
- **Manual:** ábrelo en *DB Browser for SQLite* (**Execute SQL**) o ejecútalo con la consola de SQLite:
  ```bash
  sqlite3 inventario.db < sql/inventario_db_sqlite.sql
  ```

![Diagrama entidad-relación](docs/diagrama_ER.png)

## 📂 Estructura del Proyecto

```text
ProyectoPooUTS/
├── build.xml, manifest.mf, nbproject/     ← proyecto NetBeans (Ant)
├── lib/sqlite-jdbc-3.46.1.3.jar           ← driver JDBC de SQLite
├── sql/inventario_db_sqlite.sql           ← script de la base de datos
├── docs/
│   ├── CARACTERISTICAS_GENERALES.md       ← documento de características generales
│   ├── Presentacion_Gestor_Inventario.pptx ← diapositivas de la exposición
│   └── diagrama_ER.png                    ← diagrama entidad-relación
├── src/
│   ├── db.properties                      ← ruta del archivo de base de datos
│   └── inventario/
│       ├── InventarioPOO.java             ← clase principal (abre el login)
│       ├── modelo/                        ← Categoria, Proveedor, Producto (abstracta), ProductoPerecedero,
│       │                                    ProductoNoPerecedero, Movimiento, Rol, Usuario, Permisos, Sesion
│       ├── persistencia/                  ← ConexionBD (JDBC/SQLite) y DAOs
│       ├── controlador/                   ← validaciones, reglas de negocio, autenticación y permisos
│       ├── vista/                         ← LoginFrame, MenuPrincipal, LogoIcon, PanelCrudBase y un panel por módulo
│       └── recursos/inventario_sqlite.sql ← copia del script que se ejecuta al crear la base
└── data/inventario.db                     ← se crea al ejecutar (no se sube al repositorio)
```

La aplicación sigue una arquitectura por capas (**MVC + DAO**): la vista llama al controlador, que valida reglas y permisos y usa los DAO para leer y escribir en SQLite.

### Usuarios y roles

| Módulo | ADMINISTRADOR | ALMACENISTA | VENDEDOR |
|---|---|---|---|
| Usuarios | completo | — | — |
| Productos | completo | completo | solo consulta |
| Categorías | completo | completo | — |
| Proveedores | completo | completo | — |
| Compras y ventas | completo | completo | solo ventas |
| Reportes y alertas | consulta | consulta | consulta |

Seguridad: contraseñas con `SHA-256(sal + contraseña)`; permisos validados en el controlador; no se puede eliminar ni desactivar al último administrador activo ni al usuario con sesión abierta; cada compra o venta guarda el usuario que la hizo.

## 🧰 Lista de Tecnologías Usadas
- **Java 17+** (POO: herencia, polimorfismo, encapsulamiento) · **Swing** (aspecto Nimbus)
- **JDBC** + **sqlite-jdbc 3.46.1.3** · **SQLite 3**
- **NetBeans** con proyecto **Apache Ant**
- **Git** y **GitHub** (control de versiones)
- **Graphviz** (diagrama entidad-relación)

## 🔧 Solución de problemas
- *«No se pudo abrir la base de datos»*: verifica que la aplicación tenga permisos de escritura en la ubicación de la base de datos y que `lib/sqlite-jdbc-3.46.1.3.jar` aparezca en Libraries del proyecto.
- *«La base de datos está ocupada»*: cierra DB Browser u otro programa que tenga abierto `inventario.db`.
- Si NetBeans pregunta por **Resolve Reference Problems** en las librerías, selecciona `lib/sqlite-jdbc-3.46.1.3.jar`.
- Si tu JDK es más antiguo que 17: instala un JDK compatible y configúralo en **Tools → Java Platforms** y en las propiedades del proyecto.
- Si aparece `BUILD FAILED`, revisa la pestaña **Output** de NetBeans para identificar el error de compilación.
- Si la aplicación no abre, comprueba que la clase principal sea `inventario.InventarioPOO`.

## 🔮 Mejoras futuras
- Módulo de pedidos a proveedores (las tablas `pedido` y `detalle_pedido` ya están creadas).
- Edición de los permisos por rol desde la interfaz.
- Exportación de reportes a PDF o Excel.
- Pruebas automatizadas y Javadoc completo.

## 👥 Autores
- Juan Diego Quintero
- Lizeth Tatiana Mancilla Picón
- Amed Felipe Pinzón
