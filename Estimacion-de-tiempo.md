# Estimacion de tiempo

El presente informe tiene como objetivo estimar el esfuerzo y tiempo necesario para el
desarrollo del sistema Viva Eventos, el cual forma parte de una arquitectura basada en
microservicios.

El equipo de desarrollo está conformado por 2 personas, se aplicaron diversas técnicas de
estimación con el fin de obtener una visión más precisa del esfuerzo requerido y facilitar la
planificación del proyecto.

## 1. Catálogo de Actividades

A partir de los requisitos definidos, se identificaron las siguientes actividades:

| Nro. | Actividad |
| ---- | --------- |
| 1 | Configuración del entorno de desarrollo |
| 2 | Creación del proyecto con Spring Boot |
| 3 | Diseño de la base de datos |
| 4 | Implementación de entidades (Entity) |
| 5 | Implementación de repositorios (Repository) |
| 6 | Desarrollo de lógica de negocio (Service) |
| 7 | Creación de controladores REST (Controller) |
| 8 | Configuración de seguridad (JWT, autenticación) |
| 9 | Pruebas del microservicio |
| 10 | Dockerización del microservicio |
| 11 | Configuración de Docker Compose (app + PostgreSQL) |
| 12 | Documentación con Swagger |

---

## 2. Estimación por Técnica Análoga

Basada en experiencias previas con proyectos similares:
Microservicio simple con autenticación: 40 - 60 horas
Se toma un promedio de: 50 horas

---

## 3. Estimación Ascendente (Bottom-Up)

Estimación detallada por actividad:

| Actividad | Horas |
| --------- | ----- |
| Configuración inicial | 4 |
| Creación proyecto | 3 |
| Base de datos | 5 |
| Entities | 4 |
| Repositories | 3 |
| Services | 8 |
| Controllers | 6 |
|Seguridad (JWT) | 10 |
| Pruebas | 5 |
| Dockerización | 6 |
| Docker Compose | 4 |
| Swagger | 2 |
| Total | 60 horas |

---

## 4. Estimación Ágil (Planning Poker)

Se asignaron puntos de historia (escala Fibonacci):

| Actividad | Puntos |
| --------- | ------ |
| Setup inicial | 3 |
| Backend base | 5 |
| Seguridad | 13 |
| Endpoints | 8 |
| Docker | 5 |
| Testing | 5 |
| Documentación | 2 |
| Total | 41 puntos |

**Conversión:**
1 punto ≈ 1.5 horas
**Total:**
41 × 1.5 = 61.5 horas (~62 horas)

---

## 5. Estimación con COCOMO Básico

**Supuestos:**
Tamaño del proyecto: 2 KLOC
Tipo: Orgánico

**Fórmula:**

Esfuerzo = 2.4 × (KLOC)^1.05

**Resultado:**

Esfuerzo ≈ 5.2 persona-mes

**Convertido a horas:**

1 mes ≈ 160 horas
5.2 × 160 = 832 horas (teórico)

---

## 6. Cálculo de Duración

**Datos:**

Total estimado: 60 horas

**Equipo:** 
2 personas

**Horas por persona:**

60 / 2 = 30 horas
Si trabaja 5 horas/día:
30 / 5 = 6 días

**Resultado:** 
Duración estimada: 1 semana

> (Se debe de tener en cuenta que no sera la unica actividad en prioridad debido a cuestiones personales, estudio, trabajos, etc. Por lo mismo, este resultado se debe de dividir en 2 para obtener un resultado más acorde a la realidad)

---

## 7. Cronograma del Proyecto

| Actividad Duración | (días) |
| ------------------ | ------ |
| Setup inicial | 1 |
| Desarrollo base | 2 |
| Seguridad | 2 |
| Dockerización | 1 |
| Pruebas | 1 |
| Documentación | 1 |

**Total:**
7 días

---

## 8. Comparación de Técnicas

| Técnica | Resultado |
| ------- | --------- |
| Análoga | 50 horas |
| Bottom-Up | 60 horas |
| Ágil | 62 horas |
| COCOMO | 832 horas |

**Análisis:**

Las técnicas análoga, ágil y bottom-up son consistentes entre sí.
COCOMO sobreestima debido al tamaño pequeño del proyecto.
La estimación más confiable es la combinación de:

- Bottom-Up
- Planning Poker

---

## 9. Estimación Final

**Se define como estimación oficial del equipo:**

60 horas de trabajo total

1 semana de duración con 2 desarrolladores

---

## Conclusión

El proceso de estimación permitió identificar de forma clara el esfuerzo requerido para el
desarrollo del micro servicios de Viva Eventos.

**Se concluye que:**

- El proyecto es de complejidad media.
- Las técnicas ágiles y detalladas ofrecen resultados más realistas.
- La planificación inicial permite reducir riesgos en etapas posteriores.
- Este informe servirá como base para la gestión del cronograma y análisis de riesgos en el
proyecto.
