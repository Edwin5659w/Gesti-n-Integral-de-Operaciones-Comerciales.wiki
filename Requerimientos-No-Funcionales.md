# Requerimientos No Funcionales

### 1. Rendimiento
- El sistema debe responder a las solicitudes de usuario en menos de **3 segundos**.  
- Las operaciones de consulta y actualización deben ejecutarse sin retrasos perceptibles.  

### 2. Disponibilidad
- El sistema debe poder **funcionar sin conexión a internet**, utilizando almacenamiento local para guardar temporalmente la información.  
- Cuando haya conexión, los datos se deben **sincronizar automáticamente** con la base de datos principal.  

### 3. Seguridad
- Todo acceso al sistema debe requerir **usuario y contraseña válidos**.  
- Cada acción relevante debe registrarse en un **historial de auditoría**.  
- Solo los usuarios con rol **administrador** pueden modificar o eliminar información crítica.  

### 4. Mantenibilidad
- El código fuente debe estar **organizado por capas (MVC)** y **documentado claramente**.  
- Debe permitir realizar correcciones o mejoras sin afectar el resto del sistema.  
- Los módulos deben ser **reutilizables y fáciles de actualizar**.  

### 5. Portabilidad
- El sistema debe poder ejecutarse en **Windows y Linux** sin configuraciones complejas.  
- Debe funcionar con una **base de datos ligera (SQLite)** para garantizar su portabilidad y facilidad de instalación.  

### 6. Usabilidad
- La interfaz debe ser **intuitiva y amigable**, orientada a usuarios sin experiencia técnica.  
- El registro de un pedido debe realizarse en **menos de 5 clics**.  
- Los mensajes del sistema deben ser **claros y comprensibles** para el personal administrativo.  

### 7. Escalabilidad
- La arquitectura debe permitir **ampliar funcionalidades** sin reestructurar completamente el sistema.  
- Debe ser posible **migrar la base de datos a MySQL o PostgreSQL** en el futuro sin cambios mayores en el código.  

### 8. Integridad de Datos
- El sistema debe garantizar la **consistencia entre ventas, inventario y facturación**.  
- No debe permitir **registros duplicados** ni operaciones que dejen los datos incompletos.  

### 9. Fiabilidad
- Debe realizar **copias de respaldo automáticas** de la base de datos.  
- En caso de fallo, el sistema debe poder **recuperar la última versión estable** sin pérdida de información.  

### 10. Compatibilidad
- La aplicación debe ser compatible con **versiones recientes de navegadores y sistemas operativos**.  
- Debe adaptarse a pantallas de diferentes resoluciones si se utiliza una versión web.  