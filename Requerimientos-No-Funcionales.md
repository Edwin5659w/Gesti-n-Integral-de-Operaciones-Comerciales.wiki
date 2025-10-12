| ID | Atributo de Calidad | Requerimiento No Funcional |
| :--- | :--- | :--- |
| **RNF01** | **Seguridad y Autenticación** | El sistema debe permitir el acceso mediante credenciales y roles definidos (vendedor, bodega, contabilidad, gerencia). Las contraseñas deben almacenarse de forma segura. |
| **RNF02** | **Consistencia e Integridad de Datos** | Las operaciones críticas (pedidos, inventario, facturación, pagos) deben garantizar la consistencia entre los registros. En caso de error, no debe quedar información parcial. |
| **RNF03** | **Trazabilidad y Auditoría** | Cada operación debe registrar el usuario responsable, la fecha y la hora, manteniendo un historial básico de cambios visibles en reportes. |
| **RNF04** | **Rendimiento y Eficiencia** | Las validaciones de inventario y confirmaciones de pedido deben completarse en menos de **3 segundos** bajo carga normal. |
| **RNF05** | **Escalabilidad y Evolución** | El sistema debe permitir agregar nuevos módulos o ampliar el volumen de datos sin afectar la estabilidad general. |
| **RNF06** | **Usabilidad e Interfaz** | La interfaz debe ser clara, con navegación sencilla y orientada a usuarios administrativos sin perfil técnico. |
| **RNF07** | **Mantenibilidad** | El código debe organizarse de forma modular y con comentarios que faciliten futuras modificaciones o correcciones. |
| **RNF08** | **Disponibilidad y Recuperación** | El sistema debe manejar errores comunes (por ejemplo, pérdida de conexión) sin comprometer la integridad de la información. |
