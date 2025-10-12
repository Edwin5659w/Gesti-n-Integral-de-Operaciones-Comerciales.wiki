| Atributo | Descripción | Impacto |
|-----------|--------------|----------|
| **Seguridad y Autenticación** | Control de acceso por roles, manejo de credenciales y protección de datos de usuario. | Alta prioridad |
| **Consistencia / Integridad de Datos** | Uso de una base de datos única con control transaccional entre pedidos, stock y facturación. | Alta prioridad |
| **Trazabilidad** | Registro histórico completo de operaciones con identificación de usuario, fecha y hora. | Alta prioridad |
| **Rendimiento** | Validación de stock y confirmación de pedido en tiempo real. | Media prioridad |
| **Escalabilidad** | Arquitectura modular preparada para migrar a plataformas más robustas. | Media prioridad |
| **Usabilidad** | Interfaz clara y adaptada a perfiles administrativos no técnicos. | Media prioridad |

``` 
**Objetivo Principal del Sistema**
│
├── **Seguridad y Autenticación** — *Alta Prioridad*
│     ├─ Control de acceso por roles
│     ├─ Cifrado básico de credenciales
│     └─ Protección de datos sensibles (usuarios y transacciones)
│
├── **Consistencia e Integridad de Datos** — *ASR Crítico*
│     ├─ Base de datos única y centralizada
│     ├─ Control de transacciones atómicas (pedidos, stock, pagos)
│     └─ Reversión segura ante fallos (rollback)
│
├── **Trazabilidad y Auditoría** — *Alta Prioridad*
│     ├─ Registro de usuario, fecha y hora por operación
│     ├─ Bitácora de cambios (pedidos, facturas, pagos)
│     └─ Soporte para reportes históricos de gestión
│
├── **Rendimiento y Eficiencia** — *Media Prioridad*
│     ├─ Validación de stock y confirmación < 3 segundos
│     ├─ Optimización de consultas de base de datos
│     └─ Respuesta fluida en equipos de bajo rendimiento
│
├── **Escalabilidad y Evolución** — *Media Prioridad*
│     ├─ Arquitectura modular orientada a servicios
│     ├─ Capacidad de crecer 50% sin rediseño
│     └─ Preparación para migrar a entornos en la nube
│
└── **Usabilidad e Interfaz** — *Media Prioridad*
      ├─ Diseño intuitivo para usuarios no técnicos
      ├─ Flujo de navegación claro y minimalista
      └─ Adaptable a pantallas de escritorio (portátiles)
