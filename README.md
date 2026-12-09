<p align="center">
  <a href="https://www.kestra.io">
    <img src="https://kestra.io/banner.png"  alt="Kestra workflow orchestrator" />
  </a>
</p>

<h1 align="center" style="border-bottom: none">
    Kestra Examples
</h1>

<div align="center">
 <a href="https://github.com/kestra-io/kestra/releases"><img src="https://img.shields.io/github/v/tag/kestra-io/kestra.svg?sort=semver&include_prereleases&color=blueviolet" alt="Last Version" /></a>
  <a href="https://github.com/kestra-io/examples/blob/main/LICENSE"><img src="https://img.shields.io/github/license/kestra-io/examples?color=blueviolet" alt="License" /></a>
  <a href="https://github.com/kestra-io/kestra/stargazers"><img src="https://img.shields.io/github/stars/kestra-io/kestra?color=blueviolet&logo=github" alt="GitHub star" /></a> <br>
<a href="https://kestra.io"><img src="https://img.shields.io/badge/Website-kestra.io-192A4E?color=blueviolet" alt="Kestra infinitely scalable orchestration and scheduling platform"></a>
<a href="https://kestra.io/slack"><img src="https://img.shields.io/badge/Slack-Join%20Community-blueviolet?logo=slack" alt="Slack"></a>
</div>

<br />

<p align="center">
  <a href="https://x.com/kestra_io" style="margin: 0 10px;">
        <img height="25" src="https://kestra.io/twitter.svg" alt="twitter" width="35" height="25" /></a>
  <a href="https://www.linkedin.com/company/kestra/" style="margin: 0 10px;">
        <img height="25" src="https://kestra.io/linkedin.svg" alt="linkedin" width="35" height="25" /></a>
  <a href="https://www.youtube.com/@kestra-io" style="margin: 0 10px;">
        <img height="25" src="https://kestra.io/youtube.svg" alt="youtube" width="35" height="25" /></a>
</p>

## 🌟 What is this repository?

Runnable code that goes with Kestra's guides on [kestra.io](https://kestra.io), plus the public container images that the [docs](https://kestra.io/docs) and [Blueprints](https://kestra.io/blueprints) use in script tasks.

Each guide has its own folder with a README, the Kestra flows, and any files the flows need (playbooks, scripts, inventories). Flows clone this repository at `main`, so what you see here is what runs.

> [!TIP]
> **Looking for flow examples?** [Blueprints](https://kestra.io/blueprints) is the best place to find them. It has over 2,000 ready-to-use flows covering data, AI and infrastructure use cases, and you can import any of them straight into Kestra from the **Blueprints** page in the UI. The source lives in [kestra-io/blueprints](https://github.com/kestra-io/blueprints).
>
> This repository is for examples that need more than a single flow file, such as the playbooks, scripts and inventories that go with a migration guide.

## 📖 Table of Contents

- [📚 Guides](#-guides)
- [🐳 Container Images](#-container-images)
- [🚀 Quick Start](#-quick-start)
- [🗂️ Repository Layout](#️-repository-layout)
- [🤝 Contributing](#-contributing)
- [🌐 Join the Community](#-join-the-community)
- [📄 License](#-license)

---

## 📚 Guides

| Guide | Folder | What it shows |
|---|---|---|
| [AWX and AAP migration](https://kestra.io/resources/migration/awx) | [`infra/awx-aap-migration-guide`](infra/awx-aap-migration-guide) | An AWX job template converted to a Kestra flow: survey to inputs, schedule to a `Schedule` trigger, plus an MCP tool trigger. The Ansible playbook runs unchanged. |

Read each folder's README for the secrets and plugin versions it needs.

---

## 🐳 Container Images

Images are built from [`dockerfiles/`](dockerfiles) and published to GitHub Container Registry as `ghcr.io/kestra-io/<name>:latest` for `linux/amd64` and `linux/arm64`. Use them as the `containerImage` of a script task:

```yaml
- id: transform
  type: io.kestra.plugin.scripts.python.Script
  containerImage: ghcr.io/kestra-io/pydata:latest
  script: |
    import pandas as pd
    print(pd.__version__)
```

| Image | Contents |
|---|---|
| `pydata` | Python 3.11 with `kestra`, pandas, pyarrow, scikit-learn, SQLAlchemy, requests, Faker, openai |
| `kestrapy` | Python 3.11 (Alpine) with the `kestra` package only |
| `aws` | `pydata` basics plus awswrangler |
| `awsbatch` | `aws` plus the AWS CLI |
| `duckdb` | Python 3.11 with DuckDB, pandas, pyarrow |
| `polars` | Python 3.10 with Polars (SQLAlchemy and ADBC extras) |
| `modal` | Python 3.11 with the Modal client |
| `sqlmesh` | Python 3.11 with SQLMesh |
| `malloy` | Node with `malloy-cli` (`linux/amd64` only) |
| `rdata` | R with dplyr, arrow, tidyverse, data.table and other common packages |
| `powershell` | PowerShell 7 with OpenSSH and PSWSMan |
| `ghcli` | Alpine with the GitHub CLI and git |

See [Installing dependencies](https://kestra.io/docs/scripts/installing-dependencies) for other ways to manage packages in script tasks.

---

## 🚀 Quick Start

Make sure Docker is running, then start Kestra:

```bash
docker run --pull=always --rm -it -p 8080:8080 --user=root \
  --name kestra \
  -v kestra_data:/app/storage \
  -v kestra_db:/app/data \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /tmp:/tmp \
  -e KESTRA_PLUGINS_AUTO_INSTALL_ENABLED=true \
  kestra/kestra:latest-slim server local
```

Open [http://localhost:8080](http://localhost:8080), go to **Flows**, then **Create**, and paste the flow from the guide you're following (for example [`infra/awx-aap-migration-guide/flows/linux_patching.yml`](infra/awx-aap-migration-guide/flows/linux_patching.yml)). Add the secrets listed in that guide's README before you run it.

For Windows commands and other ways to install Kestra, see the [installation docs](https://kestra.io/docs/installation).

---

## 🗂️ Repository Layout

```
<area>/<guide-name>/
  README.md        link to the guide, required secrets and plugin versions
  flows/           Kestra flows
  ...              whatever the flows run: playbooks, scripts, inventories, data
dockerfiles/       images rebuilt when their Dockerfile changes
dockerfiles-manual/  images built on demand
```

Paths inside a guide folder are referenced by its flows, so moving or renaming a folder breaks anyone who already imported them.

---

## 🤝 Contributing

To add a guide:

1. Create `<area>/<guide-name>/` following the layout above.
2. Reference files by their path from the repository root, since flows clone the whole repository.
3. Use placeholder values only: documentation IP ranges such as `192.0.2.0/24`, and `{{ secret('...') }}` for credentials.
4. Test the flow end to end on a recent Kestra version and say which one in the PR.
5. Add a row to the [Guides](#-guides) table.

If your example is a single self-contained flow, contribute it to [kestra-io/blueprints](https://github.com/kestra-io/blueprints) instead.

To add or change an image, edit or add a `*.Dockerfile` in `dockerfiles/`. Pushing to `main` builds and publishes it. Include `LABEL org.opencontainers.image.source=https://github.com/kestra-io/examples` so the package links back here.

---

## 🌐 Join the Community

- **Slack:** ask questions in our [Slack community](https://kestra.io/slack).
- **LinkedIn:** follow [Kestra on LinkedIn](https://www.linkedin.com/company/kestra/) for product updates.
- **YouTube:** watch tutorials on our [YouTube channel](https://www.youtube.com/@kestra-io).

---

## 📄 License

This repository is licensed under the [MIT License](LICENSE). Kestra itself is licensed under Apache 2.0 © [Kestra Technologies](https://kestra.io).

---

## ⭐️ Stay Updated

Star the [main Kestra repository](https://github.com/kestra-io/kestra) to hear about new releases.

[![Star the Repo](https://kestra.io/star.gif)](https://github.com/kestra-io/kestra)
