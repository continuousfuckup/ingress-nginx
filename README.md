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
| CVE scan | **no fixable findings remain.** trivy 0.77.0: 0. Docker Scout: 5, all with no upstream fix available — see [Scanner coverage](#scanner-coverage-and-what-is-not-fixed) |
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

A scan result is a statement about *today's* vulnerability database, not about the code. It will rot. Check it
yourself before you deploy, with more than one scanner — see below for why that matters:

```bash
trivy image      continuousfuckup/ingress-nginx-patch:v1.15.1-nginx1.31.11-go1.27.5
docker scout cves --only-fixed=false continuousfuckup/ingress-nginx-patch:v1.15.1-nginx1.31.11-go1.27.5
```

## Scanner coverage, and what is NOT fixed

**These images are not CVE-free, and no rebuild can make them so right now.** Two scanners disagree about
them, and both are correct about different things:

| Scanner | Result |
| --- | --- |
| trivy 0.77.0 | 0 findings |
| Docker Scout | 5 findings — 1 critical, 1 high, 2 medium, 1 low |

The disagreement is structural, not a bug in either tool. **Alpine's security database is fix-based**: an
advisory is published once a fixed package version exists. Trivy reads that database, so a vulnerability
Alpine has acknowledged but not yet fixed is invisible to it *by construction*. Scout cross-references NVD,
which records the vulnerability regardless of whether a fix exists.

So: a clean trivy report on an Alpine-based image means "nothing with an available fix is missing", not
"nothing is wrong". Do not read it as the latter. Upstream v1.15.1 is also affected by all five of these.

### The five remaining findings

Every one has **`Fixed version: not fixed`** — there is no newer Alpine 3.23 package to move to. Identical on
amd64 and arm64.

**Four of the five name a component this image does not contain.** Each was checked against the actual
filesystem, not inferred:

| Severity | CVE | Package | What is actually vulnerable | Present here? |
| --- | --- | --- | --- | --- |
| CRITICAL 9.1 | CVE-2026-33186 | `grpc` 1.76.0-r2 | gRPC-**Go** server routing (`:path` without a leading slash bypasses `grpc/authz` deny rules); fixed in grpc-go 1.79.3 | **No.** The image ships gRPC **C++** (`libgrpc++.so.1.76`, `libgrpc.so.51`). The controller binary contains zero `google.golang.org/grpc` references, `go.mod` is already at the fixed 1.79.3, and nothing here runs a gRPC server |
| HIGH | CVE-2026-0994 | `protobuf` 31.1-r1 | **Python** protobuf — `json_format.ParseDict()` recursion-depth bypass (PYSEC-2026-1805) | **No.** No `python3` interpreter and no `google.protobuf` module; only the C++ `libprotobuf` |
| MEDIUM | CVE-2026-58055 | `nghttp2` 1.69.0-r0 | **nghttpx**, nghttp2's standalone proxy daemon (request smuggling via Upgrade + Content-Length) | **No.** `nghttpx` is absent; only `libnghttp2.so.14` is linked, for NGINX's HTTP/2 |
| LOW | CVE-2025-8732 | `libxml2` 2.13.9-r2 | the **`xmlcatalog`** CLI tool, uncontrolled recursion, local access required | **No.** The binary is absent; only the library ships |
| MEDIUM 6.5 | CVE-2025-60876 | `busybox` 1.37.0-r31 | BusyBox **wget** accepting raw CR/LF in the request target, allowing header injection | **Binary present** at `/usr/bin/wget`. Nothing in the controller, Lua or template layer invokes it, so there is no path by which a request can reach it |

Why this happens: scanners match advisories to packages largely by **name and version range**, and `grpc`,
`protobuf` and `nghttp2` each name a family with multiple independent implementations. A Go advisory and an
Alpine C++ package share a name but not a codebase.

**This does not mean "ignore your scanner."** It means a finding is a question, not a verdict — the useful
work is checking whether the vulnerable component is in your image and reachable. The above is that check,
with its evidence, so you can repeat it rather than take it on trust.

One caveat stated honestly: it is possible Alpine curated the `grpc` mapping for a reason not visible from
the advisory. The advisory text is unambiguous that the defect is in gRPC-Go's server routing and the Go
`grpc/authz` package, neither of which exists in this image, but that is an assessment, not a vendor
statement.

Because `grpc` and `protobuf` are present only to support the OpenTelemetry module, dropping that module
would remove two findings — but, on the analysis above, no actual vulnerability. It has not been done, and
doing it to improve a scan score would be theatre.

### What *was* fixable and has been fixed

Three findings Scout reported on the earlier `-go1.26.12` build are gone:

- **CVE-2026-97050** (high, 7.5, Go `stdlib`) — affected range `>=1.25.0, <1.27.5`. No 1.26.x release fixes
  it; 1.26.12 was the newest and still vulnerable. This is why the toolchain here is **1.27.5** rather than
  the newest patch of the branch upstream pinned. Trivy never reported it — the CVE is absent from OSV, which
  is where trivy sources Go advisories.
- **CVE-2026-56288 / CVE-2026-56289** (medium, `patch` 2.8-r0) — `patch(1)` was installed into the *runtime*
  stage of the NGINX base image as well as the builder. `build.sh` installs its own copy to apply the NGINX
  patches, and nothing in the controller, Lua or template layer shells out to it at runtime, so the runtime
  copy was removed.

## Images

Published to **[`docker.io/continuousfuckup/ingress-nginx-patch`](https://hub.docker.com/r/continuousfuckup/ingress-nginx-patch)**.
One repository holds everything, separated by tag.

| Tag | Contents | Digest |
| --- | --- | --- |
| `v1.15.1-nginx1.31.11-go1.27.5` | **manifest list — deploy this one** | `sha256:72ff3e6dda006bd057e10deffc5ec2349e08c1990c844e578c1b83ebd80961b3` |
| `v1.15.1-nginx1.31.11-go1.27.5-chroot` | manifest list, chroot variant | `sha256:3ef2a00819e95e5f3e7ccf07c6d197f50864bdc51a6a8ef7d1ca25456af2017d` |
| `v1.15.1-nginx1.31.11-go1.27.5-amd64` | controller, x86-64 | `sha256:81eb7ab375cd53e889622627efd118cef3609f4ce4211f795353cf471f8cdec1` |
| `v1.15.1-nginx1.31.11-go1.27.5-arm64` | controller, arm64 | `sha256:7a8779105b533735adb83ab87ff94eaec9a3bc415a23789fee588a5f45ee0db7` |
| `v1.15.1-nginx1.31.11-go1.27.5-chroot-amd64` | chroot controller, x86-64 | `sha256:9b2477fee702c4b5b8102d5c4d3ae75288429ad4fed3ee8b7c44431d5073f8a3` |
| `v1.15.1-nginx1.31.11-go1.27.5-chroot-arm64` | chroot controller, arm64 | `sha256:68d5bc924506c5be8165c7c92f54333732c6ce68c600ad2411ada2404a974bd8` |

The earlier `-go1.26.12` tags have been **deleted from the registry**. They carried the same NGINX core but a
Go toolchain affected by CVE-2026-97050 and a runtime `patch` package with two unfixed mediums, so leaving
them pullable would have meant offering a knowingly vulnerable image. Anything pinned to one of those digests
will now fail to pull rather than quietly keep running.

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
    tag: v1.15.1-nginx1.31.11-go1.27.5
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

# must report v1.15.1-nginx1.31.11-go1.27.5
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
