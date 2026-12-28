<h1 align="center">
  <img src="media/logo/icon-sba.svg" alt="Perdu" width="144" height="64">
</h1>

<p align="center">
  <strong>
    Perdu is a self-hosted landing page that discovers services automatically from docker labels, for homelabs and family stacks.
  </strong>
</p>

<p align="center">
  <a href="demo/README.md">Demo</a>
  •
  <a href="https://crazygolem.github.io/perdu/deploy/">Deployment</a>
  •
  <a href="https://crazygolem.github.io/perdu/">Manual</a>
  •
  <a href="https://github.com/crazygolem/perdu/discussions">Feedback</a>
</p>

<p align="center">
  Docker image for <i>linux/amd64</i> and <i>linux/arm64</i><br>
  <code>ghcr.io/crazygolem/perdu</code>
  <br>
  <a href="https://github.com/crazygolem/perdu/pkgs/container/perdu">Registry</a>
  •
  <a href="CHANGELOG.md">Release Notes</a>
</p>

<p align="center">
  <img alt="The demo's page, listing a home server's services with their icons and descriptions, split diagonally between its light and dark schemes" src="media/screenshot.png">
</p>

<details>
  <summary>Gallery: more screenshots showcasing perdu</summary>
  <p align="center">
    <img alt="The user menu open, listing 'Change password' and 'Log out' actions" src="media/screenshot-menu.png" width="720"><br>
    <em>The user menu, where services can place actions typically relevant to users for managing their account and settings.
    The menu is only shown when it contains entries visible to the user.</em>
  </p>
  <p align="center">
    <img alt="The language switcher's dropdown open, listing six languages" src="media/screenshot-locales.png" width="720"><br>
    <em>The language switcher in its dropdown form, accommodating a large number of languages.</em>
  </p>
  <p align="center">
    <img alt="The demo's page on a phone, in the dark scheme" src="media/screenshot-phone.png" width="390"><br>
    <em>The adaptive layout accommodates smaller screens.</em>
  </p>
</details>

> [!IMPORTANT]
> Perdu has not reached its 1.0 release, and nothing in it is a compatibility promise yet: its flags, labels, expressions, cookie names and log lines may change in any release, including a minor one.

## Why perdu

Label a container with the services it provides, and perdu automatically updates its pages to reflect your stack; no need to maintain a separate configuration for your list of services.

Perdu is essentially a static site generator reading its dynamic inputs from docker labels, and paired with a mechanism to enable per-viewer frontend customizations: behind an authenticating reverse proxy, the frontend can apply small per-viewer touches, such as hiding services and actions based on the viewer's groups.

Perdu is geared towards homelabs, family stacks and internal team deployments: protecting services or keeping them secret from some users is not in its scope, and the backend sends the whole list of services it discovers to any user able to reach it, including hidden ones.

- **Deployment-tool agnostic**: Works out of the box with compose and the tools built on it (e.g. Portainer stacks, Dockge), and with other container deployment tools (e.g. Podman Quadlets, Ansible) via configurable workload labels (mixing tools that use different labels on the roadmap); reads Docker Engine's API, or Podman's Docker-compatible one.
- **Multilingual**: Service names and description in any language (operator-provided translations for interface text on the roadmap); automatic detection by default of the user's preferred languages via their system and browser settings, and explicit selection via a language switcher.
- **Flexible support of icon libraries**: Configurable icon providers via shorthands mapped to their CDN (or any other proxy or resource server), asynchronous fetching and caching by the backend with graceful handling of temporary disruptions; local-only library mounts for private libraries and overrides.
- **Dark theme support**: Follows the user's system dark/light theme preference (manual switch on the roadmap); recolors monochrome icons to follow the theme in dark/light mode.
- **Vanilla JS**: The frontend's dynamic features and per-viewer touches are implemented via small, lean and reusable scripts, making use of standard browser APIs (operator-provided asset overrides on the roadmap).
- **Accessible**: The built-in template targets WCAG 2.2, level AA.

## Trying perdu out

The [**demo**](demo/README.md) (a family's home server behind a mock login that offers three viewers) provides a beginner-friendly docker compose stack to try out perdu with some mock services.
If you don't use compose, read on to get a feel.

```sh
docker pull ghcr.io/crazygolem/perdu:latest
```

To try it on the machine running docker, give it the docker socket, and the locale its pages fall back to, the one flag it requires:

```sh
docker run --rm -p 127.0.0.1:8080:8080 \
    -v /var/run/docker.sock:/var/run/docker.sock \
    --group-add "$(stat -c %g /var/run/docker.sock)" \
    ghcr.io/crazygolem/perdu:latest \
        --default-locale=en \
        --workload-labels='' \
        --icons-remote='si:https://cdn.jsdelivr.net/npm/simple-icons@v16/icons/{name}.svg'
```

Then open <http://localhost:8080/>, which lists the containers carrying perdu's [labels](https://crazygolem.github.io/perdu/labels/): none until you add some.
This one runs nothing and carries a service's labels:

```sh
docker run -d --name perdu-example --network none \
    --label perdu.enable=true \
    --label perdu.name=Example \
    --label perdu.description='An idle container, labelled for perdu' \
    --label perdu.url=https://example.com/ \
    --label perdu.icon=si:docker \
    docker.io/alpine:3.25 tail -f /dev/null
```

Reload the page to see its tile, and remove it with `docker rm -f perdu-example`.

By default, perdu expects to run in a compose stack; the `--workload-labels=''` option makes perdu read its labels from each container individually instead.
Perdu ships no icon library: the `--icons-remote` option fetches the example's `si:` icon from [Simple Icons](https://crazygolem.github.io/perdu/icons/#simple-icons).

> [!NOTE]
> Mounting the socket is root-equivalent on the host, which suits a try but not a deployment: [Deploying perdu](https://crazygolem.github.io/perdu/deploy/) has a compose stack snippet reaching the docker API through a socket proxy, and describes what the reverse proxy in front of perdu must do.

## This repository

I'd love to hear your feedback, whether you're trying perdu out or running it; don't hesitate to open a [discussion](https://github.com/crazygolem/perdu/discussions) in this repository.

Perdu's sources aren't public yet: they will be released when perdu reaches the 1.0 milestone, likely under a copyleft licence.
Until then, this repository holds what its releases publish, the manual, the demo, the release notes and the licences, and is updated automatically.
Changes made here don't survive the next update.

Each release's tag keeps its manual, in `docs/`, as it shipped, while the [site](https://crazygolem.github.io/perdu/) follows the latest release.

## Licences

* Perdu's image, its binary and what ships with it, is licensed under the MIT licence, in [`LICENSE`](LICENSE), as is the rest of this repository where nothing below says otherwise.
  [`NOTICES`](NOTICES) gives the licences of what the image ships besides perdu, which it also carries in `/licenses/`.
* The manual, [`docs/`](docs/), is licensed under CC BY-SA 4.0, and its examples under 0BSD: [`docs/LICENSE`](docs/LICENSE).
* The demo, [`demo/`](demo/), is licensed under 0BSD: [`demo/LICENSE`](demo/LICENSE).
* Perdu's icon and favicon, in [`media/logo/`](media/logo/) and copied in `overrides/` for the site, aren't covered by those licences: all rights are reserved, except redistributing them unmodified as part of perdu and using them unmodified to refer to perdu, as [`media/logo/LICENSE`](media/logo/LICENSE) says.
* The screenshots aren't covered by those licences: the logos they show belong to their owners.
