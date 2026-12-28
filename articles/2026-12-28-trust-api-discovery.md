# Descubrir una API de confianza no equivale a autorizar una acción

28 de diciembre de 2026 · AliceLabs LLC

En el ecosistema de agentes, encontrar una herramienta es solo el primer paso. Una ficha en un catálogo ayuda a comprender qué hace una API, dónde está documentada y cómo se consume; no sustituye la verificación de su identidad, de la confianza depositada en sus emisores ni de los permisos de cada operación.

## Un aporte concreto: UTA Trust API en Chain-Love

El [PR #4483](https://github.com/Chain-Love/chain-love/pull/4483) fue integrado el 16 de diciembre. Su **diff final**, a diferencia de la propuesta inicial, incorpora la ficha de UTA Trust API en la categoría de seguridad, su referencia en el listado general y los datos del proveedor. El resultado es una contribución de documentación y descubrimiento, no una certificación independiente.

La descripción de la oferta explica la verificación de tarjetas de confianza ATC/1.0 existentes: firma Ed25519, anclas de confianza fijadas, vigencia y estado activo. Es importante distinguir estas comprobaciones de la autorización de una herramienta concreta.

## Tres decisiones independientes

```mermaid
flowchart TD
    A[Catálogo: descubrir la API y su documentación] --> B[Verificador: comprobar tarjeta, firma, ancla y vigencia]
    B --> C{Política del consumidor autoriza esta acción concreta?}
    C -->|No| D[Denegar]
    C -->|Sí| E[Evaluar y ejecutar según política]
    E --> F[Registrar evidencia de resultado]
```

*Diagrama conceptual, no captura de producción ni resultado de una auditoría.*

Un ejemplo: aunque la firma de una tarjeta se verifique correctamente, la acción solicitada puede haber quedado fuera del alcance permitido o requerir una comprobación adicional de revocación. La aplicación consumidora debe decidir de manera explícita si esa operación está permitida. Tampoco debe inferir ejecución única de la firma de una solicitud: los reintentos y los efectos secundarios necesitan controles separados.

## Qué comprobar al integrar

- Leer la especificación real de la API y fijar la identidad de los emisores admitidos.
- Separar verificación criptográfica, vigencia y decisión de política.
- Probar casos de denegación con datos ficticios; registrar qué comprobación falló.
- Mantener evidencia de la versión y de las reglas usadas, y no anunciar garantías que el ensayo no cubre.

La inclusión de una ficha en el catálogo facilita el descubrimiento; no acredita una auditoría externa, una asociación comercial ni el comportamiento de cada integración.

**Fuentes primarias:** [PR integrado y diff final](https://github.com/Chain-Love/chain-love/pull/4483/files), [commit de fusión](https://github.com/Chain-Love/chain-love/commit/e0436b7ee19a04d27d161ae7b4547489b9bce29f), [OpenAPI anunciada en la ficha](https://uta-trust-api.eddyflores100.workers.dev/openapi.json).

Texto elaborado con asistencia de IA a partir de la contribución pública verificada. No presenta una nueva auditoría ni una prueba de pagos reales.
