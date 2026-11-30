# Runbook: desmontaje completo de Skyroute en AWS

Destruye todo lo de Skyroute en la cuenta `437266392155` (región `eu-west-3`): entornos `prod` y `dev`, y después `bootstrap`. La cuenta se conserva y al final solo queda el usuario root.

- Lo ejecuta el owner a mano, en zsh en macOS, desde la raíz del repo (`skyroute/`).
- Un comando por bloque. Antes de cada `destroy`, lee el plan entero.
- ⚠️ marca los pasos irreversibles.
- Autenticación: `aws login` con el perfil `skyroute-dev` (el mismo que usa `foundations-bootstrap.md`). El state de los tres root modules vive en `s3://skyroute-tfstate-437266392155-eu-west-3` (claves `envs/prod/`, `envs/dev/` y `bootstrap/terraform.tfstate`).

Hechos del código que fijan el orden:

| Hecho | Dónde | Consecuencia |
|-------|-------|--------------|
| Bucket de datos `skyroute-<env>-data-437266392155` con `force_destroy = false` y sin versioning | `modules/generator-landing/bucket.tf` | Hay que vaciarlo por CLI antes del destroy (paso 2). Basta con `aws s3 rm --recursive`, no hay versiones. |
| Bases Glue `skyroute_<env>_{bronze,silver,gold,ops}` gestionadas; las tablas no | `modules/lakehouse/glue_catalog.tf` | `DeleteDatabase` de Glue borra también sus tablas. Los archivos Iceberg viven en el bucket de datos y se van al vaciarlo. |
| Workgroups Athena `skyroute-<env>` y `skyroute-<env>-dbt`, resultados en `athena-results/` del bucket de datos | `modules/lakehouse/athena.tf` | Los resultados se van al vaciar el bucket. El workgroup no tiene `force_destroy`: si tiene named queries, su destroy falla (ver 2.6). |
| Bucket de state con `prevent_destroy = true`, `force_destroy = false`, versioning `Enabled` y política `DenyDeleteBucket` | `bootstrap/state_bucket.tf` | Hay que cambiar el código antes del destroy de bootstrap (paso 4). La política se borra antes que el bucket porque depende de él. |
| El state de bootstrap vive en el bucket que bootstrap destruye | `bootstrap/backend.tf` | Hay que migrar el state de bootstrap a local antes de destruir (paso 4). |
| `skyroute-dev`, `admins` y su `AdministratorAccess` están en el state de bootstrap | `bootstrap/owner_user.tf` | Si el destroy los borra, la sesión se queda sin permisos a mitad. Se sacan del state y se borran al final como root. |
| Cuota de Lambda `L-B99A9384` = 1000 | `bootstrap/lambda_quota.tf` | `destroy` solo la quita del state. AWS no permite bajarla por API; queda en 1000 sin coste. |
| `terraform-apply` corre en `push` (sin cron); `terraform-plan` y `spark-tests` en PR/push | `.github/workflows/` | Hay que desactivarlos para que un merge no recree nada. Ningún workflow tiene `schedule:`. |
| Glue jobs sin trigger ni schedule; schedule del generador ya `DISABLED` en dev y prod | `modules/lakehouse/glue_jobs.tf`, `envs/*/main.tf` | El paso 1 solo comprueba y para runs en curso. |

---

## 0. Antes de empezar

0.1. Desactiva el workflow de apply (es el que podría recrear recursos con un push a `main`).

```zsh
gh workflow disable terraform-apply
```

0.2. Desactiva el workflow de plan (asume `ci-plan`, que va a desaparecer).

```zsh
gh workflow disable terraform-plan
```

0.3. Opcional: desactiva los tests de Spark (no tocan AWS).

```zsh
gh workflow disable spark-tests
```

0.4. Comprueba que los dos (tres si hiciste 0.3) salen `disabled_manually`.

```zsh
gh workflow list --all
```

0.5. Limpia las variables AWS de la shell, una a una.

```zsh
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN AWS_PROFILE AWS_DEFAULT_PROFILE AWS_REGION AWS_DEFAULT_REGION
```

0.6. Inicia sesión con el usuario de arranque.

```zsh
aws login --profile skyroute-dev
```

0.7. Fija el perfil y la región para el resto de la sesión.

```zsh
export AWS_PROFILE=skyroute-dev
```

```zsh
export AWS_REGION=eu-west-3
```

0.8. Comprueba la identidad. Debe salir `Account: 437266392155` y `Arn: arn:aws:iam::437266392155:user/skyroute-dev`.

```zsh
aws sts get-caller-identity
```

0.9. Las variables `alarm_email` de `envs/*` no tienen default. Para el destroy vale cualquier valor; usa el real si lo tienes.

```zsh
export TF_VAR_alarm_email='<email de alarmas>'
```

0.10. Comprobación de solo lectura antes de cualquier paso destructivo. Si alguna salida no coincide con lo esperado, para aquí y consúltalo antes de seguir.

Terraform llega al backend y planifica sin error de credenciales:

```zsh
terraform -chdir=infra/terraform/envs/dev init
```

```zsh
terraform -chdir=infra/terraform/envs/dev plan -refresh-only
```

Solo debe salir el parámetro HMAC de cada entorno:

```zsh
aws ssm describe-parameters --region eu-west-3
```

Solo deben salir grupos `/aws-glue/...` y `/aws/lambda/skyroute-*`:

```zsh
aws logs describe-log-groups --region eu-west-3 --query "logGroups[].logGroupName"
```

Ambos deben devolver `[]`:

```zsh
aws athena list-named-queries --work-group skyroute-dev --region eu-west-3
```

```zsh
aws athena list-named-queries --work-group skyroute-prod --region eu-west-3
```

## 1. Parar lo que corre solo

1.1. Comprueba que los schedules del generador están `DISABLED`.

```zsh
aws scheduler get-schedule --name skyroute-prod-generator --group-name default --region eu-west-3 --query State
```

```zsh
aws scheduler get-schedule --name skyroute-dev-generator --group-name default --region eu-west-3 --query State
```

Si alguno sale `ENABLED`, no lo cambies por CLI: el destroy del paso 3 lo borra igualmente. Haz el paso 3 cuanto antes.

1.2. Lista los Glue jobs del proyecto.

```zsh
aws glue list-jobs --region eu-west-3
```

1.3. Para cada job `skyroute-<env>-<job>` de la lista, mira si hay runs en curso.

```zsh
aws glue get-job-runs --job-name <nombre-del-job> --region eu-west-3 --query "JobRuns[?JobRunState=='RUNNING'].Id"
```

1.4. Si alguno devuelve ids, páralos.

```zsh
aws glue batch-stop-job-run --job-name <nombre-del-job> --job-run-ids <id> --region eu-west-3
```

1.5. Para Airflow local y cualquier `dbt` o sesión Spark local que apunte a AWS (cierra sus terminales).

## 2. Vaciar lo que bloquea el destroy y lo creado fuera de Terraform

2.1. Lista las tablas de cada base (solo para dejar constancia; `DeleteDatabase` de Glue las arrastra en el paso 3). Repite para `prod` y `dev` y para `bronze`, `silver`, `gold` y `ops`.

```zsh
aws glue get-tables --database-name skyroute_prod_bronze --region eu-west-3 --query "TableList[].Name"
```

No las borres a mano: la base de datos es de Terraform y su destroy borra las tablas.

2.2. Mira el tamaño del bucket de datos de prod antes de vaciarlo.

```zsh
aws s3 ls s3://skyroute-prod-data-437266392155 --recursive --summarize --human-readable
```

2.3. ⚠️ Vacía el bucket de datos de prod (landing, bronze, silver, gold, ops, `athena-results/`, `glue-temp/`, scripts de Glue). No tiene versioning, así que no quedan versiones ni delete markers. Es necesario porque el bucket tiene `force_destroy = false` y S3 no borra un bucket con objetos.

```zsh
aws s3 rm s3://skyroute-prod-data-437266392155 --recursive
```

2.4. ⚠️ Igual para dev.

```zsh
aws s3 ls s3://skyroute-dev-data-437266392155 --recursive --summarize --human-readable
```

```zsh
aws s3 rm s3://skyroute-dev-data-437266392155 --recursive
```

2.5. Confirma que no hay versiones (debe salir `null` o vacío en ambos).

```zsh
aws s3api get-bucket-versioning --bucket skyroute-prod-data-437266392155
```

```zsh
aws s3api get-bucket-versioning --bucket skyroute-dev-data-437266392155
```

2.6. Named queries en los workgroups (bloquean el destroy del workgroup). Repite para `skyroute-prod`, `skyroute-prod-dbt`, `skyroute-dev` y `skyroute-dev-dbt`.

```zsh
aws athena list-named-queries --work-group skyroute-prod --region eu-west-3
```

Si alguno devuelve ids, bórralos (fuera de Terraform):

```zsh
aws athena delete-named-query --named-query-id <id> --region eu-west-3
```

2.7. Los log groups no gestionados se borran en el paso 5.1, después del destroy, para que ningún job o Lambda los recree.

## 3. `terraform destroy` de prod y luego de dev (local)

Se hace en local con la identidad de `aws login`: los roles `ci-apply-*` no tienen permisos para borrar el bucket de datos ni las bases y la CI no tiene workflow de destroy.

### 3.1 prod

```zsh
terraform -chdir=infra/terraform/envs/prod init
```

```zsh
terraform -chdir=infra/terraform/envs/prod plan -destroy -out=destroy.tfplan
```

Revisa el plan antes de seguir:

- Solo `destroy`, ningún `create` ni `update`.
- Todo con nombres `skyroute-prod-*` o `skyroute_prod_*`; nada de `dev` ni de bootstrap (`ci-*`, `workload-boundary-*`, `skyroute-tfstate-*`).
- Incluye `aws_s3_bucket.data`, las 4 `aws_glue_catalog_database.layer`, los 2 `aws_athena_workgroup`, los `aws_glue_job`, `aws_lambda_function.generator`, `aws_scheduler_schedule.generator`, los roles IAM y `aws_ssm_parameter.hmac_email_key`.
- La línea final `Plan: 0 to add, 0 to change, N to destroy`.

3.2. ⚠️ Aplica el destroy de prod.

```zsh
terraform -chdir=infra/terraform/envs/prod apply destroy.tfplan
```

3.3. Si el destroy falla en `aws_s3_bucket.data` con `BucketNotEmpty`, repite 2.3 y vuelve a 3.1. Si falla en un `aws_athena_workgroup`, repite 2.6 y vuelve a 3.1.

3.4. Comprueba que el state de prod está vacío (no debe listar nada).

```zsh
terraform -chdir=infra/terraform/envs/prod state list
```

### 3.5 dev

```zsh
terraform -chdir=infra/terraform/envs/dev init
```

```zsh
terraform -chdir=infra/terraform/envs/dev plan -destroy -out=destroy.tfplan
```

Mismas comprobaciones que en 3.1 con `dev`, más los roles `skyroute-dev-local-data` y `skyroute-dev-local-dbt`.

3.6. ⚠️ Aplica el destroy de dev.

```zsh
terraform -chdir=infra/terraform/envs/dev apply destroy.tfplan
```

```zsh
terraform -chdir=infra/terraform/envs/dev state list
```

3.7. Borra los planes locales.

```zsh
rm infra/terraform/envs/prod/destroy.tfplan infra/terraform/envs/dev/destroy.tfplan
```

## 4. bootstrap, al final

Orden: (a) quitar del state la identidad con la que estás autenticado, (b) traer el state de bootstrap a local, (c) quitar las protecciones del bucket de state, (d) destroy, (e) borrar el usuario como root en el paso 5.

Los cambios de código de este paso son locales y no se commitean (el repo queda como registro de lo que existió). No hagas push: los workflows ya están desactivados, pero no cuentes con ello.

### 4.1 Sacar del state el usuario, el grupo y sus vínculos

Si el destroy borrase `skyroute-dev`, la pertenencia a `admins` o el attachment de `AdministratorAccess`, la sesión de `aws login` se quedaría sin permisos a mitad del destroy.

```zsh
terraform -chdir=infra/terraform/bootstrap init
```

```zsh
terraform -chdir=infra/terraform/bootstrap state rm aws_iam_user_group_membership.owner_admins
```

```zsh
terraform -chdir=infra/terraform/bootstrap state rm aws_iam_group_policy_attachment.admins_administrator_access
```

```zsh
terraform -chdir=infra/terraform/bootstrap state rm aws_iam_group.admins
```

```zsh
terraform -chdir=infra/terraform/bootstrap state rm aws_iam_user.owner
```

Borra también su configuración, para que los bloques `import` no los vuelvan a traer al plan:

```zsh
rm infra/terraform/bootstrap/owner_user.tf
```

### 4.2 Migrar el state de bootstrap a local

Edita `infra/terraform/bootstrap/backend.tf` y sustituye el backend S3 por uno local:

```diff
 terraform {
-  backend "s3" {
-    bucket       = "skyroute-tfstate-437266392155-eu-west-3"
-    key          = "bootstrap/terraform.tfstate"
-    region       = "eu-west-3"
-    use_lockfile = true
-    encrypt      = true
-  }
+  backend "local" {
+    path = "terraform.tfstate"
+  }
 }
```

Migra el state (responde `yes` a la copia).

```zsh
terraform -chdir=infra/terraform/bootstrap init -migrate-state
```

Comprueba que el state local tiene los recursos (sin los cuatro de 4.1).

```zsh
terraform -chdir=infra/terraform/bootstrap state list
```

### 4.3 Quitar las protecciones del bucket de state

Edita `infra/terraform/bootstrap/state_bucket.tf`:

```diff
 resource "aws_s3_bucket" "state" {
   bucket        = var.state_bucket_name
-  force_destroy = false
+  force_destroy = true
@@
-  lifecycle {
-    prevent_destroy = true
-  }
 }
```

`force_destroy = true` hace que Terraform borre todas las versiones y delete markers del bucket versionado antes de borrarlo. Solo surte efecto si está en el state, así que aplícalo antes del destroy, limitado al bucket:

```zsh
terraform -chdir=infra/terraform/bootstrap plan -target=aws_s3_bucket.state -out=force.tfplan
```

El plan debe mostrar solo `~ update in-place` de `aws_s3_bucket.state` con `force_destroy: false -> true`.

```zsh
terraform -chdir=infra/terraform/bootstrap apply force.tfplan
```

La política `DenyDeleteBucket` no hace falta quitarla a mano: `aws_s3_bucket_policy.state` depende del bucket y Terraform la borra antes que él.

### 4.4 Conservar el bloqueo público de S3 de la cuenta (recomendado)

Saca `aws_s3_account_public_access_block.this` del state para que el destroy no lo elimine. No cuesta nada y protege cualquier bucket que crees en el futuro en esta cuenta. Si quieres borrarlo, omite este paso.

```zsh
terraform -chdir=infra/terraform/bootstrap state rm aws_s3_account_public_access_block.this
```

### 4.5 Destroy de bootstrap

```zsh
terraform -chdir=infra/terraform/bootstrap plan -destroy -out=destroy.tfplan
```

Revisa el plan:

- Solo `destroy`.
- Debe incluir: `aws_s3_bucket.state` y sus recursos asociados, `aws_iam_openid_connect_provider.github`, `aws_iam_role.ci_plan`, `ci_apply_dev`, `ci_apply_prod` y sus policies, `aws_iam_policy.ci_boundary`, `workload_boundary_dev`, `workload_boundary_prod`, `aws_budgets_budget.monthly` y `aws_servicequotas_service_quota.lambda_concurrent_executions`.
- No debe incluir `aws_iam_user.owner`, `aws_iam_group.admins` ni sus vínculos. Tampoco `aws_s3_account_public_access_block.this` si hiciste 4.4.

4.6. ⚠️ Aplica el destroy. Tras esto no queda state remoto de ningún entorno.

```zsh
terraform -chdir=infra/terraform/bootstrap apply destroy.tfplan
```

Qué pasa con cada recurso especial:

- `aws_servicequotas_service_quota`: Terraform solo lo quita del state; la cuota sigue en 1000 (AWS no deja bajarla por API). No tiene coste.
- `aws_s3_account_public_access_block`: si hiciste 4.4, se conserva en la cuenta; si no, se elimina el bloqueo público a nivel de cuenta.
- `aws_budgets_budget.monthly`: desaparece y la cuenta se queda sin alerta de coste. El paso 5.7 crea una nueva.

4.7. Guarda o borra el state local (ya no describe nada vivo).

```zsh
rm infra/terraform/bootstrap/terraform.tfstate infra/terraform/bootstrap/terraform.tfstate.backup infra/terraform/bootstrap/force.tfplan infra/terraform/bootstrap/destroy.tfplan
```

4.8. Descarta los cambios locales de `.tf`.

```zsh
git restore infra/terraform/bootstrap/backend.tf infra/terraform/bootstrap/state_bucket.tf infra/terraform/bootstrap/owner_user.tf
```

## 5. Limpieza que Terraform no cubre

5.1. ⚠️ Log groups creados por Glue y Lambda fuera de Terraform. Lístalos:

```zsh
aws logs describe-log-groups --log-group-name-prefix /aws-glue/ --region eu-west-3 --query "logGroups[].logGroupName"
```

```zsh
aws logs describe-log-groups --log-group-name-prefix /aws/lambda/ --region eu-west-3 --query "logGroups[].logGroupName"
```

Borra cada uno de Glue (son compartidos por los jobs de la cuenta; en esta cuenta solo los usa Skyroute). De `/aws/lambda/`, borra solo los que contengan `skyroute`; si sale alguno sin `skyroute`, no es del proyecto: déjalo.

```zsh
aws logs delete-log-group --log-group-name <nombre> --region eu-west-3
```

5.2. Cierra la sesión de la CLI antes de tocar el usuario.

```zsh
aws logout --profile skyroute-dev
```

5.3. ⚠️ Consola como root, IAM > Users > `skyroute-dev`:

1. Security credentials: desactiva y borra el MFA virtual `mfa/skyroute`.
2. Borra el console password (login profile) y cualquier access key.
3. Quita el usuario del grupo `admins`.
4. Borra el usuario `skyroute-dev`.
5. IAM > User groups > `admins`: desasocia `AdministratorAccess` y borra el grupo.

Si queda el MFA virtual suelto, IAM > MFA devices o:

```zsh
aws iam list-virtual-mfa-devices --assignment-status Unassigned
```

(este último requiere credenciales de root, que no se recomiendan en CLI: hazlo en consola).

5.4. Borra los perfiles de Skyroute de `~/.aws/config` (bloque `[profile skyroute-dev]` y cualquier otro `skyroute-*`). Ábrelo y edítalo a mano:

```zsh
open -e ~/.aws/config
```

5.5. Borra la caché de login de la CLI si queda.

```zsh
ls ~/.aws/login/cache
```

Si solo contiene la caché de `aws login` de Skyroute, bórrala:

```zsh
rm -r ~/.aws/login/cache
```

5.6. Secretos, variables y environments del repo en GitHub.

```zsh
gh secret list
```

```zsh
gh secret delete ALARM_EMAIL
```

```zsh
gh variable list
```

Borra cada variable que salga:

```zsh
gh variable delete <NOMBRE>
```

Environments `dev` y `prod` (usados por `terraform-apply`):

```zsh
gh api -X DELETE repos/{owner}/{repo}/environments/dev
```

```zsh
gh api -X DELETE repos/{owner}/{repo}/environments/prod
```

5.7. Facturación. En la consola como root, Billing > Bills: el mes en curso todavía mostrará el uso hasta hoy. Comprueba en Cost Explorer, filtrando por región `eu-west-3`, que el coste diario es 0 a partir de 48 h después del destroy (Cost Explorer tarda hasta 24 h en reflejarlo). Confírmalo otra vez cuando cierre la factura del mes siguiente. El presupuesto `skyroute-monthly-10usd` ya no existe y la cuenta no tiene ninguna alerta de coste.

5.8. ⚠️ Crea como root una alerta de gasto cero antes de cerrar, para enterarte si algo sigue cobrando. En la consola: Billing and Cost Management > Budgets > Create budget > plantilla "Zero spend budget". Pon de nombre, por ejemplo, `zero-spend`, y en los destinatarios `<tu email>`. Crea el budget y comprueba que aparece en la lista.

## 6. Verificación final (solo lectura)

Ejecuta como root en CloudShell de `eu-west-3` (la CLI local ya no tiene credenciales). Todo debe salir vacío o sin nada `skyroute`.

```zsh
aws s3 ls --region eu-west-3
```

```zsh
aws glue get-databases --region eu-west-3 --query "DatabaseList[].Name"
```

```zsh
aws glue list-jobs --region eu-west-3
```

```zsh
aws iam list-roles --path-prefix /workload/ --region eu-west-3 --query "Roles[].RoleName"
```

```zsh
aws iam list-roles --region eu-west-3 --query "Roles[?starts_with(RoleName, 'ci-') || starts_with(RoleName, 'skyroute')].RoleName"
```

```zsh
aws iam list-open-id-connect-providers
```

```zsh
aws iam list-users --query "Users[].UserName"
```

```zsh
aws lambda list-functions --region eu-west-3 --query "Functions[].FunctionName"
```

```zsh
aws scheduler list-schedules --region eu-west-3
```

```zsh
aws logs describe-log-groups --region eu-west-3 --query "logGroups[].logGroupName"
```

```zsh
aws athena list-work-groups --region eu-west-3
```

(Solo debe quedar `primary`, que AWS no deja borrar.)

```zsh
aws ssm get-parameters-by-path --path /skyroute/ --recursive --region eu-west-3
```

```zsh
aws sns list-topics --region eu-west-3
```

```zsh
aws budgets describe-budgets --account-id 437266392155
```

(Solo debe quedar el budget de gasto cero de 5.8.)
