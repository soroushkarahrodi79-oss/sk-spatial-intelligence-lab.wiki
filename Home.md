# SK Spatial Intelligence Lab

**Investigación geoespacial reproducible y sistemas de inteligencia espacial con evidencia trazable.**
*Reproducible geospatial research and evidence-first spatial intelligence. This wiki is written in Spanish; the [README](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab#readme) is in English.*

> **Fecha de corte de esta wiki:** 2026-12-01 · rama `main` en [`23d165a`](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/commit/23d165a2aaf27c37d6e31f8e99b52d8043f3bbb3) (merge del PR #28).
> La fuente de verdad es el repositorio. Si esta wiki y el repositorio no coinciden, prevalece el repositorio.

[Repositorio](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab) · [Space público](https://huggingface.co/spaces/soroushkararodi/sk-spatial-intelligence-lab) · [Roadmap por gates (#27)](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/issues/27) · [Changelog](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/CHANGELOG.md) · [ADRs](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/tree/main/docs/architecture-decisions)

---

## Qué es

Un laboratorio de investigación e ingeniería con una regla central: **toda afirmación espacial debe poder rastrearse hasta un cálculo determinista e inspeccionable**. Si alguna vez se usa texto generado por un modelo, va separado de las observaciones y declara procedencia, alcance geográfico y temporal, incertidumbre y límites de interpretación.

## Qué no es

- No es un producto validado científicamente. Ningún componente tiene validación científica independiente.
- No ejecuta ningún LLM, agente, modelo de observación de la Tierra ni backend en el sitio público. El Space es HTML estático.
- No es un servicio alojado: el MCP y el Studio funcionan solo en local.
- Los elementos de la hoja de ruta son planes, no funcionalidades.

## Estado en una tabla

| Componente | Qué es | Estado a 2026-12-01 |
|---|---|---|
| Space público | Sitio estático bilingüe (ES/EN) en Hugging Face | Publicado. Último despliegue manual registrado: 2026-11-17 (`89ca0df`) |
| Evidence Explorer V0.1 | Búsqueda estática sobre un catálogo fijo de 12 registros | Publicado en el Space. Procedencia, no validación |
| Claim-to-Source Trace V0.1 | Afirmación → líneas exactas de un documento fijado por commit (3 registros) | Borrador; visible en el Space |
| GeoImpact Evidence Copilot V0.1–V0.2.1 | Preguntas y respuestas deterministas sobre informes V4/V5 | Prototipo local. Veredicto **HOLD** |
| Madrid Evidence MCP v0.4 | Servidor MCP local, solo lectura, 4 herramientas sobre el registro de Lens | Prototipo local. Gate P0: **LOCAL_READY** (uso exploratorio privado) |
| Spatial Investigation Studio v0.2 | Interfaz local sobre el MCP real, con abstención explícita | Prototipo local. Sin validar |
| Evaluación del agente MCP | Estudios exploratorios v0.1, v0.3, v0.3/v0.4 y Stage 2 | Veredicto **MODIFY** (Stage 2: MODIFY provisional) |
| Tourism Data Guard v0.1 | Fichas de límites de interpretación de estadísticas turísticas públicas | Paso A fusionado (PR #25); paso B en PR #26 (borrador abierto). Fichas con contenido pendiente `[X]` |

Detalle y evidencia de cada fila: [[Estado y evidencia]] · Descripción técnica: [[Componentes]]

## Cómo leer el estado

En este laboratorio son cinco cosas distintas y ninguna implica la siguiente:

1. **Desarrollo técnico:** el código o el documento existe y está fusionado en `main`.
2. **Verificación de software:** las pruebas automáticas pasan (CI *Validate static lab*). Demuestra que el software hace lo que sus pruebas comprueban, no que sus resultados sean ciertos.
3. **Evaluación experimental:** un estudio con protocolo mide el comportamiento (por ejemplo, de un agente con el MCP). Sus cifras valen para esa muestra y ese protocolo.
4. **Validación científica:** contraste independiente de los resultados frente a una referencia adecuada. **Pendiente en todos los componentes.**
5. **Autorización de publicación:** decisión expresa del propietario de publicar algo (despliegue manual con aprobación).

**Una CI en verde no es validación científica.** Un hash correcto demuestra identidad con los archivos fijados, no corrección de los resultados.

## Flujo de datos (conceptual)

```text
Fuentes oficiales -> Madrid Urban Evidence Lens (app pública, repositorio propio)
                  -> Madrid Evidence MCP (local) -> Spatial Investigation Studio (local)

La evaluación del agente estudia cómo se comporta un modelo con las herramientas MCP;
no forma parte de la ruta de datos.
```

Diagrama conceptual, no de despliegue. Lens es la fuente canónica de cálculos y evidencia; SK Lab es la interfaz transversal.

## Empezar en local

Requisitos: **Node.js 22 o superior**. Las dependencias son solo de desarrollo y están fijadas en `package-lock.json`.

```sh
npm ci
npm test
```

- `npm test` necesita Chromium para las pruebas de navegador (`npx playwright install chromium`).
- Las suites del MCP y del Studio necesitan la variable `MADRID_LENS_ROOT` apuntando a una copia de Lens en el commit fijado ([`lens-pin.json`](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/mcp/madrid-evidence/lens-pin.json)). Sin ella fallan, como está previsto.
- Configuración del MCP en macOS con VS Code y Claude Code: [guía](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/madrid-evidence-mcp-macos.es.md). No se ha reejecutado desde cero en una máquina limpia.

## Principios de integridad

1. Los hechos espaciales salen de cálculos deterministas e inspeccionables.
2. La salida de un modelo nunca se presenta como observación.
3. Toda afirmación lleva procedencia, alcance, incertidumbre y límites.
4. El estado es multidimensional: «sin revisar» significa sin revisar.
5. Ante la duda, el sistema se abstiene en lugar de adivinar.
6. Nada de la hoja de ruta se describe como implementado.

## Sostenibilidad

- **Hecho:** el sitio público es HTML estático sin backend, base de datos ni servicio de modelos ([ADR 0001](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/architecture-decisions/0001-static-html.md)). La hoja de ruta prohíbe añadir backend, base vectorial o API de pago hasta que una necesidad de investigación medida lo justifique.
- **Inferencia:** esas decisiones mantienen bajo el consumo operativo del laboratorio. No se ha medido.
- **Hecho:** Tourism Data Guard incluye una ficha sobre el uso público del Parque Nacional de la Sierra de Guadarrama, todavía con contenido pendiente `[X]`.
- **Pendiente:** el repositorio no declara un objetivo de sostenibilidad ni indicadores. `[X]`

## Pendientes conocidos

| Tema | Estado |
|---|---|
| Licencia | Sin licencia publicada: todos los derechos reservados por defecto. Decisión pendiente `[X]` |
| Protección de `main` | Sin protección de rama. Decisión pendiente `[X]` |
| Validación científica independiente | Pendiente en todos los componentes |
| Claude Desktop | No configurado ni probado (P0 se cerró con Claude Code) |
| Gate P1 (repin del MCP al Lens actual) | No iniciado; requiere autorización expresa |
| Forma de citar el proyecto | Sin archivo de cita `[X]` |
| Contacto | `[X]` |

## Mapa de la wiki

- [[Home]]: esta página.
- [[Estado y evidencia]]: estado de cada componente en los cinco niveles, con enlaces a la evidencia.
- [[Componentes]]: qué hace cada pieza, dónde está y sus límites.
- [[Hoja de ruta]]: gates P0–P4, etapas GeoAI y Tourism Data Guard.

---

*Autor: Soroush Karahrodi. Esta wiki es una capa de orientación: no sustituye la documentación versionada del repositorio ni se revisa mediante pull requests.*
