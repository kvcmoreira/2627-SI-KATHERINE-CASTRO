# 2627-SI-KATHERINE-CASTRO

Proyecto práctico-experimental de la asignatura **Seguridad Informática** (`UEA-L-UFPTI-015`) — **Universidad Estatal Amazónica (UEA)**, carrera de Ingeniería en Telecomunicaciones e Informática.

> **Estado actual:** Se eligió como escenario académico al Gobierno Autónomo Descentralizado Municipal de Lago Agrio y comenzó el avance documental de la Entrega 01 con fuentes públicas. Los datos internos siguen pendientes de validación; no se han ejecutado pruebas ni auditorías.
>
> **Guía original:** [`documentacion/guia-practica/guia-practica-seguridad-informatica-uea.pdf`](./documentacion/guia-practica/guia-practica-seguridad-informatica-uea.pdf)

---

## 1. Información General de la Práctica

| Campo | Detalle (según Guía de Prácticas #01) |
| :--- | :--- |
| **Institución** | Universidad Estatal Amazónica (UEA) |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Unidad** | Unidad N.° 4: Seguridad en Redes LAN e Inalámbricas *(integra todas las unidades)* |
| **Práctica** | Guía de Prácticas #01 — Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |
| **Tipo de práctica** | Prácticas experimentales de escritorio |
| **Duración** | 32 horas (desarrollo progresivo de la semana 1 a la semana 15) |
| **Modalidad** | Individual o grupal (máximo 3 personas) |
| **Entrega final** | Semana 16, mediante el Aula Virtual (Moodle): **informe final en formato UEA y video de 10–15 minutos** |
| **Lineamiento ético y legal** | Todas las pruebas, simulaciones y revisiones deben realizarse en **entornos controlados, propios, académicos o autorizados**. No se deben probar, escanear ni intervenir sistemas reales sin autorización expresa. |

---

## 2. Estructura del Proyecto

La guía PDF está guardada en `documentacion/guia-practica/`. El proyecto se organizará en cuatro entregas parciales e incrementales. Cada carpeta tendrá un README con el alcance, el avance y los productos que se prepararán en esa etapa:

```text
2627-SI-KATHERINE-CASTRO/
├── documentacion/
│   └── guia-practica/
│       └── guia-practica-seguridad-informatica-uea.pdf
├── entregas/
│   ├── entrega-01-fundamentos-y-riesgos/
│   │   ├── DOCUMENTO/
│   │   │   ├── avance-entrega-01.md
│   │   │   ├── informe-entrega-01.md
│   │   │   ├── diagrama-contexto.md
│   │   │   ├── inventario-activos.md
│   │   │   ├── fundamentos-y-controles.md
│   │   │   ├── matriz-riesgos-preliminar.md
│   │   │   └── propuesta-entrega-01-lago-agrio.md
│   │   ├── EVIDENCIA/
│   │   │   ├── registro-fuentes.md
│   │   │   ├── inventario-activos.csv
│   │   │   ├── matriz-riesgos.csv
│   │   │   └── diagrama-contexto.drawio
│   │   ├── GUION-VIDEO/
│   │   │   └── guion-exposicion-avance-01.md
│   │   ├── PRESENTACION/
│   │   │   └── presentacion-avance-01.md
│   │   └── README.md
│   ├── entrega-02-seguridad-web/
│   │   ├── DOCUMENTO/
│   │   ├── EVIDENCIA/
│   │   ├── GUION-VIDEO/
│   │   ├── PRESENTACION/
│   │   └── README.md
│   ├── entrega-03-seguridad-bases-datos/
│   │   ├── DOCUMENTO/
│   │   ├── EVIDENCIA/
│   │   ├── GUION-VIDEO/
│   │   ├── PRESENTACION/
│   │   └── README.md
│   └── entrega-04-redes-y-propuesta-final/
│       ├── DOCUMENTO/
│       ├── EVIDENCIA/
│       ├── GUION-VIDEO/
│       ├── PRESENTACION/
│       └── README.md
└── README.md
```

La [propuesta de trabajo](./entregas/entrega-01-fundamentos-y-riesgos/DOCUMENTO/propuesta-entrega-01-lago-agrio.md) y el [avance documental de la Entrega 01](./entregas/entrega-01-fundamentos-y-riesgos/DOCUMENTO/avance-entrega-01.md) usan fuentes públicas del municipio y del portal LOTAIP. Los documentos son preliminares y distinguen hechos observados de supuestos por validar. La siguiente etapa aprovechará y ampliará los resultados confirmados; los hallazgos, evidencias y datos internos solo se incorporarán cuando se confirmen o realicen.

Productos editables añadidos para preparar la revisión: [informe de avance](./entregas/entrega-01-fundamentos-y-riesgos/DOCUMENTO/informe-entrega-01.md), [presentación Markdown](./entregas/entrega-01-fundamentos-y-riesgos/PRESENTACION/presentacion-avance-01.md), [PDF preliminar de la presentación](./entregas/entrega-01-fundamentos-y-riesgos/PRESENTACION/presentacion-avance-01.pdf), [guion de exposición](./entregas/entrega-01-fundamentos-y-riesgos/GUION-VIDEO/guion-exposicion-avance-01.md), [inventario CSV](./entregas/entrega-01-fundamentos-y-riesgos/EVIDENCIA/inventario-activos.csv), [matriz CSV](./entregas/entrega-01-fundamentos-y-riesgos/EVIDENCIA/matriz-riesgos.csv) y [diagrama Draw.io](./entregas/entrega-01-fundamentos-y-riesgos/EVIDENCIA/diagrama-contexto.drawio). Son borradores originales adaptados al escenario del proyecto y requieren revisión; no se generó un archivo PowerPoint.

**Límite de la consulta:** al revisar el portal LOTAIP el 18 de diciembre de 2026, se encontró el archivo del período fiscal 2025, pero no un archivo LOTAIP de 2026 ni documentos específicos de octubre de 2026. No se deben presentar datos de 2025 como si fueran de octubre de 2026.

---

## 3. Lista de Entregables por Fase

El proyecto cubre las **9 fases** de la Guía de Prácticas #01, organizadas en **4 entregas**:

### Entrega 01 — Fundamentos y riesgos

Carpeta prevista: `entregas/entrega-01-fundamentos-y-riesgos/`

- **Fase 1 — Caracterización del entorno organizacional y activos de información (1.1–1.5):**
  - Selección y descripción del contexto organizacional (nombre, actividad, usuarios, áreas, servicios, sistemas, conectividad y necesidades de protección).
  - Inventario y clasificación de activos según **Confidencialidad, Integridad y Disponibilidad (C-I-D)**.
  - **Diagrama general del entorno tecnológico** (usuarios, áreas, LAN, Wi-Fi, servidores, base de datos, aplicación web, salida a Internet y controles).
- **Fase 2 — Análisis de fundamentos, modelos y estándares de seguridad informática (2.1–2.4):**
  - Aplicación de principios de seguridad al escenario (C-I-D, autenticación, autorización, trazabilidad, no repudio y continuidad).
  - Relación con **ISO/IEC 27001**, **ISO/IEC 27002**, **Marco de Ciberseguridad NIST**, gestión de riesgos y políticas internas.
  - Identificación de medidas de seguridad física y lógica, y tabla *Activo – Amenaza – Vulnerabilidad – Impacto – Control recomendado*.
- **Fase 3 — Gestión del riesgo, amenazas y vulnerabilidades (3.1–3.4):**
  - Identificación de amenazas internas y externas, y perfiles de posibles atacantes.
  - **Matriz básica de riesgos** y priorización justificada (atención inmediata frente a controles preventivos, correctivos o de monitoreo).

### Entrega 02 — Seguridad web

Carpeta prevista: `entregas/entrega-02-seguridad-web/`

- **Fase 4 — Seguridad para sistemas web (4.1–4.7):**
  - Definición del escenario web organizacional y **diagrama o descripción de arquitectura web** (cliente, servidor web, servidor de aplicaciones, base de datos, autenticación, sesiones, API si aplica, HTTPS y roles).
  - Identificación de la **superficie de ataque** y análisis de vulnerabilidades críticas con referencia a buenas prácticas de **OWASP**.
  - Práctica en un entorno controlado (por ejemplo, OWASP Juice Shop, DVWA o WebGoat, si está disponible) y revisión básica con OWASP ZAP, Burp Suite Community, herramientas del navegador o listas de verificación.
  - Capturas y explicación general de hallazgos, sin intervenir sistemas no autorizados, y propuesta de **controles de desarrollo seguro**.

### Entrega 03 — Seguridad en bases de datos

Carpeta prevista: `entregas/entrega-03-seguridad-bases-datos/`

- **Fase 5 — Seguridad en bases de datos (5.1–5.6):**
  - Definición de la base de datos del escenario y análisis de activos, amenazas y riesgos asociados.
  - **Esquema básico de control de acceso** (administradores, usuarios operativos y de consulta, roles y mínimo privilegio).
  - Implementación o descripción de controles básicos en el SGBD (usuarios, privilegios, revocación, contraseñas seguras, copias de seguridad, restauración y auditoría o registro de accesos).
  - Análisis preventivo de **inyección SQL** (explicación conceptual y mitigaciones) y propuesta de **controles avanzados** (cifrado, integridad, auditoría, monitoreo, respaldo periódico, recuperación, hardening y separación de desarrollo y producción).

### Entrega 04 — Redes y propuesta final

Carpeta prevista: `entregas/entrega-04-redes-y-propuesta-final/`

- **Fase 6 — Seguridad en redes LAN e inalámbricas (6.1–6.6):**
  - Diseño o simulación de red LAN (router, switch, equipos finales, servidor, punto de acceso, segmentos, VLAN, firewall o filtrado e Internet simulada).
  - Amenazas y controles LAN (VLAN, listas de control de acceso, contraseñas, servicios innecesarios, seguridad de puertos, monitoreo, registros y hardening).
  - Diseño o análisis de red Wi-Fi segura (SSID, WPA2/WPA3, red de invitados, cobertura y firmware) y **comparación de configuraciones inseguras y seguras**.
- **Fase 7 — Análisis de tráfico, monitoreo y evidencias técnicas (7.1–7.5):**
  - Captura o análisis de tráfico (ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP y tráfico de simulación) en entornos propios, simulados o autorizados.
  - Tabla de interpretación técnica, revisión complementaria de registros cuando sea posible y capturas explicadas.
- **Fase 8 — Propuesta integral de seguridad informática (8.1–8.4):**
  - Integración del escenario, inventario de activos, matriz de riesgos, controles físicos y lógicos, controles web, base de datos, LAN y Wi-Fi, políticas, monitoreo, respaldo y recuperación, y plan básico de respuesta ante incidentes.
  - **Diagrama final de la solución de seguridad propuesta** y justificación respecto de confidencialidad, integridad, disponibilidad, trazabilidad y continuidad.
- **Fase 9 — Presentación final del proyecto (9.1–9.3):**
  - **Informe final en formato oficial UEA**, con:
    1. *Introducción:* fundamentación teórica, antecedentes y justificación con citas bibliográficas recientes.
    2. *Desarrollo:* escenarios, ubicación, características y procedimientos.
    3. *Resultados:* hallazgos relacionados con las actividades de la guía.
    4. *Conclusiones:* precisas, concisas y vinculadas al objetivo.
    5. *Bibliografía:* **Norma APA, 7.ª edición**; fuentes de los últimos cinco años salvo casos excepcionales.
    6. *Anexos:* diagramas, capturas, matrices de riesgo, tablas de controles, evidencias de simuladores y herramientas, y enlace al video.
  - **Video final o exposición virtual de 10 a 15 minutos**, cubriendo los puntos del numeral 9.2 de la guía, con enlace y permisos de acceso habilitados para la entrega en Moodle (semana 16).

---

## 4. Herramientas Sugeridas en la Guía

| Categoría | Herramientas mencionadas en la guía | Fases | Uso principal en el proyecto |
| :--- | :--- | :--- | :--- |
| **Diagramación y diseño visual** | Draw.io, Lucidchart, Visio, PowerPoint, Canva *(o equivalentes)* | Fases 1, 4, 6, 8 | Diagrama general del entorno tecnológico, arquitectura web, topologías y diagrama final de la solución |
| **Simulación de redes** | Cisco Packet Tracer, GNS3, EVE-NG *(o equivalente)* | Fases 6, 7 | Diseño o simulación de red LAN, VLAN, listas de control de acceso, firewall, red inalámbrica y tráfico de prueba |
| **Laboratorios web controlados** | OWASP Juice Shop, DVWA, WebGoat *(u otro laboratorio académico equivalente)* | Fase 4 | Entornos académicos controlados para práctica ética de seguridad web |
| **Revisión web** | OWASP ZAP, Burp Suite Community, herramientas del navegador, listas de verificación manuales | Fase 4 | Revisión básica y documentación de hallazgos en entornos autorizados |
| **Bases de datos (SGBD)** | MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin *(o equivalente)* | Fase 5 | Usuarios, privilegios, respaldos, restauración y auditoría básica |
| **Análisis de tráfico, monitoreo y auditoría** | Wireshark, herramientas internas del simulador, Wazuh, registros del sistema operativo, servidor web y base de datos *(o equivalentes)* | Fases 7, 8 | Captura e interpretación de tráfico y revisión de registros |

---

## 5. Datos Confirmados y Pendientes

### Confirmado para el escenario académico

- Organización elegida: **Gobierno Autónomo Descentralizado Municipal de Lago Agrio (GADMLA)**.
- Ubicación general seleccionada: **cantón Lago Agrio, provincia de Sucumbíos**.
- Fuentes públicas iniciales: [sitio municipal](https://www.lagoagrio.gob.ec/) y [portal LOTAIP](https://lotaip.lagoagrio.gob.ec/lotaip/).

### Pendiente de confirmar o investigar con autorización

- [ ] Áreas, número de usuarios, responsables y procesos internos.
- [ ] Sistemas, aplicación web, base de datos, redes, proveedores y controles internos reales.
- [ ] Autorización para entrevistas o acceso a información no pública; sin autorización, limitarse a fuentes públicas y supuestos académicos.
- [ ] Modalidad individual o grupal (máximo 3 personas) e integrantes.
- [ ] Herramientas disponibles para el diagrama y las actividades posteriores.
- [ ] Publicación del archivo LOTAIP del período 2026; en la consulta del 18 de diciembre de 2026 no se encontró la página anual ni documentos de octubre de ese año.

La [propuesta de la Entrega 01](./entregas/entrega-01-fundamentos-y-riesgos/DOCUMENTO/propuesta-entrega-01-lago-agrio.md) detalla el alcance inicial, los activos candidatos, las preguntas pendientes y los límites éticos. No describe vulnerabilidades ni controles del municipio como hechos comprobados.
