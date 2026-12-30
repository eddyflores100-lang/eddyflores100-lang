# UTA Trust API en Chain.Love: evidencia, arquitectura y límites de verificación
**Estudio técnico de AliceLabs LLC · 29 de diciembre de 2026 (Quito)**

## Resumen ejecutivo

Un catálogo de servicios permite encontrar un endpoint. Un protocolo de pago permite adquirir una respuesta. Ninguno de esos dos hechos, por sí solo, demuestra que el agente esté autorizado a realizar una operación. Esta distinción explica por qué nuestra contribución a Chain.Love clasifica UTA Trust API como un servicio de seguridad, no como un proveedor de datos de blockchain.

El [PR #4483](https://github.com/Chain-Love/chain-love/pull/4483) fue fusionado el 16 de diciembre de 2026 a las 14:22:45 UTC. El resultado final proporciona descubrimiento del servicio y enlaces a su documentación; no integra una ejecución de UTA dentro de Chain.Love. En esta revisión verificamos el resultado de la fusión, examinamos el catálogo fijado al commit y vinculamos experimentos de UTA que pueden reproducirse sin una cuenta ni una operación financiera.

## 1. Arquitectura y separación de responsabilidades

```mermaid
flowchart LR
  C[Catálogo Chain.Love] -->|Descubrimiento y enlace| A[UTA Trust API]
  W[Cliente o agente] -->|Credencial existente| A
  W -->|Requisitos de pago x402| P[Facilitador de pago]
  P -->|Verificación del pago| A
  A --> V[Verificador de credencial ATC]
  V --> T[Ancla de confianza fijada por el verificador]
  V --> S[Estado, validez y revocación]
  V --> R[Resultado de verificación]
  R --> D[Motor de política del consumidor]
  D -->|Solo si autorizado| X[Operación de negocio]
```

Este diagrama conceptual separa interfaces y responsabilidades: no es una traza de ejecución registrada. La oferta publicada documenta verificación de tarjetas ATC/1.0 existentes con Ed25519, anclas de confianza, ventanas de validez y estado activo, individual o por lote. x402 es el mecanismo comercial de acceso a la API; el control de autorización de una acción concreta permanece separado. El [repositorio canónico UTA](https://github.com/alicelabs-llc/universal-trust-adapter) contiene el protocolo y los vectores de conformidad, la capa de adaptación y el esquema UTS; [el repositorio MARKETNOW](https://github.com/alicelabs-llc/MARKETNOW) contiene SDK e integraciones. No confundimos estos límites con el producto Sentinel ni con una auditoría de una aplicación.

La firma Ed25519 vincula los bytes representados por la firma con una clave. La canonicalización JSON [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785) reduce discrepancias de representación para los datos firmados. El algoritmo [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032) no determina por sí mismo si el emisor merece confianza, si el estado sigue vigente o si una operación está permitida. El consumidor debe contar con una política, un contexto y una decisión independiente.

## 2. Qué cambió realmente en Chain.Love

El [commit fusionado](https://github.com/Chain-Love/chain-love/commit/e0436b7ee19a04d27d161ae7b4547489b9bce29f) y el diff final contienen cuatro archivos: tres filas de CSV y una imagen del proveedor.

| Archivo | Cambio |
| --- | --- |
| [Proveedores](https://github.com/Chain-Love/chain-love/blob/e0436b7ee19a04d27d161ae7b4547489b9bce29f/references/providers/providers.csv) | Identificador `alicelabs`, nombre y datos públicos |
| [Ofertas security](https://github.com/Chain-Love/chain-love/blob/e0436b7ee19a04d27d161ae7b4547489b9bce29f/references/offers/security.csv) | Oferta `uta-trust-api`, descripción, documentación, OpenAPI y atributos |
| [Listados generales security](https://github.com/Chain-Love/chain-love/blob/e0436b7ee19a04d27d161ae7b4547489b9bce29f/listings/all-networks/security.csv) | Referencia `!offer:uta-trust-api` a la oferta canónica |
| [Imagen del proveedor](https://github.com/Chain-Love/chain-love/blob/e0436b7ee19a04d27d161ae7b4547489b9bce29f/references/providers/images/alicelabs.png) | Identidad visual del proveedor |

El historial del PR incluye intentos anteriores con otras ofertas y problemas de esquema; el diff final es la fuente de verdad. La guía oficial de [categorías de Chain.Love](https://github.com/Chain-Love/chain-love/wiki/Categories-definitions) distingue servicios de datos de blockchain de herramientas de seguridad y evaluación de riesgo. Por ello no presentamos la oferta bajo `apis` solo por tratarse de HTTP. Tampoco atribuimos al merge una inclusión de MarketNow MCP: no figura en los cuatro archivos finales.

Durante la revisión se corrigieron problemas de campos nulos, arrays JSON codificados dentro del CSV y referencias perdidas en cambios previos. El [informe automático final](https://github.com/Chain-Love/chain-love/actions/runs/49817577704) registró 5 enlaces comprobados y 0 errores para el head `9d4f3cc3809814be70f9929af6beb7dbc9a22b15`. Es un control de enlaces; no una prueba criptográfica ni una auditoría de seguridad.

## 3. Comprobación reproducible del catálogo fusionado

Ejecutamos una segunda lectura de los tres CSV del commit fusionado usando el conector GitHub y un parser compatible con comillas escapadas. Se contaron las filas de datos, se revisó su número de columnas y se resolvieron las referencias de las ofertas de seguridad.

| Tabla | Filas de datos | Columnas | Filas mal formadas | Slugs distintos |
| --- | ---: | ---: | ---: | ---: |
| Proveedores | 707 | 14 | 0 | 707 |
| Ofertas security | 114 | 16 | 0 | 114 |
| Listados security | 34 | 16 | 0 | 34 |
| **Total** | **855** | | **0** | |

Diez aserciones: unicidad de las tres filas de UTA, correspondencia del proveedor, referencia del listado, dos botones, etiqueta ATC/1.0, un elemento de cobertura, resolución de referencias y ancho de las filas. Resultado observado: 10/10. Es una inspección de integridad estructural en este commit, no una afirmación de que las 855 filas ni los servicios externos estén certificados.

Equivalente reproducible en Python 3 (solo lectura pública; no requiere credenciales ni pagos; si GitHub bloquea la red, puede descargarse el commit y sustituirse el lector remoto):

```python
import csv, io, json, urllib.request
rev = "e0436b7ee19a04d27d161ae7b4547489b9bce29f"
base = f"https://raw.githubusercontent.com/Chain-Love/chain-love/{rev}/"
def read(path):
    with urllib.request.urlopen(base + path, timeout=30) as r:
        rows = list(csv.reader(io.StringIO(r.read().decode("utf-8"))))
    assert rows and all(len(x) == len(rows[0]) for x in rows[1:])
    return rows
p = read("references/providers/providers.csv")
o = read("references/offers/security.csv")
l = read("listings/all-networks/security.csv")
for name, rows in [("providers", p), ("offers", o), ("listings", l)]:
    print(name, len(rows)-1, len(rows[0]), len(set(x[0] for x in rows[1:])))
def matching(rows, slug):
    return [r for r in rows[1:] if r[0] == slug]
pr = matching(p, "alicelabs")
of = matching(o, "uta-trust-api")
ls = matching(l, "uta-trust-api")
expected = [
    len(pr) == 1, len(of) == 1, len(ls) == 1,
    of[0][1] == pr[0][1],
    ls[0][2] == "!offer:uta-trust-api",
    len(json.loads(of[0][3])) == 2,
    "ATC/1.0" in json.loads(of[0][4]),
    len(json.loads(of[0][14])) == 1,
    all(r[2][7:] in {x[0] for x in o[1:]}
        for r in l[1:] if r[2].startswith("!offer:")),
    all(len(r) == len(rows[0])
        for rows in (p, o, l) for r in rows[1:]),
]
assert all(expected), expected
print(sum(expected), "/", len(expected))
```

El código anterior expresa las mismas aserciones de nuestra comprobación; la ejecución de esta revisión se realizó con un parser JavaScript y archivos recuperados por el conector. No hemos ejecutado este ejemplo Python contra raw.githubusercontent.com en esta sesión.

## 4. Evidencia técnica de UTA: qué demuestra cada experimento

**Corpus ATC v3.0.** El [manifest público](https://github.com/alicelabs-llc/universal-trust-adapter/blob/main/uta-monorepo/vectors/MANIFEST.json), leído en esta revisión, enumera 36 identificadores: 8 positivos, 17 negativos, 5 mutaciones y 6 de canonicalización entre lenguajes. El conjunto contempla credenciales alteradas, caducadas, revocadas, dominio incorrecto, clave incorrecta y casos de prueba de posesión. Es evidencia del alcance diseñado del corpus, no 36 ejecuciones nuevas realizadas hoy ni cobertura completa de todos los riesgos. El documento indica versión UTA-P2-VECTORS/1.0.

**Interoperabilidad y atribución NOSAI.** En el [experimento público](https://github.com/orgs/NOSAI-Federation/discussions/14#discussioncomment-20407747), AliceLabs reportó tres verificadores sobre seis casos sintéticos (18 comprobaciones locales). El caso crítico: dos declaraciones firmadas apuntan a revisiones distintas; ambas firmas y digests coinciden, pero solo una revisión contiene la función declarada. Dos consumidores independientes publicaron sus resultados: [APS](https://gist.github.com/aeoess/8ee60d80b47949da6e7fe81dd4c1bc02) y [Default Settlement](https://gist.github.com/nutstrut/4dcff65fcb9dc864a610e15d47c29ba8). El resultado documentado coincide en la distinción entre autenticidad y soporte de una declaración. No prueba uso real de código, autoría ni conformidad universal. La [guía con el paquete y el procedimiento de reproducción](https://github.com/alicelabs-llc/universal-trust-adapter#try-uta-a-valid-signature-can-still-cite-the-wrong-source) permite estudiar el ejercicio con Python 3 y OpenSSL 3, sin pagar. Revisar el código del paquete antes de ejecutarlo.

**Conformidad y transparencia.** El README canónico enlaza la [suite de conformidad pública](https://www.marketnow.site/uta/conformance/) y los [controles de Sigstore Rekor](https://www.marketnow.site/uta/conformance/anchors/verify-rekor.mjs). La documentación informa un conjunto separado de 14 vectores, 24 verificaciones y 10 mutaciones de la suite, y tres entradas de transparencia con índices 2762061972, 2764017355 y 2764479676. Son cifras históricas declaradas en los documentos del proyecto, no medidas repetidas en este estudio. El [postmortem de rotación y revocación](https://marketnow.site/security/incidents/2026-09-08) es una referencia de evidencia operacional publicada por AliceLabs, separada de las pruebas sintéticas. Una inclusión en un registro de transparencia permite verificar un compromiso; no certifica automáticamente el significado de las afirmaciones registradas.

## 5. Límites y verificación de la API

El endpoint anunciado en el catálogo es [UTA Trust API](https://uta-trust-api.eddyflores100.workers.dev/). El contrato de interfaz se publica en [OpenAPI](https://uta-trust-api.eddyflores100.workers.dev/openapi.json), y los requisitos de pago se documentan en [metadata x402](https://uta-trust-api.eddyflores100.workers.dev/.well-known/x402.json). La [especificación de x402](https://github.com/coinbase/x402) es un punto de partida independiente para comprender el flujo de pago.

En esta sesión, las tres lecturas HTTP de metadata (`/openapi.json`, `/.well-known/x402.json`, `/v1`) devolvieron HTTP 403 desde el entorno de comprobación. No se pudo verificar la metadata vigente ni la disponibilidad del servicio de pago en vivo; no inferimos una caída general. No enviamos transacciones, no conectamos billeteras y no probamos liquidaciones. Los atributos de la oferta son los del catálogo fusionado, no una medición de producción actual. Las pruebas de contrato en un entorno autorizado deberían cubrir recepción de credenciales válidas e inválidas, rechazo de credenciales caducadas o revocadas, indisponibilidad del servicio de estado y distinción entre respuesta de verificación y autorización. Registrar fecha, versión, entorno y resultados por caso, sin secretos ni transacciones reales.

## 6. Conclusión y próximos controles

La contribución real concluye con un servicio descubrible y una estructura de catálogo válida; la evidencia técnica describe qué puede verificar un consumidor y qué debe evaluar aparte. El próximo paso técnico defendible es reproducir las suites publicadas en versiones fijadas, comparar salidas de los verificadores y probar el contrato del endpoint en un entorno de prueba accesible, documentando también cualquier rechazo o error. No es suficiente que un catálogo muestre una etiqueta "security": el consumidor debe poder comprobar la evidencia, distinguir el contexto y conservar el derecho a denegar una operación.

**Fuente de la investigación:** PR y commit fusionado, tres CSV de ese commit, guía de clasificación, manifest UTA, discusión y evaluaciones públicas NOSAI, documentación canónica UTA, RFC 8785/8032. La auditoría separa explícitamente datos observados en esta revisión, resultados históricos publicados y pruebas pendientes.
