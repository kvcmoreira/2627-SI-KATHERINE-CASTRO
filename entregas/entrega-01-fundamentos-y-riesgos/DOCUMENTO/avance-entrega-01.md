# Avance de la Entrega 01 — Fundamentos y riesgos

**Escenario:** Gobierno Autónomo Descentralizado Municipal de Lago Agrio (GADMLA)

**Versión:** 0.1 — avance documental inicial

**Fecha de consulta de fuentes:** 18 de diciembre de 2026

**Estado:** En desarrollo; información interna y valoraciones finales pendientes de validar.

## 1. Resumen

Este avance inicia las fases 1, 2 y 3 de la Guía de Prácticas #01 usando el GADMLA como escenario académico. Se revisaron páginas oficiales del municipio y su portal de transparencia. La evidencia disponible permite describir algunos canales públicos, pero no confirma áreas, número de usuarios, arquitectura, redes, bases de datos, controles internos ni responsables.

Por ese motivo, el trabajo se limita por ahora a fuentes públicas, clasificación preliminar de activos y escenarios de riesgo para análisis. No constituye una auditoría, no atribuye vulnerabilidades o incidentes al municipio y no incluye pruebas técnicas.

## 2. Objetivo

Documentar un contexto institucional verificable, identificar activos de información visibles o candidatos, aplicar principios básicos de seguridad y preparar una matriz inicial que permita orientar el trabajo posterior sin convertir supuestos en hechos.

## 3. Contexto y límites del escenario

El sitio oficial identifica al Gobierno Autónomo Descentralizado Municipal de Lago Agrio y presenta información, procesos y servicios para la ciudadanía [S01]. El portal municipal enlaza a un buzón de quejas y sugerencias; la página de contacto muestra un formulario con campos de nombre, correo electrónico y mensaje [S02, S03]. El portal LOTAIP organiza información de transparencia y presenta categorías sobre estructura, normativa, servicios, personal, presupuesto, contratación y otros temas [S04, S05].

La consulta del portal LOTAIP no encontró un archivo anual 2026 ni documentos específicos de octubre de ese año: el archivo enlazado disponible fue el del período fiscal 2025 y la ruta anual de 2026 devolvió 404 [S04–S06]. Los datos de 2025 se tratarán únicamente como referencia histórica, no como datos de octubre de 2026.

### Hechos observados

- El municipio mantiene un sitio web institucional y un portal de transparencia.
- El sitio ofrece un canal de contacto con nombre, correo electrónico y mensaje.
- Existe una página pública titulada “Buzón de quejas y sugerencias”; los campos y el tratamiento de la información no pudieron confirmarse desde la página consultada.
- El portal LOTAIP publica categorías de información y enlaza archivos del período fiscal 2025.

### Aspectos no confirmados

- Unidades, departamentos, número de personas usuarias, roles y responsables.
- Aplicaciones y sistemas internos, arquitectura web, infraestructura, red, base de datos, alojamiento, proveedores y respaldos.
- Cómo se autentica el personal que publica información y qué controles están implementados.
- Qué datos captura el buzón, cuánto tiempo se conservan y quién los consulta.
- Disponibilidad, incidentes, vulnerabilidades o cumplimiento de controles.

## 4. Estado de las fases

| Fase | Trabajo iniciado | Estado |
|---|---|---|
| 1 — Caracterización y activos | Contexto público preliminar, registro de activos candidatos y diagrama conceptual | En desarrollo; validar datos internos solo con autorización. |
| 2 — Fundamentos y controles | Aplicación conceptual de C-I-D, acceso, trazabilidad y continuidad; controles recomendados | Borrador académico; no verifica controles existentes. |
| 3 — Gestión de riesgos | Escenarios de riesgo y método de puntuación | Preliminar; probabilidad y niveles finales no calculados por falta de evidencia técnica. |

## 5. Documentos de trabajo

- [Propuesta de trabajo](./propuesta-entrega-01-lago-agrio.md)
- [Informe de avance](./informe-entrega-01.md)
- [Diagrama conceptual del escenario](./diagrama-contexto.md)
- [Inventario preliminar de activos](./inventario-activos.md)
- [Fundamentos y controles recomendados](./fundamentos-y-controles.md)
- [Matriz preliminar de riesgos](./matriz-riesgos-preliminar.md)
- [Registro de fuentes consultadas](../EVIDENCIA/registro-fuentes.md)
- [Inventario CSV](../EVIDENCIA/inventario-activos.csv) y [matriz de riesgos CSV](../EVIDENCIA/matriz-riesgos.csv)
- [Diagrama editable Draw.io](../EVIDENCIA/diagrama-contexto.drawio)
- [Borrador de presentación](../PRESENTACION/presentacion-avance-01.md) y [guion de exposición](../GUION-VIDEO/guion-exposicion-avance-01.md)

## 6. Próximos pasos

1. Confirmar con la estudiante si existe autorización para validar áreas, procesos o sistemas con personal municipal. Sin autorización, mantener el alcance documental público.
2. Elegir el servicio digital que servirá de caso transversal para las siguientes entregas.
3. Revisar nuevamente el portal LOTAIP antes de cerrar el informe y actualizar las fuentes si se publica el archivo 2026.
4. Completar impacto y probabilidad de los riesgos cuando existan criterios y evidencia suficientes; hasta entonces, conservarlos como escenarios por validar.
5. Si se requiere representar sistemas no publicados, diseñar una arquitectura académica hipotética separada y rotularla explícitamente como propuesta, no como infraestructura del GADMLA.

## 7. Referencias y trazabilidad

Los identificadores [S01–S06] remiten al [registro de fuentes](../EVIDENCIA/registro-fuentes.md), que incluye URL, fecha, observación y límites de cada consulta. Las referencias a ISO/IEC 27001, ISO/IEC 27002 y NIST CSF 2.0 se desarrollan en [fundamentos y controles](./fundamentos-y-controles.md).
