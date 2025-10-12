# Requerimientos Funcionales

### 1. Gestión de Clientes
- El sistema debe permitir **registrar, consultar, actualizar y eliminar información de clientes**.  
- Debe almacenar datos como: nombre, identificación, dirección, teléfono y correo electrónico.  
- Cada cliente debe tener un **historial de transacciones** accesible desde su perfil.

### 2. Gestión de Productos
- Permitir **registrar nuevos productos**, editar información y eliminar productos descontinuados.  
- Mostrar el **inventario disponible en tiempo real**.  
- Registrar las **entradas y salidas** de productos con trazabilidad.

### 3. Gestión de Ventas / Pedidos
- El **vendedor** podrá registrar pedidos directamente en el sistema.  
- El sistema debe **generar un número consecutivo automático** para cada pedido.  
- Validar la **disponibilidad del producto en inventario** antes de confirmar la venta.  
- Mantener el **estado del pedido** (pendiente, en proceso, despachado, entregado).  

### 4. Gestión de Inventario
- Actualizar automáticamente el **stock** después de cada venta o despacho.  
- Registrar los **movimientos de inventario** (entradas, salidas, ajustes) con fecha y responsable.  
- Permitir **consultar niveles de inventario mínimos** y generar alertas cuando un producto esté por agotarse.

### 5. Facturación
- Generar **facturas electrónicas** asociadas a los pedidos registrados.  
- Permitir **registrar pagos** (efectivo, transferencia, otros) y actualizar el estado de la factura.  
- Mantener un **historial de facturación** por cliente.  

### 6. Reportes y Métricas
- La gerencia podrá consultar **reportes consolidados** sobre:
  - Ventas totales por periodo  
  - Rotación de inventario  
  - Clientes con mayor frecuencia de compra  
  - Productos más vendidos  
- Permitir **exportar reportes** en formato PDF o Excel.  

### 7. Gestión de Usuarios
- Crear diferentes **roles de usuario** (administrador, vendedor, bodega, contabilidad).  
- Asignar **permisos de acceso** según el rol definido.  
- Permitir la **autenticación segura** mediante usuario y contraseña.