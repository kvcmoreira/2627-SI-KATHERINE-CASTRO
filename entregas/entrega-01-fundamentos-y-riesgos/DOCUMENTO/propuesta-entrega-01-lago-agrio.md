# Propuesta de trabajo — Entrega 01: fundamentos y riesgos

## Estado y alcance de esta propuesta

Este archivo propone cómo desarrollar las fases 1, 2 y 3 de la Guía de Prácticas #01 usando como escenario académico al **Gobierno Autónomo Descentralizado Municipal de Lago Agrio (GADMLA)**. La elección del municipio fue realizada por la estudiante y coincide con el nombre institucional publicado en el sitio municipal.

Esta propuesta **no es una auditoría**, no describe la arquitectura interna real del municipio y no afirma que se hayan ejecutado pruebas técnicas. Los datos no disponibles públicamente se marcarán como **por confirmar** o como **supuestos académicos**; no se atribuirán sistemas, controles, vulnerabilidades ni incidentes al GADMLA sin evidencia autorizada.

## 1. Escenario seleccionado y datos públicos iniciales

| Dato | Información inicial | Estado y fuente |
|---|---|---|
| Organización del escenario | Gobierno Autónomo Descentralizado Municipal de Lago Agrio | Nombre presentado en el [sitio web oficial](https://www.lagoagrio.gob.ec/). |
| Ubicación | Cantón Lago Agrio, provincia de Sucumbíos | Selección de la estudiante. La página de [contacto municipal](https://www.lagoagrio.gob.ec/contacto/) publica una dirección de atención en calle 12 de Febrero y Cofanes; confirmar la ubicación institucional exacta en el informe. |
| Canales digitales públicos | Sitio municipal, portal de transparencia LOTAIP y buzón de quejas y sugerencias | Páginas públicas: [sitio municipal](https://www.lagoagrio.gob.ec/), [portal LOTAIP](https://lotaip.lagoagrio.gob.ec/lotaip/) y [buzón](https://www.lagoagrio.gob.ec/buzon/). |
| Servicios del sitio | El portal se presenta como fuente de información, procesos y servicios; incluye enlaces a servicios y canales ciudadanos | Observación de la portada municipal. Los sistemas que soportan esos servicios no están identificados. |
| Información de transparencia | El portal LOTAIP organiza información pública, entre otras categorías, sobre estructura, base legal, regulaciones, personal, servicios, presupuesto, contratación, programas, rendición de cuentas y activos de información | Categorías visibles en la página LOTAIP y su [archivo del período fiscal 2025](https://lotaip.lagoagrio.gob.ec/lotaip-2025/). Consultar solo lo necesario y no reproducir datos personales en los entregables. |

### Comprobación solicitada: octubre de 2026

La revisión se realizó el **18 de diciembre de 2026**:

- La página principal del portal LOTAIP enlaza el período 2025 y años anteriores; no muestra un archivo 2026.
- La dirección [lotaip-2026](https://lotaip.lagoagrio.gob.ec/lotaip-2026/) devuelve **404** al consultarla. Por tanto, en el portal revisado no se encontró un archivo LOTAIP de octubre de 2026.
- La portada del sitio municipal sí mostraba una convocatoria pública con fechas del **19 al 21 de octubre de 2026**. Esa publicación no es un archivo mensual LOTAIP y no aporta evidencia sobre redes, servidores, bases de datos o controles de seguridad.

**Decisión para el avance:** usar la estructura de categorías visible del portal y, si hace falta un ejemplo documental, consultar el archivo 2025 claramente rotulado como referencia histórica. Antes de cerrar el informe, volver a revisar si el portal publicó el período 2026. No presentar datos de 2025 como si correspondieran a octubre de 2026.

## 2. Objetivo de la entrega

Caracterizar, a nivel documental y sin intervenir sistemas, el escenario municipal seleccionado; identificar los activos de información que pueden sustentarse con fuentes públicas o que deban confirmarse; relacionar principios y buenas prácticas de seguridad con el escenario; y proponer una matriz académica de riesgos inicial, con sus supuestos y límites explícitos.

## 3. Alcance propuesto

### Incluye

1. **Fase 1 — Caracterización y activos:** perfil institucional con fuentes; descripción de servicios digitales públicamente visibles; delimitación del escenario; inventario preliminar de activos; clasificación cualitativa de confidencialidad, integridad y disponibilidad (C-I-D); y diagrama conceptual de contexto.
2. **Fase 2 — Fundamentos y controles:** aplicación de C-I-D, autenticación, autorización, mínimo privilegio, trazabilidad y continuidad; comparación académica con ISO/IEC 27001, ISO/IEC 27002 y NIST CSF 2.0; y controles físicos y lógicos recomendables, sin afirmar que el municipio los tenga o no.
3. **Fase 3 — Riesgos:** identificación de amenazas y escenarios de riesgo plausibles para los activos delimitados; análisis de impacto y probabilidad con una escala explicada; priorización preliminar; y propuestas de tratamiento.
4. **Trazabilidad:** registro de fuentes públicas, fecha de consulta, qué evidencia aporta cada fuente y qué preguntas deja abiertas.

### No incluye

- Escaneo, pruebas de penetración, envío de formularios, autenticación ni interacción técnica con los portales municipales.
- Acceso a redes, equipos, cuentas, bases de datos o información no pública.
- Afirmaciones sobre infraestructura, proveedores, arquitectura, controles, incidentes o vulnerabilidades internas del GADMLA.
- Publicación de información personal obtenida de directorios, formularios o conjuntos de datos. Para el análisis bastan las categorías y necesidades de protección.

Si en otra fase se requiere práctica técnica, deberá realizarse en un laboratorio propio, simulado o expresamente autorizado; no en el sitio real del municipio.

## 4. Actividades y método de trabajo

### Actividad 1 — Delimitar el caso y registrar evidencia

- Mantener al GADMLA como organización del escenario.
- Definir como punto de observación los servicios de información pública y transparencia en línea.
- Para cada afirmación, anotar si es **hecho publicado**, **inferencia académica** o **dato pendiente**.
- Registrar URL, título o sección consultada, fecha y descripción breve; guardar capturas solo si son necesarias y sin datos personales.
- Solicitar confirmación o autorización antes de incorporar información interna.

### Actividad 2 — Caracterizar servicios y flujos a nivel conceptual

- Describir quiénes son los grupos de usuarios previstos (por ejemplo, ciudadanía y personal municipal), marcándolos como categorías de análisis, no como conteos confirmados.
- Documentar la información y servicios que las páginas oficiales publican o anuncian.
- Representar únicamente el flujo conceptual **persona usuaria → portal público/portal LOTAIP → información o trámite publicado**.
- Marcar cualquier servidor, aplicación interna, sistema de identidad, base de datos, proveedor, enlace de red o dependencia tecnológica como **desconocido/no confirmado**; no dibujarlo como arquitectura real.

### Actividad 3 — Elaborar inventario y clasificación inicial

Usar una ficha por activo con: identificador, nombre, tipo, propietario o custodio (si se conoce), fuente, propósito, usuarios, datos tratados, dependencia, estado de validación y valoración C-I-D cualitativa.

La valoración inicial será **provisional**. Una página o conjunto ya publicado puede tener baja necesidad de confidencialidad como contenido público, pero mantener una alta necesidad de integridad y disponibilidad. La información que pudiera recibirse mediante un buzón o formulario ciudadano se tratará como potencialmente personal y de acceso restringido hasta verificar el proceso de tratamiento por medios autorizados.

### Actividad 4 — Aplicar fundamentos y proponer controles

Relacionar cada activo con los principios pertinentes:

- **Confidencialidad:** limitar el acceso a información no pública y proteger los datos personales que pudieran recibirse en canales ciudadanos.
- **Integridad:** evitar cambios no autorizados en información institucional, documentos y publicaciones de transparencia.
- **Disponibilidad:** mantener accesibles los servicios y la información pública; analizar continuidad y recuperación como necesidades, no como controles confirmados.
- **Autenticación y autorización:** proponer identidades verificables, roles y mínimo privilegio para funciones administrativas, si estas existen en el escenario validado.
- **Trazabilidad y rendición de cuentas:** proponer registros adecuados para cambios y accesos administrativos, sin inspeccionar registros reales.

Las referencias ISO/IEC y NIST se utilizarán como marcos para justificar recomendaciones, no como una certificación ni como prueba de cumplimiento del GADMLA.

### Actividad 5 — Construir la matriz de riesgos

Para cada riesgo, documentar: activo, evento/amenaza, condición o vulnerabilidad **hipotética o respaldada por evidencia**, consecuencia, impacto, probabilidad, nivel, tratamiento y fuente o supuesto.

Escala propuesta para el ejercicio:

- Probabilidad: 1 (rara) a 5 (muy probable).
- Impacto: 1 (menor) a 5 (crítico).
- Puntaje académico: probabilidad × impacto. Definir rangos bajo/medio/alto/crítico antes de calificar y explicar que los valores son estimaciones, no mediciones del municipio.

Ejemplos de **escenarios a evaluar**, no hallazgos: interrupción de un portal público; alteración no autorizada de una publicación; exposición de datos personales enviados por un canal ciudadano; o pérdida de disponibilidad de documentos de transparencia. La inclusión de un escenario no significa que haya ocurrido ni que exista una vulnerabilidad conocida.

## 5. Registro preliminar de activos por validar

| ID | Activo o grupo de activos | Base de la identificación | C-I-D inicial propuesta | Validación necesaria |
|---|---|---|---|---|
| A-01 | Sitio web institucional y contenido público | Portal municipal consultable públicamente | C baja para contenido destinado a publicación; I y A importantes para información oficial | Confirmar responsables, plataforma, dependencias y controles solo con información autorizada. |
| A-02 | Portal y publicaciones de transparencia LOTAIP | Portal oficial con categorías y enlaces a documentos | C baja para documentos publicados; I/A importantes para exactitud y acceso ciudadano | Confirmar periodicidad, responsables y proceso de publicación. |
| A-03 | Canal de quejas/sugerencias o contacto ciudadano | Páginas oficiales enlazan un buzón y un formulario de contacto | C potencialmente alta por los datos que la ciudadanía pudiera ingresar; I/A por validar | La carga consultada no reveló todos los campos ni el procesamiento posterior. No enviar formularios ni recopilar datos. |
| A-04 | Conjuntos documentales publicados (p. ej., estructura, servicios, presupuesto y contratación) | Categorías visibles en el portal LOTAIP; existen enlaces al archivo 2025 | C baja para lo publicado; I/A según impacto de error o indisponibilidad | Revisar categorías y metadatos evitando copiar información personal innecesaria. |
| A-05 | Sistemas internos, red, equipos, servidores, bases de datos, respaldos y cuentas administrativas | Necesidades del análisis académico, no confirmadas por las páginas revisadas | Por determinar | Mantener como desconocidos hasta recibir información autorizada; si no se obtiene, usar un diseño ficticio separado y rotulado como tal. |

## 6. Productos que se prepararán para la Entrega 01

1. **Documento de avance:** contexto, alcance, método, hallazgos documentales, límites, referencias, resultados y pendientes.
2. **Inventario de activos:** fichas con fuente y clasificación C-I-D provisional o validada.
3. **Diagrama conceptual:** actores y canales públicos conocidos, con incógnitas explícitas; no representa la topología real.
4. **Análisis de fundamentos y controles:** tabla principio/activo/necesidad/control recomendado/justificación.
5. **Matriz de riesgos:** escenarios, estimaciones justificadas y tratamientos.
6. **Registro de fuentes y evidencias:** enlaces, fecha de consulta y capturas públicas pertinentes con datos personales ocultos, si se necesitan.

Los documentos de trabajo se guardarán en formato Markdown dentro de las carpetas de la Entrega 01. Los archivos que representen análisis pendiente no se marcarán como resultados concluidos.

## 7. Preguntas pendientes antes de cerrar el avance

- ¿El proyecto será individual o grupal y quiénes integran el equipo?
- ¿Se dispone de autorización o entrevista con personal municipal para validar áreas, usuarios, servicios internos y responsables? Si no, el análisis se limitará a fuentes públicas y supuestos académicos.
- ¿Qué servicio público digital se tomará como caso transversal en las siguientes entregas: portal institucional, transparencia LOTAIP o un servicio específico?
- ¿Qué categorías de documentos del período 2025 servirán de referencia histórica mientras se comprueba si el portal publica 2026?
- ¿Qué herramienta se utilizará para elaborar el diagrama conceptual?

## 8. Criterios de aceptación

- Cada dato institucional tiene fuente, fecha y estado de validación.
- Los hechos publicados se diferencian claramente de inferencias y supuestos.
- El inventario y los riesgos no revelan información personal innecesaria ni presentan hipótesis como vulnerabilidades encontradas.
- El diagrama no atribuye al municipio una arquitectura interna no confirmada.
- La matriz explica su escala y justifica prioridades.
- No se ha interactuado técnicamente con sistemas reales ni realizado actividad sin autorización.

## Fuentes consultadas

Consultadas el **18 de diciembre de 2026**:

1. Gobierno Autónomo Descentralizado Municipal de Lago Agrio. [Sitio web oficial](https://www.lagoagrio.gob.ec/).
2. Gobierno Autónomo Descentralizado Municipal de Lago Agrio. [Contacto](https://www.lagoagrio.gob.ec/contacto/).
3. Gobierno Autónomo Descentralizado Municipal de Lago Agrio. [Buzón de quejas y sugerencias](https://www.lagoagrio.gob.ec/buzon/).
4. Portal de Transparencia del GAD Municipal de Lago Agrio. [Ley Orgánica de Transparencia y Acceso a la Información Pública](https://lotaip.lagoagrio.gob.ec/lotaip/).
5. Portal de Transparencia del GAD Municipal de Lago Agrio. [Ley de Transparencia — período fiscal 2025](https://lotaip.lagoagrio.gob.ec/lotaip-2025/).
6. National Institute of Standards and Technology. [The NIST Cybersecurity Framework (CSF) 2.0](https://www.nist.gov/cyberframework).
7. International Organization for Standardization. [ISO/IEC 27001 — Information security management systems](https://www.iso.org/standard/27001).
8. International Organization for Standardization. [ISO/IEC 27002 — Information security controls](https://www.iso.org/standard/75652.html).
