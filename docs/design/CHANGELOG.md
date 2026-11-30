# Skyroute Marketing Lakehouse Changelog

Newest first. One `##` heading per day with activity. Write outcomes, not implementation steps. This file is appended to, never rewritten, and is not loaded by default.

## 2026-11-12

### platform-blueprint — Sesión 1: base de la memoria de diseño
- Scaffold de `docs/design/` (CONTEXT, README, CHANGELOG) y del topic `platform-blueprint`; documentación en español.
- Nueve Conventions de proyecto extraídas del blueprint y aprobadas por el owner (Table format, Medallion layers, Compute split, Orchestration runtime, Region, No hourly-billed resources, IaC only, Apply gate, Idempotency). Apply gate: el owner corre `terraform plan` él mismo.
- README de diseño con las 8 fases del blueprint (sin topics) y 5 decisiones abiertas.
- Deliverable `platform-blueprint/current/project/README.md` (descripción de producto).
- Quitados del índice los `.DS_Store` versionados; `.gitignore` queda para la sesión 2.
- Falta `.claude/agents/adversarial-reviewer.md` (lo necesita reppit-propose); se crea en la sesión 2.

### Files (skyroute, rama main)
- `docs/design/CONTEXT.md`, `README.md`, `CHANGELOG.md` (new)
- `docs/design/platform-blueprint/context.md`, `current/project/README.md` (new)
- `.DS_Store` ×5 (deleted)

### agent-workflow — Sesión 2: archivos raíz del repo
- Nuevo topic `agent-workflow` (cubre esta sesión y la siguiente).
- Dos Conventions nuevas aprobadas por el owner: Single design writer y Read-only subagents (con excepción para los implementers de `reppit-implement`). Ruling del topic: AGENTS.md budget. Los traspasos en el chat se quedan como regla de la skill `design-memory`, sin ruling.
- Escritos `AGENTS.md` (120 líneas), `CLAUDE.md`, `README.md` raíz y `.gitignore`; `docs/design/` sigue versionado entero.

### Files (skyroute, rama main, sin commit)
- `AGENTS.md`, `CLAUDE.md`, `README.md`, `.gitignore` (new)
- `docs/design/agent-workflow/context.md` (new)
- `docs/design/CONTEXT.md`, `README.md`, `CHANGELOG.md` (modified)

### agent-workflow — Sesión 3: agentes, permisos y hooks; topic cerrado
- Promoted ruling "AGENTS.md budget" from agent-workflow to Conventions.
- Nueva Convention "Git workflow" (antes solo en `AGENTS.md` § Git, que se quita).
- Agentes en `.claude/agents/`: `infra-lead` (sesión principal), `adversarial-reviewer` (sin Bash) y cinco subagentes de solo lectura (`aws-researcher`, `terraform-researcher`, `security-reviewer`, `cost-guard`, `cicd-researcher`). Sin implementer con nombre: `reppit-implement` no lo espera.
- La doc oficial dice que los subagentes pueden anidar por defecto (hasta 3 niveles): se fija `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=1` y ningún subagente tiene la herramienta Agent; `CLAUDE.md` corregido.
- `.claude/settings.json`: deny de `terraform plan/apply/destroy/import/state` (también con `-chdir`), `aws` y lectura de `.env*` y `*.tfvars`; ask para commit/push; allow de fmt/validate/tflint/checkov, git de lectura y `design_check.py`. Hooks Stop (`design-check-on-stop.sh`) y PostToolUse (`terraform-fmt.sh`).
- `session-orchestration` no se usa en el proyecto (choca con Single design writer).
- Pruebas: `aws --version` denegado; Stop hook silencioso con 0 FAIL y bloqueante en una copia con un FAIL.

### Files (skyroute, rama main, sin commit)
- `.claude/agents/*.md` ×7, `.claude/settings.json`, `.claude/hooks/terraform-fmt.sh` (new)
- `AGENTS.md`, `CLAUDE.md` (modified)
- `docs/design/CONTEXT.md`, `README.md`, `CHANGELOG.md`, `agent-workflow/context.md` (modified)

### reppit-orchestration — Adopción de session-orchestration para RePPIT
- Decisión del owner: las etapas RePPIT se ejecutan con `session-orchestration`. Va en el topic nuevo `reppit-orchestration`; `agent-workflow` sigue cerrado.
- Ruling reversal: "Single design writer" (solo el agente principal escribe en `docs/design/`) → "Design write ownership" (el orquestador escribe los archivos de proyecto, los context.md, `## Decision` y los movimientos entre carpetas; cada stage file tiene como autor al subagente de su brief).
- Ruling reversal: "Read-only subagents" (solo lectura salvo implementers) → "Subagent roles" (investigadores y revisores de solo lectura; autores y ejecutores escriben solo en las rutas de su brief; ninguno tiene Agent).
- Nuevas Conventions: "Skills location" y "Simple shell commands". `AGENTS.md` nombra 15 Conventions (120 líneas, dentro de AGENTS.md budget).
- Agentes: nuevos `stage-author` y `executor` (implementer de `reppit-implement`); `infra-lead` pasa al contrato de orquestador; "Reviewer sin Bash" actualizada (lo no comprobado lo ejecuta `executor`); todos los agentes en Sonnet 5.5.
- `settings.json`: allow de `WebSearch`, `WebFetch` por dominio de documentación oficial, `Edit(/docs/design/*/working/**)`, `pytest` y `ruff`. Los deny del Apply gate no cambian y tienen precedencia.
- Abierta: quién ejecuta la verificación (choque de `reppit-implement` y `reppit-test` con "Subagent roles").
- `platform-blueprint` cerrado.

### Files (skyroute, rama main, sin commit)
- `.claude/agents/stage-author.md`, `executor.md`, `docs/design/reppit-orchestration/context.md` (new)
- `.claude/agents/*.md` ×7, `.claude/settings.json`, `AGENTS.md`, `CLAUDE.md` (modified)
- `docs/design/CONTEXT.md`, `README.md`, `CHANGELOG.md`, `agent-workflow/context.md`, `platform-blueprint/context.md` (modified)

### reppit-orchestration — Verificación y modelos
- Decisión del owner (opción b): nueva Convention "Verification ownership"; fila retirada de Open decisions (Accepted).
- Ruling reversal "Modelo de los agentes": antes todos los agentes con `model: sonnet` (Sonnet 5.5); ahora `model: inherit` y el modelo se fija en cada prompt de sesión (contrato 4 de `session-orchestration`).
- `AGENTS.md` nombra 16 Conventions (121 líneas).
- Prueba de `stage-author` en segundo plano no ejecutada: los agentes de `.claude/agents/` no están cargados en esta sesión (`Agent type 'stage-author' not found`). Pendiente en una sesión nueva; `reppit-orchestration` sigue abierto.

### Files (skyroute, rama main, sin commit)
- `.claude/agents/*.md` ×9, `AGENTS.md` (modified)
- `docs/design/CONTEXT.md`, `README.md`, `CHANGELOG.md`, `reppit-orchestration/context.md` (modified)

### reppit-orchestration — Smoke test y cierre del topic
- Prueba superada: `stage-author` (Sonnet), lanzado en segundo plano, escribió `working/smoke.md` con Write sin bloqueo de permisos; archivo borrado tras comprobarlo.
- Retirado el problema conocido "agentes no cargados en la sesión que los creó". Topic `reppit-orchestration` cerrado (Done).

### Files (skyroute, rama main, sin commit)
- `docs/design/CONTEXT.md`, `README.md`, `CHANGELOG.md`, `reppit-orchestration/context.md` (modified)

### foundations — Topic abierto (Fase 1)
- Scaffold de `foundations/context.md`; Fase 1 pasa a In progress en README. Siguiente: Research.

### Files (skyroute, rama main, sin commit)
- `docs/design/foundations/context.md` (new)
- `docs/design/CONTEXT.md`, `README.md`, `CHANGELOG.md` (modified)

### foundations — Research (sesión infra-lead)
- `working/research.md` consolidado a partir de cuatro notas de área (terraform-layout, cicd-oidc, iam-security, account-cost); una ronda de revisión (adversarial-reviewer GO-WITH-FIXES, security-reviewer, cost-guard) y corrección de 22 hallazgos.
- Siete tensiones con Conventions registradas sin resolver (Region en el alta nueva de AWS, Budgets global, revisores de environments según plan de GitHub, bucket de state frente a IaC only, Apply gate frente al criterio de la Fase 1, cobros horarios de KMS, orden budget/backend). Decisión abierta "Plan de cuenta AWS" documentada, no decidida. Siguiente: Propose.
- Datos del owner añadidos a `research.md`: repo `javiladino/skyroute` creado 2026-11-12 (formato `sub` inmutable) y público; cuenta AWS existente en eu-west-3. Tensiones 1 (Region en el alta) y 3 (revisores de environments) resueltas por dato del owner.
- Conventions Region y Apply gate aclaradas con el owner (grill-me): servicios globales exentos de Region; GitHub Actions publica `plan` en cada PR; excepción única de bootstrap aplicada por el owner en local. Resueltas las tensiones 2, 4, 5 y 7; KMS queda para Propose.

### Files (skyroute, rama infra-foundations, sin commit)
- `docs/design/foundations/working/research.md`, `working/research/{terraform-layout,cicd-oidc,iam-security,account-cost}.md` (new)
- `docs/design/CONTEXT.md`, `CHANGELOG.md`, `foundations/context.md` (modified)

### foundations — Propose (sesión infra-lead)
- `working/proposal.md` con tres propuestas (mínimo coste; postura gestionada con Organizations e Identity Center; intermedia), una ronda de revisión (adversarial-reviewer GO-WITH-FIXES, security-reviewer, cost-guard) y corrección de todos los hallazgos.
- El owner eligió P1 con dos roles de CI: Ruling Foundations design. Decisión abierta "Plan de cuenta AWS" cerrada: Free, Paid aplazado. Siguiente: Plan.

### Files (skyroute, rama infra-foundations, sin commit)
- `docs/design/foundations/working/proposal.md` (new)
- `docs/design/CONTEXT.md`, `README.md`, `CHANGELOG.md`, `foundations/context.md` (modified)

## 2026-11-13

### foundations — Plan (sesión infra-lead)
- `working/plan.md`: 7 fases, la última solo del owner y la CI; una ronda de revisión (adversarial-reviewer GO-WITH-FIXES, security-reviewer, cost-guard) y corrección.
- Conventions IaC only y Apply gate aclaradas con el owner: excepción para los recursos previos al bootstrap (usuario, grupo y pertenencia importados; budget y bucket manuales que borra el owner); "los roles de CI". El bucket manual está en eu-north-1 y no se adopta.

### Files (skyroute, rama infra-foundations, sin commit)
- `docs/design/foundations/working/plan.md` (new)
- `docs/design/CONTEXT.md`, `CHANGELOG.md`, `foundations/context.md` (modified)

### foundations — Implement, fases 1-6 (sesión infra-lead)
- Bootstrap de Terraform (budget, bucket de state, OIDC, roles `ci-plan`/`ci-apply` con boundary, imports del usuario del owner), backends de dev y prod, workflows de plan y apply, `.tflint.hcl`, runbook y comandos de `AGENTS.md`. fmt, validate y tflint pasan; checkov y la Fase 7 quedan para la CI y el owner.

### Files (skyroute, rama infra-foundations, sin commit)
- `infra/terraform/**`, `.github/workflows/terraform-{plan,apply}.yml`, `docs/runbooks/foundations-bootstrap.md` (new)
- `AGENTS.md`, `docs/design/foundations/working/plan.md` (modified)

### foundations — Test (sesión infra-lead)
- `working/test.md`: 57 PASS, 0 FAIL, 5 PENDIENTE de evidencia del owner o la CI (checkov, budget, plan del bootstrap, criterio de Fase 1, environments). Revisión GO-WITH-FIXES; aplicados 4 skips de checkov justificados y dos notas del runbook. Veredicto PENDIENTE hasta la Fase 7.

### Files (skyroute, rama infra-foundations, sin commit)
- `docs/design/foundations/working/test.md` (new)
- `infra/terraform/bootstrap/state_bucket.tf`, `docs/runbooks/foundations-bootstrap.md`, `docs/design/CONTEXT.md`, `CHANGELOG.md`, `foundations/context.md` (modified)

### foundations — Fase 7, pasos 1-2 (owner)
- Bootstrap aplicado por el owner: los primeros recursos AWS gestionados por Terraform existen (bucket de state en eu-west-3, OIDC, roles de CI, budget) y el state del bootstrap está migrado a S3 (verificado por el owner: `state list` con 18 recursos, `plan` sin cambios; state local borrado). Evidencia del plan en `evidence/bootstrap-plan.txt`; B9 PASS. Se había registrado la migración antes de estar hecha; corregido con esta verificación.

### Files (skyroute, rama infra-foundations, sin commit)
- `docs/design/foundations/evidence/bootstrap-plan.txt`, `infra/terraform/bootstrap/backend.tf` (new)
- `docs/design/foundations/working/test.md`, `CONTEXT.md`, `CHANGELOG.md`, `foundations/context.md` (modified)

### foundations — checkov en la PR
- Nueva Convention Bootstrap identity: el usuario de arranque con `AdministratorAccess` es un riesgo aceptado; CKV_AWS_273 y CKV_AWS_274 se omiten solo en sus dos recursos. checkov local con el comando de la CI: 35 passed, 0 failed, 6 skipped. Corregido en `test.md` el PASS engañoso (greps estáticos, no ejecuciones de checkov).

### Files (skyroute, rama infra-foundations)
- `infra/terraform/bootstrap/owner_user.tf`, `AGENTS.md`, `docs/design/CONTEXT.md`, `CHANGELOG.md`, `foundations/context.md`, `foundations/working/test.md` (modified)

### foundations — B6 (owner)
- Budget de Terraform verificado con `evidence/describe-budgets.json`; el budget manual de 1 USD y el bucket manual de eu-north-1 están borrados. Con las salidas de cifrado (AES256) y versionado (Enabled) del bucket de state que aportó el owner, B6 pasa a PASS.

### foundations — PR #1 fusionada
- Criterio de la Fase 1 cumplido: la PR muestra el plan de Terraform y el merge lo aplica (runs 43446309534 y 43449637195). Test FAIL por A10: el environment `prod` no tiene revisor obligatorio y apply-prod se aplicó sin aprobación.
- Corregido por el owner (revisor obligatorio en `prod`, sin bypass de admins) y verificado con `gh`. Test PASS: 65 de 65.

### foundations — Topic cerrado (Fase 1 hecha)
- Deliverables en `current/` (`plan.md`, `test.md`); research, notas de área y propuesta en `archive/`. Status Done; README actualizado (Fase 1 Done).

### Files (skyroute, rama docs/foundations-close)
- `docs/design/foundations/{working → current}/{plan,test}.md`, `{working → archive}/{research.md,research/*,proposal.md}` (moved)
- `docs/design/CONTEXT.md`, `README.md`, `CHANGELOG.md`, `foundations/context.md`, `foundations/current/test.md` (modified)

### foundations — Aprobación manual de prod verificada
- En el merge de la PR #2, apply-prod esperó la aprobación del owner en el environment `prod` y después se aplicó (run 43462639280). Follow-up resuelto en `current/test.md`.

### Files (skyroute, rama docs/foundations-prod-approval)
- `docs/design/foundations/current/test.md`, `CONTEXT.md`, `CHANGELOG.md`, `foundations/context.md` (modified)

### Files (skyroute, rama infra-foundations)
- `docs/design/foundations/evidence/describe-budgets.json` (new)
- `docs/design/foundations/working/test.md`, `CONTEXT.md`, `CHANGELOG.md`, `foundations/context.md` (modified)

### generator-landing — Topic abierto (Fase 2)
- Scaffold del topic `generator-landing` (Fase 2 — Generador y landing) en la rama `docs/generator-landing-research`.
- Research: cinco notas de área y `working/research.md`, revisado en una ronda (adversarial, seguridad y coste) y corregido. Quedan 22 tensiones con las Conventions, sin resolver. Hallazgo verificado sobre la Fase 1: `ci-apply` (trust `environment:dev`) puede escribir el state de prod, y `dev` tiene `can_admins_bypass: true` (T17). Pendiente: visto bueno del owner.
- El owner aprobó Research y decidió en grill-me 10 puntos (Ruling Research decisions en `generator-landing/context.md`). Entre ellos: el histórico de `landing/` se regenera bajo demanda y el backfill lo hace la Lambda; se separan `ci-apply-dev` y `ci-apply-prod`; se crea una `workload-boundary` propia; el bucket de datos va sin versioning y con SSE-S3; el schedule queda ENABLED solo en prod; la cuenta sigue en plan Free.
- Convention Apply gate aclarada: el owner re-aplica `bootstrap/` en cada cambio, con el state remoto y su plan como evidencia; la CI nunca aplica bootstrap.
- Nuevo `findings.md` con 3 entradas. Nueva decisión abierta: credenciales de AWS para lo que corre en local.
- Acciones del owner: `can_admins_bypass: false` en `dev`, verificado. Plan Free ACTIVE, con 170,55 USD y vencimiento el 2027-01-22. Budget con `IncludeCredit: false`. Las dos salidas están en `generator-landing/evidence/`. Nueva decisión abierta: paso a Paid.

### Files (skyroute, rama docs/generator-landing-research, sin commit)
- `docs/design/generator-landing/context.md`, `working/research.md`, `working/research/{generator-data,lambda-eventbridge,postgres-local,landing-s3,ci-permissions}.md` (new)
- `docs/design/findings.md` (new)
- `docs/design/CONTEXT.md`, `docs/design/README.md`, `docs/design/CHANGELOG.md` (modified)

### generator-landing — Propose
- `working/proposal.md` con 3 propuestas, revisadas (adversarial, security, cost-guard) y corregidas. El owner eligió la Propuesta 1: un módulo, zip con stdlib, arm64 y `ci-apply-dev`/`ci-apply-prod`.
- Nuevo Ruling Propose decisions: `-lock=false` obligatorio en `ci-plan` y una boundary de workload por entorno.

### Files (skyroute, rama docs/generator-landing-propose, sin commit)
- `docs/design/generator-landing/working/proposal.md` (new)
- `docs/design/generator-landing/context.md`, `docs/design/CONTEXT.md`, `docs/design/README.md`, `docs/design/CHANGELOG.md` (modified)

### generator-landing — Plan
- `working/plan.md`: 10 fases para la Propuesta 1. La transición de `ci-apply` se hace en dos re-applies de bootstrap que ejecuta el owner (Fases 5 y 8); el backfill y el schedule también son del owner (Fase 10).
- Una ronda de revisión: adversarial (NEEDS-REVISION), security y cost-guard. Los 28 hallazgos están aplicados. El owner aceptó todas las opciones por defecto y aprobó el plan (Ruling Plan decisions).

### Files (skyroute, rama docs/generator-landing-plan, sin commit)
- `docs/design/generator-landing/working/plan.md` (new)
- `docs/design/generator-landing/context.md`, `docs/design/CONTEXT.md`, `docs/design/CHANGELOG.md` (modified)

## 2026-11-14

### generator-landing — Implement, Fases 1-8
- Generador OTA con stdlib y Postgres local en `main` (#7/#9). Plan de PR con `-lock=false` (#8).
- Transición de los roles de CI, creando antes de destruir. Fases 4 y 5: `ci-apply-dev`/`ci-apply-prod`, boundaries de workload y bloqueo público de S3 de la cuenta (#10). Fase 6: workflow con los roles nuevos (#11). Fases 7 y 8: retirada de `ci-apply` (#12, #13). T17 queda cerrada.
- Nuevo Ruling Implement decisions: la cuota de Lambda es 10, así que no hay concurrencia reservada hasta que AWS la suba (petición por Terraform en `bootstrap/`; PR-Q después). La `description` de `ci-boundary` es inmutable.
- `working/test.md` nace como registro de evidencia en curso, con las Fases 1-8 y PC6.

### Files (skyroute, rama infra/generator-landing-lambda-quota, sin commit)
- `infra/terraform/bootstrap/lambda_quota.tf` (new)
- `docs/runbooks/foundations-bootstrap.md`, `docs/design/generator-landing/working/plan.md`, `docs/design/generator-landing/working/test.md`, `docs/design/generator-landing/context.md`, `docs/design/CONTEXT.md`, `docs/design/CHANGELOG.md` (modified)

### bronze-silver — Topic abierto
- Scaffold del topic de la Fase 3 (Bronze y Silver con Spark + Iceberg) en la rama `docs/bronze-silver-research`; Research lanzado.

## 2026-11-19

### generator-landing — Test en PASS
- Cuota de Lambda aprobada (1000) y backfill del día D con 96 objetos: el veredicto de `working/test.md` pasa a PASS. PR-Q (#20) fusionada y aplicada (run 44540251360): concurrencia reservada de 1 en prod (TS-C2c PASS).

### generator-landing — Topic cerrado (Done)
- Fase 2 hecha: `plan.md` y `test.md` a `current/`, Research y Propose a `archive/`. Ruling Foundations design enmendado: tres roles de CI y boundaries de workload por entorno.

### bronze-silver — Research revisado
- `working/research.md` pasó una ronda de revisión (adversarial GO-WITH-FIXES, security, cost) y tiene los hallazgos aplicados: 14 tensiones. Las de más peso: sin sesiones de varios eventos, el backfill caduca entero hacia el 2026-12-14, sin historial para SCD2, sin permisos de Glue ni Athena, y `_ingested_at` frente a Idempotency.

## 2026-11-20

### bronze-silver — Grill-me del Research
- El owner aprobó el gate del Research. El grill-me resolvió 13 decisiones, recogidas en el Ruling Research decisions: Spark en local con Glue solo en demos, rol `local-data` con MFA, Bronze con reemplazo de partición y Silver CoW, checks WAP en PySpark con YAML, `_ingested_at` por fecha lógica, export de Reservas y tipos del BCE a `landing/`, workgroup de Athena con corte de 100 MB, PR de bootstrap primero y PII con HMAC. Quedan aceptadas cuatro decisiones abiertas del README.

### bronze-silver — Propose decidido
- `working/proposal.md` con 3 propuestas, una revisión adversarial y una comprobación de coherencia contra el Ruling, con sus hallazgos aplicados. El owner eligió la Proposal 2 (por tabla de extremo a extremo, PySpark de pip). Ruling Research decisions enmendado: export desde `bookings_history`, relanzar independiente del orden y tipo de cambio por `created_at`.

### bronze-silver — Plan escrito y revisado
- `working/plan.md`: 8 fases (bootstrap, módulo lakehouse, generador, Bronze, Reservas, FX, clickstream, demo en Glue). Revisión adversarial NEEDS-REVISION con sus hallazgos aplicados. Nuevo Ruling Plan decisions (9 recomendaciones aceptadas). Glue Flex en eu-west-3 confirmado a 0,29 USD/DPU-h.

### Convention Medallion layers enmendada
- Las bases Glue pasan a ir por entorno, `skyroute_<env>_{bronze,silver,gold,ops}`. Motivo: con las bases compartidas, los roles de dev podían borrar o reescribir tablas de prod (hallazgo H1 de security-reviewer en la PR 1 de bronze-silver).

### bronze-silver — Fase 1 (bootstrap) implementada
- Permisos de CI y boundaries para Glue, Athena, SSM y KMS, PassRole acotado a `glue-job` y `scripts/*` exento del Deny de ci-plan. Dos rondas de security-reviewer, la última con OK para re-aplicar.

## 2026-11-21

### bronze-silver — Fase 2 (módulo lakehouse) aplicada
- PR #26 fusionada y aplicada por CI en dev y prod: bases Glue `skyroute_<env>_{bronze,silver,ops}`, workgroup Athena con corte de 100 MB, parámetro HMAC con `value_wo` y roles `glue-job` y `local-data` (este solo en dev). 0 destroy.
- Gate de MFA en PASS: `skyroute-dev-local-data` se asume desde `aws login` con MFA.

### bronze-silver — Fase 3 (generador) verificada
- Generador con sesiones por cliente y reservas con varias versiones, trigger `bookings_history`, export diario idéntico byte a byte y FX del BCE (un archivo por día natural, enmienda del Ruling Plan decisions). `ruff.toml` en la raíz. 52 tests en verde y G3 comprobado contra Postgres.
- PR #28 aplicada en dev y prod. La Lambda de prod también pasó al generador nuevo, en contra de lo previsto; el owner lo aceptó y el Ruling Plan decisions quedó enmendado.

### bronze-silver — Fase 4 (Bronze genérico e histórico en dev)
- Ingesta Bronze en Spark con Iceberg y Glue: esquema explícito por fuente y rangos `--from/--to` con un commit por día (PR #30). Runbook del gate Histórico (PR #31).
- El owner ejecutó el runbook. Bronze de dev tiene 182 días de clickstream, bookings y fx (Athena). R=2026-11-21. Clickstream se reanudó una vez por la sesión MFA de 1 h. La espera del paso 7 del runbook tenía una carrera y se corrigió.

### bronze-silver — Fase 5 (Silver de Reservas)
- `bookings_scd2` (SCD2 por `(booking_id, history_id)` con cierre acotado y precondición de `changed_at` dentro de D) y `bookings_current`, escritos con WAP. Hay un check de una sola `is_current` por reserva y `amount` es decimal(12,2) HALF_EVEN. 32 tests en verde y `ruff.toml` excluye `.claude/`.

### bronze-silver — Fase 6 (Silver FX)
- `fx_daily` (copia el día D con `rate_per_eur` y `source_date`, sin arrastre en Silver) y `bookings_eur` (tipo del día UTC de `created_at`, HALF_EVEN, UPDATE solo con una versión más nueva), escritos con WAP. Decisiones del owner: renombrar el tipo y no arrastrar en Silver. 92 tests en verde (generators + spark).

### bronze-silver — Fase 7 (Silver clickstream)
- `events` (deduplicado, email → HMAC sobre `lower(trim(email))`) y `sessions` (hueco > 30 min, tope de 24 h, reescritura de [D-4, D]), escritos con WAP. Dos revisiones adversariales: la primera NEEDS-REVISION por los tardíos que cruzaban medianoche; las decisiones del owner están en plan.md §5 y §8. 110 tests en verde.

### bronze-silver — Fase 8 (mantenimiento y Glue), verificada en local
- `expire_snapshots` y `rewrite_data_files`; 7 jobs Glue 5 Flex en el módulo `lakehouse` con scripts, zip y YAML en `scripts/`; `spark-tests.yml` en CI; comandos de AGENTS.md. Revisiones: adversarial, security y cost-guard, todas con notas, ya aplicadas. Glue 5.0 no trae PyYAML y se añadió como módulo. Deuda aceptada: un log group de Glue por entorno (necesita `bootstrap/`). 126 tests en verde. Faltan el apply y la demo.

## 2026-11-22

### bronze-silver — Fase 8: apply y demo en Glue
- PR #36 aplicada en dev y prod. La demo del owner encontró cuatro fallos solo de Glue, corregidos en PRs #37-#41: `__init__.py` para zipimport, argumentos de runtime e internos no documentados, diagnóstico de argumentos rechazados y `SystemExit: 0` tratado como FAILED. `silver-fx_daily` y `silver-bookings_eur` en SUCCEEDED; Athena y local coinciden (132 filas, 109297.89 €). 142 tests en verde. Pendiente: coste en Cost Explorer (2026-11-23). Finding nuevo sobre Glue 5.0 Flex en `findings.md`.

## 2026-11-23

### bronze-silver — coste de la demo sin confirmar
- Cost Explorer da 0 USD de AWS Glue del 21 al 23 de noviembre, pero con `Estimated: true` (retraso de facturación). El owner reconsultará; la fila 8.4 de `test.md` y el cierre del topic quedan pendientes.
- Guía de demo nueva: `docs/runbooks/demo-recorrido-fases-1-3.md` (generador → landing → Bronze → Silver → Athena).

### gold-dbt — Fase 4 abierta, Research hecho
- Topic `gold-dbt` creado. `working/research.md` con una ronda adversarial (GO-WITH-FIXES, hallazgos aplicados): Silver no tiene gasto publicitario, canal, ruta, fecha de viaje ni eventos de funnel, y los tres modelos de atribución coincidían con el generador actual.
- Grill-me de 10 preguntas: el generador se amplía en un único backfill (ad_spend, recorridos multi-campaña, ruta y fecha, funnel ordenado); rol `local-dbt`; CI de dbt sin AWS; CRM aplazada a la Fase 7 (Ruling Research decisions).
- Propose: tres propuestas con dos rondas adversariales; el owner eligió la Proposal 1 (recrear Bronze y Silver, generador y después dbt, spike de dbt-athena) y aprobó la Ruling Bronze rebuild exception (DROP de un solo uso en dev y en prod).
- Plan: `working/plan.md` (fases 0a-7) revisado por security-reviewer, cost-guard y dos rondas adversariales. Ruling Plan decisions: workgroup propio `skyroute-<env>-dbt`, `local-data` temporal en prod para el rebuild, backfill en Spark local (en Glue costaría 20-60 USD) y `ad_spend` local.
- Implement: fases 0a (bootstrap, aplicada por el owner) y 0b (módulo lakehouse, aplicada por CI) en PASS; PRs #43-#45. O17 con simulate-principal-policy: explicitDeny de local-dbt sobre landing, bronze y silver. Detectada deriva perpetua de BUCKET_NAME en la Lambda del generador (previa a la Fase 4).
- Spike 0c en PASS (rama spike/gold-dbt-0c): merge Iceberg con pre_hook DELETE e incremental_predicates en dbt-athena 1.11.2, materialización table y full-refresh con local-dbt, idempotente (132/132), 45 KB en Athena, sin permisos IAM que falten. Deriva: bookings_eur en lugar de sessions (no existe en dev). El perfil de local-dbt necesita mfa_serial.
- Deriva BUCKET_NAME de la Lambda del generador resuelta: el Deny kms:Decrypt de los roles de CI ocultaba sus variables de entorno. Allow acotado por ViaService lambda y FunctionArn skyroute-<env>-* en ci-plan y ci-apply-{dev,prod}, y techo en ci-boundary (6.068 de 6.144 caracteres tras compactar). Bootstrap aplicado por el owner (PR #47); plan de CI sin cambios en dev y prod. Finding nuevo.

## 2026-11-24 — gold-dbt: fase 1 en PASS

- PR #48 (pausa del schedule de prod) aplicada en prod; PR #49 (generador de la Fase 4) fusionada y desplegada en dev y prod (run 45361072667).
- Umbral multi-campaña del test al 50 %, decisión del owner. Evidencia de la fase 1 en `gold-dbt/working/test.md` (rama `docs/gold-dbt-1-evidence`). Siguiente: fase 2.

## 2026-11-24 — gold-dbt: fase 2 en PASS

- PR #50 (Spark: `ad_spend`, ruta y fecha en reservas, guard `schema_mismatch`, Glue job `silver-ad_spend_daily`) fusionada y aplicada en dev y prod (run 45372615727, 3 added y 11 changed por entorno). Reviews: cost-guard OK, security apto, adversarial GO-WITH-FIXES corregido en 96dc5a1. Evidencia en `gold-dbt/working/test.md`. Siguiente: fase 3.

## 2026-11-24 — gold-dbt: fase 3 en PASS

- PR #52 (`rebuild_tables`, runbook del backfill, `boto3==1.34.131`, `--from/--to` en `ota.ad_spend` y `ota.export_bookings`; enmienda de alcance del owner) y PR #53 (`glue:DeleteTable` de `local-data` solo en bronze y silver) fusionadas y aplicadas. Evidencia de las fases 2 y 3 en `gold-dbt/working/test.md`. Deuda: Create/UpdateTable de `local-data` sobre gold. Siguiente: fase 4 (backfill de dev, owner).

## 2026-11-30 — proyecto parado y AWS desmontado

- gold-dbt fase 4: el backfill de Silver de dev en Spark local no pudo terminar; cada tramo moría a la hora por el límite de sesión de `local-data`. PR #55 (sesión de 12 h en dev) y PR #56 (`iam:UpdateAssumeRolePolicy` para `ci-apply`) fusionadas y aplicadas, pero AWS limita a 1 h los roles asumidos desde `aws login` (role chaining; `findings.md`).
- El owner para el proyecto. Desmontaje completo según `docs/runbooks/aws-teardown.md` (adversarial-reviewer GO-WITH-FIXES, corregido): buckets vaciados; destroy de prod (38), dev (40, con los dos workgroups de Athena borrados por CLI con `--recursive-delete-option`) y bootstrap (19, state migrado a local); log groups de Glue, GitHub y usuario `skyroute-dev` borrados como root. Se conservan el bloqueo de acceso público de S3 de la cuenta y la cuota de Lambda (1000). Verificación en CloudShell sin restos.
- Docker local de Skyroute borrado (contenedor y volumen de Postgres, imagen de Spark, caché de Ivy y build cache).
- `bronze-silver` y `gold-dbt` pasan a Cancelled; sin topics activos.
