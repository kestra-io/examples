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

Complete example projects for Kestra: flows together with the files they run, such as Ansible playbooks and inventories, Python packages, SQL models or sample data. Projects usually go with a guide on [kestra.io](https://kestra.io).

Each project has its own folder with a README, its flows, and everything those flows need. The flows clone this repository at `main`, so what you see here is what runs.

> [!TIP]
> **Looking for flow examples?** Use [Blueprints](https://kestra.io/blueprints). It has over 2,000 ready-to-use flows covering data, AI and infrastructure use cases, and you can import any of them straight into Kestra from the **Blueprints** page in the UI. The source lives in [kestra-io/blueprints](https://github.com/kestra-io/blueprints).
>
> This repository is only for projects that don't fit in a single flow file.

## 📖 Table of Contents

- [📚 Projects](#-projects)
- [🚀 Quick Start](#-quick-start)
- [🗂️ Repository Layout](#️-repository-layout)
- [🤝 Contributing](#-contributing)
- [🐳 Container Images](#-container-images)
- [🌐 Join the Community](#-join-the-community)
- [📄 License](#-license)

---

## 📚 Projects

| Project | Folder | What it shows |
|---|---|---|
| [AWX and AAP migration guide](https://kestra.io/resources/migration/awx) | [`infra/awx-aap-migration-guide`](infra/awx-aap-migration-guide) | An AWX job template converted to a Kestra flow: survey to inputs, schedule to a `Schedule` trigger, plus an MCP tool trigger. The Ansible playbook runs unchanged. |

Read each project's README for the secrets and plugin versions it needs.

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

Open [http://localhost:8080](http://localhost:8080), go to **Flows**, then **Create**, and paste the flow from the project you're trying (for example [`infra/awx-aap-migration-guide/flows/linux_patching.yml`](infra/awx-aap-migration-guide/flows/linux_patching.yml)). Add the secrets listed in that project's README before you run it.

For Windows commands and other ways to install Kestra, see the [installation docs](https://kestra.io/docs/installation).

---

## 🗂️ Repository Layout

```
<area>/<project-name>/
  README.md        what it shows, linked guide, required secrets and plugin versions
  flows/           Kestra flows
  ...              whatever the flows run: playbooks, scripts, inventories, data
dockerfiles/       legacy images, see below
dockerfiles-manual/
```

Paths inside a project folder are referenced by its flows, so moving or renaming a folder breaks anyone who already imported them.

---

## 🤝 Contributing

Before adding a project, check that it needs more than one flow file. If it's a single self-contained flow, contribute it to [kestra-io/blueprints](https://github.com/kestra-io/blueprints) instead.

To add a project:

1. Create `<area>/<project-name>/` following the layout above.
2. Reference files by their path from the repository root, since flows clone the whole repository.
3. Use placeholder values only: documentation IP ranges such as `192.0.2.0/24`, and `{{ secret('...') }}` for credentials.
4. Use official images (for example `python:3.13-slim`) and install what the flow needs in the task. Don't add new images to `dockerfiles/`.
5. Test the flow end to end on a recent Kestra version and say which one in the PR.
6. Add a row to the [Projects](#-projects) table.

---

## 🐳 Container Images

[`dockerfiles/`](dockerfiles) builds the `ghcr.io/kestra-io/<name>:latest` images (`pydata`, `kestrapy`, `rdata` and others). Older docs pages, blueprints and user flows still pull them, so they stay published, but new examples no longer use them. See [Installing dependencies](https://kestra.io/docs/scripts/installing-dependencies) for the current approach.

Changes here are limited to keeping the existing images building.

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
