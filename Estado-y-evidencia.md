# Estado y evidencia

> Fecha de corte: 2026-12-01 · `main` en `23d165a`. Prevalece el repositorio si hay discrepancia.

Cinco niveles, independientes entre sí (definiciones en [[Home]]). «—» significa que el nivel no aplica.

## Matriz de estado

| Componente | Desarrollo técnico | Verificación de software | Evaluación experimental | Validación científica | Publicación |
|---|---|---|---|---|---|
| Space público | Fusionado | CI: validación HTML, enlaces y navegador | — | — | Despliegue manual aprobado; último registrado 2026-11-17 (`89ca0df`). `space/` no cambia desde entonces |
| Evidence Explorer V0.1 | Fusionado | CI: `check:evidence` | — | No. Procedencia, no validación | En el Space |
| Claim-to-Source Trace V0.1 | Borrador fusionado | CI: `test:trace`, `check:trace:online` | — | No. Que un documento afirme algo no lo valida | En el Space |
| GeoImpact Evidence Copilot V0.1–V0.2.1 | Fusionado, borrador | CI: suites del Copilot y evaluación sintética | Solo datos sintéticos; ninguna revisión independiente completada | No. Veredicto **HOLD** | No publicado (local) |
| Madrid Evidence MCP v0.4 | Fusionado (PRs #9, #12, #15) | CI contra copia de Lens fijada en `f67cd47`: MCP, licencias, verificador | Ver fila de evaluación | No | No alojado. P0 **LOCAL_READY**: uso exploratorio privado |
| Spatial Investigation Studio v0.2 | Fusionado (PRs #18, #19) | CI: suites y pruebas de navegador del Studio | — | No | No alojado |
| Evaluación del agente MCP | Protocolos y resultados fusionados (Stage 2: PR #17) | CI: `eval.mjs verify` (sello) y suites v0.3 y v0.4cmp | Exploratoria: v0.1 (30 casos sellados); v0.3 licencias **MODIFY**; v0.3/v0.4 cerrada **MODIFY**; Stage 2 **MODIFY provisional** | No. La adjudicación de Stage 2 la hizo un modelo, no una persona independiente | Informes en el repositorio |
| Case Study 01 (Mahou-Calderón) | Fusionado | — | — | No. No contrastado con el portal oficial | Aprobado como demostrador técnico (2026-11-12) |
| Tourism Data Guard v0.1 | Paso A fusionado (PR #25); paso B en PR #26 (borrador) | Paso A: `test:source-card-schema` | — | — | No publicado |

La CI *Validate static lab* pasó en `23d165a` ([ejecución](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/actions/runs/46658334809)). Eso es verificación de software, no validación científica.

## Cifras de evaluación que se pueden citar, y cómo

Solo con su protocolo y sus límites:

- **v0.3/v0.4 (comparación preregistrada):** errores críticos 5/20 frente a 2/20; R4 falla en ambas versiones. Descriptivo; no permite afirmar mejora ni seguridad. [Informe de cierre](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/madrid-evidence-mcp-v04cmp-cierre.es.md).
- **Stage 2:** 6 casos adversariales × 2 repeticiones sobre v0.4 sin cambios; 0/12 errores críticos y 1/12 afirmaciones locales no soportadas. Una interpretación alternativa del límite superior E1 daría HOLD. [Informe Stage 2](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/mcp/madrid-evidence/eval/results-stage2/informe-stage2.es.md).
- Las puntuaciones del Copilot se miden sobre datos sintéticos y no son precisión en el mundo real.

## Gate P0 (cerrado el 2026-12-01)

- Dictamen **LOCAL_READY**: activación local para uso exploratorio privado en Claude Code (VS Code, macOS). No es validación científica ni autoriza P1. [Evidencia](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/issues/27#issuecomment-7311652775).
- Verificado: suites del MCP, licencias, verificador y Studio con la copia fijada de Lens; rechazo ante commit incorrecto y ante archivo alterado; llamadas a las cuatro herramientas, incluidas abstenciones e input inválido.
- Límites: Claude Desktop no probado; la guía de macOS no se ha reejecutado en una máquina limpia; el servidor se sirve desde el árbol de trabajo, así que cambiar de rama cambia el código en la siguiente sesión.

## Qué haría falta para la validación científica

No hay un plan común para todos los componentes `[X]`. Para el Copilot, el repositorio ya fija condiciones mínimas: informes reales con derechos de uso, etiquetas independientes con revisión humana y un conjunto de prueba sellado con segundo revisor (piloto de 8 informes, gate de publicación de 300). Ver [ADR 0006](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/architecture-decisions/0006-evaluation-data-and-claims-policy.md) y [ADR 0008](https://github.com/soroushkarahrodi79-oss/sk-spatial-intelligence-lab/blob/main/docs/architecture-decisions/0008-independent-review-readiness.md).
