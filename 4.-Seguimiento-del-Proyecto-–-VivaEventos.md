<html>
<body>
<!--StartFragment--><h2 data-section-id="13mrey6" data-start="271" data-end="325">1. Seguimiento con EVM (Earned Value Management)</h2>
<p data-start="327" data-end="450">El método <strong data-start="337" data-end="371">EVM (Gestión del Valor Ganado)</strong> se utiliza para medir el desempeño del proyecto en términos de costo y tiempo.</p>
<h3 data-section-id="619lw4" data-start="452" data-end="479"> Métricas principales</h3>
<ul data-start="481" data-end="603">
<li data-section-id="1mlehnc" data-start="481" data-end="526">
<strong data-start="483" data-end="505">PV (Planned Value)</strong>: Valor planificado
</li>
<li data-section-id="rk8jbq" data-start="527" data-end="566">
<strong data-start="529" data-end="550">EV (Earned Value)</strong>: Valor ganado
</li>
<li data-section-id="4r61ai" data-start="567" data-end="603">
<strong data-start="569" data-end="589">AC (Actual Cost)</strong>: Costo real
</li>
</ul>
<hr data-start="605" data-end="608">
<h3 data-section-id="1o49otz" data-start="610" data-end="631"> Fórmulas clave</h3>
<ul data-start="633" data-end="808">
<li data-section-id="1r8k9rd" data-start="633" data-end="673">
<strong data-start="635" data-end="661">SV (Schedule Variance)</strong> = EV - PV
</li>
<li data-section-id="s55vqr" data-start="674" data-end="710">
<strong data-start="676" data-end="698">CV (Cost Variance)</strong> = EV - AC
</li>
<li data-section-id="187y0g7" data-start="711" data-end="761">
<strong data-start="713" data-end="749">SPI (Schedule Performance Index)</strong> = EV / PV
</li>
<li data-section-id="1oth0wt" data-start="762" data-end="808">
<strong data-start="764" data-end="796">CPI (Cost Performance Index)</strong> = EV / AC
</li>
</ul>
<hr data-start="810" data-end="813">
<h3 data-section-id="8358bl" data-start="815" data-end="852"> Ejemplo aplicado a VivaEventos</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

| Métricas | Válor |
| -------- | ----- |
| PV | 100 horas | 
| EV | 80 horas |
| AC | 90 horas |

---

### Resultados

- SV = 80 - 100 = -20 → Retraso en el proyecto
- CV = 80 - 90 = -10 → Sobre costo
- SPI = 0.8 → Rendimiento bajo en tiempo
- CPI = 0.89 → Ineficiencia en costos

---

### Interpretación

El proyecto VivaEventos presenta:

- Retrasos en el cronograma
- Consumo de recursos mayor al planificado
- Necesidad de ajustes en planificación

---

# 2. Plan de Calidad – Proyecto "Chambones TV"

### Objetivo

Garantizar que el sistema de microservicios cumpla con estándares de calidad en:

- Funcionalidad
- Seguridad
- Rendimiento
- Mantenibilidad

---

### Estándares de calidad
- Código limpio (Clean Code)
- Arquitectura basada en microservicios
- Uso de buenas prácticas REST
- Control de versiones con Git
- Documentación con Swagger

---

### Actividades de aseguramiento de calidad

| Actividad | Descripción |
| --------- | ----------- |
| Code Review | Revisión entre compañeros |
| Pruebas manuales | Validación de endpoints |
| Pruebas con Thunder Client o Postman | Validación HTTP |
| Validación de JWT | Seguridad |
| Pruebas en Docker | Entorno real |

---

### Pruebas realizadas

CRUD completo en microservicio de eventos

- Autenticación con JWT
- Validación de roles y permisos
- Integración con base de datos PostgreSQL

---

### Métricas de calidad

- Cobertura de pruebas (básica/manual)
- Tiempo de respuesta de endpoints
- Número de errores detectados

---

# 3. Plan de Calidad del Proyecto

### Seguridad

- Autenticación con JWT
- Encriptación de contraseñas (BCrypt)
- Control de acceso por roles

---

### Rendimiento

- Uso de conexiones pool (HikariCP)
- Optimización de consultas JPA

---

### Mantenibilidad

Separación por capas:
- Controller
- Service
- Repository
- Uso de DTOs (opcional mejora futura)

---

### Despliegue

Docker Compose

Contenedores independientes:

- auth-service
- api-eventos
- base de datos

---

# 4. Diagrama de Red (PERT)

El diagrama PERT muestra la secuencia de actividades del proyecto.

### Flujo del proyecto

Inicio -> Análisis de requerimientos -> Diseño de arquitectura -> Configuración de entorno (Docker, DB) -> Desarrollo auth-service
-> Desarrollo api-eventos -> Integración entre servicios -> Pruebas -> Documentación -> Fin

---

### 5. Tabla de Actividades – Diagrama de Red

| ID | Actividad | Predecesor | Duracion (Dias) |
| -- | --------- | ---------- | --------------- |
| A | Análisis de requerimientos | - | 2 |
| B | Diseño arquitectura | A | 2 |
| C | Configuración entorno | B | 1 |
| D | Desarrollo auth-service | C | 3 |
| E | Desarrollo api-eventos | C | 3 |
| F | Integración | D, E | 2 |
| G | Pruebas | F | 2 |
| H | Documentación | G | 1 |

---

### Ruta crítica

A → B → C → D → F → G → H

Duración total: 13 días

---

### Conclusión general

El proyecto VivaEventos:

- Implementa correctamente una arquitectura de microservicios
- Cumple con estándares básicos de calidad

Presenta oportunidades de mejora en:

- pruebas automatizadas
- monitoreo
- optimización de tiempos
