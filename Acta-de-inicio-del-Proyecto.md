# 1. Propósito del proyecto 
Desarrollar un backend basado en microservicios que permita gestionar eventos, venta de 
boletas digitales, validación de acceso mediante QR, integración con pasarelas de pago y 
notificaciones, garantizando escalabilidad, disponibilidad y trazabilidad. 

## 1.1 Justificación 
Actualmente los organizadores manejan procesos manuales (WhatsApp, Excel), lo que 
genera: 
* Pérdida de ventas 
* Fraude (reventa y duplicación) 
* Falta de control de aforo 
* Mala experiencia de usuario 

El sistema permitirá automatizar y centralizar estos procesos.

## 1.2. Objetivos 
Construir un MVP funcional en 13 semanas basado en microservicios. 
Objetivos específicos
* Gestionar usuarios con roles (cliente, organizador, admin) 
* Permitir creación y gestión de eventos 
* Implementar compra de boletas 
* Integrar pasarela de pagos (sandbox real) 
* Generar boletas digitales con QR 
* Validar entradas en tiempo real 
* Implementar sistema de notificaciones 
* Garantizar trazabilidad de acciones 

## 1.3. Alcance 

### Incluye: 
* Backend completo en microservicios 
* API REST documentada 
* Contenedores Docker 
* Base de datos 
* Integración con pagos (sandbox) 
* Generación y validación de QR 

### No incluye: 
* App móvil 
* IA o recomendaciones 
* Sistema contable completo 

## 1.4. Stakeholders 
* Gerente (cliente principal) 
* Organizadores de eventos 
* Usuarios compradores 
* Equipo de desarrollo (2 personas) 

## 1.5. Restricciones 
* Tiempo: 13 semanas 
* Equipo: 2 desarrolladores 
* Uso de microservicios 
* Uso de contenedores (Docker) 

## 1.6. Riesgos 
* Alta concurrencia (picos de usuarios) 
* Fallos en pagos Alta concurrencia (picos de usuarios) 
* Fallos en pagos 
* Problemas de red en validación QR 
* Integración con servicios externos 
* Sobrecarga del equipo (solo 2 personas) 
* Problemas de red en validación QR 
* Integración con servicios externos 
* Sobrecarga del equipo (solo 2 personas) 
---

# 2. CLEAN ARCHITECTURE A NIVEL PROYECTO 

### Microservicios del sistema:
 
## 2.1. Auth Service: 
* Registro / login 
* Roles y permisos 
* JWT 

## 2.2. User Service: 
* Gestión de usuarios 
* Perfil 

## 2.3. Event Service: 
* Crear eventos 
* Tipos de boletas 
* Cupos 

## 2.4. Payment Service 

* Integración con pasarela 
* Estados: pendiente, aprobado, rechazado 

## 2.5. Order/Ticket Service 
* Compra de boletas 
* Generación de QR 
* Control de duplicados 

## 2.6. Notification Service 
* Emails 
* Mensajes 
* Procesos asincrónicos 

## 2.7. Analytics / Monitoring Service 
* Métricas 
* Ventas 
* Logs 

### Flujo general del sistema: 
Usuario → Auth → Event → Order → Payment → Ticket → Notification 

### Cada servicio tiene:
 
Controller → entrada HTTP 
Service → lógica de negocio 
Repository → acceso a datos 
Entity → modelo 

---

# 3. CASOS DE USO GENERALES DEL PROYECTO 

## 3.1. Crear evento 
Actor: Organizador 
### Flujo: 
* Ingresa datos del evento 
* Define cupos y tipos de boleta 
* Publica evento 

## 3.2. Buscar eventos 
Actor: Usuario 
### Flujo: 
* Consulta eventos disponibles 
* Filtra por categoría/fecha 
* Visualiza detalles 

## 3.3. Comprar boleta 
Actor: Usuario 
### Flujo: 
* Selecciona evento 
* Elige tipo de boleta 
* Crea orden 
* Redirige a pago 

## 3.4. Procesar pago 
Actor: Sistema + pasarela 
### Flujo: 
* Usuario paga 
* Pasarela responde (pendiente/aprobado) 
* Sistema actualiza estado 

## 3.5. Generar boleta (QR) 
Actor: Sistema 
### Flujo: 
* Pago confirmado 
* Genera ticket con QR único 
* Guarda en BD 

## 3.6. Validar entrada 
Actor: Personal logístico 
### Flujo: 
* Escanea QR 
* Sistema verifica: 
* Existencia 
* No usado 
* Marca como usado 

## 3.7. Enviar notificación 
Actor: Sistema 
### Flujo: 
* Evento (compra, cambio, cancelación) 
* Se envía email/mensaje 

## 3.8. Ver métricas 
Actor: Gerente 
### Flujo: 
* Consulta dashboard 
* Visualiza ventas y comportamiento 

---

# 4. TECNOLOGÍAS UTILIZADAS 
Backend, Java, Spring Boot, Base de datos, PostgreSQL, Arquitectura de Microservicios, 
REST API, Contenedores, Docker, Docker Compose, Documentación, Swagger, Otros, JWT 
(autenticación), QR (tickets), Pasarela de pagos (sandbox) 

---

### 5. Conclusión 
El proyecto Viva Eventos propone una solución moderna basada en microservicios para 
resolver problemas reales del mercado de eventos. A través de una arquitectura escalable, 
integración con servicios externos y manejo eficiente de alta concurrencia, el sistema 
permite garantizar una experiencia confiable tanto para organizadores como para usuarios 
finales.