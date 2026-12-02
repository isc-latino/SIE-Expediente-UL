# Expediente Estudiantil · Universidad Latino (MVP)

Prototipo funcional del Sistema de Información Estudiantil (SIE): expediente del alumno desde el ingreso hasta prácticas profesionales y servicio social.

**Demo:** https://isc-latino.github.io/SIE-Expediente-UL/

## Qué incluye

- **Directivo:** lista de alumnos con búsqueda, filtros y alertas; alta y baja de alumnos; expediente editable en tres pestañas (información personal, ingreso y desarrollo académico); atención de solicitudes de cambio.
- **Alumno:** consulta parcial de su expediente (sin salud, datos económicos ni familiares) y envío de solicitudes de corrección.
- Cálculo automático de promedio, materias en riesgo (promedio parcial < 7) y reprobadas (promedio final < 6). Umbrales por confirmar.

## Limitaciones del MVP

- El selector "Ver como" sustituye al inicio de sesión: no hay permisos reales.
- Los datos se guardan solo en el navegador de quien lo usa (`localStorage`). Cada persona ve sus propios cambios.
- Los alumnos cargados son ficticios.

La versión real usaría el mismo esquema que la Agenda Institucional: React + FastAPI + Firestore, con acceso por cuenta institucional de Google.

## Ejecutar localmente

Es un solo archivo estático. Ábrelo con cualquier servidor local, por ejemplo:

```bash
python -m http.server 8080
```
