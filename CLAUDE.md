# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

ingress-nginx is [retired](https://www.kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/): best-effort
maintenance until March 2026, then no further releases. Per `CONTRIBUTING.md`, **new feature work is not
accepted** — only a limited set of patches (bug/security fixes). Keep changes minimal and in the style of the
surrounding code; prefer fixing over refactoring.

## Commands

Most `make` targets run inside the `e2e-test-runner` container via `build/run-in-docker.sh`, so Docker is
required and the host Go toolchain is mostly irrelevant. `make help` lists all targets.

```bash
make build            # build nginx-ingress-controller, dbg, wait-shutdown into rootfs/bin/$ARCH
make test             # Go unit tests (all packages except test/e2e, images, docs/examples)
make lua-test         # Lua unit tests (busted via resty, shared dicts preconfigured)
make helm-test        # helm unittest for charts/ingress-nginx (needs helm-unittest plugin locally)
make static-check     # runs every hack/verify-*.sh: boilerplate, codegen, gofmt, golangci-lint, luacheck, chart
make golint-check     # golangci-lint only (v2.3.0, config .golangci.yml)
make verify-docs      # regenerates annotation docs and fails if they differ
make dev-env          # kind cluster + build + deploy the controller
make dev-env-stop
make live-docs        # mkdocs on http://localhost:8000
```

### Running a single test

```bash
# one Go test (inside the toolchain image; some tests need /etc/ingress-controller, which the wrapper mounts)
build/run-in-docker.sh go test -run TestCheckIngress k8s.io/ingress-nginx/internal/ingress/controller/...

# one Lua test file (test/test-lua.sh takes an optional path; without args it runs the whole dir)
build/run-in-docker.sh test/test-lua.sh rootfs/etc/nginx/lua/test/balancer/ewma_test.lua
```

### e2e tests

```bash
make kind-e2e-test                                  # creates kind cluster, builds images, runs ginkgo suite
FOCUS="no-auth-locations" make kind-e2e-test        # ginkgo focus regex, matched against Describe text
E2E_NODES=7 E2E_CHECK_LEAKS=true make kind-e2e-test
make kind-e2e-chart-tests                           # helm chart e2e
make print-e2e-suite                                # list all specs
```

Useful env for iterating: `SKIP_CLUSTER_CREATION=true`, `SKIP_INGRESS_IMAGE_CREATION=true`,
`SKIP_E2E_IMAGE_CREATION=true`, `KIND_CLUSTER_NAME`, `IS_CHROOT=true`, `DEBUG=true` (keeps the cluster alive).
e2e runs against images tagged `ingress-controller/controller:1.0.0-dev` loaded into kind.

### Generated files that must be regenerated and committed

| Artifact | Generator | Verified by |
| --- | --- | --- |
| `docs/user-guide/nginx-configuration/annotations-risk.md` | `hack/update-annotation-doc.sh` (`cmd/annotations`) | `make verify-docs` |
| `pkg/apis/ingress/zz_generated.deepcopy.go` | `hack/update-codegen.sh` | `hack/verify-codegen.sh` |
| `deploy/static/provider/**/deploy.yaml` | `hack/generate-deploy-scripts.sh` (renders the chart with `hack/manifest-templates/*/values.yaml`) | — |
| `charts/ingress-nginx/README.md` | `helm-docs --chart-search-root charts` | CI `chart-lint` job (`git diff --exit-code`) |

New files need the Apache boilerplate header (`hack/boilerplate/`), enforced by `make static-check`.
`magefiles/` is maintainer release tooling (mage): chart/tag bumps and changelog generation.

## Architecture

### Processes and binaries

- `cmd/nginx` → `nginx-ingress-controller`, the only control loop shipped in the image. It owns both the
  Kubernetes watches and the NGINX master process.
- `cmd/dbg`, `cmd/waitshutdown` → small helpers also baked into `rootfs` (see `build/build.sh`).
- `cmd/dataplane` is an unfinished control-plane/dataplane split (same `controller.NewNGINXController`, no
  Kubernetes client, TODOs about webhook/ingress-class). It is **not** built into the image; don't assume it is live.
- `cmd/plugin` → `kubectl-ingress-nginx` krew plugin, built by goreleaser, not by `make build`.
- `cmd/annotations` → annotation documentation generator.

### The sync loop (the thing to understand first)

1. `internal/ingress/controller/store` runs informers over Ingress, IngressClass, Service, EndpointSlice,
   Secret, ConfigMap and keeps a local model. Annotations are parsed once per Ingress change in the store's own
   `syncIngress` (`store.go`) and cached in a parallel annotation store (`ingress_annotation.go`), not re-parsed
   on every read — the admission path deliberately bypasses that cache.
2. Events enqueue into `internal/task` — a single-worker rate-limited queue, so sync is serialized.
3. `syncIngress` (`internal/ingress/controller/controller.go`) builds a fresh `ingress.Configuration`
   (`pkg/apis/ingress/types.go`) via `getConfiguration` → `getBackendServers`/`createServers`/`createUpstreams`,
   and diffs it against `n.runningConfig`.
4. If `utilingress.IsDynamicConfigurationEnough` says the diff needs a reload, `OnUpdate`
   (`internal/ingress/controller/nginx.go`) renders `rootfs/etc/nginx/template/nginx.tmpl`, validates it with
   `nginx -t` (`testTemplate`), writes `/etc/nginx/nginx.conf` and reloads.
5. Either way, `configureDynamically` POSTs backends, servers and certificates to
   `http://127.0.0.1:10246/configuration/*`, handled by `rootfs/etc/nginx/lua/configuration.lua`, which stores
   them in shared dicts consumed by `balancer.lua` / `certificate.lua`. Endpoint and certificate changes
   therefore never reload NGINX.

Ports (`internal/nginx/main.go`): `10245` Go profiler, `10246` NGINX status + internal configuration endpoint,
`10247` stream configuration.

### Three configuration layers

- **Flags** — `pkg/flags` produces `controller.Configuration`.
- **ConfigMap** — `internal/ingress/controller/template/configmap.go:ReadConfig` maps string keys onto
  `internal/ingress/controller/config/config.go` (`NewDefault()` holds every default). Adding a global setting
  means touching `config.go`, possibly `ReadConfig`, `nginx.tmpl`, chart values and docs.
- **Annotations** — per-Ingress, `internal/ingress/annotations`.

### Adding or changing an annotation

Each annotation is its own package exposing `NewParser(resolver.Resolver) parser.IngressAnnotation` with
`Parse`, `Validate` and `GetDocumentation`, plus a `parser.Annotation` var declaring `Group`, `Scope`
(location/ingress), `Risk` and a `Validator` (see `internal/ingress/annotations/upstreamvhost/main.go` as the
canonical small example). Wire it up in `internal/ingress/annotations/annotations.go` (field on the `Ingress`
struct **and** an entry in `NewAnnotationFactory`), consume it in `controller.go`
(`locationApplyAnnotations`/`createServers`) and in `nginx.tmpl`, then regenerate the annotation docs.

`Risk` is a security control, not metadata: `parser.CheckAnnotationRisk` rejects annotations above the
configured `annotations-risk-level`, and `dropSnippetDirectives` strips snippets when
`allow-snippet-annotations` is off. The project's threat model assumes anyone who can create an Ingress is a
cluster admin — never loosen validation or risk levels casually.

### Admission webhook

`CheckIngress`/`CheckWarning` in `controller.go` do a full dry-run: parse annotations, build the whole
configuration, render the template and run `nginx -t`. A template or annotation bug consequently surfaces as
rejected Ingress objects, and webhook latency scales with cluster size — keep that path cheap.

### Template layer

`internal/ingress/controller/template/template.go` holds the `funcMap`; any helper used in `nginx.tmpl`
(~1500 lines) must be registered there and unit-tested in `template_test.go`. The template is rendered for
http and stream config; `buffer_pool.go` exists because rendering happens on every reload.

### Lua layer

`rootfs/etc/nginx/lua/` is OpenResty code loaded by `ngx_conf_init*.lua`: `balancer.lua` plus strategies in
`balancer/` (round robin, chash, chashsubset, ewma, sticky balanced/persistent), `certificate.lua` (dynamic
certs + OCSP), `monitor.lua` (metrics socket), `lua_ingress.lua` (per-request rewrite/redirect logic),
`tcp_udp_*` for stream. Shared dict declarations live in `nginx.tmpl` and are mirrored in `test/test-lua.sh`
— add a dict in one place and you must add it in the other. Test files must be named `*_test.lua`.
`luacheck` globals are whitelisted in `hack/verify-lualint.sh` and `.luacheckrc`.

### Packaging

`images/` builds the base images (the NGINX base is a custom OpenResty-ish build, pinned by the `NGINX_BASE`
file); `rootfs/` builds the controller image (`Dockerfile` and `Dockerfile-chroot`, the latter running NGINX in
a chroot via `rootfs/chroot.sh`). `TAG` holds the controller version. `charts/ingress-nginx` is the published
chart and the source of truth for `deploy/static`.
