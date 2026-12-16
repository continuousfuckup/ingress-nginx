# Building and deploying the patched controller (`continuousfuckup/ingress-nginx-patch`)

This fork rebases the NGINX base image onto **nginx 1.31.11** (upstream ingress-nginx ships 1.27.1) and
publishes the resulting controller image to a single Docker Hub repository,
`docker.io/continuousfuckup/ingress-nginx-patch`.

Upstream ingress-nginx is [retired](https://www.kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/) and
will never publish this combination, so these images — and the CVE patching that follows them — are
self-maintained.

| | |
| --- | --- |
| Source | <https://github.com/continuousfuckup/ingress-nginx>, branch `nginx-1.31.11-go1.27.5` (forked from `kubernetes/ingress-nginx` at the v1.15.1 release commit `dbb11b92d`) |
| Images | `docker.io/continuousfuckup/ingress-nginx-patch` |
| Deployable tag | `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25` (manifest list, amd64 + arm64) |

### Security content of the current core

1.31.11 (09 Dec 2026) and 1.31.10 (23 Nov 2026) close seven CVEs on top of 1.31.9. Those reachable from an
ingress-nginx configuration:

| CVE | Issue |
| --- | --- |
| CVE-2026-137663 | use-after-free when a subrequest is created while discarding the request body |
| CVE-2026-141128 | segfault under TLSv1.3 when a connection goes keepalive with a pending write |
| CVE-2026-141132 | buffer overflow with `underscores_in_headers` when proxying to FastCGI/SCGI/uwsgi |
| CVE-2026-141133 | uninitialized worker memory disclosed via `$document_root` when `root`/`alias` use variables containing nulls |
| CVE-2026-141135 | use-after-free with HTTP/3 plus OCSP stapling or `ssl_ocsp` |
| CVE-2026-132779 | excessive CPU usage via `ssl_early_data` |

Plus HTTP/2 flow-control, resolver and HTTP/3 bugfixes, and a fix for CPU spinning on SSL connections to
backends. CVE-2026-141138 (`ngx_http_mp4_module` buffer overflow) does not apply — that module is not built
into this image.

### Security content of the Go side

Rebasing the core cleared every OS-package finding, which left the three Go binaries
(`nginx-ingress-controller`, `dbg`, `wait-shutdown`) as the only remaining source of CVEs. A trivy scan of
`v1.15.1-nginx1.31.11` reported 166 findings: 48 distinct `stdlib` CVEs against Go 1.26.1, counted once per
binary, plus 22 module CVEs in the controller binary alone.

| Component | Was | Now | Floor demanded by the scan |
| --- | --- | --- | --- |
| Go toolchain (`stdlib`) | 1.26.1 | 1.27.5 | **1.27.5** — trivy's floor was 1.26.12, but Docker Scout additionally reports `CVE-2026-97050` (HIGH 7.5) against `>=1.25.0, <1.27.5`, which no 1.26.x release fixes |
| `golang.org/x/net` | 0.52.0 | 0.65.0 | 0.64.0 — 17 CVEs across eight fix tiers |
| `golang.org/x/text` | 0.35.0 | 0.45.0 | 0.41.0 — `CVE-2026-56851`, `CVE-2026-56852` |
| `golang.org/x/sys` | 0.42.0 | 0.51.0 | 0.44.0 — `CVE-2026-39824` |
| `go-openapi/swag` + 11 submodules | 0.25.5 | 0.30.1 | 0.27.1 — `CVE-2026-85280` in `swag/yamlutils` |
| `go.opentelemetry.io/otel`, `otel/trace` | 1.42.0 | 1.48.0 | 1.47.0 — `CVE-2026-128085` |

Each was taken to the newest release rather than the exact fix floor, so the next scan has margin.

Two consequences of the resolution, both deliberate:

- `golang.org/x/crypto` was pulled 0.49.0 → 0.61.0 by x/net's own requirement, and that version has removed
  the `openpgp` package, so `go mod tidy` added `golang.org/x/crypto/openpgp v0.1.0-deprecated` as an
  indirect. It is reached only through `magefiles/steps` → `go-github/v48`, which is maintainer release
  tooling and is not compiled into any shipped binary. Pinning x/crypto back to 0.49.0 drags x/net back to
  0.52.0, so holding it is not an option.
- `go-openapi/jsonpointer` moved 0.22.5 → 1.0.4 as part of the swag family bump.

The `go` directive in `go.mod` stays at `1.26.1`. The toolchain is newer than the directive, which is fine —
the directive sets the language version, not a ceiling.

### Scanner coverage — trivy alone is not enough here

**Use two scanners.** trivy and Docker Scout disagree about these images, and the disagreement is structural:

| Scanner | On `-go1.27.5-alpine3.25` | On the earlier `-go1.27.5` | On upstream v1.15.1 |
| --- | --- | --- | --- |
| trivy 0.77.0 | **0 findings** | 0 findings | 461 (195 unique) |
| Docker Scout | **0C 0H 0M 0L** | 5 findings, "none fixable" | affected by the same 5, plus everything trivy reports |

Alpine's security database is **fix-based**: an advisory lands once a fixed package exists. trivy reads that
database, so an acknowledged-but-unfixed Alpine vulnerability is invisible to it *by construction*. Scout
cross-references NVD, which records the vulnerability regardless. A clean trivy report therefore means
"nothing with an available fix is missing" — not "nothing is wrong".

There is also one genuine trivy gap, which is what drove the move to Go 1.27.5: `CVE-2026-97050` (HIGH 7.5,
Go `stdlib`, affected `>=1.25.0, <1.27.5`) is **absent from OSV**, where trivy sources its Go advisories. Only
Scout reported it. Had the toolchain stayed on the 1.26 branch — where no release fixes it — trivy would have
kept reporting a clean image indefinitely.

### The "not fixed" trap, and how the last five were actually cleared

Five Scout findings survived the Go 1.27.5 rebuild. All five read **`Fixed version: not fixed`**, and that
field was read here as "no fix exists". **It does not mean that.** Alpine's secdb is per-branch, so the field
means "not fixed *on the branch this image is built from*". Alpine 3.25 shipped a newer version of all five:

| CVE | Package | Alpine 3.23.3 | Alpine 3.25.1 |
| --- | --- | --- | --- |
| `CVE-2026-33186` (CRITICAL 9.1) | `grpc` | 1.76.0-r2 | **1.85.4-r0** |
| `CVE-2026-0994` (HIGH) | `protobuf` / `libprotobuf` | 31.1-r1 | **31.1-r4** |
| `CVE-2025-60876` (MEDIUM 6.5) | `busybox` | 1.37.0-r31 | **1.38.0-r9** (arm64) / **r10** (amd64) |
| `CVE-2026-58055` (MEDIUM) | `nghttp2-libs` | 1.69.0-r0 | **1.71.0-r0** |
| `CVE-2025-8732` (LOW) | `libxml2` | 2.13.9-r2 | **2.13.9-r5** |

Moving the base to `alpine:3.25.1` took all five out of range and brought both scanners to zero. The lesson
for the next round: when a finding says "not fixed", check the *other* branches of the distro before writing
it off, and check what your base is pinned to.

#### The reachability analysis, kept for the record

Before the 3.25 move, each of the five was checked against the published arm64 image's filesystem rather than
inferred. Four named a component the image does not contain:

| CVE | Vulnerable component | Verified in image |
| --- | --- | --- |
| `CVE-2026-33186` | gRPC-**Go** server routing (`:path` without a leading slash bypasses `grpc/authz`) | **absent** — ships gRPC C++ (`libgrpc++.so.1.76`); `strings` on the controller binary finds no `google.golang.org/grpc`; `go list -deps ./cmd/nginx` matches no grpc package; no gRPC server exists |
| `CVE-2026-0994` | **Python** protobuf `json_format.ParseDict()` (PYSEC-2026-1805) | **absent** — no `python3`, no `google.protobuf` |
| `CVE-2026-58055` | **nghttpx** proxy daemon | **absent** — only `libnghttp2.so.14` |
| `CVE-2025-8732` | **`xmlcatalog`** CLI, local attack required | **absent** — library only |
| `CVE-2025-60876` | BusyBox **wget** request-target CRLF injection | `/usr/bin/wget` **present**, but no caller in the controller, Lua or template layer |

Scanners match advisories to packages largely by name and version range, and `grpc`, `protobuf` and `nghttp2`
each name a family with several independent implementations — a Go advisory and an Alpine C++ package share
a name but not a codebase.

That analysis was correct as far as it went, and it is the right first response to a critical finding. But it
was used here to argue the findings were *unfixable*, which they were not — they were one base branch away
the whole time. **Reachability justifies not panicking; it never justifies not patching.** Note also the
corollary: dropping the OpenTelemetry module was considered as the "only lever" against the `grpc` finding.
It would have removed two findings and no vulnerability, and it would have been the wrong fix even if the
findings had been real.

## What changed relative to upstream

| Area | Change |
| --- | --- |
| NGINX core | `1.27.1` → `1.31.11` (`images/nginx/rootfs/build.sh:21`) |
| Core patches | 32 OpenResty `1.31.11` patches replace the `1.27.1` set; `00_drop-alias-root.patch` rebased by hand |
| Patches dropped | `CVE-2025-23419` backport (fixed upstream in 1.27.4) and `stream_proxy_protocol_v2` (nginx 1.31.x implements `ngx_proxy_protocol_v2_write` natively) |
| Lua/OpenResty | component pins aligned to the OpenResty `1.31.8.1` matrix — `lua-nginx-module v0.10.32rc7`, `stream-lua v0.0.20rc3`, `lua-resty-core v0.1.35rc2`, `luajit2 v2.1-20261023`, and others |
| `ngx_devel_kit` | source moved from `vision5` (stalled at v0.3.4) to the maintained `openresty` fork at v0.3.6 |
| Template | `nginx.tmpl` now emits `keepalive 0;` when `upstream-keepalive-connections: 0`, because nginx 1.29.7 made upstream keepalive default-on |
| Base OS | `alpine:3.23.3` → `alpine:3.25.1` in both stages of `images/nginx/rootfs/Dockerfile` and in `rootfs/Dockerfile-chroot:26`, to clear the last five Scout findings. `abseil-cpp-crc-cpu-detect` had to become `abseil-cpp-crc-internal`: abseil 2608 no longer builds `libabsl_crc_cpu_detect.so` at all, so the 3.23 package name does not exist in 3.25 and the runtime `apk add` fails outright without the swap |
| Base image tag | `images/nginx/TAG` → `v2.3.3` |
| Go toolchain | `GOLANG_VERSION` `1.26.1` → `1.27.5`, to clear 48 `stdlib` CVEs in the three shipped binaries plus `CVE-2026-97050`, which has no fix on the 1.26 branch |
| Go builder image | `golang:${GOLANG_VERSION}-alpine3.23` → `-alpine3.25` (Makefile:113 and five `images/*/rootfs/Dockerfile`), because no `alpine3.23` tag is published for Go 1.26.12 or 1.27.5 |
| Go dependencies | `x/net` 0.52.0 → 0.65.0, `x/text` 0.35.0 → 0.45.0, `x/sys` 0.42.0 → 0.51.0, `go-openapi/swag` (12 submodules) 0.25.5 → 0.30.1, `otel`/`otel/trace` 1.42.0 → 1.48.0, `google.golang.org/grpc` 1.79.3 → 1.86.0 (also in the separate module `images/go-grpc-greeter-server/rootfs/go.mod`) |
| Runtime `patch` | removed from the runtime `apk add` in `images/nginx/rootfs/Dockerfile`. `build.sh:157` installs its own copy for the builder stage and applies the patches at `:430`; nothing in the controller, Lua or template layer shells out to `patch(1)` at runtime. Clears `CVE-2026-56288` and `CVE-2026-56289` |
| Provenance labels | `org.opencontainers.image.{title,source,documentation,vendor}` in `rootfs/Dockerfile` and `rootfs/Dockerfile-chroot` repointed at this fork, and `REPO_INFO` passed explicitly at build time so `--version` stops reporting `kubernetes/ingress-nginx` as the source |

The Go controller *source* is unchanged — only the toolchain and the module pins moved. The `rc`-suffixed Lua module versions are not prereleases in any
meaningful sense: the newest *stable* `lua-nginx-module` (v0.10.31) does not support nginx 1.31.x at all, and
these exact versions are what the stable OpenResty 1.31.8.1 release ships.

The core and the Lua stack are versioned independently here, and they have drifted apart: the core is at the
newest mainline nginx while the Lua pins still track OpenResty 1.31.8.1. OpenResty has since released
1.31.9.1, which moves `lua-nginx-module` to 0.10.32rc8, `stream-lua` to 0.0.20rc4, `lua-resty-core` to
0.1.35rc3 and `luajit2` to 2.1-20261117. Those bumps are *not* applied — aligning them is a separate change
that needs its own `make lua-test` and e2e run.

## Prerequisites

- Docker with buildx
- `docker login` as the owner of `continuousfuckup/ingress-nginx-patch`
- Go toolchain only if you build outside the provided containers (the `make` targets run in Docker)
- ~20-60 minutes for the base image build; it compiles nginx, LuaJIT, ModSecurity, opentelemetry-cpp and brotli
- **Memory:** ~8 GiB available to Docker is enough for one architecture at a time. It is *not* enough to
  build two architectures in a single `--platform a,b` invocation — see Appendix B. `build.sh` parallelises
  to `nproc - 1` (`:279`, `:543`), so concurrent platform builds double an already memory-hungry compile.

### Credentials and remotes

**No credential belongs in this working tree.** The SSH key for the fork lives at
`~/.ssh/id_github_continuousfuckup` (mode 600) and is bound to this repository alone:

```bash
git config core.sshCommand "ssh -i ~/.ssh/id_github_continuousfuckup -o IdentitiesOnly=yes"
```

`IdentitiesOnly=yes` matters — without it, ssh offers every key the agent holds and GitHub authenticates you
as whichever one it accepts first, which on a machine with several GitHub identities is not necessarily this
one. Scoping it with `core.sshCommand` rather than a global `~/.ssh/config` entry keeps the choice local to
this clone.

Remotes follow the standard fork layout, so a bare `git push` cannot aim at the upstream project:

| Remote | URL | Purpose |
| --- | --- | --- |
| `origin` | `git@github.com:continuousfuckup/ingress-nginx.git` | this fork — push here |
| `upstream` | `https://github.com/kubernetes/ingress-nginx.git` | fetch only; its push URL is deliberately set to an invalid placeholder |

Docker Hub uses the credential already in Docker Desktop's store. To check *which* account is active without
printing the secret:

```bash
echo "https://index.docker.io/v1/" | docker-credential-desktop get   # read only the Username field
```

Getting this wrong is not subtle but it is easy: pushing to a namespace the stored credential does not own
fails with `denied: requested access to the resource is denied` only after every layer has been uploaded.

## Tag scheme

One Docker Hub repository holds everything, separated by tag:

| Tag | Contents |
| --- | --- |
| `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25-amd64` | controller image, x86-64 |
| `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25-arm64` | controller image, arm64 |
| `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25` | manifest list pointing at both of the above — the tag you deploy |
| `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25-chroot` | the chroot controller variant (optional, same arch-suffix scheme) |
| `nginx-base-1.31.11` | the NGINX base image (only needed in the registry for a concurrent multi-platform build) |

Build and push one arch-suffixed tag per architecture, then join them into the unsuffixed manifest-list tag
(Appendix B). Nodes pull their own architecture and `exec format error` becomes impossible. If you only ever
run one architecture, pushing just that arch-suffixed tag and deploying it directly is fine.

Do not reuse the repo's own `TAG` file value. It still reads `v1.15.0` while the tree is the v1.15.1 release
commit (the chart's `appVersion` is `1.15.1`), so an unqualified `v1.15.0` would understate what you built.
Encode the controller release and every pinned component that moves independently of it — currently the
nginx core and the Go toolchain, as above. The `-go<version>` segment exists because a Go-only rebuild shares
its nginx core with `v1.15.1-nginx1.31.11`; republishing that tag with different contents would be served
stale to every node that already cached it under `imagePullPolicy: IfNotPresent`.

## Step 0 — check your node architecture first

Do this before building anything. An architecture mismatch is the single most common way this goes wrong,
and it fails as `exec /usr/bin/dumb-init: exec format error` only after you have built, pushed and deployed.

```bash
kubectl get nodes -o custom-columns=NAME:.metadata.name,ARCH:.status.nodeInfo.architecture
```

An Apple Silicon Mac builds `arm64` by default, so if that command prints `amd64` you **must** set
`TARGET_ARCH=amd64` below. Cross-building works through QEMU emulation but is slow for this image; a native
amd64 host or CI is considerably faster. A mixed-architecture cluster needs the manifest list from
Appendix B.

```bash
export HUB_REPO=continuousfuckup/ingress-nginx-patch
export IMG_TAG=v1.15.1-nginx1.31.11-go1.27.5-alpine3.25
export TARGET_ARCH=amd64                       # must match your nodes
export BASE_LOCAL=nginx-base:v2.3.3-${TARGET_ARCH}
```

`${IMG_TAG}` stays architecture-free; the arch suffix is added when tagging and pushing, so the same
`IMG_TAG` is reused for the ldflags version string and the manifest-list tag.

## Step 1 — build the NGINX base image

```bash
cd images/nginx/rootfs
docker buildx build --platform linux/${TARGET_ARCH} --load -t ${BASE_LOCAL} .
cd -
```

The patch loop is the first thing that runs, and `build.sh` uses `set -o errexit`, so a patch that no longer
applies fails here immediately. Expect plenty of `Hunk … succeeded … with fuzz N (offset M lines)` messages
even though the bundle is OpenResty's own set for this exact core — OpenResty carries many of these patches
forward unchanged across releases, so their context lines are stale and GNU patch absorbs the drift. Fuzz up
to 2 and offsets of several hundred lines are normal here and are *not* evidence of a version mismatch.

Because fuzz can place a hunk somewhere plausible but wrong, the build succeeding is not sufficient
verification. The check that actually settles it is a tree comparison: patch the new core and the previous
known-good core, diff the two patched trees, and confirm that diff is identical to the pure upstream delta
between the two nginx versions. See Appendix A for the 1.31.11 run of exactly that.

Note for anyone verifying on macOS: `/usr/bin/patch` is `patch 2.0-12u11-Apple`, which does **not** print
fuzz or offset diagnostics at all. Dry-running the patch set there looks perfectly clean and tells you
nothing. Use GNU patch (the Alpine build container has 2.8) for any claim about fuzz.

Sanity check:

```bash
docker run --rm ${BASE_LOCAL} nginx -V 2>&1 | head -3
```

## Step 2 — build the controller image under your repo name

`make image` hardcodes its tag as `$(REGISTRY)/controller:$(TAG)` (`Makefile:81`), which cannot produce
`continuousfuckup/ingress-nginx-patch:…`. Compile the binaries with `make`, then run `docker build` yourself:

```bash
# compiles nginx-ingress-controller, dbg and wait-shutdown into rootfs/bin/${TARGET_ARCH}/
# TAG is not optional: it is baked into the binary via ldflags
# (build/build.sh -> -X k8s.io/ingress-nginx/version.RELEASE=${TAG}) and is what
# `nginx-ingress-controller --version` and the startup banner report. Omit it and you
# inherit the repo's TAG file (v1.15.0) or whatever a previous build left behind.
make ARCH=${TARGET_ARCH} TAG=${IMG_TAG} build

docker build \
  --platform linux/${TARGET_ARCH} \
  --build-arg BASE_IMAGE=${BASE_LOCAL} \
  --build-arg VERSION=${IMG_TAG} \
  --build-arg TARGETARCH=${TARGET_ARCH} \
  --build-arg COMMIT_SHA=git-$(git rev-parse --short HEAD) \
  --build-arg BUILD_ID=UNSET \
  -t ${HUB_REPO}:${IMG_TAG}-${TARGET_ARCH} \
  rootfs
```

`--platform` matters when host and target differ: the `Dockerfile` has `RUN` steps that execute inside the
target-architecture image, so a cross-arch build needs QEMU emulation and an explicit platform.

Note the image is tagged `${IMG_TAG}-${TARGET_ARCH}` while `VERSION`/ldflags stay the plain `${IMG_TAG}`:
the arch belongs in the tag, not in the version the controller reports.

For the chroot variant, run the same command from the repo root with
`-f rootfs/Dockerfile-chroot` added (before the `rootfs` context argument — putting it after is a quoting
mistake that fails with `resolve : lstat  rootfs: no such file or directory`) and `-chroot` in the tag.

Note the published arch-specific chroot tags read `${IMG_TAG}-chroot-${TARGET_ARCH}`, not
`${IMG_TAG}-${TARGET_ARCH}-chroot`, so that `-chroot` stays adjacent to the manifest-list tag it belongs to.
Either ordering builds; retag before pushing if you build with the arch last.

## Step 3 — verify the image before you push it

Metadata can say `amd64` while the contents are wrong, and the failure mode is a crashlooping deployment.
Check the binaries themselves — no execution required, so this works for any architecture on any host:

```bash
c=$(docker create ${HUB_REPO}:${IMG_TAG}-${TARGET_ARCH})
for f in /usr/bin/dumb-init /nginx-ingress-controller /usr/local/nginx/sbin/nginx; do
  docker cp "$c":$f /tmp/archcheck >/dev/null && printf "%-32s %s\n" "$f" "$(file -b /tmp/archcheck | cut -d, -f2)"
done
docker rm -f "$c" >/dev/null
docker image inspect ${HUB_REPO}:${IMG_TAG}-${TARGET_ARCH} --format '{{.Os}}/{{.Architecture}}'
```

For `TARGET_ARCH=amd64` every line must say `x86-64`; for `arm64`, `ARM aarch64`. `dumb-init` is the one
that matters most — it is the ENTRYPOINT (`rootfs/Dockerfile:87`), so a mismatch there fails the container
instantly with `exec format error`, before any controller log line is ever written.

## Step 4 — push

```bash
docker push ${HUB_REPO}:${IMG_TAG}-${TARGET_ARCH}
```

Only the controller image needs pushing. The base image's layers are included in it, so
`nginx-base-1.31.11` only has to reach the registry for a concurrent multi-platform build (Appendix B).

For a multi-architecture cluster, repeat Steps 0-4 for the second architecture and then join the two tags
into a manifest list (Appendix B). For a single-architecture cluster, deploy
`${IMG_TAG}-${TARGET_ARCH}` directly.

## Step 5 — deploy with Helm

### The one thing that will silently defeat you

`controller-deployment.yaml:88` composes the image reference as:

```
{{ if .repository }}{{ .repository }}{{ else }}{{ .registry }}/{{ include "ingress-nginx.image" . }}{{ end }}:{{ .tag }}{{ include "ingress-nginx.imageDigest" . }}
```

The digest is appended **after** the tag, and the chart ships `controller.image.digest`
(`values.yaml:34`). If you set only `tag`, Kubernetes resolves the pinned digest and quietly pulls
**upstream v1.15.1** instead of your build. `digest` must be nulled.

### Values

Create `fork-values.yaml`:

```yaml
controller:
  image:
    # setting `repository` replaces registry + image entirely
    repository: continuousfuckup/ingress-nginx-patch
    # the manifest-list tag if you published one (Appendix B),
    # otherwise the arch-suffixed tag, e.g. v1.15.1-nginx1.31.11-amd64
    tag: v1.15.1-nginx1.31.11
    digest: null
    digestChroot: null
    pullPolicy: IfNotPresent
```

Then upgrade your existing release:

```bash
helm upgrade <release> <your-chart-ref> -n <namespace> -f fork-values.yaml
```

Prefer a values file over `--set … --reuse-values`; `--reuse-values` can silently drop values set by other
means. A quick one-off is still possible:

```bash
helm upgrade <release> <your-chart-ref> -n <namespace> --reuse-values \
  --set controller.image.repository=${HUB_REPO} \
  --set controller.image.tag=${IMG_TAG} \
  --set controller.image.digest=null
```

Notes:

- Because `repository` short-circuits the helper, it also **bypasses the automatic `-chroot` suffix**. To run
  the chroot image, set `controller.image.chroot: true` *and* point `repository`/`tag` at your
  `-chroot` tag. The `chroot` flag additionally switches the `extraModules` mount path to
  `/chroot/modules_mount` (`controller-deployment.yaml:160`), so it is not purely cosmetic.
- `controller.image.runAsUser: 101` / `runAsGroup: 82` still match this image; leave them alone.

### Recommended: canary alongside the current controller

This is a four-branch nginx jump with real behaviour changes. Rather than replacing your running controller,
install a second release with its own IngressClass and leader-election lock so the two do not fight:

```bash
helm install ingress-nginx-next <your-chart-ref> \
  -n ingress-nginx-next --create-namespace \
  -f fork-values.yaml \
  --set controller.ingressClassResource.name=nginx-next \
  --set controller.ingressClassResource.controllerValue=k8s.io/ingress-nginx-next \
  --set controller.ingressClassResource.default=false \
  --set controller.ingressClass=nginx-next \
  --set controller.electionID=ingress-nginx-next-leader
```

Move one low-risk Ingress across with `ingressClassName: nginx-next`, watch it, then widen.

## Step 6 — verify the rollout

```bash
kubectl -n <namespace> rollout status deploy/<release>-controller

# must report 1.31.11 — if it says 1.27.1, the digest override did not take effect
kubectl -n <namespace> exec deploy/<release>-controller -- nginx -V 2>&1 | head -3

# must report your tag — if it says v1.15.0 or 1.0.0-dev, TAG was missing from `make build`
kubectl -n <namespace> exec deploy/<release>-controller -- /nginx-ingress-controller --version

# confirm the image actually running
kubectl -n <namespace> get pods -l app.kubernetes.io/component=controller \
  -o jsonpath='{.items[*].spec.containers[*].image}{"\n"}'

kubectl -n <namespace> logs deploy/<release>-controller | grep -iE "nginx version|successfully reloaded"
```

The controller runs `nginx -t` on every sync and the admission webhook uses the same path, so a controller
that reconciles Ingresses at all has already validated its whole rendered configuration.

## Rollback

Only the image changed, so rollback is immediate:

```bash
helm rollback <release> -n <namespace>
```

## Behaviour changes to watch in production

These arrive with nginx 1.29.x and are the real operational risk — not the build:

1. **Host and port validation now follows RFC 3986** (1.29.4). Hostnames with underscores or unusual
   authority forms that previously passed may now be rejected.
2. **A bare LF as a chunked-body line terminator is now an error** (1.29.4). Affects non-conforming clients.
3. **Upstream keepalive is enabled by default** (1.29.7), along with `proxy_http_version 1.1` and no
   `Connection` header sent by default. This fork's template fix preserves the documented meaning of
   `upstream-keepalive-connections: 0`; confirm in your rendered config if you rely on it:
   ```bash
   kubectl -n <namespace> exec deploy/<release>-controller -- cat /etc/nginx/nginx.conf | grep -A3 upstream_balancer
   ```
4. **TLS 1.3 certificate compression is disabled by default** (1.29.1).

## Troubleshooting

### `exec /usr/bin/dumb-init: exec format error`

The image architecture does not match the node architecture. `/usr/bin/dumb-init` is the container
ENTRYPOINT (`rootfs/Dockerfile:87`), so a mismatch fails instantly at startup, before the controller runs.
Almost always: an `arm64` image built on an Apple Silicon Mac, deployed to `amd64` nodes.

Confirm both sides:

```bash
kubectl get nodes -o custom-columns=NAME:.metadata.name,ARCH:.status.nodeInfo.architecture
docker image inspect ${HUB_REPO}:${IMG_TAG} --format '{{.Os}}/{{.Architecture}}'
```

Restore service first, then rebuild for the right architecture:

```bash
helm rollback <release> -n <namespace>
```

Rebuild following Steps 1-4 with `TARGET_ARCH=amd64`, **and publish it under a new tag**:

```bash
export TARGET_ARCH=amd64
export BASE_LOCAL=nginx-base:v2.3.3-${TARGET_ARCH}
export IMG_TAG=v1.15.1-nginx1.31.11-amd64
```

Reusing the old tag is a trap: the chart defaults to `imagePullPolicy: IfNotPresent`
(`values.yaml:36`), so nodes that already cached the broken image under that tag will keep running it even
after you re-push. A new tag sidesteps the cache entirely. The alternatives are a multi-arch manifest
(Appendix B — one tag serving every architecture, the best long-term answer) or
`controller.image.pullPolicy=Always`.

Building amd64 on an arm64 Mac works through QEMU emulation but is slow — this image compiles nginx, LuaJIT,
ModSecurity and opentelemetry-cpp. Building on an amd64 host or in CI is considerably faster.

### Controller reports the wrong version

`Release: v1.15.0` or `1.0.0-dev` from `--version` means `TAG` was missing from `make build`. The `VERSION`
build-arg only sets an OCI label; the reported release is baked in by ldflags. Rebuild with
`make ARCH=... TAG=${IMG_TAG} build`.

### `nginx -V` still reports 1.27.1

The chart's pinned `controller.image.digest` won over your tag. Set `controller.image.digest: null`
(and `digestChroot: null` for the chroot variant). See Step 5.

### `WARN: InvalidDefaultArgInFrom ... (line 17)`

Cosmetic BuildKit lint, present in unmodified upstream Dockerfiles: `ARG BASE_IMAGE` has no default, so the
linter notes that `FROM ${BASE_IMAGE}` would be invalid if the arg were omitted. Every documented build
passes `--build-arg BASE_IMAGE`, so it resolves fine. Suppress with
`--build-arg BUILDKIT_DOCKERFILE_CHECK=skip=InvalidDefaultArgInFrom` if desired. Do not "fix" it by giving
`BASE_IMAGE` a default value — that converts a harmless warning into a silent risk of building against a
stale base image.

### e2e fails immediately in `BeforeEach` at `framework/deployment.go:158` or `:258`

Symptom: a handful of specs fail after exactly ~90 seconds with
`Expected nil, but got: context.deadlineExceededError{}`, then `FAIL! - Interrupted by Other Ginkgo Process`
aborts the rest (the suite runs `--fail-fast`). The controller is healthy — the failure output even contains
a correctly rendered `nginx.conf`.

Cause: those lines are `WaitForEndpoints(..., DefaultTimeout, ...)` for the *fixture* deployments (echo,
HTTPBun), and `DefaultTimeout` is 90s (`test/e2e/framework/util.go:45`). `run-kind-e2e.sh` preloads only the
controller images into kind (`:112-113`); the fixtures are pulled from `registry.k8s.io` at test time. The
echo image alone is 97 MB, so on a slow link the pull exceeds 90s and the spec fails before the pod exists.
This is load-independent — it reproduces at `--nodes=1` — and it is intermittent, because it depends purely
on transient throughput. Do not mistake it for a resource or concurrency problem.

Fix — preload the fixtures into the nodes by exact digest before running:

```bash
IMGS="registry.k8s.io/ingress-nginx/e2e-test-echo:v1.2.9@sha256:9920d084b452b38ee663005a455aa7ed12c15afa512741ea9596e206a189bdf0
$(cat test/e2e/HTTPBUN_IMAGE)
registry.k8s.io/ingress-nginx/fastcgi-helloserver:v1.2.9@sha256:0e3d0f312967bec687cc335accb989a6b72e3faa20c1d71e4e77ab842320b9c6
registry.k8s.io/ingress-nginx/cfssl:v1.2.9@sha256:40abba2d26b5aba72bd40bbadde1a00eabf6dfbd7111c7dd40ebe0281e70bb93"
for node in ingress-nginx-dev-worker ingress-nginx-dev-worker2; do
  echo "$IMGS" | while read -r img; do [ -n "$img" ] && docker exec "$node" crictl pull "$img"; done
done
# then reuse that warmed cluster
SKIP_CLUSTER_CREATION=true E2E_NODES=3 NGINX_BASE_IMAGE=... make kind-e2e-test
```

Use `crictl pull` inside the nodes, not `kind load docker-image`: the fixture refs are digest-pinned, so a
tag-based load does not satisfy them, and images pulled by digest have no local tag for `kind load` to name
in the first place.

Preloading is preferable to raising `DefaultTimeout`, which would also mask a genuinely slow controller.

## Rebuilding later / bumping nginx again

1. Edit `NGINX_VERSION` and the tarball sha256 in `images/nginx/rootfs/build.sh` (`:21`, `:192`).
2. Replace `images/nginx/rootfs/patches/` with the OpenResty set for the new core from
   `openresty/openresty` → `patches/nginx/<version>/`, keeping the `NN_` ordering. OpenResty only publishes
   patch sets for **mainline** branches (`1.29.x`, `1.31.x`) — there is none for stable `1.30.x`, so a stable
   core means rebasing ~27 patches by hand.
3. Keep `00_drop-alias-root.patch` (this project's own hardening) and rebase it if it rejects.
4. Align the Lua component pins to the matching OpenResty release's `util/mirror-tarballs`.
5. Bump `images/nginx/TAG`, rebuild, and re-run the verification below.

Checksum verification in `get_src()` is commented out (`build.sh:125`), so the sha256 values are
documentation only. If supply-chain integrity matters to you, re-enable that line; note three components
carry the placeholder hash `abc123` and `ssdeep` is cloned unpinned from its default branch.

## Appendix A — what was verified for this build

### Alpine 3.25.1 rebase (current pin)

Same NGINX core, same Go toolchain and same Lua *pins* as the entry below — but the base OS moved from
3.23.3 to 3.25.1, so BuildKit could not reuse the `build.sh` layer. The NGINX binary, LuaJIT, OpenResty,
ModSecurity, brotli and opentelemetry-cpp were all **recompiled from source** against musl 1.2.6, zlib 1.4
and yaml-cpp 0.9. Nothing here is byte-identical to `v2.3.2`, which is why the Lua gates were repeated this
time and skipped last time.

Library deltas that the stack was rebuilt against: `musl` 1.2.5-r24 → 1.2.6-r7, `zlib` 1.3.2-r1 → 1.4-r0,
`yaml-cpp` 0.8.0-r1 → 0.9.0-r0, `grpc` 1.76.0-r2 → 1.85.4-r0, `protobuf` 31.1-r1 → 31.1-r4, `re2`
2025.11.05-r5, `c-ares` 1.34.9-r0. **`openssl` is identical at 3.5.10-r0 on both branches**, and `pcre`
8.45-r4 / `pcre2` 10.49-r0 likewise — which removes the largest single source of risk in a base-branch jump.

| Gate | Result |
| --- | --- |
| Package resolution | both the builder and runtime `apk add` sets dry-run clean on 3.25.1 (`apk add --simulate`), after swapping `abseil-cpp-crc-cpu-detect` → `abseil-cpp-crc-internal` |
| Base image, both arches | build clean; `nginx/1.31.11` on both; `patch` confirmed absent |
| **Module loading** | all **nine** dynamic modules (`modsecurity`, `otel`, both `brotli`, both `geoip2`, both `njs`, `auth_digest`) load together under `nginx -t` on **both** arches, with `modsecurity on;` and `brotli on;` accepted |
| Dynamic linkage | every `.so` under `/etc/nginx` and `/usr/local/lib` resolves — zero `Error loading shared library` / `=> not found` on both arches. (`ldd` on an nginx dynamic module always reports unresolved `ngx_*` symbols; those resolve against the nginx binary at load time and are not a defect) |
| Controller + chroot | all four images build on the rebuilt `nginx-base:v2.3.3-*` bases |
| Binary architecture | all binaries per image (`dumb-init`, `nginx-ingress-controller`, `dbg`, `wait-shutdown`) verified correct arch |
| Reported versions | `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25` / `nginx/1.31.11` / `Repository: https://github.com/continuousfuckup/ingress-nginx.git`; `/etc/alpine-release` → `3.25.1` |
| **trivy 0.77.0** | **0 findings** on all four images |
| **Docker Scout** | **0C 0H 0M 0L** on all four images — the first round where both scanners agree on zero |
| Lua unit tests | **184/184**, 0 failures, 0 errors |
| **e2e (full, arm64)** | **451 specs, 0 failures, 0 errors, 0 flakes, 56m10s** at `E2E_NODES=5` against `nginx-base:v2.3.3-arm64` |
| e2e (amd64) | **not run** — same source and module graph; verified structurally only |

One spec, `[Setting] use-proxy-protocol should enable PROXY Protocol for TCP`, tripped ginkgo's
`--poll-progress-after=180s` and emitted a Progress Report with a full goroutine dump. That is a slow-spec
notice, not a failure — the spec passed. Do not mistake it for a stack trace when reading the log.

Published to `docker.io/continuousfuckup/ingress-nginx-patch`:

| Tag | Registry digest |
| --- | --- |
| `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25` (manifest list) | `sha256:b1e57dea81ab7d72f800c7e4f46b21078b751b65fabf36223e1b42541f47c68b` |
| `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25-chroot` (manifest list) | `sha256:21091738cc6ba4d840a452dbc00624678d944ca3b31b9b76982ee13659ef6322` |
| `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25-amd64` | `sha256:973b1940d017e3d746810c124cea64d95bd75322a5edfa936d0b09ed9357a855` |
| `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25-arm64` | `sha256:021f6583c9cf0a8b9c0d09960ac9b6fadb638eef50b7f846fb724cb50c373453` |
| `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25-chroot-amd64` | `sha256:c7587ad6839c25e5d7669fa2640ef69602be19d03e8eb345ca35c56a500e7d71` |
| `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25-chroot-arm64` | `sha256:b995b3542275c08c7aff21436c6a688a86ee0a6275869f173742d79b5586f8df` |

Both manifest lists confirmed to carry `linux/amd64` and `linux/arm64`. Digests were read back from the
registry with `docker buildx imagetools inspect --raw … | shasum -a 256`, not copied from the push output.

### Go 1.27.5 rebuild (superseded by the Alpine 3.25.1 rebase above)

Same NGINX core and same Lua stack as the entries below. BuildKit kept the `build.sh` layer across the base
rebuild, so the NGINX binary, OpenResty and every Lua module are byte-identical to the `v2.3.1` base — only
the runtime `apk` layer changed, which is where `patch` was dropped. That is why the Lua gates were not
repeated: there was nothing new for them to exercise.

| Gate | Result |
| --- | --- |
| Base image, both arches | rebuild clean; `nginx/1.31.11` on both; `patch` confirmed absent (`command -v patch` → nothing, `apk list --installed` → 0 matches) |
| Controller + chroot | all four images build on the rebuilt `nginx-base:v2.3.2-*` bases |
| Binary architecture | all five binaries per image (`dumb-init`, `nginx-ingress-controller`, `dbg`, `wait-shutdown`, `nginx`) verified correct arch, incl. the `/chroot/...` path |
| Reported versions | `v1.15.1-nginx1.31.11-go1.27.5` / `nginx/1.31.11`, and `Repository:` now reports this fork rather than `kubernetes/ingress-nginx` |
| Embedded toolchain | `go version` on the shipped binary reports `go1.27.5` |
| **trivy 0.77.0** | **0 findings** on all four images |
| **Docker Scout** | **5 findings**, reported as zero-fixable — identical on amd64 and arm64; down from 8 on `-go1.26.12`. All five were in fact fixed on Alpine 3.25; see *Scanner coverage* above |
| **e2e (full, arm64)** | **451 specs, 0 failures, 0 errors, 2 skipped, 1h26m51s** at `E2E_NODES=3` against `nginx-base:v2.3.2-arm64` |
| Lua unit tests | not re-run — Lua stack byte-identical to the previous base (see above) |
| e2e (amd64) | **not run** — same source and module graph; verified structurally only |

Published to `docker.io/continuousfuckup/ingress-nginx-patch`:

| Tag | Registry digest |
| --- | --- |
| `v1.15.1-nginx1.31.11-go1.27.5` (manifest list) | `sha256:72ff3e6dda006bd057e10deffc5ec2349e08c1990c844e578c1b83ebd80961b3` |
| `v1.15.1-nginx1.31.11-go1.27.5-chroot` (manifest list) | `sha256:3ef2a00819e95e5f3e7ccf07c6d197f50864bdc51a6a8ef7d1ca25456af2017d` |
| `v1.15.1-nginx1.31.11-go1.27.5-amd64` | `sha256:81eb7ab375cd53e889622627efd118cef3609f4ce4211f795353cf471f8cdec1` |
| `v1.15.1-nginx1.31.11-go1.27.5-arm64` | `sha256:7a8779105b533735adb83ab87ff94eaec9a3bc415a23789fee588a5f45ee0db7` |
| `v1.15.1-nginx1.31.11-go1.27.5-chroot-amd64` | `sha256:9b2477fee702c4b5b8102d5c4d3ae75288429ad4fed3ee8b7c44431d5073f8a3` |
| `v1.15.1-nginx1.31.11-go1.27.5-chroot-arm64` | `sha256:68d5bc924506c5be8165c7c92f54333732c6ce68c600ad2411ada2404a974bd8` |

Both manifest lists confirmed to carry `linux/amd64` and `linux/arm64`.

### Go 1.26.12 rebuild (superseded by the 1.27.5 build above)

Same nginx core and same Lua stack as the 1.31.11 entry below — only `GOLANG_VERSION` and the Go module pins
moved, so none of the nginx gates were repeated. The base images from that build
(`nginx-base:1.31.11-{amd64,arm64}`) were reused as-is.

| Gate | Result |
| --- | --- |
| `go build ./...`, `linux/amd64` | clean. On darwin it fails in `test/e2e/cgroups` on `runtime.GetCgroupVersion`/`NumCPUWithCustomPath` — those are in `pkg/util/runtime/cpu_linux.go` with no counterpart in `cpu_notlinux.go`, so that is pre-existing and host-OS-only |
| Go unit tests | **two pre-existing failures, neither from the bumps.** (1) `pkg/flags` fails 22 tests with `port 10246 is already in use`; it passes in isolation — `test/test.sh` runs every package in parallel and `internal/ingress/metric/collectors` binds `:10246`, the port `pkg/flags` probes for availability. (2) `cmd/plugin/commands/ingresses` fails to link with `collect2: fatal error: cannot find 'ld'`; reproduced identically with the original `go.mod`/`go.sum` restored, so it is a defect of the pinned `e2e-test-runner:v2.2.9` image (gcc invoked `-fuse-ld=gold`, no linker present). That package is not in the controller image. Every other package passes |
| Lua unit tests | **not re-run** — no Lua, template or nginx source changed |
| Controller + chroot | all four images build (2 arches × 2 variants) on the reused 1.31.11 bases |
| Binary architecture | verified per image: `dumb-init`, `nginx-ingress-controller`, `dbg`, `wait-shutdown`, `nginx` all correct arch incl. the `/chroot/...` path |
| Reported versions | `v1.15.1-nginx1.31.11-go1.26.12` / `nginx/1.31.11` (arm64, native) |
| Embedded toolchain | `go version` on the shipped binary reports `go1.26.12`; `go version -m` confirms `x/net v0.65.0`, `x/text v0.45.0`, `x/sys v0.51.0`, `otel/trace v1.48.0` |
| **CVE scan (trivy 0.77.0)** | **0 findings on all four images** — OS packages and all three Go binaries, down from 166 Go findings on `v1.15.1-nginx1.31.11` |
| **e2e (full, arm64)** | **451 specs, 0 failures, 0 errors, 2 skipped, 0 flakes, 1h27m33s** at `E2E_NODES=3` against `nginx-base:1.31.11-arm64` |
| e2e (amd64) | **not run** — same source and module graph; verified structurally only, as with the 1.31.11 build |

The dependency bumps touch the controller's HTTP/2 and TLS paths to the API server (`x/net`, `stdlib`), which
is why the full suite was run rather than a focused subset.

Two notes for whoever repeats this run:

- `run-kind-e2e.sh:50` only defaults `KUBECONFIG` when it is **unset**. If yours is set — a `:`-separated
  list is common — `kind create cluster` writes its context into the *first* file of that list and overwrites
  that file's `current-context`, which no longer points anywhere once the cluster is deleted. Pass
  `KUBECONFIG=$HOME/.kube/kind-config-ingress-nginx-dev` explicitly.
- Preload `NGINX_BASE` into the kind nodes too, not just the four fixtures listed under Troubleshooting.
  `run-e2e-suite.sh:52` re-reads `NGINX_BASE_IMAGE` from the `NGINX_BASE` file, ignoring the environment, and
  `framework.GetNginxBaseImage()` (`test/e2e/framework/deployment.go:308`) uses it for every
  `NGINXWithConfigDeployment` fixture — so it is pulled at test time and counts against the same 90s
  `WaitForEndpoints` budget.

**These tags were deleted from Docker Hub on 2026-12-16** once `-go1.27.5` superseded them. Keeping an image
pullable that carries a fixable HIGH (`CVE-2026-97050`) plus two unfixed `patch` mediums would have meant
offering a knowingly vulnerable artifact. The digests are kept here as a record only — they no longer resolve,
and anything pinned to one of them now fails to pull rather than quietly continuing to run.

Formerly at `docker.io/continuousfuckup/ingress-nginx-patch`:

| Tag (deleted) | Registry digest |
| --- | --- |
| `v1.15.1-nginx1.31.11-go1.26.12` (manifest list) | `sha256:d483359d4427bc7dc1925c20ea02f3d26c5ffcead81e516709e0419434fa4caf` |
| `v1.15.1-nginx1.31.11-go1.26.12-chroot` (manifest list) | `sha256:17ee18ad21fd8e806e673372d6a5b41f69a413ad4557127828eab2d6efdb8ec9` |
| `v1.15.1-nginx1.31.11-go1.26.12-amd64` | `sha256:3a8c2eec62b481eb41596228696ab6ca4b1a147f08e611d87899dc2673deaf6b` |
| `v1.15.1-nginx1.31.11-go1.26.12-arm64` | `sha256:71e65c8381545296fe8524d05cd8b1ff06cdaa35a02f48cfaac8bb1095b79c6e` |
| `v1.15.1-nginx1.31.11-go1.26.12-chroot-amd64` | `sha256:8f8dbfced7a288590a39d499e561fa73d4501a8bd796f19937d08c58d2cbeff2` |
| `v1.15.1-nginx1.31.11-go1.26.12-chroot-arm64` | `sha256:bb434e02f7950201bc159716fee2ad9ef6e24cab397c097043d159ed9365e960` |

Both manifest lists were confirmed to carry `linux/amd64` and `linux/arm64`.

### nginx 1.31.11 (the core these images still carry)

| Gate | Result |
| --- | --- |
| Tarball authenticity | PGP signature verified against nginx.org keys — good signature, Roman Arutyunyan, key `43387825DDB1BB97EC36BA5D007C8D7C15D87369`; `build.sh:192` sha256 updated to the verified tarball |
| Patch set | all 33 apply, 0 rejects — **with** fuzz up to 2 and offsets up to ~750 lines (normal; see Step 1) |
| Patch correctness | patched 1.31.11 tree vs patched 1.31.9 tree differs by content **byte-identical** to the pristine 1.31.9→1.31.11 upstream delta (1182 diff lines, 28 files, no extra file touched). Confirms every hunk landed equivalently despite fuzz |
| Base image, arm64 | builds; `nginx/1.31.11`, OpenSSL 3.5.10, 9 dynamic modules |
| Base image, amd64 | builds under Rosetta; same version/module set; LuaJIT DynASM step clean |
| Controller + chroot | all four images build (2 arches × 2 variants) |
| Binary architecture | verified per image: `dumb-init`, `nginx-ingress-controller`, `nginx` all correct arch incl. `/chroot/...` path |
| Reported versions | `v1.15.1-nginx1.31.11` / `nginx/1.31.11` on both arches (amd64 `--version` executed under Rosetta) |
| Go unit tests | pass |
| Lua unit tests | 184 successes / 0 failures |
| **e2e (full, arm64)** | **449 specs, 0 failures, 1h26m27s**, run against `nginx-base:1.31.11-arm64` |
| e2e (amd64) | **not run** — emulated run costs hours; amd64 verified structurally only |

The full suite takes ~86 minutes at `E2E_NODES=3`, which exceeds the hardcoded `--timeout=75m` in
`test/e2e-image/e2e.sh:35`. It was run with that raised to 150m and then reverted. Raise it again for any
future full run, or the suite dies at the 75-minute mark having passed everything.

Published artifacts — note these predate the move to `continuousfuckup` and live under the older
`docker.io/mandraenke/ingress-nginx-patch` repository:

| Tag | Digest |
| --- | --- |
| `v1.15.1-nginx1.31.11` (manifest list) | `sha256:f9838925fe133f5103002a7942be086bc2229fc6f74f6d4d62a6e0f925b6d8de` |
| `v1.15.1-nginx1.31.11-chroot` (manifest list) | `sha256:fe025a92c15b5b6f932b6c09f69f7777bc5f67e56eb31010f3907bdace7a8cfc` |
| `v1.15.1-nginx1.31.11-amd64` | `sha256:01b693796fa8ebb7be015b8a9a8b7e32a636647844a1ad0054c4bacb3d967d38` |
| `v1.15.1-nginx1.31.11-arm64` | `sha256:78d7262a57e291c1d32797f77440e40a14a771d8dd25241e168290075e9dc884` |
| `v1.15.1-nginx1.31.11-chroot-amd64` | `sha256:f148c280c751fe49f632ebe9b7b3b958ccdafebbbc56aa5ec400b90073bb8f08` |
| `v1.15.1-nginx1.31.11-chroot-arm64` | `sha256:a58310d03448b8aa2369a7ee89f8cf4db6d67635a6dfc2c5927bd9cdd9085187` |

### nginx 1.31.9 (previous pin)

These gates ran against the 1.31.9 core. Retained for the coverage the 1.31.11 run did not repeat
(chart e2e, proxy-protocol isolation, leak checks):

| Gate | Result |
| --- | --- |
| Base image | builds; `nginx/1.31.9`, OpenSSL 3.5.9, all configure flags, 9 dynamic modules |
| Patch set | 33 applied (with fuzz, against the 1.31.8 bundle) |
| Controller + chroot images | both build on the new base |
| Lua/module stack | `nginx -t` passes with every `resty.*` and every ingress-nginx Lua module loaded |
| Lua unit tests | 184/184 on the new OpenResty |
| Go unit tests, `go vet` | pass |
| e2e (focused) | 29/29 |
| e2e (full) | 402 passed, 0 failed, 3 flaked (passed on retry), 49 skipped |
| e2e (proxy-protocol, isolated) | 6/6 |

The full e2e run reports `FAIL! - Suite Timeout Elapsed` because `test/e2e-image/e2e.sh:35` hardcodes
`--timeout=75m` and a 3-way-parallel laptop run takes ~76 minutes. No spec failed.

**Scope of that evidence:** every functional gate above ran on the **arm64** build, in a kind cluster on
arm64. The amd64 image is the same source, patches and component versions, verified structurally only —
correct architecture for all binaries, correct labels, correct reported version — but it has not served a
request. For exact coverage on amd64, recreate the kind cluster with `ARCH=amd64` and the amd64 base image
(slow under emulation), or run the suite in CI on amd64 runners.

**That caveat has been overtaken.** The 1.31.11 core was built and run through the full arm64 suite
(449 specs, 0 failures — see its table above), and the Go 1.26.12 rebuild on top of it has since had the same
treatment (451 specs, 0 failures, 1h27m33s). Both remain unexercised on amd64.

## Appendix B — multi-arch images

### Recommended: build each architecture separately, then join them

A single `--platform linux/amd64,linux/arm64` invocation builds both platform graphs **concurrently**.
`build.sh` sets `MAKEFLAGS=-j$(nproc-1)` (`:279`) and builds opentelemetry-cpp with `cmake --build . -j`
(`:543`), so two platforms at once means roughly twice `nproc` concurrent C++ compiles. On a Docker with
~8 GiB that reliably dies with:

```
ERROR: failed to solve: ResourceExhausted: process "/bin/sh -c apk update ... && /build.sh"
did not complete successfully: cannot allocate memory
```

Build the architectures one at a time instead, push them under arch-suffixed tags, and publish a manifest
list that points at both. Peak memory is then the same as a single-arch build, and nothing is built twice.

```bash
# 1. per-arch images, built sequentially (Steps 0-3 for each arch)
#    -> continuousfuckup/ingress-nginx-patch:v1.15.1-nginx1.31.11-go1.27.5-alpine3.25-amd64
#    -> continuousfuckup/ingress-nginx-patch:v1.15.1-nginx1.31.11-go1.27.5-alpine3.25-arm64

# 2. push both arch-specific tags
docker push ${HUB_REPO}:${IMG_TAG}-amd64
docker push ${HUB_REPO}:${IMG_TAG}-arm64

# 3. publish a manifest list under the clean tag
docker buildx imagetools create \
  -t ${HUB_REPO}:${IMG_TAG} \
  ${HUB_REPO}:${IMG_TAG}-amd64 \
  ${HUB_REPO}:${IMG_TAG}-arm64

# 4. verify both platforms are present
docker buildx imagetools inspect ${HUB_REPO}:${IMG_TAG}
```

`imagetools create` only rewrites registry manifests — it pulls no layers and builds nothing. Helm then uses
the clean `${IMG_TAG}`, and each node pulls its own architecture, so `exec format error` cannot recur.

### If you want a single concurrent buildx invocation anyway

It needs a multi-platform **base** image in a registry, because buildx cannot assemble a multi-platform
image from a single-arch local base:

```bash
cd images/nginx/rootfs
docker buildx build --platform linux/amd64,linux/arm64 \
  --push -t ${HUB_REPO}:nginx-base-1.31.11 .
cd -

make ARCH=amd64 TAG=${IMG_TAG} build
make ARCH=arm64 TAG=${IMG_TAG} build

docker buildx build --platform linux/amd64,linux/arm64 \
  --build-arg BASE_IMAGE=${HUB_REPO}:nginx-base-1.31.11 \
  --build-arg VERSION=${IMG_TAG} \
  --build-arg COMMIT_SHA=git-$(git rev-parse --short HEAD) \
  --push -t ${HUB_REPO}:${IMG_TAG} \
  rootfs
```

Do not pass `--build-arg TARGETARCH` here; buildx sets it per platform, and the Dockerfile uses it to pick
the matching `rootfs/bin/<arch>/` binaries — which is why both `make ARCH=… build` runs are required first.

To survive the concurrent base-image build you need to relieve memory pressure, by one of:

- raise Docker's memory limit to 16 GiB or more (Docker Desktop → Settings → Resources)
- lower Docker's CPU count, which lowers `nproc` and therefore `-j` — slower, but much less resident memory
- build each platform on a native host or on separate CI runners
