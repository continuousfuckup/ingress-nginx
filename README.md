# ingress-nginx-patch — a CVE-patched fork of ingress-nginx

> ### ⚠️ Read this first
>
> **This is a personal project. It is not connected to the Kubernetes project, to SIG Network, or to the
> upstream `kubernetes/ingress-nginx` maintainers in any way.** Nobody upstream has reviewed, endorsed or
> approved it, and no issue you have with these images is theirs to answer.
>
> **There is no warranty of any kind, and no support.** These images are built when the author needs them,
> for the author's own clusters. There is no release schedule, no security-response SLA, no guarantee that
> the next CVE will ever be patched, and no promise that any given tag will keep existing. If you deploy
> this, you own the outcome. Test it yourself before it touches anything you care about.
>
> Inherited from upstream and still true: **do not use ingress-nginx in multi-tenant production clusters.**
> The threat model assumes anyone who can create an Ingress object is a cluster administrator.

## Why this fork exists

Upstream ingress-nginx is [retired](https://www.kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/).
Best-effort maintenance runs until March 2026, after which there will be no further releases and **no fixes
for security vulnerabilities discovered after that point**. The published images will stay available, but
they will not be rebuilt, so their CVE count only grows.

The last upstream controller, v1.15.1, ships an NGINX core from the 1.27.1 branch and a Go 1.26.1 toolchain.
Scanning it turns up a large and growing pile of findings in both. This fork does the only two things that
actually clear them: it rebases the NGINX core and it rebuilds the Go binaries on a current toolchain with
current dependencies.

**No features are added and no behaviour is changed beyond what the version bumps themselves bring.** The Go
controller source is upstream's. The one deliberate template change exists only to preserve the documented
meaning of a ConfigMap setting that an NGINX default flip would otherwise have inverted.

## Current status

| | |
| --- | --- |
| Based on | upstream `kubernetes/ingress-nginx` v1.15.1 (commit `dbb11b92d`) |
| NGINX core | **1.31.11** (upstream ships 1.27.1) |
| Go toolchain | **1.27.5** (upstream ships 1.26.1) |
| Base OS | **Alpine 3.25.1** (upstream ships 3.23.3) |
| CVE scan | **0 findings — both scanners agree.** trivy 0.77.0: 0. Docker Scout: 0C 0H 0M 0L. See [Scanner coverage](#scanner-coverage--read-this-before-trusting-a-0) for why that sentence needs two scanners in it |
| e2e | full suite passes on arm64: 451 specs, 0 failures, 0 errors, 2 skipped, 0 flakes |
| Source branch | [`nginx-1.31.11-go1.27.5`](https://github.com/continuousfuckup/ingress-nginx/tree/nginx-1.31.11-go1.27.5) |

### What that cleared

Moving the core from 1.27.1 to 1.31.11 picks up four branches of NGINX fixes. The CVEs closed by 1.31.10 and
1.31.11 alone that are reachable from an ingress-nginx configuration:

| CVE | Issue |
| --- | --- |
| CVE-2026-137663 | use-after-free when a subrequest is created while discarding the request body |
| CVE-2026-141128 | segfault under TLSv1.3 when a connection goes keepalive with a pending write |
| CVE-2026-141132 | buffer overflow with `underscores_in_headers` when proxying to FastCGI/SCGI/uwsgi |
| CVE-2026-141133 | uninitialized worker memory disclosed via `$document_root` |
| CVE-2026-141135 | use-after-free with HTTP/3 plus OCSP stapling or `ssl_ocsp` |
| CVE-2026-132779 | excessive CPU usage via `ssl_early_data` |

That rebase also cleared every OS-package finding, which left the three Go binaries
(`nginx-ingress-controller`, `dbg`, `wait-shutdown`) as the only remaining source of CVEs — 166 findings:
48 distinct `stdlib` CVEs counted once per binary, plus 22 module CVEs. Clearing those took:

| Component | Upstream v1.15.1 | Here |
| --- | --- | --- |
| Go toolchain (`stdlib`) | 1.26.1 | 1.27.5 |
| `golang.org/x/net` | 0.52.0 | 0.65.0 |
| `golang.org/x/text` | 0.35.0 | 0.45.0 |
| `golang.org/x/sys` | 0.42.0 | 0.51.0 |
| `go-openapi/swag` (+11 submodules) | 0.25.5 | 0.30.1 |
| `go.opentelemetry.io/otel`, `otel/trace` | 1.42.0 | 1.48.0 |
| `google.golang.org/grpc` | 1.79.3 | 1.86.0 |

The last five findings were in C libraries in the base image, and clearing them meant moving the base from
**Alpine 3.23.3 to 3.25.1** — see [How the last five were cleared](#how-the-last-five-were-cleared-alpine-323--325).

A scan result is a statement about *today's* vulnerability database, not about the code. It will rot. Check it
yourself before you deploy, with more than one scanner — see below for why that matters:

```bash
trivy image      continuousfuckup/ingress-nginx-patch:v1.15.1-nginx1.31.11-go1.27.5-alpine3.25
docker scout cves --only-fixed=false continuousfuckup/ingress-nginx-patch:v1.15.1-nginx1.31.11-go1.27.5-alpine3.25
```

## Scanner coverage — read this before trusting a 0

Both scanners now report zero. That took two scanners to achieve, and the reason is worth understanding
before you run one scanner against your own images and believe the answer.

| Scanner | On this image | On upstream v1.15.1 |
| --- | --- | --- |
| trivy 0.77.0 | 0 | 461 findings (195 unique: 4 critical, 146 high, 160 medium, 131 low, 20 unknown) |
| Docker Scout | 0C 0H 0M 0L | 1 critical, 1 high, 2 medium, 1 low *on top of* what trivy sees |

**Alpine's security database is fix-based**: an advisory is published once a fixed package version exists.
Trivy reads that database, so a vulnerability Alpine has acknowledged but not yet fixed is invisible to it
*by construction*. Scout cross-references NVD, which records the vulnerability whether or not a fix exists.

So a clean trivy report on an Alpine image means **"nothing with an available fix is missing"**, not
"nothing is wrong". For most of this fork's life trivy said 0 while Scout said 5 or 8, and Scout was right.

There is a second, independent gap: **CVE-2026-97050** (high, 7.5, Go `stdlib`) is absent from OSV, which is
where trivy sources its Go advisories, so trivy never reported it on any build. Scout did. Two databases, two
blind spots, not the same two.

### How the last five were cleared: Alpine 3.23 → 3.25

Five findings survived the Go 1.27.5 rebuild. Every one carried `Fixed version: not fixed` — and that is
exactly as far as a fix-based database can see. It means "not fixed **on the 3.23 branch**", not "not fixed".
Alpine 3.25 ships a newer version of all five:

| Severity | CVE | Package | Alpine 3.23.3 | Alpine 3.25.1 |
| --- | --- | --- | --- | --- |
| CRITICAL 9.1 | CVE-2026-33186 | `grpc` | 1.76.0-r2 | **1.85.4-r0** |
| HIGH | CVE-2026-0994 | `protobuf` | 31.1-r1 | **31.1-r4** |
| MEDIUM 6.5 | CVE-2025-60876 | `busybox` | 1.37.0-r31 | **1.38.0-r9/r10** |
| MEDIUM | CVE-2026-58055 | `nghttp2` | 1.69.0-r0 | **1.71.0-r0** |
| LOW | CVE-2025-8732 | `libxml2` | 2.13.9-r2 | **2.13.9-r5** |

That is why the base here is 3.25.1 rather than the 3.23.3 upstream pinned. It is a base-OS branch jump, not
a package bump — see [Behaviour changes](#behaviour-changes-to-watch) for what else moved with it.

### The reachability analysis, kept for the record

Before the 3.25 move, each of the five was checked against the published image's actual filesystem. Four
named a component the image does not contain:

- **CVE-2026-33186** is a gRPC-**Go** defect (`:path` without a leading slash bypasses `grpc/authz` deny
  rules). The image ships gRPC **C++**. The controller binary contains zero `google.golang.org/grpc`
  references and runs no gRPC server.
- **CVE-2026-0994** is **Python** protobuf (`json_format.ParseDict()`). No `python3`, no `google.protobuf`
  module — only the C++ `libprotobuf`.
- **CVE-2026-58055** is **nghttpx**, nghttp2's standalone proxy daemon. Absent; only `libnghttp2.so.14` is
  linked, for NGINX's HTTP/2.
- **CVE-2025-8732** is the **`xmlcatalog`** CLI, local access required. Binary absent.
- **CVE-2025-60876** is BusyBox **wget**, which *is* present at `/usr/bin/wget` — but no caller exists in the
  controller, Lua or template layer.

Scanners match advisories to packages largely by **name and version range**, and `grpc`, `protobuf` and
`nghttp2` each name a family with several independent implementations. A Go advisory and an Alpine C++
package share a name but not a codebase.

Two lessons, and the second one is the one that cost time here. First: a finding is a question, not a
verdict — checking whether the vulnerable component is actually in your image is real work and often changes
the answer. Second: **that analysis is not a substitute for upgrading.** All five were patchable the whole
time, one branch away. "Not exploitable here" is an argument for not panicking, never an argument for not
fixing.

### Earlier rounds

- **CVE-2026-97050** (high, 7.5, Go `stdlib`) — affected range `>=1.25.0, <1.27.5`. No 1.26.x release fixes
  it, so the toolchain here is **1.27.5** rather than the newest patch of the branch upstream pinned.
- **CVE-2026-56288 / CVE-2026-56289** (medium, `patch` 2.8-r0) — `patch(1)` was installed into the *runtime*
  stage of the NGINX base image as well as the builder. `build.sh` installs its own copy to apply the NGINX
  patches, and nothing shells out to it at runtime, so the runtime copy was removed.
- **Four gRPC-Go advisories** (GO-2026-6061, GO-2026-6443/CVE-2026-84445, GO-2026-6348/CVE-2026-84304,
  GO-2026-6441/CVE-2026-84303) against `google.golang.org/grpc` v1.79.3, bumped to **v1.86.0**. No shipped
  binary links it — it is reached only from the e2e suite — but it was a vulnerable pin in `go.mod`
  regardless.

## Images

Published to **[`docker.io/continuousfuckup/ingress-nginx-patch`](https://hub.docker.com/r/continuousfuckup/ingress-nginx-patch)**.
One repository holds everything, separated by tag.

| Tag | Contents | Digest |
| --- | --- | --- |
| `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25` | **manifest list — deploy this one** | `sha256:b1e57dea81ab7d72f800c7e4f46b21078b751b65fabf36223e1b42541f47c68b` |
| `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25-chroot` | manifest list, chroot variant | `sha256:21091738cc6ba4d840a452dbc00624678d944ca3b31b9b76982ee13659ef6322` |
| `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25-amd64` | controller, x86-64 | `sha256:973b1940d017e3d746810c124cea64d95bd75322a5edfa936d0b09ed9357a855` |
| `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25-arm64` | controller, arm64 | `sha256:021f6583c9cf0a8b9c0d09960ac9b6fadb638eef50b7f846fb724cb50c373453` |
| `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25-chroot-amd64` | chroot controller, x86-64 | `sha256:c7587ad6839c25e5d7669fa2640ef69602be19d03e8eb345ca35c56a500e7d71` |
| `v1.15.1-nginx1.31.11-go1.27.5-alpine3.25-chroot-arm64` | chroot controller, arm64 | `sha256:b995b3542275c08c7aff21436c6a688a86ee0a6275869f173742d79b5586f8df` |

### Superseded tags

- The `-go1.26.12` tags were **deleted from the registry**. They carried the same NGINX core but a Go
  toolchain affected by CVE-2026-97050 and a runtime `patch` package with two unfixed mediums, so leaving
  them pullable would have meant offering a knowingly vulnerable image. Anything pinned to one of those
  digests now fails to pull rather than quietly keeping an old image running.
- The plain `-go1.27.5` tags (without `-alpine3.25`) are **still pullable but superseded**. They are built on
  Alpine 3.23.3 and Docker Scout reports five findings against them, including CVE-2026-33186 at CVSS 9.1.
  Nothing in that set is reachable in this image — see [the reachability
  analysis](#the-reachability-analysis-kept-for-the-record) — but there is no reason to use them now that an
  equivalent build with zero findings exists. **Move to `-alpine3.25`.**

The tag encodes the upstream controller release, the NGINX core, the Go toolchain and the base OS, because
all four move independently. Tags are never republished with different contents: the chart defaults to
`imagePullPolicy: IfNotPresent`, so a reused tag would be served stale from the node cache forever.

Pin the digest in production. The tag is a convenience; the digest is the artifact.

## Using them

These are drop-in replacements for the upstream controller image. The upstream Helm chart, CRDs, RBAC and
ConfigMap keys are unchanged — only the image reference differs.

### The one thing that will silently defeat you

The chart composes the image reference as `{{ repository }}:{{ tag }}{{ imageDigest }}`, and it ships a
pinned `controller.image.digest`. The digest is appended **after** your tag, so if you set only `tag`,
Kubernetes resolves the pinned digest and quietly pulls **upstream v1.15.1** instead of this build. `digest`
must be nulled.

### Values

```yaml
controller:
  image:
    # setting `repository` replaces registry + image entirely
    repository: continuousfuckup/ingress-nginx-patch
    tag: v1.15.1-nginx1.31.11-go1.27.5-alpine3.25
    digest: null          # REQUIRED — see above
    digestChroot: null
    pullPolicy: IfNotPresent
```

```bash
helm upgrade <release> ingress-nginx/ingress-nginx -n <namespace> -f fork-values.yaml
```

Prefer a values file over `--set … --reuse-values`; `--reuse-values` can silently drop values set by other
means.

Because `repository` short-circuits the chart's image helper, it also bypasses the automatic `-chroot`
suffix. To run the chroot variant, set `controller.image.chroot: true` **and** point `repository`/`tag` at a
`-chroot` tag. `controller.image.runAsUser: 101` / `runAsGroup: 82` still match this image; leave them alone.

### Recommended: canary alongside your current controller

This is a four-branch NGINX jump with real behaviour changes. Rather than replacing a running controller,
install a second release with its own IngressClass and leader-election lock so the two do not fight:

```bash
helm install ingress-nginx-next ingress-nginx/ingress-nginx \
  -n ingress-nginx-next --create-namespace \
  -f fork-values.yaml \
  --set controller.ingressClassResource.name=nginx-next \
  --set controller.ingressClassResource.controllerValue=k8s.io/ingress-nginx-next \
  --set controller.ingressClassResource.default=false \
  --set controller.ingressClass=nginx-next \
  --set controller.electionID=ingress-nginx-next-leader
```

Move one low-risk Ingress across with `ingressClassName: nginx-next`, watch it, then widen.

### Verify what you actually got

```bash
# must report 1.31.11 — if it says 1.27.1, the digest override did not take effect
kubectl -n <namespace> exec deploy/<release>-controller -- nginx -V 2>&1 | head -3

# must report v1.15.1-nginx1.31.11-go1.27.5-alpine3.25
kubectl -n <namespace> exec deploy/<release>-controller -- /nginx-ingress-controller --version

kubectl -n <namespace> get pods -l app.kubernetes.io/component=controller \
  -o jsonpath='{.items[*].spec.containers[*].image}{"\n"}'
```

### Rollback

Only the image changed, so rollback is immediate:

```bash
helm rollback <release> -n <namespace>
```

## Behaviour changes to watch

These arrive with NGINX 1.29.x and are the real operational risk — not the build:

1. **Host and port validation now follows RFC 3986** (1.29.4). Hostnames with underscores or unusual
   authority forms that previously passed may now be rejected.
2. **A bare LF as a chunked-body line terminator is now an error** (1.29.4). Affects non-conforming clients.
3. **Upstream keepalive is enabled by default** (1.29.7), along with `proxy_http_version 1.1` and no
   `Connection` header sent by default. This fork's template change preserves the documented meaning of
   `upstream-keepalive-connections: 0` by emitting `keepalive 0;` explicitly — without it, setting that key
   to zero would silently leave keepalive on.
4. **TLS 1.3 certificate compression is disabled by default** (1.29.1).

The Alpine 3.23.3 → 3.25.1 base move is a second axis of risk, separate from NGINX. It replaces the C
libraries everything is linked against:

| Library | 3.23.3 | 3.25.1 | Note |
| --- | --- | --- | --- |
| `musl` | 1.2.5-r24 | **1.2.6-r7** | libc — every binary in the image |
| `zlib` | 1.3.2-r1 | **1.4-r0** | gzip/gunzip modules |
| `yaml-cpp` | 0.8.0-r1 | **0.9.0-r0** | ModSecurity links this |
| `grpc` | 1.76.0-r2 | **1.85.4-r0** | OpenTelemetry module |
| `openssl` | 3.5.10-r0 | 3.5.10-r0 | **identical** — no TLS change |

OpenSSL being identical across the two branches removes what would otherwise be the largest risk here. The
whole NGINX/OpenResty/ModSecurity/OpenTelemetry stack was recompiled against the new libraries, all nine
dynamic modules verified to load, and the full e2e suite re-run — but this is a deeper change than a version
bump, and the canary path below is the right way to adopt it.

## What was actually verified

Honest scope, so you can judge how much weight to put on it:

| Gate | Result |
| --- | --- |
| Tarball authenticity | NGINX 1.31.11 PGP signature verified against nginx.org keys |
| Patch correctness | patched tree diffed against the pristine upstream delta — byte-identical, no extra file touched |
| CVE scan | **0 findings on all six published tags, on both trivy and Docker Scout** |
| nginx module loading | all nine dynamic modules load together under `nginx -t` on **both** architectures; no unresolved shared libraries anywhere in the image |
| Go unit tests | pass, apart from two failures reproducible on unmodified upstream (a port race in the suite itself, and a missing linker in the pinned test-runner image) |
| Lua unit tests | 184/184 |
| **e2e, full suite** | **451 specs, 0 failures, 0 errors, 0 flakes, 56m10s** — on **arm64 only** |
| e2e, amd64 | **not run.** Same source, same module graph, correct architecture and reported versions verified structurally — but the amd64 image has never served a request in a test cluster |

If you run amd64 in production, that last row is the gap you are accepting.

## Building it yourself

[`FORK_BUILD_DEPLOY.md`](FORK_BUILD_DEPLOY.md) is the full operational record: every divergence from upstream,
the step-by-step build for both architectures, how to bump the NGINX core again, the memory limits that make
a concurrent two-platform build fail, and troubleshooting for the failure modes actually hit along the way.

Everything is reproducible from this tree — `make build`, then a plain `docker build` against a locally built
NGINX base image. Nothing depends on the author's machine.

## Contributing and support

There is none. Issues and pull requests on this repository may be ignored indefinitely.

**Do not report problems with these images to upstream `kubernetes/ingress-nginx`.** They did not build them
and cannot help. If you think you have found a bug in ingress-nginx itself rather than in this rebase,
reproduce it on an upstream image first.

For the controller's own documentation — annotations, ConfigMap keys, Ingress semantics — use the
[upstream docs](https://kubernetes.github.io/ingress-nginx/). They still apply; this fork changes no API.

## License

Apache License 2.0, inherited from upstream `kubernetes/ingress-nginx`. See [LICENSE](LICENSE).

NGINX, OpenResty, LuaJIT, ModSecurity and the other components compiled into the base image carry their own
licenses.
