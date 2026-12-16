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
| Go toolchain | **1.26.12** (upstream ships 1.26.1) |
| CVE scan | **0 findings** — trivy 0.77.0, OS packages and all Go binaries, on every published image |
| e2e | full suite passes on arm64: 451 specs, 0 failures, 0 errors, 2 skipped, 0 flakes |
| Source branch | [`nginx-1.31.11-go1.26.12`](https://github.com/continuousfuckup/ingress-nginx/tree/nginx-1.31.11-go1.26.12) |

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
| Go toolchain (`stdlib`) | 1.26.1 | 1.26.12 |
| `golang.org/x/net` | 0.52.0 | 0.65.0 |
| `golang.org/x/text` | 0.35.0 | 0.45.0 |
| `golang.org/x/sys` | 0.42.0 | 0.51.0 |
| `go-openapi/swag` (+11 submodules) | 0.25.5 | 0.30.1 |
| `go.opentelemetry.io/otel`, `otel/trace` | 1.42.0 | 1.48.0 |

A clean scan is a statement about *today's* vulnerability database, not about the code. It will rot. Check it
yourself before you deploy:

```bash
trivy image continuousfuckup/ingress-nginx-patch:v1.15.1-nginx1.31.11-go1.26.12
```

## Images

Published to **[`docker.io/continuousfuckup/ingress-nginx-patch`](https://hub.docker.com/r/continuousfuckup/ingress-nginx-patch)**.
One repository holds everything, separated by tag.

| Tag | Contents | Digest |
| --- | --- | --- |
| `v1.15.1-nginx1.31.11-go1.26.12` | **manifest list — deploy this one** | `sha256:d483359d4427bc7dc1925c20ea02f3d26c5ffcead81e516709e0419434fa4caf` |
| `v1.15.1-nginx1.31.11-go1.26.12-chroot` | manifest list, chroot variant | `sha256:17ee18ad21fd8e806e673372d6a5b41f69a413ad4557127828eab2d6efdb8ec9` |
| `v1.15.1-nginx1.31.11-go1.26.12-amd64` | controller, x86-64 | `sha256:3a8c2eec62b481eb41596228696ab6ca4b1a147f08e611d87899dc2673deaf6b` |
| `v1.15.1-nginx1.31.11-go1.26.12-arm64` | controller, arm64 | `sha256:71e65c8381545296fe8524d05cd8b1ff06cdaa35a02f48cfaac8bb1095b79c6e` |
| `v1.15.1-nginx1.31.11-go1.26.12-chroot-amd64` | chroot controller, x86-64 | `sha256:8f8dbfced7a288590a39d499e561fa73d4501a8bd796f19937d08c58d2cbeff2` |
| `v1.15.1-nginx1.31.11-go1.26.12-chroot-arm64` | chroot controller, arm64 | `sha256:bb434e02f7950201bc159716fee2ad9ef6e24cab397c097043d159ed9365e960` |

The tag encodes the upstream controller release, the NGINX core and the Go toolchain, because all three move
independently. Tags are never republished with different contents: the chart defaults to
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
    tag: v1.15.1-nginx1.31.11-go1.26.12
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

# must report v1.15.1-nginx1.31.11-go1.26.12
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

## What was actually verified

Honest scope, so you can judge how much weight to put on it:

| Gate | Result |
| --- | --- |
| Tarball authenticity | NGINX 1.31.11 PGP signature verified against nginx.org keys |
| Patch correctness | patched tree diffed against the pristine upstream delta — byte-identical, no extra file touched |
| CVE scan | 0 findings on all six published tags |
| Go unit tests | pass, apart from two failures reproducible on unmodified upstream (a port race in the suite itself, and a missing linker in the pinned test-runner image) |
| Lua unit tests | 184/184 |
| **e2e, full suite** | **451 specs, 0 failures, 1h27m33s** — on **arm64 only** |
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
