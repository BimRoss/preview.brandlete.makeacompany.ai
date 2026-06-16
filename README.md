# preview.brandlete.makeacompany.ai

Preview / staging mirror of `brandlete.makeacompany.ai`. Lives at <https://preview.brandlete.makeacompany.ai>.

Use this repo to iterate on UI/UX changes without touching the live lander. Same stack (single `index.html`, nginx-alpine container); separate namespace (`preview-brandlete`), separate ingress + TLS cert. Robots `Disallow: /` so it stays out of search.

When a preview iteration is locked in, port the change to `BimRoss/brandlete` and tag a release there.

## Stack

- `index.html` — the whole lander (Instrument Serif + Inter + JetBrains Mono).
- `img/` — brand assets.
- `Dockerfile` — `nginx:1.27-alpine`, static copy.
- `.github/workflows/build.yml` — tag a `v*` to build + ship via the BimRoss gitops release pipeline.
- Cluster manifests live in [`BimRoss/rancher-admin`](https://github.com/BimRoss/rancher-admin) under `admin/apps/preview-brandlete/`.
