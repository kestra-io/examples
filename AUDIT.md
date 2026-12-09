# Repo audit: what's still used (2026-12-04, updated 2026-12-09)

Scanned `kestra-io/docs` (`origin/main` @ b9474aeb4) and `kestra-io/blueprints` (`origin/main`, 2026-12-01) for links to this repo, GHCR images built here, and file names. `tests/fixtures/api/*.json` hits in docs are cached blueprint API responses, not real usage, so they're excluded from counts below.

### Container images (legacy, kept published)

Built by `.github/workflows/*.yml` and pushed as `ghcr.io/kestra-io/<name>:latest`.

Decision (2026-12-09): **leave the images as they are.** Examples are moving away from them, but docs pages, blueprints and user flows we can't see may still pull them. The "Verdict" column below is now just a record of current usage, not a removal plan.

| Image | Docs pages | Blueprints | Verdict |
|---|---|---|---|
| `pydata` | 25 (tutorial, scripts, task runners, cloud compute, migration guides, blogs) | 7 flows (+1 archived) | **Keep**, critical |
| `kestrapy` | 4 (task runners, migration guides) + 1 blog | 0 | Keep |
| `modal` | 0 | `gpu-modal` | Keep |
| `malloy` | 0 | `malloy-semantic-row-count-parity-gate` | Keep |
| `sqlmesh` | 0 | `sqlmesh-model-unit-test-and-breaking-change-gate` | Keep |
| `rdata` (manual build) | `16.scripts/05.installing-dependencies` | 0 | Keep |
| `aws` | 1 blog (`iceberg-for-aws-users`) | 0 | Unused or barely used |
| `polars` | 1 blog (2023 Dremio) | 0 | Unused or barely used |
| `powershell` | 0 (fixtures only) | 0 | Unused or barely used |
| `awsbatch` | 0 | 0 | Unused |
| `duckdb` | 0 | 0 | Unused |
| `ghcli` | 0 | 0 | Unused |
| `product-automations` | 0 | 0 | Unused or barely used |

Docs `16.scripts/05.installing-dependencies` still advertises this repo as the home of Kestra's public images. Worth updating that page to say they're legacy once docs and blueprints stop using them.

Images used by docs/blueprints that are **not** built here: `tools` (104 refs), `dbt-duckdb`, `dbt-bigquery`, `dbt-postgres`, `dbt-snowflake`, `dbt-redshift`, `dbt-dremio`, `docker-dbt`, `liquibase`, `dlt`, `scrapy`, `databricks-sql-cli`, `migration-assistant`, `mcp-server-python`.

### Image build health

- `Scheduled Container Image Packages` is **disabled_inactivity** (last run 2026-05-18). Images haven't been rebuilt in ~6.5 months; `kestra` pip package inside is stale.
- `Container Image Packages` only fires on push to `dockerfiles/*`.
- `rdata` only builds via manual dispatch.
- `loguru` is still installed in `aws`, `awsbatch`, `duckdb`, `modal`, `polars`, `pydata`, `sqlmesh` despite commit `0ba0eb4 fix!: remove loguru`.
- `pydata` installs `amazon-ion` and `kestra[ion]` (redundant).
- EOL bases: `powershell` on `7.2.0-ubuntu-20.04`, `malloy` on `node:19.9-slim`, `polars` on `python:3.10`.
- Actions pinned to old majors (`docker/build-push-action@v4`).

### Repo URL references (broken)

These docs flows `git.Clone` this repo and run scripts that were deleted in 2023 (`451553f cleanup`). They fail if copy-pasted.

| Docs page | Runs | Exists? |
|---|---|---|
| `06.concepts/02.namespace-files` | `scripts/sample_python.py` | No |
| `16.scripts/07.input-output-files` | `scripts/clean_messy_dataset.py` | No |
| `resources/pipeline-as-code` | `scripts/validation.py data/customers.csv` | No |
| blog `2023-07-10-release-0-10...` | clone only | n/a (old blog) |

Other links (fine, just generic pointers): `07.enterprise/04.scalability/apps` (Button example URL), `tutorial-videos/1.yaml`, `tutorial-videos/2.yaml` (describe a CI/CD dev-to-prod repo that this no longer is).

Blueprints: zero links to the repo itself, only image refs.

### Everything else in the repo

No references found in docs or blueprints for any of these:

| Path | Notes | Verdict |
|---|---|---|
| `ForEachItem/` | `0_orders_parallel` matches an inline snippet in the 0.13 release blog, not a link | Drop or convert to blueprints |
| `main.tf`, `variables.tf`, `.terraform.lock.hcl`, `terraform_oss.md`, `terraform_cloud.md`, `data_infrastructure_as_code.md` | Old Terraform provider walkthrough; docs has its own Terraform pages | Unused |
| `images/` (`gcp_setup.md`, `s3.tf`, PNGs) | Only `install.png` is used (README) | Drop all but `install.png` |
| `docker-compose.yml` | README tells users to curl the one from `kestra-io/kestra` instead | Unused |
| `.env_example`, `encode_env_vars.bash` | Old `SECRET_` env var pattern | Drop (or fold into a short secrets note) |
| `pluginDefaults.yml`, `requirements.txt` | Orphaned | Unused |
| README "Cloud & Eneterprise Edition" section | Typo, unrelated to the repo's purpose | Rewrite |

### AWX/AAP migration guide (added in #10, 2026-12-07)

`infra/awx-aap-migration-guide/` is the companion code for https://kestra.io/resources/migration/awx (docs PR kestra-io/docs#6478, still open). This is now the main reason to resurface the repo, and it puts hard constraints on the cleanup:

- `flows/linux_patching.yml` does `git.Clone` of `https://github.com/kestra-io/examples` at `branch: main`, then runs `ansible-playbook -i infra/awx-aap-migration-guide/inventory/linux.yml infra/awx-aap-migration-guide/playbooks/patch.yml`. **Don't rename `main` or move/rename that folder** without updating the flow (and anyone who already imported it).
- The flow sets `autoInstallPythonRequirements: false` because of the root `requirements.txt`. Deleting that file is still fine; the flag becomes a harmless no-op, but its comment should be updated.
- Every execution clones the whole repo, so dropping the PNGs, Terraform files and old images keeps that clone small.
- The image build workflow only triggers on `dockerfiles/*`, so changes under `infra/` won't kick off image builds.
- Gap: the example README links to the guide, but the guide page in docs#6478 doesn't link back to this folder yet.

### Suggested direction

The repo's job is **example projects with more than one file** (flows plus playbooks, scripts, data), usually tied to a kestra.io guide. Single-flow examples go to Blueprints. The images stay published for existing users but aren't part of the pitch.

```
README.md                         index of projects, Blueprints pointer, short legacy images note
infra/awx-aap-migration-guide/    unchanged (path is load-bearing)
<area>/<project-name>/            future projects, same shape: README, flows/, supporting files
dockerfiles/  dockerfiles-manual/ legacy images, left as is
.github/workflows/                image builds (+ flow validation for */*/flows/*.yml later)
```

1. Rewrite the root README as that index, with the AWX guide first.
2. Delete the orphaned Terraform/ForEachItem/env/compose/`pluginDefaults.yml`/`requirements.txt` files and unused `images/`. Update the comment in `linux_patching.yml`.
3. Images: no removals. At most, keep them building (re-enable the weekly rebuild or leave it off) and drop `loguru` if it ever breaks a build.
4. Docs: ask Fernando to link the folder from the guide in docs#6478. Separately, either restore the three `scripts/*.py` the old docs examples clone (as a guide-shaped folder, with the docs paths updated) or rewrite those snippets to use namespace files.

Not checked: `kestra-io/kestra`, plugin repos, academy repos, and external blogs that may pull these images. GHCR pull counts weren't available (token lacks `read:packages`).
