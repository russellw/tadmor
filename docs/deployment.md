# Deployment

tadmor is not deployed anywhere. A public demo ran at `tadmor.belunaro.com`
on a fixed-price VPS until December 2026, when that server was shut down; the
project now exists only as its GitHub repository. This document records what
a deployment needs, for whoever stands one up next.

For the local dev loop see `docs/local-development.md`.

---

## 1. The deployable

The server binary is fully self-contained: `web/dist` and `db/migrations` are
both embedded (`//go:embed`), and pending migrations are applied on startup.
Build it static, for the target platform:

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 make release   # SPA build + static Go binary
```

`CGO_ENABLED=0` makes it static. The migration runner treats an embedded FS
with zero migration files as a startup error, so a broken build fails loudly
instead of serving against an empty schema.

Configuration is environment variables only (`DATABASE_URL`, `HTTP_ADDR` or
`PORT`, and the optional `SMTP_ADDR`, `SMTP_USER`, `SMTP_PASS` and `MAIL_FROM`;
see `internal/config`). The server speaks plain HTTP and
expects a reverse proxy in front of it for TLS; it honours `X-Forwarded-Proto`
from that proxy when setting secure cookies. `GET /readyz` is the readiness
probe.

Single instance by design: `db.Apply` takes no cross-instance lock, so a
one-instance setup sidesteps any migration race. If this ever scales to
multiple instances, give `db.Apply` a Postgres advisory lock first.

## 2. Creating login users

The API sits behind session auth and there is no sign-up screen. Bootstrap the
first user with the deployed binary and the same `DATABASE_URL` the server
uses. Users created this way are administrators by default; day-to-day accounts
are better created from the app's Users screen.

```bash
read -rsp 'Password: ' PW && echo && printf '%s\n' "$PW" | \
  ./server -adduser -email you@example.com -name "Your Name"
```

The password is read without echo and piped over stdin, so it never lands in
shell history or the process list. Add `-admin=false` to provision an ordinary
(non-admin) login instead.

---

## 3. The container build

The repo-root `Dockerfile` builds a self-contained image (`make image`) for any
container host. It follows the same hermetic build discipline as the bare
binary:

1. **SPA** — `node:22` + corepack-pinned `pnpm@10.18.0`, installed from the
   frozen lockfile, `pnpm build` → `web/dist`.
2. **Go** — `golang:1.25.11`, hermetic and vendored (`GOFLAGS=-mod=vendor`,
   `GOPROXY=off`, `GOTOOLCHAIN=local`, `CGO_ENABLED=0`), embedding the SPA from
   stage 1.
3. **Runtime** — `gcr.io/distroless/static:nonroot` carrying just the binary
   (migrations are embedded in it).

### 3.1 On pinning the base images (deferred, deliberately)

The three base images float on their tags: `golang:1.25.11-bookworm` pins the Go
version but not the Debian layer under it, `node:22-bookworm-slim` pins only the
major, and `gcr.io/distroless/static:nonroot` floats entirely. They could be
pinned by digest (`golang:1.25.11-bookworm@sha256:...`). We have **not** done so,
and this section records why, so it isn't mistaken for an oversight.

What pinning would and wouldn't buy:

- **It does not affect dependency versions.** Go deps come from the committed
  `vendor/` tree with `GOPROXY=off` (fails closed if anything is missing); npm
  deps come from the frozen `pnpm-lock.yaml`; pnpm itself is corepack-pinned.
  None of that floats regardless of the base images.
- **The real gap it closes is toolchain integrity.** The `golang` and `node`
  images are *builders* — they compile the binary and build the SPA. A poisoned
  builder could inject code into the shipped artifacts, and vendoring plus a
  frozen lockfile do **nothing** against that: they verify the dependencies, not
  the compiler. A repointed official-image tag (Docker Hub push-access
  compromise is the concrete precedent) is exactly the vector that path leaves
  open. Digest pinning means a rebuild keeps using the known-good image instead
  of silently ingesting a swapped one.
- **But it is an exposure-window reduction, not a cure.** It only protects until
  the next deliberate re-pin, at which point trust re-extends to whatever is
  current; it assumes the digest pinned today was itself verified against
  Docker's published digest (pinning whatever the wire happened to serve just
  freezes an unaudited snapshot); and freezing the *runtime* image means it stops
  receiving OS security patches until bumped. So pinning without a renovate-style
  bump discipline trades one risk for another.

Calibration: **low probability, high impact.** With no production deployment
the expected value is small enough that pinning here would be closer to theater
than defence, so we skip it. When this project moves to a real production
deployment, pin the two
**builder** images by verified digest (that is the part vendoring cannot
cover), with a deliberate process for bumping them — and justify it
**reproducibility-first** (a rebuild months later is provably the image you
audited, benefit with probability 1), **toolchain-integrity-second** (the
low-probability attack above).

Note that the bare-binary path (§1) has no container builders at all: the
binary is built by the locally installed, pinned Go toolchain from the vendored
tree, so the base-image question doesn't arise.
