
| Categoría | Prioridad | Requisitos Arquitectónicos |
|------------|------------|-----------------------------|
| Seguridad y Autenticación | Alta | • Control básico de acceso por roles (vendedor, bodega, contabilidad, gerencia). <br>• Validación de credenciales mediante cifrado básico. <br>• Protección mínima de datos sensibles (usuarios y transacciones). |
| Consistencia e Integridad de Datos | Crítica | • Base de datos única y centralizada. <br>• Control de transacciones atómicas (pedidos, stock, pagos). <br>• Reversión segura ante errores (rollback). |
| Trazabilidad y Auditoría | Alta | • Registro de usuario, fecha y hora por cada operación. <br>• Bitácora básica de cambios (pedidos, facturas, pagos). <br>• Soporte para consultas históricas básicas. |
| Rendimiento y Eficiencia | Media | • Validación de stock y confirmación de pedido en menos de 3 segundos. <br>• Consultas optimizadas a la base de datos. <br>• Fluidez aceptable en equipos de bajo rendimiento. |
| Escalabilidad y Evolución | Media | • Arquitectura modular orientada a servicios internos. <br>• Capacidad de crecimiento del 50% sin rediseño estructural. <br>• Preparación básica para futura migración a entornos en la nube. |
| Usabilidad e Interfaz | Media | • Interfaz sencilla, intuitiva y funcional para usuarios no técnicos. <br>• Flujo de navegación claro y minimalista. <br>• Adaptado a pantallas de escritorio (portátiles). |


``` 
**Objetivo Principal del Sistema para un MVP en 30 días**
│
├── Seguridad y Autenticación — Alta Prioridad
│     ├─ Control básico de acceso por roles
│     └─ Validación de usuario mediante credenciales seguras
│
├── Consistencia e Integridad de Datos — ASR Crítico
│     ├─ Base de datos única y centralizada
│     ├─ Control transaccional entre pedidos y stock
│     └─ Reversión ante errores
│
├── Trazabilidad y Auditoría — Alta Prioridad
│     ├─ Registro de usuario y fecha por operación
│     └─ Bitácora básica de cambios (pedidos, pagos)
│
└── Usabilidad e Interfaz — Media Prioridad
      ├─ Interfaz sencilla, funcional y sin dependencias pesadas
      └─ Flujo de navegación claro en entorno de escritorio
