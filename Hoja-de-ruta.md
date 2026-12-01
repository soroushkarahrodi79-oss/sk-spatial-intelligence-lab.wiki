# Componentes

> Fecha de corte: 2026-12-01 · `main` en `23d165a`. Cada sección enlaza a su documentación versionada, que prevalece sobre este resumen.

Base de enlaces: `https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/`

## Space público · `space/`

Sitio bilingüe (ES/EN) en HTML estático, sin paso de compilación ni dependencias en ejecución. Incluye el Evidence Explorer y las trazas de afirmaciones.
- Despliegue solo manual: sin disparador por push, inventario previo, aprobación explícita, entorno protegido de GitHub, tres archivos permitidos y borrado desactivado.
- Docs: [despliegue](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/deployment.md) · [rollback](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/rollback.md) · [credenciales](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/security-and-credentials.md)

## Evidence Explorer V0.1 y Claim-to-Source Trace V0.1 · `data/`

Catálogo fijado por commit con 12 registros. Cada registro tiene etiquetas separadas de procedencia, reproducibilidad, validación y revisión; no existe una insignia única de «VERIFIED». Tres registros tienen trazas: afirmación, método y limitación ligados a rangos de líneas exactos de documentos fijados.
- Límite: muestra procedencia. Que un documento fuente afirme un resultado no lo valida.
- Docs: [Explorer](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/evidence-explorer-v0.1.md) · [Trace](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/claim-trace-v0.1.md)

## GeoImpact Evidence Copilot · `geoimpact-copilot/`

Prototipo local y determinista de preguntas y respuestas sobre informes GeoImpact-CI V4/V5 en JSON. Valida la estructura, liga cada cantidad a una ruta tipada del informe, rechaza valores asociados al campo, etiqueta o unidad incorrectos y se abstiene cuando el informe no responde a la pregunta.
- Sin cliente LLM, credenciales, API ni interfaz. Veredicto **HOLD**.
- Límite: evaluado solo con datos sintéticos.
- Docs: [V0.1](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/geoimpact-evidence-copilot-v0.1.md) · [V0.2](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/geoimpact-evidence-copilot-v0.2.md) · [V0.2.1](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/geoimpact-v0.2.1-independent-review-readiness.md) · [diseño V0.3](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/geoimpact-v0.3-claude-integration-design.md)

## Madrid Evidence MCP v0.4 · `mcp/madrid-evidence/`

Servidor MCP local (stdio), solo lectura, sin LLM, red ni claves. Expone cuatro herramientas sobre cinco consultas que ya resuelve [Madrid Urban Evidence Lens](https://github.com/soroushkarahrodi79-oss/madrid-tourism-intelligence-lens): `ambito_at_point`, `ambito_snapshot_at_point`, `source_provenance` y `licences_in_lens`.
- Reutiliza el código del registro de Lens en el commit fijado `f67cd47` y comprueba el SHA-256 de 11 archivos al arrancar. Si no coinciden, no arranca.
- Límites: el pin no equivale al Lens actual. Las licencias son concedidas: no prueban obra ni apertura. Los estados administrativos no prueban avance físico.
- Docs: [README del MCP](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/mcp/madrid-evidence/README.md) · [evaluaciones](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/mcp/madrid-evidence/eval/README.md) · [guía macOS](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/madrid-evidence-mcp-macos.es.md)

## Spatial Investigation Studio v0.2 · `studio/`

Interfaz web local que arranca el MCP real y muestra lo que devuelve. Cada valor mostrado se liga a un puntero JSON de la respuesta original. v0.2 añade preguntas guiadas y un enrutador determinista en español que se abstiene (sin llamar al MCP) cuando no puede asignar la pregunta con certeza.
- Sin LLM, geocodificación ni alojamiento. Sin validar.
- Docs: [README del Studio](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/studio/README.md)

## Tourism Data Guard v0.1 · `data/sources/`

Fichas de límites de interpretación de estadísticas turísticas públicas: qué mide cada fuente, qué no, dónde se rompe la serie, bajo qué licencia se reutiliza y hasta qué tipo de afirmación llega. No es una calificación de fiabilidad.
- Siete fichas esqueleto: MITMS estudios básicos y completos, INE turismo con móviles (experimental), FRONTUR, EOH, SIT Madrid (Flujo de Visitantes) y uso público del PN Sierra de Guadarrama.
- Límite: todo el contenido de las fichas sigue pendiente `[X]`; ninguna fuente se ha leído todavía en su página oficial.
- Docs: [diseño](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/tourism-data-guard-v0.1.md)

## Case Study 01: Nuevo Mahou-Calderón

Demostrador técnico de trazabilidad fuente → afirmación con el MCP. No contrastado con el portal oficial ni validado científicamente.
- Docs: [caso de estudio](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/case-studies/01-mahou-calderon.md)

## Decisiones de arquitectura (ADR)

| ADR | Decisión |
|---|---|
| [0001](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/architecture-decisions/0001-static-html.md) | Mantener el sitio público en HTML estático |
| [0002](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/architecture-decisions/0002-manual-space-sync.md) | Sincronización manual del Space, sin borrado |
| [0003](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/architecture-decisions/0003-deterministic-spatial-evidence.md) | La evidencia espacial determinista es la autoridad |
| [0004](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/architecture-decisions/0004-local-geoimpact-evidence-copilot.md) | Copilot GeoImpact local y determinista |
| [0005](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/architecture-decisions/0005-semantic-claim-binding.md) | Vinculación semántica de afirmaciones y vocabulario cerrado |
| [0006](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/architecture-decisions/0006-evaluation-data-and-claims-policy.md) | Datos de evaluación y qué puntuaciones se pueden afirmar |
| [0007](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/architecture-decisions/0007-claude-provider-evaluation-and-v0.3-gate.md) | Especificación de evaluación de un proveedor Claude y gate V0.3 |
| [0008](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/architecture-decisions/0008-independent-review-readiness.md) | Preparación para revisión independiente antes de cualquier experimento con modelos |
