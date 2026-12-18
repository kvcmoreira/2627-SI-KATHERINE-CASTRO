# Diagrama conceptual del escenario

**Estado:** borrador basado en canales publicados; no representa la arquitectura técnica real del GADMLA.

```mermaid
flowchart LR
    U[Ciudadanía / personas usuarias<br/>grupo de análisis]
    W[Portal institucional público]
    L[Portal de transparencia LOTAIP]
    C[Formulario de contacto<br/>nombre, correo y mensaje]
    B[Buzón de quejas y sugerencias<br/>campos por confirmar]
    I[Información y servicios publicados]
    X[Procesamiento, almacenamiento<br/>e infraestructura: desconocidos]
    P[Personal que administra publicaciones<br/>rol por confirmar]

    U -->|consulta| W
    U -->|consulta| L
    U -->|envía consulta| C
    U -->|usa canal| B
    W -->|presenta| I
    L -->|presenta| I
    C -.->|tratamiento posterior no verificado| X
    B -.->|campos y tratamiento no verificados| X
    P -.->|función administrativa por validar| W
    P -.->|función administrativa por validar| L
```

## Interpretación y límites

- Las páginas institucionales, el portal LOTAIP, el formulario de contacto y el buzón son canales públicos observados [S01–S05].
- El formulario de contacto muestra nombre, correo y mensaje [S02]. La página del buzón mostró el título y el formulario en carga; no se confirmaron sus campos [S03].
- Las líneas punteadas representan relaciones que requieren validación. No afirman que exista una base de datos concreta, que el formulario almacene información, ni que el personal acceda mediante una plataforma determinada.
- No se conocen dominios internos, servidores, proveedores, mecanismos de autenticación, topología LAN/Wi-Fi, bases de datos, controles ni flujos de publicación.
- Para una práctica técnica posterior, la infraestructura deberá ser simulada en un laboratorio o estar expresamente autorizada; no se harán pruebas contra estos portales públicos.
