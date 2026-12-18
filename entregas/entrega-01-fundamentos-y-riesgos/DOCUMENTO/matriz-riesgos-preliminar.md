# Matriz preliminar de riesgos

**Estado:** escenarios para análisis documental; no son vulnerabilidades ni incidentes encontrados en el GADMLA.

## Método

El riesgo se analizará como combinación de probabilidad e impacto:

- **Probabilidad (P):** 1 rara, 2 improbable, 3 posible, 4 probable, 5 casi cierta.
- **Impacto (I):** 1 menor, 2 limitado, 3 moderado, 4 mayor, 5 crítico.
- **Puntaje:** `P × I`.
- Rangos propuestos para cuando exista evidencia: 1–4 bajo; 5–9 medio; 10–15 alto; 16–25 crítico.

En esta versión no se asigna puntaje porque las fuentes consultadas no permiten estimar frecuencia, controles actuales, impacto institucional aprobado ni arquitectura. La columna **prioridad de análisis** indica qué conviene validar primero; no es el nivel de riesgo calculado.

## Escenarios por validar

| ID | Activo | Evento de riesgo hipotético | Condición / vulnerabilidad | Consecuencia potencial | P | I | Prioridad de análisis | Tratamiento a estudiar |
|---|---|---|---|---|---|---|---|---|
| R-01 | A-01, A-02 | Interrupción del portal institucional o de transparencia. | Dependencias, redundancia, monitoreo y recuperación no conocidos; no se afirma que falten. | La ciudadanía podría no consultar información o servicios durante la interrupción. | No estimable | Potencialmente alto; validar criterios institucionales. | Alta | Confirmar responsables y dependencias; proponer monitoreo, copias verificables y recuperación con objetivos acordados. |
| R-02 | A-01, A-02, A-05 | Modificación o publicación no autorizada de contenido oficial. | Proceso de aprobación, cuentas, autenticación y registros no confirmados. | Información incorrecta o no auténtica; pérdida de confianza y necesidad de corregir publicaciones. | No estimable | Potencialmente alto; validar. | Alta | Revisar control editorial, permisos mínimos, MFA para roles privilegiados e historial de cambios. |
| R-03 | A-03, A-04 | Acceso o divulgación no autorizada de información enviada por canales ciudadanos. | A-03 muestra nombre, correo y mensaje; manejo, almacenamiento, acceso y retención no publicados. Campos de A-04 desconocidos. | Exposición de datos de contacto o de contenido potencialmente personal. | No estimable | Potencialmente alto según el contenido; validar. | Alta | Confirmar finalidad y flujo con autorización; minimizar datos, restringir acceso, definir retención y proteger transferencias y almacenamiento. |
| R-04 | A-05 | Publicación accidental de información personal o no destinada a difusión. | Revisión previa y criterios de publicación no confirmados; no se identificó un caso concreto. | Divulgación innecesaria y posible afectación a personas o a la entidad. | No estimable | Potencialmente alto; depende del documento y los datos. | Media-alta | Proponer lista de verificación, revisión de metadatos y datos personales, aprobación y corrección de publicaciones. |
| R-05 | A-06 | Pérdida o imposibilidad de recuperar información de sistemas internos relevantes. | A-06, sus respaldos y pruebas de restauración no están confirmados; escenario sujeto a alcance autorizado. | Interrupción de procesos internos o incapacidad para mantener información institucional. | No estimable | Por confirmar. | Pendiente de autorización | Primero confirmar que esos activos y procesos forman parte del escenario; después definir respaldo, recuperación y pruebas en entorno autorizado. |

## Interpretación

1. Los escenarios R-01 a R-04 derivan de la importancia potencial de los canales de publicación y contacto observados, no de una prueba de seguridad.
2. R-05 no se considera un hallazgo ni se califica mientras no se confirme la existencia y el alcance de sistemas internos.
3. No se asigna un perfil de atacante específico ni se describen técnicas de intrusión. Se consideran, a nivel general, errores de operación, interrupciones de servicio y acceso indebido como categorías de amenaza.
4. Antes de priorizar formalmente, validar criterios de impacto, probabilidad, obligaciones de publicación, responsables y controles existentes.

## Próxima revisión de la matriz

Para completar puntajes: confirmar el servicio seleccionado, los propietarios de activos, criterios de impacto, dependencias y controles mediante fuentes públicas o autorización explícita. Registrar por cada cambio la fuente y la fecha. Mantener como “no estimable” cualquier valor sin evidencia suficiente.

**Trazabilidad:** [registro de fuentes S01–S06](../EVIDENCIA/registro-fuentes.md) e [inventario preliminar](./inventario-activos.md).
