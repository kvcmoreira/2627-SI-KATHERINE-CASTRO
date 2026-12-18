# Graph Report - 2627-SI-KATHERINE-CASTRO  (2026-12-18)

## Corpus Check
- 7 files · ~5,906 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 55 nodes · 92 edges · 9 communities (8 shown, 1 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 8 edges (avg confidence: 0.85)
- Token cost: not tracked for Copilot-host extraction (exact usage unavailable)

## Community Hubs (Navigation)
- Redes y monitoreo
- Marco del proyecto
- Fundamentos y riesgos
- Guía y fases de práctica
- Seguridad de bases de datos
- Principios C-I-D
- Seguridad de aplicaciones web
- Prevención de inyección SQL
- Integración Graphify en VS Code

## God Nodes (most connected - your core abstractions)
1. `Entrega 04 — Redes y propuesta final` - 15 edges
2. `Guía de Prácticas #01: seguridad informática` - 14 edges
3. `Entrega 03 — Seguridad en bases de datos` - 12 edges
4. `Entrega 02 — Seguridad web` - 12 edges
5. `Project README: Seguridad Informática UEA` - 11 edges
6. `Entrega 01 — Fundamentos y riesgos` - 10 edges
7. `Alcance planificado: fases 1–9 de la guía` - 7 edges
8. `Fase 9: informe final y presentación` - 5 edges
9. `Confidencialidad, integridad y disponibilidad (C-I-D)` - 5 edges
10. `Fase 8: propuesta integral de seguridad informática` - 4 edges

## Surprising Connections (you probably didn't know these)
- `Producto previsto: informe UEA y video final de 10–15 minutos` --references--> `Fase 9: informe final y presentación`  [EXTRACTED]
  README.md → documentacion/guia-practica/guia-practica-seguridad-informatica-uea.pdf
- `Guía de Prácticas #01 referenciada por el proyecto` --references--> `Guía de Prácticas #01: seguridad informática`  [EXTRACTED]
  README.md → documentacion/guia-practica/guia-practica-seguridad-informatica-uea.pdf
- `Plan: caracterización del entorno y clasificación de activos` --references--> `Confidencialidad, integridad y disponibilidad (C-I-D)`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → documentacion/guia-practica/guia-practica-seguridad-informatica-uea.pdf
- `Confidencialidad, integridad y disponibilidad (C-I-D)` --conceptually_related_to--> `Confidencialidad, integridad y disponibilidad (C-I-D)`  [INFERRED]
  README.md → documentacion/guia-practica/guia-practica-seguridad-informatica-uea.pdf
- `Plan: diseñar o simular red LAN e inalámbrica y controles` --conceptually_related_to--> `Seguridad de redes LAN e inalámbricas`  [INFERRED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → documentacion/guia-practica/guia-practica-seguridad-informatica-uea.pdf

## Communities (9 total, 1 thin omitted)

### Community 0 - "Redes y monitoreo"
Cohesion: 0.28
Nodes (8): Seguridad de redes LAN e inalámbricas, Monitoreo, análisis de tráfico y evidencias técnicas, Fase 9: informe final y presentación, Plan: interpretar tráfico o registros en sistemas propios, simulados o autorizados, Entrega 04 — Redes y propuesta final, Plan: informe final UEA y video/exposición de 10–15 minutos, Plan: consolidar activos, riesgos y controles web, base de datos, LAN y Wi-Fi, Plan: diseñar o simular red LAN e inalámbrica y controles

### Community 1 - "Marco del proyecto"
Cohesion: 0.25
Nodes (3): Producto previsto: informe UEA y video final de 10–15 minutos, Guía de Prácticas #01 referenciada por el proyecto, Project README: Seguridad Informática UEA

### Community 2 - "Fundamentos y riesgos"
Cohesion: 0.29
Nodes (7): Evaluación y tratamiento de riesgos de seguridad, Continuidad prevista: usar contexto, activos y riesgos en Entrega 02, Entrega 01 — Fundamentos y riesgos, Plan: caracterización del entorno y clasificación de activos, Plan: fundamentos, modelos y estándares de seguridad, Plan: identificar amenazas, vulnerabilidades e impactos; priorizar riesgos, Referencias planificadas: ISO/IEC 27001, ISO/IEC 27002 y Marco NIST

### Community 3 - "Guía y fases de práctica"
Cohesion: 0.48
Nodes (7): Guía de Prácticas #01: seguridad informática, Fase 4: seguridad para sistemas web, Fase 5: seguridad en bases de datos, Fase 8: propuesta integral de seguridad informática, Fases 1–3: entorno, activos, fundamentos y gestión de riesgos, Fases 6–7: redes LAN/inalámbricas y análisis de tráfico, Alcance planificado: fases 1–9 de la guía

### Community 4 - "Seguridad de bases de datos"
Cohesion: 0.33
Nodes (5): Continuidad prevista: integrar controles de datos con redes y propuesta final, Plan: controles de respaldo, recuperación, monitoreo y auditoría, Plan: describir y clasificar datos y activos de base de datos, Entrega 03 — Seguridad en bases de datos, Plan: diseñar roles y privilegios bajo mínimo privilegio

### Community 5 - "Principios C-I-D"
Cohesion: 0.50
Nodes (4): Confidencialidad, integridad y disponibilidad (C-I-D), Diseño, análisis y evaluación de un esquema integral de seguridad informática, Confidencialidad, integridad y disponibilidad (C-I-D), Proyecto práctico-experimental de Seguridad Informática

### Community 6 - "Seguridad de aplicaciones web"
Cohesion: 0.40
Nodes (4): Continuidad prevista: relacionar aplicación y datos con Entrega 03, Entrega 02 — Seguridad web, Plan: controles de desarrollo seguro para entradas, sesiones, roles, cookies y API, Plan: describir arquitectura y flujos de la aplicación web

### Community 7 - "Prevención de inyección SQL"
Cohesion: 0.50
Nodes (4): Prevención de inyección SQL, Seguridad web y buenas prácticas OWASP, Plan: identificar superficie expuesta y riesgos web, Plan: explicar conceptualmente la inyección SQL y proponer mitigaciones preventivas

## Knowledge Gaps
- **7 isolated node(s):** `Plan: consolidar activos, riesgos y controles web, base de datos, LAN y Wi-Fi`, `Plan: controles de respaldo, recuperación, monitoreo y auditoría`, `Plan: describir y clasificar datos y activos de base de datos`, `Plan: diseñar roles y privilegios bajo mínimo privilegio`, `Plan: controles de desarrollo seguro para entradas, sesiones, roles, cookies y API` (+2 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 14 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Entrega 04 — Redes y propuesta final` connect `Redes y monitoreo` to `Marco del proyecto`, `Fundamentos y riesgos`, `Guía y fases de práctica`, `Seguridad de bases de datos`, `Principios C-I-D`, `Seguridad de aplicaciones web`?**
  _High betweenness centrality (0.252) - this node is a cross-community bridge._
- **What connects `Plan: consolidar activos, riesgos y controles web, base de datos, LAN y Wi-Fi`, `Plan: controles de respaldo, recuperación, monitoreo y auditoría`, `Plan: describir y clasificar datos y activos de base de datos` to the rest of the system?**
  _7 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Entrega 03 — Seguridad en bases de datos` connect `Seguridad de bases de datos` to `Redes y monitoreo`, `Marco del proyecto`, `Fundamentos y riesgos`, `Guía y fases de práctica`, `Seguridad de aplicaciones web`, `Prevención de inyección SQL`?**
  _High betweenness centrality (0.192) - this node is a cross-community bridge._
- **Why does `Entrega 02 — Seguridad web` connect `Seguridad de aplicaciones web` to `Redes y monitoreo`, `Marco del proyecto`, `Fundamentos y riesgos`, `Guía y fases de práctica`, `Seguridad de bases de datos`, `Prevención de inyección SQL`?**
  _High betweenness centrality (0.191) - this node is a cross-community bridge._