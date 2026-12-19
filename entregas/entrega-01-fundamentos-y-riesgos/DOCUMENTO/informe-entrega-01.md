# UNIVERSIDAD ESTATAL AMAZÓNICA

## Informe de avance de prácticas — Entrega 01

| Dato | Información |
|---|---|
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Práctica** | Guía de Prácticas #01 |
| **Título** | Fundamentos, caracterización documental y gestión preliminar de riesgos |
| **Estudiante(s)** | Por completar |
| **Docente** | Por completar |
| **Fecha de elaboración** | 18 de diciembre de 2026 |
| **Estado** | Borrador académico; requiere revisión antes de su entrega |

## Resumen

Este avance desarrolla documentalmente las fases 1, 2 y 3 de la práctica usando al Gobierno Autónomo Descentralizado Municipal de Lago Agrio (GADMLA) como escenario académico. Se revisaron canales institucionales y el portal municipal de transparencia para registrar activos públicos observables y preguntas que no pueden responderse con esas fuentes.

El trabajo no es una auditoría ni una evaluación técnica del municipio. No se enviaron formularios, no se realizaron escaneos o pruebas y no se accedió a sistemas internos. Las valoraciones y escenarios de riesgo son preliminares; cuando falta evidencia se indica “por confirmar” o “no estimable”, en lugar de atribuir una vulnerabilidad o control al GADMLA.

## 1. Introducción y objetivos

Los portales de información pública y los canales de contacto requieren preservar la autenticidad y disponibilidad de las publicaciones, además de tratar prudentemente la información que las personas pudieran enviar. Para analizar estas necesidades sin confundirlas con hechos sobre infraestructura interna, el avance separa observaciones públicas, recomendaciones y aspectos pendientes.

**Objetivo general.** Establecer una base documental para caracterizar activos visibles, relacionar principios de seguridad con el escenario y preparar una evaluación preliminar de riesgos con límites explícitos.

**Objetivos específicos**

1. Registrar el contexto y los canales institucionales observados en fuentes públicas.
2. Identificar activos candidatos y valorar cualitativamente confidencialidad, integridad y disponibilidad (C-I-D).
3. Relacionar necesidades observadas con controles recomendables y marcos de referencia.
4. Describir escenarios de riesgo sin calificarlos como incidentes o vulnerabilidades comprobadas.

## 2. Alcance y método

El alcance comprende la revisión documental de las fases 1–3: contexto organizacional, inventario inicial, fundamentos de seguridad y escenarios de riesgo. La consulta de fuentes se realizó el 18 de diciembre de 2026; el detalle y los límites de cada fuente constan en el [registro de fuentes](../EVIDENCIA/registro-fuentes.md).

La clasificación de activos es cualitativa y provisional. La matriz define una escala posible, pero no asigna probabilidad, impacto ni puntaje cuando las fuentes no permiten estimarlos. No se recopilaron datos personales ni se interactuó con los formularios del municipio.

## 3. Contexto observado y límites

Las fuentes consultadas muestran un sitio institucional, un portal LOTAIP y canales ciudadanos. El formulario de contacto muestra campos de nombre, correo electrónico y mensaje. La página del buzón de quejas y sugerencias existía, pero sus campos no pudieron confirmarse durante la consulta.

El portal LOTAIP enlazaba información del período fiscal 2025; no se localizó allí un archivo anual 2026 y la ruta anual consultada devolvió 404 en la fecha registrada. El material de 2025 se considera únicamente referencia histórica, no información de octubre de 2026.

No se confirmaron departamentos, cantidad de usuarios, responsables, proveedores, arquitectura, servidores, redes, bases de datos, controles internos, respaldos, incidentes ni vulnerabilidades. En consecuencia, los diagramas y tablas no representan una arquitectura real ni resultados de una auditoría.

## 4. Resultados preliminares

### 4.1 Activos y clasificación C-I-D

Se registraron seis grupos de activos candidatos. La confidencialidad se considera baja únicamente para el contenido publicado destinado al público; los datos que pudieran recibirse en canales ciudadanos requieren validación y tratamiento prudente. Integridad y disponibilidad reflejan necesidades potenciales del servicio, no controles medidos.

| ID | Activo o grupo | Estado de clasificación |
|---|---|---|
| A-01 | Sitio institucional y contenido público | Observado; plataforma y responsables por confirmar. |
| A-02 | Portal LOTAIP y publicaciones de transparencia | Portal observado; archivo 2025 visible; período 2026 no localizado en la consulta. |
| A-03 | Formulario municipal de contacto | Campos visibles; procesamiento y retención desconocidos. |
| A-04 | Buzón de quejas y sugerencias | Página observada; campos y tratamiento por confirmar. |
| A-05 | Documentos públicos de transparencia | Categorías visibles; revisar exactitud y evitar replicar datos personales innecesarios. |
| A-06 | Sistemas, red, equipos, bases de datos, cuentas y respaldos internos | No confirmados; deben permanecer sin valoración hasta contar con información autorizada. |

El detalle de evidencia, custodios y valores C-I-D está en el [inventario de activos](./inventario-activos.md) y su formato tabular en [inventario-activos.csv](../EVIDENCIA/inventario-activos.csv).

### 4.2 Fundamentos y controles recomendados

El análisis aplica confidencialidad a la información no pública y a datos potenciales de contacto; integridad a las publicaciones oficiales; y disponibilidad a los canales de información. Como recomendaciones sujetas a validación se incluyen permisos editoriales mínimos, cuentas individuales y autenticación reforzada para funciones privilegiadas, revisión de cambios, minimización de datos y planificación de recuperación.

ISO/IEC 27001, ISO/IEC 27002 y NIST CSF 2.0 se usan como referencias conceptuales para ordenar recomendaciones. Este avance no evalúa cumplimiento, certificación ni madurez del municipio. La relación detallada entre activos, necesidades y controles está en [fundamentos y controles](./fundamentos-y-controles.md).

### 4.3 Escenarios preliminares de riesgo

Se registraron escenarios de interrupción de portales, cambio no autorizado de publicaciones, divulgación de información recibida por canales ciudadanos, publicación accidental de datos no destinados a difusión y pérdida de información de sistemas internos hipotéticos. Son posibilidades para análisis, no incidentes ni vulnerabilidades identificados.

La escala prevista usa probabilidad e impacto de 1 a 5 y puntaje `P × I`. En esta versión no se asignan puntajes porque faltan datos sobre controles, frecuencia, dependencias e impactos institucionales aprobados. La columna de prioridad del material preliminar indica orden de análisis, no nivel de riesgo calculado. Véase la [matriz de riesgos](./matriz-riesgos-preliminar.md) y su [versión CSV](../EVIDENCIA/matriz-riesgos.csv).

### 4.4 Diagrama conceptual

El [diagrama editable](../EVIDENCIA/diagrama-contexto.drawio) representa únicamente los portales, canales y grupos de usuarios observables o por confirmar. Sus conexiones discontinuas marcan procesos desconocidos; no deben interpretarse como una descripción de sistemas internos.

## 5. Conclusiones

1. Las fuentes públicas permiten identificar canales institucionales y formular preguntas para un análisis posterior, pero no describen la arquitectura ni los controles internos del GADMLA.
2. Es posible proponer necesidades de C-I-D y escenarios de riesgo a nivel académico, siempre que se distingan de hallazgos verificados.
3. No hay evidencia suficiente para calcular niveles de riesgo ni para afirmar que exista una vulnerabilidad, incidente o control específico.
4. Antes de ampliar el alcance se debe decidir si el trabajo continuará limitado a fuentes públicas o si existe autorización para validar información con responsables. Cualquier práctica técnica debe limitarse a un laboratorio propio, simulado o expresamente autorizado.

## 6. Próximos pasos

- Revisar el borrador con la estudiante y completar los datos académicos pendientes.
- Elegir un servicio público digital como caso transversal para las siguientes entregas.
- Volver a consultar el portal LOTAIP antes de cerrar el informe y actualizar el registro si cambia la disponibilidad de documentos.
- Completar valores de riesgo solo cuando existan criterios y evidencia suficientes.
- Exportar o adaptar los borradores Markdown a los formatos solicitados por el curso, después de revisión y aprobación.

## Referencias

- Gobierno Autónomo Descentralizado Municipal de Lago Agrio. [Sitio institucional](https://www.lagoagrio.gob.ec/).
- Gobierno Autónomo Descentralizado Municipal de Lago Agrio. [Contacto](https://www.lagoagrio.gob.ec/contacto/).
- Gobierno Autónomo Descentralizado Municipal de Lago Agrio. [Buzón de quejas y sugerencias](https://www.lagoagrio.gob.ec/buzon/).
- Portal de Transparencia del GAD Municipal de Lago Agrio. [Portal LOTAIP](https://lotaip.lagoagrio.gob.ec/lotaip/).
- Portal de Transparencia del GAD Municipal de Lago Agrio. [Período fiscal 2025](https://lotaip.lagoagrio.gob.ec/lotaip-2025/). Consultado solo como referencia histórica.
- National Institute of Standards and Technology. [Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework).
- International Organization for Standardization. [ISO/IEC 27001](https://www.iso.org/standard/27001).
- International Organization for Standardization. [ISO/IEC 27002](https://www.iso.org/standard/75652.html).

El registro con fechas, observaciones y límites de las fuentes del escenario se encuentra en [registro-fuentes.md](../EVIDENCIA/registro-fuentes.md).
