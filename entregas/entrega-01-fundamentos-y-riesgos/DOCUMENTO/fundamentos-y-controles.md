# Fundamentos de seguridad y controles recomendados

**Estado:** análisis académico preliminar. Las recomendaciones no describen controles existentes ni determinan cumplimiento del municipio.

## Principios aplicados al escenario

| Principio | Aplicación al caso | Necesidad que se propone atender |
|---|---|---|
| Confidencialidad | Distinguir entre información destinada a publicación LOTAIP y datos no públicos que pudieran recibirse por contacto o quejas. | Limitar el acceso a información no pública y evitar la exposición o copia innecesaria de datos personales. |
| Integridad | Proteger la exactitud y autoría de páginas y documentos institucionales. | Validar cambios editoriales, restringir permisos de publicación y conservar trazabilidad de cambios. |
| Disponibilidad | Considerar accesibilidad de los portales como requisito del servicio público. | Definir recuperación, respaldos y continuidad con responsables y objetivos aprobados. |
| Autenticación | Verificar la identidad de quienes administren contenidos, si existe un panel administrativo. | Proponer cuentas individuales y autenticación reforzada para roles privilegiados. La existencia de esos roles no está confirmada. |
| Autorización y mínimo privilegio | Separar consulta pública de funciones de edición o administración. | Asignar solo los permisos necesarios, revisar accesos y retirar cuentas cuando ya no se requieran. |
| Trazabilidad y rendición de cuentas | Registrar cambios y acciones administrativas relevantes, si la plataforma lo permite. | Poder atribuir cambios a cuentas autorizadas y apoyar revisiones; no se han consultado registros reales. |
| Continuidad | Analizar fallas que impidan consultar información o recibir solicitudes ciudadanas. | Definir responsables, copias de seguridad y procedimientos de recuperación como propuesta pendiente de validación. |

## Relación conceptual con marcos de referencia

| Referencia | Uso previsto en este avance | Lo que no se concluye |
|---|---|---|
| ISO/IEC 27001:2022 | Enfoque de sistema de gestión, evaluación y tratamiento de riesgos, responsabilidades y mejora. | No se afirma que el GADMLA esté certificado o cumpla la norma. |
| ISO/IEC 27002:2022 | Referencia para seleccionar y justificar controles de acceso, protección de información, registros y continuidad. | No se asignan controles implementados sin evidencia. |
| NIST CSF 2.0 | Organizar recomendaciones en Govern, Identify, Protect, Detect, Respond y Recover. | No se presenta un perfil de madurez ni una evaluación formal del municipio. |

## Controles recomendados para analizar

| Activo / necesidad | Control recomendado para la propuesta | Evidencia actual |
|---|---|---|
| A-01 y A-02: publicación oficial | Flujo de revisión y aprobación antes de publicar; permisos editoriales por rol; historial de cambios y revisión periódica de contenidos. | Recomendación; proceso real por confirmar. |
| A-01 y A-02: cuentas administrativas | Cuentas individuales, autenticación multifactor para funciones privilegiadas, mínimo privilegio y revisión de accesos. | No se verificaron paneles, cuentas ni mecanismos actuales. |
| A-03 y A-04: información ciudadana | Minimización de campos, aviso claro de finalidad, acceso restringido, retención definida y manejo seguro de solicitudes. | A-03 muestra campos de contacto; tratamiento, almacenamiento y retención desconocidos. A-04 no mostró sus campos. |
| A-01 y A-02: integridad y disponibilidad | Copias de seguridad verificables, recuperación probada en un entorno autorizado, monitoreo de disponibilidad y responsable de incidentes. | No hay evidencia pública de controles ni objetivos de recuperación. |
| A-05: transparencia activa | Lista de verificación antes de publicar: exactitud, fecha, versión, formato, accesibilidad y revisión de datos personales o reservados. | El portal muestra categorías y archivos; el flujo interno no está publicado en la fuente consultada. |
| A-06: infraestructura interna | Inventario, segmentación, hardening, gestión de cambios, monitoreo y respaldo según arquitectura confirmada. | No proponer configuración específica hasta validar alcance y autorización. |

## Aplicación académica de NIST CSF 2.0

- **Govern:** definir alcance, responsabilidades, criterios de riesgo y autorización del análisis.
- **Identify:** completar inventario, dependencias, usuarios y procesos con evidencia.
- **Protect:** proponer acceso por rol, protección de datos, procedimientos de publicación y continuidad.
- **Detect:** proponer revisión de registros y alertas solo si se confirma que existen fuentes autorizadas.
- **Respond:** documentar responsables, comunicación y tratamiento de incidentes como propuesta.
- **Recover:** proponer restauración y continuidad con objetivos que deberán aprobarse.

Esta relación es una guía para organizar el análisis, no una declaración de cumplimiento. Las necesidades legales de transparencia y privacidad deberán citarse desde fuentes oficiales vigentes en el informe final; este borrador no sustituye asesoría jurídica.

## Referencias base

- [ISO/IEC 27001](https://www.iso.org/standard/27001) e [ISO/IEC 27002](https://www.iso.org/standard/75652.html), páginas de la International Organization for Standardization.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework), National Institute of Standards and Technology.
- Fuentes del escenario: [registro de evidencia S01–S06](../EVIDENCIA/registro-fuentes.md).
