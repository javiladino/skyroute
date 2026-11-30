# Skyroute Marketing Lakehouse — Findings

Hechos duraderos que necesitan los topics posteriores. Un bloque por finding, solo se añade. Se carga solo cuando la tarea toca un tema de esta lista. Se divide en `findings/{tema}.md` al pasar de ~150 líneas.

## Credenciales: nada que corra en local puede escribir en AWS

- **Date:** 2026-11-13 · **Source topic:** `generator-landing`
- **Finding:** el único usuario humano (`skyroute-dev`) no tiene access keys (Convention Bootstrap identity), y la CI usa OIDC. Lo que corra en la máquina del owner (Airflow, Spark, export de Postgres) no tiene hoy credenciales de AWS. Es una decisión abierta en README § Open decisions.
- **Provenance:** `generator-landing/archive/research.md` (T6) y Ruling Research decisions

## `landing/`: los datos se regeneran, no se conservan

- **Date:** 2026-11-13 · **Source topic:** `generator-landing`
- **Finding:** S3 cuenta los 30 días del lifecycle desde la creación del objeto, no desde la fecha de la clave. El histórico de `landing/` es regenerable: el generador es determinista por `(run_date, slot)`. Bronze tiene que ingerirlo antes de que caduque. El bucket de datos no tiene versioning.
- **Provenance:** `generator-landing/archive/research/landing-s3.md` (H4) y Ruling Research decisions

## CI: `ci-apply` con trust en dev puede escribir el state de prod

- **Date:** 2026-11-13 · **Source topic:** `generator-landing`
- **Finding:** `ci_roles.tf:246-247` y `:270-285` (verificado). `dev` tiene `can_admins_bypass: true` (`gh api`). Se corrige en la Fase 2 separando `ci-apply-dev` y `ci-apply-prod`.
- **Provenance:** `generator-landing/archive/research.md` (T17, Hecho (c))

## Glue 5.0: sin PyYAML y logs fuera del alcance de CI

- **Date:** 2026-11-21 · **Source topic:** `bronze-silver`
- **Finding:** Glue 5.0 trae Spark 3.5.4 e Iceberg 1.7.1, pero no PyYAML (sí lo traen 4.0 y 6.0), así que todo job que lo use necesita `--additional-python-modules`. `--extra-files` se copia en el directorio de trabajo del script en el driver. `--continuous-log-logGroup` está obsoleto; los logs van a `/aws-glue/jobs/{output,error}`, que se personalizan con `--custom-logGroup-prefix`. Los roles de CI no pueden crear log groups fuera de `/aws/lambda/skyroute-*-generator` sin cambiar `bootstrap/`. Tampoco pueden crear una `aws_glue_security_configuration`: `apply_glue_actions` y la `ci-boundary` no incluyen `glue:*SecurityConfiguration` ni ARN `securityConfiguration/`. Por eso CKV_AWS_195 se omite en `aws_glue_job.this` (deuda aceptada por el owner el 2026-11-21).
- **Provenance:** `bronze-silver/working/test.md` (filas 8.3 y 8.5); docs.aws.amazon.com/glue/latest/dg/migrating-version-50.html y aws-glue-programming-python-libraries.html (consultadas el 2026-11-21)

## Glue 5.0 Flex: lo que rompe un script PySpark que funciona en local

- **Date:** 2026-11-22 · **Source topic:** `bronze-silver`
- **Finding:** (1) `--extra-py-files` con un zip se importa con zipimport, que no admite namespace packages: cada carpeta importada necesita `__init__.py`. (2) Glue inyecta argumentos no documentados (`--internal-lib-urls`, `--glue-di-packages-correlation-ids`, `--tenant-internal`, además de `--JOB_ID`, `--JOB_RUN_ID`, `--TempDir`, `--job-bookmark-option`): un parser estricto debe ignorarlos (`spark/lib/args.py`). (3) El texto de `parser.error` no aparece en `/aws-glue/jobs/error`, solo el traceback; lo impreso a stdout sí llega a `/aws-glue/jobs/output`. (4) Cualquier `SystemExit`, también el 0, deja el run en FAILED: no se llama a `sys.exit` al terminar bien (`spark/lib/entrypoint.py`). (5) Los ejecutores llaman a `cloudwatch:PutMetricData` al apagarse; sin ese permiso solo sale un aviso.
- **Provenance:** `bronze-silver/working/test.md` (fila 8.4, notas de la Fase 8); PRs #37-#41

## CI: un Deny de kms:Decrypt oculta las variables de entorno de Lambda

- **Date:** 2026-11-23 · **Source topic:** `gold-dbt`
- **Finding:** Con la clave gestionada `aws/lambda` no hace falta ningún permiso de KMS para gestionar la función, pero un `Deny kms:Decrypt` sobre `*` hace que GetFunction no devuelva `Environment.Variables`. Terraform refresca `environment` vacío y cada apply re-añade las variables: era el `1 change` perpetuo de `aws_lambda_function.generator` desde al menos la PR #42. Se corrige con un Allow `kms:Decrypt` acotado por `kms:ViaService = lambda.eu-west-3.amazonaws.com` y `kms:EncryptionContext:aws:lambda:FunctionArn`, más la excepción equivalente en el Deny (PR #47). `ci-boundary` queda en 6.068 de 6.144 caracteres: cualquier permiso nuevo de CI tiene que compactar o ir en otra boundary. El tamaño se mide sobre el plan con `terraform show -json`. Un `plan` del entorno desde macOS siempre muestra `source_code_hash` cambiado (zip local); no se aplica desde local.
- **Provenance:** `gold-dbt/working/test.md` (Follow-up); docs.aws.amazon.com/lambda/latest/dg/configuration-envvars-encryption.html (consultada el 2026-11-23); plan de CI de la PR #47 (run 45237668116, No changes en dev y prod)

## IAM: un rol asumido desde `aws login` no puede pasar de 1 h de sesión

- **Date:** 2026-11-30 · **Source topic:** `gold-dbt`
- **Finding:** Las credenciales de `aws login` (`login_session`) son temporales, así que asumir `skyroute-<env>-local-data` desde ellas cuenta como role chaining: AWS limita la sesión a 1 h aunque el rol tenga `max_session_duration = 43200` y el perfil `duration_seconds = 43200` (`ValidationError: The requested DurationSeconds exceeds the 1 hour session limit for roles assumed by role chaining`). Con MFA en la trust policy, cada renovación pide un código nuevo, y el contenedor de Spark (iceberg-aws-bundle 1.7.1, boto3 1.34) no sabe refrescar `login_session`. Consecuencia: ningún job local puede correr más de ~55 min seguidos; el backfill de la Fase 4 no cabía. Alternativas si se retoma: hacer el job por día más barato (bookings_scd2 crecía con la tabla), correr el backfill en Glue o usar una identidad base de larga duración. Además, `ci-apply` necesitaba `iam:UpdateAssumeRolePolicy` para cambiar la trust policy de un rol existente (PR #56).
- **Provenance:** sesión del 2026-11-30 (PRs #55 y #56, apply de dev de la #55); docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use.html (role chaining)
