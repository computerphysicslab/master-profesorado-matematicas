# Estado del repositorio

Diagnóstico de madurez de las carpetas de primer nivel.  
**Actualizado:** 2026-10-13 · **Cierre** del proceso supervisado de mejoras (memoria en [`99-archivo/proceso-mejoras-2026-10.md`](99-archivo/proceso-mejoras-2026-10.md)).

Leyenda: **Operativo** · **Parcial** · **Reserva** · **Vacío**

| Carpeta | Madurez | Notas (cierre oct 2026) |
|---------|---------|-------------------------|
| `00-administracion/` | **Operativo** | Calendario, matrícula, trámites Practicum/TFM |
| `01-asignaturas/` | **Operativo** (núcleo) | Incluye practicum integrado + flujo observación→memoria; Practicum II y TFM con guías |
| `02-apuntes/` | **Operativo** | Transversales con contenido; evaluación formativa enlazada a `07-evaluacion` |
| `03-materiales/` | **Operativo** | Fichas reutilizables multi-asignatura |
| `04-pbl-abp/` | **Operativo** (base) | Catálogo ≥13 SA, plantilla con evaluación, SA tarifas; ampliable |
| `05-python-jupyter/` | **Operativo** (base) | Marco + notebooks; ampliable |
| `06-inteligencia-artificial/` | **Parcial / operativo base** | Estructura y recursos prácticos; orquestación de aula ampliable |
| `07-evaluacion/` | **Operativo** (mínimo viable) | 4 rúbricas CE, 6 instrumentos, ejemplo de alineación, README/INDICE |
| `08-podcasts/` | **Operativo** | Guiones e índices |
| `09-bibliografia/` | **Operativo** | Autores-pensadores amplio |
| `99-archivo/` | **Activo** | Histórico + memoria del proceso de mejoras |
| Raíz (`README`, `MANIFEST`, `sintesis-…`, `ESTADO`) | **Operativo** | Síntesis con enlaces a evaluación, SA, practicum |

## Actualización de contenido (24/11/2026)

Tras la llegada de nuevas presentaciones y comentarios de clase, se han actualizado los sintéticos canónicos de **Psicología del desarrollo y de la educación**, **Diseño curricular e instruccional de Matemáticas** y **Procesos y contextos educativos**, y se ha ejecutado `sincronizar-canonicos-repo.py`: los bloques gestionados de seis archivos de `01-asignaturas/` han pasado a reflejar la nueva redacción. No hay cambios de carpeta ni de taxonomía; el diagnóstico de madurez de la tabla anterior sigue vigente.

## Reajuste del temario de Diseño curricular (28/11/2026)

La carpeta `01-asignaturas/diseno-curricular-e-instruccional-de-matematicas/apuntes/` pasa de nueve a **diez apuntes**, numerados según el programa dado en clase (el mismo orden que las presentaciones). La transposición didáctica y la génesis escolar, que no son temas independientes en clase, se han movido a `materiales/` conservando todo su contenido. El `README` y el `programa` de la asignatura indican las diferencias con el programa oficial de nueve bloques y hacen constar que el repositorio sigue el programa de clase. El sintético canónico se ha reordenado con esos mismos diez temas y se ha vuelto a sincronizar. La taxonomía general no cambia y el diagnóstico de la tabla anterior sigue vigente.


## Proceso supervisado (oct 2026) — cerrado

| Fase | Resultado |
|------|-----------|
| 0 Diagnóstico | `ESTADO.md` + memoria en `99-archivo/` |
| 1 Evaluación | Instrumentos + alineación + puerta de entrada |
| 2 SA | Índice, plantilla, SA tarifas |
| 3 Enlaces | Rutas Niss/NCTM/Pólya/Schoenfeld; síntesis y Diseño curricular |
| 4 Practicum/TFM | Flujo completo + README Practicum II y TFM |
| 5 Cierre | Este archivo + MANIFEST actualizados |

## Pendiente a medio plazo (no bloqueante)

- Ampliar `normativa/` y carcasas formativa/sumativa dentro de `07-evaluacion/`.
- Más SA o revisión sesión a sesión de las existentes.
- Profundizar orquestación de IA en el aula y notebooks Python adicionales.

## Rama de trabajo

Trabajo en **`main`** (usuario único; rama protegida contra force push y borrado).
