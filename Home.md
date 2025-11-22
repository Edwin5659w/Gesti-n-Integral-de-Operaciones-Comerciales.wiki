Este proyecto implementa un sistema de microservicios para la gestión integral de **clientes, productos/inventario** y **ventas**. Cada microservicio expone endpoints REST y se comunica con los demás únicamente mediante llamadas HTTP, garantizando independencia de bases de datos y escalabilidad. La infraestructura se orquesta con **Docker Compose** y se expone a través de un **API Gateway (Nginx)**.


El proyecto consiste en el desarrollo de un sistema centralizado para la gestión de pedidos, inventario y facturación, destinado a reemplazar procesos manuales e ineficientes que actualmente generan inconsistencias y pérdida de información.  

La solución deberá ser **autónoma, ligera y portable**, diseñada bajo una arquitectura modular que garantice la **consistencia de datos, trazabilidad básica y mantenibilidad**.  

El desarrollo contará únicamente con **dos desarrolladores** y un **plazo total de 30 días**, divididos en dos fases:  
- **Fase 1:** construcción del núcleo funcional y estructura lógica interna.  (15 días)
- **Fase 2:** implementación de la interfaz, documentación técnica y validación final. (15 días)  

Debido a las **limitaciones de tiempo y recursos**, se priorizan los componentes críticos del negocio, excluyendo integraciones externas, despliegue en la nube y funcionalidades avanzadas no esenciales para el MVP.  
