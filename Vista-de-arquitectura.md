# Vistas de Arquitectura — Gestión Integral de Operaciones Comerciales

## 1. Vista de Contexto (C4 Level 1)

La vista de contexto muestra los actores externos y cómo interactúan con el sistema central de gestión comercial.

**Actores:**
- **Cliente**: Usuario final que realiza compras.
- **Vendedor**: Responsable de registrar pedidos y consultar disponibilidad.
- **Sistema de Facturación**: Sistema externo (a integrar) para generación de facturas.
- **Área de Bodega**: Consulta pedidos pendientes de despacho.
- **Área de Contabilidad**: Registra pagos y reconcilia facturas.
- **Gerencia**: Consulta reportes de ventas e inventario.

---

## 2. Vista Funcional (Casos de Uso)

| ID | Caso de Uso | Actor | Descripción |
|:---|:---|:---|:---|
| CU01 | Registrar Cliente | Vendedor | Crear nuevo cliente con nombre, email y teléfono. |
| CU02 | Consultar Disponibilidad | Vendedor | Verificar stock de un producto. |
| CU03 | Registrar Venta | Vendedor | Crear pedido vinculando cliente y productos. |
| CU04 | Actualizar Inventario | Sistema | Restar stock al confirmar venta. |
| CU05 | Consultar Pedidos Pendientes | Bodega | Listar ventas sin despachar. |
| CU06 | Generar Factura | Sistema | Crear factura vinculada a venta. |
| CU07 | Registrar Pago | Contabilidad | Asociar pago a factura. |
| CU08 | Consultar Reportes | Gerencia | Ver reportes de ventas e inventario. |

---

## 3. Vista de Información (Modelo de Datos — ERD)

**Entidades Principales:**

**Clients**
| Campo | Tipo | Restricción | Descripción |
|:---|:---|:---|:---|
| id | INTEGER | PK, AUTO_INCREMENT | Identificador único. |
| name | TEXT | NOT NULL | Nombre del cliente. |
| email | TEXT | UNIQUE | Email (opcional, único). |
| phone | TEXT | - | Teléfono de contacto. |
| created_at | TEXT | DEFAULT (datetime) | Fecha de creación. |

**Products**
| Campo | Tipo | Restricción | Descripción |
|:---|:---|:---|:---|
| id | INTEGER | PK, AUTO_INCREMENT | Identificador único. |
| name | TEXT | NOT NULL | Nombre del producto. |
| price | INTEGER | DEFAULT 0 | Precio en pesos. |
| stock | INTEGER | DEFAULT 0 | Cantidad disponible. |
| created_at | TEXT | DEFAULT (datetime) | Fecha de creación. |

**Sales**
| Campo | Tipo | Restricción | Descripción |
|:---|:---|:---|:---|
| id | INTEGER | PK, AUTO_INCREMENT | Identificador único de venta. |
| client_id | INTEGER | FK → clients(id) | Cliente que realiza la compra. |
| total | INTEGER | DEFAULT 0 | Total de la venta. |
| created_at | TEXT | DEFAULT (datetime) | Fecha de creación. |

**Sale_Details**
| Campo | Tipo | Restricción | Descripción |
|:---|:---|:---|:---|
| id | INTEGER | PK, AUTO_INCREMENT | Identificador único. |
| sale_id | INTEGER | FK → sales(id) | Venta asociada. |
| product_id | INTEGER | FK → products(id) | Producto vendido. |
| quantity | INTEGER | NOT NULL | Cantidad vendida. |
| subtotal | INTEGER | NOT NULL | Precio × Cantidad. |

---

## 4. Vista de Despliegue

**Ambiente Actual (MVP — Local):**

**Ambiente Futuro (Escalabilidad):**

---

## 5. Vista de Capas (Arquitectura Detallada)

**Capas del Proyecto:**

- **Capa de Presentación**: `src/api/routes/*.ts`, `src/api/controllers/*.ts` — Exponer endpoints HTTP y validar requests.
- **Capa de Aplicación / Lógica de Negocio**: `src/infrastructure/persistence/services/*.ts` — Orquestar operaciones, validar reglas de negocio, cálculos.
- **Capa de Persistencia**: `src/infrastructure/persistence/repositories/*.ts` — Interactuar con la base de datos (CRUD, transacciones).
- **Capa de Datos**: `src/config/database.ts` — Configurar conexión y esquema SQLite.
- **Capa de Dominio**: `src/domain/entities/*.ts`, `src/domain/interfaces/repositories/*.ts` — Definir entidades y contratos.

**Flujo de Datos — Ejemplo: Registrar Venta**

---

## 6. Estructura de Carpetas del Proyecto
```
.
|-- README.md
|-- node_modules
|-- database.sqlite
|-- dist
|   |-- api
|   |   |-- controllers
|   |   |   |-- clienteController.js
|   |   |   |-- productoController.js
|   |   |   `-- ventaController.js
|   |   |-- middlewares
|   |   |   `-- validation.js
|   |   `-- routes
|   |       |-- cliente.routes.js
|   |       |-- producto.routes.js
|   |       `-- venta.routes.js
|   |-- app.js
|   |-- config
|   |   `-- database.js
|   |-- domain
|   |   |-- entities
|   |   |   |-- Cliente.js
|   |   |   |-- Producto.js
|   |   |   `-- Venta.js
|   |   `-- interfaces
|   |       `-- repositories
|   |           |-- IClienteRepository.js
|   |           |-- IProductoRepository.js
|   |           `-- IVentaRepository.js
|   `-- infrastructure
|       `-- persistence
|           |-- repositories
|           |   |-- ClienteRepository.js
|           |   |-- ProductoRepository.js
|           |   `-- VentaRepository.js
|           `-- services
|               |-- ClienteService.js
|               |-- ProductoService.js
|               `-- VentaService.js
|-- docs
|   `-- arquitectura
|       |-- C4
|       |   `-- contexto.puml
|       |-- diagramas
|       |   |-- casos-uso.puml
|       |   |-- despliegue.puml
|       |   `-- erd.puml
|       `-- postman
|           `-- gestion-comercial.postman_collection.json
|-- package-lock.json
|-- package.json
|-- src
|   |-- api
|   |   |-- controllers
|   |   |   |-- clienteController.ts
|   |   |   |-- productoController.ts
|   |   |   `-- ventaController.ts
|   |   |-- middlewares
|   |   |   `-- validation.ts
|   |   `-- routes
|   |       |-- cliente.routes.ts
|   |       |-- producto.routes.ts
|   |       `-- venta.routes.ts
|   |-- app.ts
|   |-- config
|   |   `-- database.ts
|   |-- domain
|   |   |-- entities
|   |   |   |-- Cliente.ts
|   |   |   |-- Producto.ts
|   |   |   `-- Venta.ts
|   |   `-- interfaces
|   |       `-- repositories
|   |           |-- IClienteRepository.ts
|   |           |-- IProductoRepository.ts
|   |           `-- IVentaRepository.ts
|   |-- infrastructure
|   |   `-- persistence
|   |       |-- repositories
|   |       |   |-- ClienteRepository.ts
|   |       |   |-- ProductoRepository.ts
|   |       |   `-- VentaRepository.ts
|   |       `-- services
|   |           |-- ClienteService.ts
|   |           |-- ProductoService.ts
|   |           `-- VentaService.ts
|   `-- shared
|       |-- types
|       `-- utils
|-- tests
|   |-- integration
|   `-- unit
`-- tsconfig.json
```
---

## 7. Decisiones Arquitectónicas

**¿Por qué arquitectura en capas?**
- **Mantenibilidad**: Cambios en lógica de negocio sin afectar controllers o BD.
- **Testabilidad**: Cada capa se prueba independientemente.
- **Escalabilidad**: Fácil añadir nuevas funcionalidades (auth, auditoría, reportes).

**¿Por qué SQLite?**
- **MVP rápido**: No requiere infraestructura externa.
- **Local**: Facilita desarrollo y pruebas en equipos sin conexión.
- **Migración**: Datos portátiles; fácil migrar a PostgreSQL/MySQL después.

**¿Por qué TypeScript?**
- **Type Safety**: Previene errores en tiempo de compilación.
- **Documentación**: Tipos sirven como especificación.
- **Mantenibilidad**: Código más legible y robusto.

**¿Por qué Express?**
- **Lightweight**: Perfecto para MVP.
- **Comunidad**: Librerías y middleware estables.
- **Productividad**: Rápido de desarrollar y depurar.

---

## 8. Atributos de Calidad (Non-Functional Requirements)

| Atributo | Requisito | Estado |
|:---|:---|:---|
| **Seguridad** | Autenticación con roles (vendedor, bodega, contabilidad, gerencia). | 🟡 En progreso (pendiente JWT) |
| **Integridad de Datos** | Transacciones atómicas en operaciones críticas (ventas, stock). | ✅ Implementado |
| **Trazabilidad** | Registro de usuario, fecha y hora por operación. | 🟡 Pendiente (tabla audit_logs) |
| **Rendimiento** | Validación y confirmación < 3 segundos. | ✅ Cumple (SQLite local) |
| **Escalabilidad** | Capacidad de crecer 50% sin rediseño. | ✅ Arquitectura preparada |
| **Usabilidad** | Interfaz clara para usuarios no técnicos (API + Postman). | ✅ Endpoints simples y documentados |
| **Mantenibilidad** | Código modular con comentarios. | ✅ Implementado |
| **Disponibilidad** | Manejo de errores sin comprometer integridad. | ✅ Try-catch y rollback |

---

## 9. Requisitos Funcionales Cubiertos

| ID | Requerimiento Funcional | Estado |
|:---|:---|:---|
| RF01 | Registro de usuarios con roles básicos. | 🟡 Pendiente (JWT) |
| RF02 | Registro de pedidos con información de cliente y productos. | ✅ POST /api/sales |
| RF03 | Validación de disponibilidad de inventario. | ✅ VentaService |
| RF04 | Generación automática de número consecutivo para pedido. | ✅ ID auto_increment |
| RF05 | Actualización de stock al confirmar pedido. | ✅ VentaRepository |
| RF06 | Visualización de pedidos pendientes de despacho. | ✅ GET /api/sales |
| RF07 | Generación de factura vinculada a pedido. | 🟡 Pendiente |
| RF08 | Registro de pagos en contabilidad. | 🟡 Pendiente |
| RF09 | Consolidación de información de ventas e inventario. | ✅ GET endpoints |
| RF10 | Reportes simples para gerencia. | 🟡 Pendiente |

---

## 10. Endpoints API

**Clientes:**
- `POST /api/v1/clients` — Crear cliente
- `GET /api/v1/clients` — Listar clientes
- `GET /api/v1/clients/:id` — Obtener cliente por ID
- `PUT /api/v1/clients/:id` — Actualizar cliente

**Productos:**
- `POST /api/v1/products` — Crear producto
- `GET /api/v1/products` — Listar productos
- `GET /api/v1/products/:id` — Obtener producto por ID
- `PUT /api/v1/products/:id` — Actualizar producto

**Ventas:**
- `POST /api/v1/sales` — Registrar venta
- `GET /api/v1/sales` — Listar ventas
- `GET /api/v1/sales/:id` — Obtener detalle de venta