# Graph Report - 2627-SI-KATHERINE-CASTRO  (2026-12-18)

## Corpus Check
- 7 files · ~8,108 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 18 file(s) not represented in the graph (top: (none) 18)

## Summary
- 75 nodes · 111 edges · 8 communities (7 shown, 1 thin omitted)
- Extraction: 93% EXTRACTED · 7% INFERRED · 0% AMBIGUOUS · INFERRED: 8 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `91700a36`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Redes y monitoreo
- Marco del proyecto
- Fundamentos y riesgos
- Propuesta de trabajo — Entrega 01: fundamentos y riesgos
- Entrega 02 — Seguridad web
- Principios C-I-D
- 4. Actividades y método de trabajo
- Integración Graphify en VS Code

## God Nodes (most connected - your core abstractions)
1. `Entrega 04 — Redes y propuesta final` - 15 edges
2. `Guía de Prácticas #01: seguridad informática` - 14 edges
3. `Entrega 03 — Seguridad en bases de datos` - 12 edges
4. `Entrega 02 — Seguridad web` - 12 edges
5. `Propuesta de trabajo — Entrega 01: fundamentos y riesgos` - 11 edges
6. `Project README: Seguridad Informática UEA` - 11 edges
7. `Entrega 01 — Fundamentos y riesgos` - 10 edges
8. `Alcance planificado: fases 1–9 de la guía` - 7 edges
9. `4. Actividades y método de trabajo` - 6 edges
10. `Fase 9: informe final y presentación` - 5 edges

## Surprising Connections (you probably didn't know these)
- `Producto previsto: informe UEA y video final de 10–15 minutos` --references--> `Fase 9: informe final y presentación`  [EXTRACTED]
  README.md → documentacion/guia-practica/guia-practica-seguridad-informatica-uea.pdf
- `Guía de Prácticas #01 referenciada por el proyecto` --references--> `Guía de Prácticas #01: seguridad informática`  [EXTRACTED]
  README.md → documentacion/guia-practica/guia-practica-seguridad-informatica-uea.pdf
- `Confidencialidad, integridad y disponibilidad (C-I-D)` --conceptually_related_to--> `Confidencialidad, integridad y disponibilidad (C-I-D)`  [INFERRED]
  README.md → documentacion/guia-practica/guia-practica-seguridad-informatica-uea.pdf
- `Plan: diseñar o simular red LAN e inalámbrica y controles` --conceptually_related_to--> `Seguridad de redes LAN e inalámbricas`  [INFERRED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → documentacion/guia-practica/guia-practica-seguridad-informatica-uea.pdf
- `Plan: informe final UEA y video/exposición de 10–15 minutos` --references--> `Fase 9: informe final y presentación`  [EXTRACTED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → documentacion/guia-practica/guia-practica-seguridad-informatica-uea.pdf

## Communities (8 total, 1 thin omitted)

### Community 0 - "Redes y monitoreo"
Cohesion: 0.22
Nodes (15): Guía de Prácticas #01: seguridad informática, Seguridad de redes LAN e inalámbricas, Monitoreo, análisis de tráfico y evidencias técnicas, Fase 4: seguridad para sistemas web, Fase 5: seguridad en bases de datos, Fase 8: propuesta integral de seguridad informática, Fase 9: informe final y presentación, Fases 1–3: entorno, activos, fundamentos y gestión de riesgos (+7 more)

### Community 1 - "Marco del proyecto"
Cohesion: 0.25
Nodes (3): Producto previsto: informe UEA y video final de 10–15 minutos, Guía de Prácticas #01 referenciada por el proyecto, Project README: Seguridad Informática UEA

### Community 2 - "Fundamentos y riesgos"
Cohesion: 0.33
Nodes (6): Evaluación y tratamiento de riesgos de seguridad, Continuidad prevista: usar contexto, activos y riesgos en Entrega 02, Entrega 01 — Fundamentos y riesgos, Plan: fundamentos, modelos y estándares de seguridad, Plan: identificar amenazas, vulnerabilidades e impactos; priorizar riesgos, Referencias planificadas: ISO/IEC 27001, ISO/IEC 27002 y Marco NIST

### Community 3 - "Propuesta de trabajo — Entrega 01: fundamentos y riesgos"
Cohesion: 0.14
Nodes (13): 1. Escenario seleccionado y datos públicos iniciales, 2. Objetivo de la entrega, 3. Alcance propuesto, 5. Registro preliminar de activos por validar, 6. Productos que se prepararán para la Entrega 01, 7. Preguntas pendientes antes de cerrar el avance, 8. Criterios de aceptación, Comprobación solicitada: octubre de 2026 (+5 more)

### Community 4 - "Entrega 02 — Seguridad web"
Cohesion: 0.15
Nodes (13): Prevención de inyección SQL, Seguridad web y buenas prácticas OWASP, Continuidad prevista: relacionar aplicación y datos con Entrega 03, Entrega 02 — Seguridad web, Plan: controles de desarrollo seguro para entradas, sesiones, roles, cookies y API, Plan: describir arquitectura y flujos de la aplicación web, Plan: identificar superficie expuesta y riesgos web, Continuidad prevista: integrar controles de datos con redes y propuesta final (+5 more)

### Community 5 - "Principios C-I-D"
Cohesion: 0.40
Nodes (5): Confidencialidad, integridad y disponibilidad (C-I-D), Diseño, análisis y evaluación de un esquema integral de seguridad informática, Plan: caracterización del entorno y clasificación de activos, Confidencialidad, integridad y disponibilidad (C-I-D), Proyecto práctico-experimental de Seguridad Informática

### Community 6 - "4. Actividades y método de trabajo"
Cohesion: 0.33
Nodes (6): 4. Actividades y método de trabajo, Actividad 1 — Delimitar el caso y registrar evidencia, Actividad 2 — Caracterizar servicios y flujos a nivel conceptual, Actividad 3 — Elaborar inventario y clasificación inicial, Actividad 4 — Aplicar fundamentos y proponer controles, Actividad 5 — Construir la matriz de riesgos

## Knowledge Gaps
- **7 isolated node(s):** `Plan: consolidar activos, riesgos y controles web, base de datos, LAN y Wi-Fi`, `Plan: controles de respaldo, recuperación, monitoreo y auditoría`, `Plan: describir y clasificar datos y activos de base de datos`, `Plan: diseñar roles y privilegios bajo mínimo privilegio`, `Plan: controles de desarrollo seguro para entradas, sesiones, roles, cookies y API` (+2 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 30 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Entrega 04 — Redes y propuesta final` connect `Redes y monitoreo` to `Marco del proyecto`, `Fundamentos y riesgos`, `Entrega 02 — Seguridad web`, `Principios C-I-D`?**
  _High betweenness centrality (0.134) - this node is a cross-community bridge._
- **What connects `Plan: consolidar activos, riesgos y controles web, base de datos, LAN y Wi-Fi`, `Plan: controles de respaldo, recuperación, monitoreo y auditoría`, `Plan: describir y clasificar datos y activos de base de datos` to the rest of the system?**
  _7 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Propuesta de trabajo — Entrega 01: fundamentos y riesgos` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._
- **Why does `Entrega 03 — Seguridad en bases de datos` connect `Entrega 02 — Seguridad web` to `Redes y monitoreo`, `Marco del proyecto`, `Fundamentos y riesgos`?**
  _High betweenness centrality (0.102) - this node is a cross-community bridge._
- **Why does `Entrega 02 — Seguridad web` connect `Entrega 02 — Seguridad web` to `Redes y monitoreo`, `Marco del proyecto`, `Fundamentos y riesgos`?**
  _High betweenness centrality (0.101) - this node is a cross-community bridge._