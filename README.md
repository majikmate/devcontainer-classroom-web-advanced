# devcontainer-classroom-web-advanced

The classroom image for advanced web development, with AI assistance, ESLint,
Vitest, Playwright and Docker.

**Image:** `ghcr.io/majikmate/devcontainer-classroom-web-advanced:2` ·
linux/amd64, linux/arm64 ·
[release notes](https://github.com/majikmate/devcontainer-classroom-web-advanced/releases)

## Dependencies

```text
                                               Nightly Content
devcontainer-features                                  Go library of layers, compiled into devcon
  ▼
devcontainer-core:1                            22:17   Debian 13, devcon, user dev, zsh, SSH server
├── devcontainer-base:2                        23:17   + go, build-tools, node, deno, prettier
│   ├── devcontainer-dev:2                     23:57   + github-cli
│   ├── devcontainer-classroom-web:2           00:07   + html-validate, classroom settings, AI off
│   └── devcontainer-classroom-web-advanced:2  00:17   + playwright-deps, html-validate, docker, AI on
└── devcontainer-classroom-exam-ts:2           23:47   + deno, AI and coding assistance off
```

This repository: **devcontainer-classroom-web-advanced**. Nightly checks in
UTC. Repositories: [core](https://github.com/majikmate/devcontainer-core) ·
[features](https://github.com/majikmate/devcontainer-features) ·
[base](https://github.com/majikmate/devcontainer-base) ·
[dev](https://github.com/majikmate/devcontainer-dev) ·
[classroom-web](https://github.com/majikmate/devcontainer-classroom-web) ·
[classroom-web-advanced](https://github.com/majikmate/devcontainer-classroom-web-advanced) ·
[classroom-exam-ts](https://github.com/majikmate/devcontainer-classroom-exam-ts)

## Use

Add `.devcontainer/devcontainer.json` to the assignment (template) repository:

```jsonc
{
  "name": "Classroom Advanced",
  "image": "ghcr.io/majikmate/devcontainer-classroom-web-advanced:2",
}
```

- `:2` receives all compatible updates (new tool versions, security updates).
- A full version (for example `:2.0.5`) stays available until five newer
  releases exist; only the newest 5 releases are kept.
- With a local Docker installation, run
  `docker pull ghcr.io/majikmate/devcontainer-classroom-web-advanced:2` and
  then **Dev Containers: Rebuild Container** to get the newest version.

## Content

| Layer | Content | Version |
| ----- | ------- | ------- |
| (devcontainer-base) | Debian 13, user `dev`, zsh, SSH server; Go, Node.js with npm, Deno, Prettier with Tailwind CSS class sorting | see [base](https://github.com/majikmate/devcontainer-base#content) |
| `playwright-deps` | native libraries of the Playwright browsers Chromium, Firefox and WebKit | Debian packages of the Debian release ([`debianPin`](https://github.com/majikmate/devcontainer-core/blob/main/pkg/layers/os.go#L31-L34)) |
| `html-validate` | VS Code extension HTML-validate (offline HTML5 validator) and the global configuration `/.htmlvalidate.json` | newest extension release from the Marketplace |
| `docker` | Docker Engine with Buildx and Compose in the container (see [Docker](#docker)) | newest Debian packages of Docker from `download.docker.com` |

Playwright itself is installed in each project
(`npm install -D @playwright/test`).

## Docker

The image has Docker Engine with Buildx and Compose (Docker-in-Docker): each
container has its own engine. The engine needs privileged mode, so it starts
only when the assignment asks for it. An assignment that uses Docker adds one
line to its `.devcontainer/devcontainer.json`:

```jsonc
{
  "name": "Classroom Advanced",
  "image": "ghcr.io/majikmate/devcontainer-classroom-web-advanced:2",
  "privileged": true,
}
```

- **Without this line** the container is the same as before, and Docker does
  not start (`docker` commands answer that they cannot connect to the engine).
- **With this line** the engine starts with the container. The user `dev` uses
  it without `sudo`: `docker build`, `docker run`, `docker compose`. Ports that
  a container publishes (`docker run -p 8080:80 …`) are forwarded by VS Code
  like other ports of the container.
- **Data:** images, containers and volumes of the engine are in a volume of
  the container at `/var/lib/docker`, so they stay after a rebuild.
- **Devspaces** refuses privileged mode while the host access checks are on.
  The student runs **Turn Off Host Access Checks…** once in the menu of the
  devspace in the view Docker Hosts, only for an assignment that uses Docker.
  GitHub Codespaces and the Dev Containers extension accept privileged mode.
- **Log of the engine:** `/var/log/dockerd.log`. `sudo devcon docker-start`
  starts the engine again.

## VS Code

- **Extensions:** the extensions of the base image, plus
  [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint),
  [GitHub Pull Requests](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github),
  [Live Preview](https://marketplace.visualstudio.com/items?itemName=ms-vscode.live-server),
  [Lorem Ipsum](https://marketplace.visualstudio.com/items?itemName=tyriar.lorem-ipsum),
  [Tailwind CSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss),
  [ES JS Snippets](https://marketplace.visualstudio.com/items?itemName=r5n.es-js-snippets),
  [Vitest](https://marketplace.visualstudio.com/items?itemName=vitest.explorer),
  [Playwright Test](https://marketplace.visualstudio.com/items?itemName=ms-playwright.playwright),
  [HTML-validate](https://marketplace.visualstudio.com/items?itemName=html-validate.vscode-html-validate).
- **HTML validation:** HTML-validate checks HTML while you type, offline, and
  shows the problems in the editor and in the Problems view. The global
  configuration `/.htmlvalidate.json` uses the recommended rules without the
  style rules that conflict with Prettier (`<!doctype html>`, `<br />` are
  valid HTML). A project can change single rules in its own
  `.htmlvalidate.json`.
- **Formatting and code quality:** Prettier formats on save with the standard
  Prettier style and sorts Tailwind CSS classes; ESLint fixes all fixable
  problems on save.
- **AI:** GitHub Copilot is built into VS Code and turned on. Students need
  Copilot access, for example free through
  [GitHub Education](https://education.github.com/).
- **GitHub Pull Requests:** branch names and pull request defaults are set.
  Live Preview opens in the external browser and serves the folder `dist`.
- Extension recommendations are off. The folder `.devcontainer` is hidden.

## Releases

- **Nightly check at 00:17 UTC** (02:17 CEST). A new version is released when an input
  changes: `.devcontainer`, `README.md` or the digest of `devcontainer-base:2`. Pending
  Debian updates and an age above 7 days also lead to a new version.
- **Manual:** **Actions → Release → Run workflow**. The option `upstream` (on
  by default) first updates base and core; `force` releases without a change.
- **Pull requests** build and test both architectures and publish nothing.
- **Kept versions:** the newest 5 releases and the tags `2`, `2.x` and
  `latest`. Older releases are deleted after every release run, and workflow
  runs after 30 days. **Actions → Prune** lists or deletes them at once; the
  scope `all-but-newest` keeps only the newest release and the newest run of
  each workflow.

Rules: [Releases](https://github.com/majikmate/devcontainer-core#releases).

## Change the image

Change `.devcontainer/` or `README.md` through a pull request and consider the
effect on the students. After the merge, the new image is released
automatically (GitHub shows the README of the newest image on the package
page).

---

© 2026 Hannes Stauss (scalarion@nimblescape.com) · [MIT License](LICENSE).
