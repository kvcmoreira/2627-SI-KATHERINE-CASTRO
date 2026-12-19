---
marp: true
theme: default
paginate: true
---

# Universidad Estatal Amazónica

## Seguridad Informática — Guía de Prácticas #01

**Entrega 01:** Fundamentos y riesgos<br>
**Escenario académico:** Gobierno Autónomo Descentralizado Municipal de Lago Agrio<br>
**Estudiante(s):** completar antes de presentar<br>
**Docente:** completar antes de presentar<br>
**Estado:** versión preliminar para revisión académica.

---

## Diapositiva 2 — Propósito y límites

- Analizar documentalmente las fases 1, 2 y 3.
- Escenario académico: GAD Municipal de Lago Agrio.
- Fuentes públicas consultadas el 18 de diciembre de 2026.
- Sin pruebas técnicas, envío de formularios ni acceso interno.
- No es una auditoría ni atribuye vulnerabilidades o controles al municipio.

---

## Diapositiva 3 — Contexto observado

- Sitio institucional y portal LOTAIP observados.
- Formulario de contacto con nombre, correo y mensaje.
- Página de quejas y sugerencias; campos no confirmados.
- Portal LOTAIP: referencia histórica 2025; no se localizó período 2026 en la revisión.
- Sistemas, responsables y arquitectura interna: desconocidos.

---

## Diapositiva 4 — Modelo conceptual

```text
Ciudadanía
  ├─ consulta → Portal institucional → información pública
  ├─ consulta → Portal LOTAIP → documentos publicados
  ├─ envía → Contacto - - → tratamiento no confirmado
  └─ usa → Buzón - - → tratamiento no confirmado

Personal administrador - - → portales (función por confirmar)
```

Las líneas discontinuas representan incógnitas, no flujos internos verificados. El [diagrama editable](../EVIDENCIA/diagrama-contexto.drawio) conserva el detalle conceptual.

---

## Diapositiva 5 — Activos y C-I-D

- Se identificaron seis grupos de activos candidatos.
- Contenido público: confidencialidad baja para la copia destinada a difusión.
- Publicaciones oficiales: necesidad potencial de integridad y disponibilidad.
- Canales ciudadanos: información potencialmente personal; tratamiento desconocido.
- Activos internos: sin clasificación hasta obtener información autorizada.
- Consultar [inventario de activos](../DOCUMENTO/inventario-activos.md).

---

## Diapositiva 6 — Riesgos que requieren análisis

- Interrupción de portales.
- Modificación no autorizada de publicaciones.
- Divulgación de datos enviados por canales ciudadanos.
- Publicación accidental de información no destinada a difusión.
- Pérdida de información interna hipotética, solo si se confirma el alcance.
- Probabilidad e impacto no estimables con la evidencia disponible; no se asigna puntaje.

---

## Diapositiva 7 — Controles propuestos

- Revisión editorial y permisos mínimos para publicar.
- Cuentas individuales y autenticación reforzada para funciones privilegiadas, si existen.
- Minimización de datos, acceso restringido y reglas de retención para canales ciudadanos.
- Trazabilidad de cambios y planificación de continuidad como necesidades por validar.
- ISO/IEC 27001, ISO/IEC 27002 y NIST CSF 2.0 son referencias, no afirmaciones de cumplimiento.

---

## Diapositiva 8 — Conclusiones

- Las fuentes públicas sirven para delimitar el análisis, no para inferir la infraestructura.
- Los riesgos son escenarios académicos, no hallazgos.
- No se realizaron pruebas técnicas ni auditorías.

---

## Diapositiva 9 — Siguientes pasos

- Completar los datos académicos y revisar el informe.
- Elegir un servicio público como caso transversal.
- Confirmar autorización antes de validar información interna.
- Consultar nuevamente el portal LOTAIP antes del cierre.

---

## Diapositiva 10 — Fuentes

- [Registro de fuentes y límites](../EVIDENCIA/registro-fuentes.md).
- Sitio institucional del [GAD Municipal de Lago Agrio](https://www.lagoagrio.gob.ec/).
- [Portal LOTAIP](https://lotaip.lagoagrio.gob.ec/lotaip/).
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework).
- [ISO/IEC 27001](https://www.iso.org/standard/27001) e [ISO/IEC 27002](https://www.iso.org/standard/75652.html).
