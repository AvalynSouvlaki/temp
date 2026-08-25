# T-244 — Browser-fingerprinted HTTP client survey

**Prepared:** 2026-08-25 · **For:** the agent implementing T-244 · **Status:** findings + measured builds, ready to act on

> **Scope note.** This is a steer, not a spec. Every number below was measured on one Linux x86_64 box
> (details in [§2](#2-test-environment)); the macOS and Windows claims are reasoned, **not** measured.
> Re-verify anything load-bearing before you commit to it.

---

## 1. Bottom line

**Adopt `impit` (Apache-2.0, apify) for the static tier. It is the only candidate of the nine that
builds a fully static Linux executable, because it is the only one that is not BoringSSL.**

The TODO's stated blocker — *"This tree already carries `rustls`. Two TLS stacks in one binary is a
larger change than any crate count says"* — is exactly right, and it eliminates almost the entire
field. Seven of the nine repositories you found either **are** BoringSSL or **depend on `wreq`**,
which is BoringSSL. They inherit the problem you already rejected wholesale:

| Repo | TLS stack | Verdict |
|---|---|---|
| `impit` | **rustls** (+ aws-lc-rs crypto provider) | ✅ the one exception |
| `koon` | BoringSSL (own `btls` fork) | same problem as `wreq` |
| `nokk` | `wreq` → BoringSSL | inherits it |
| `obscura` (`--features stealth`) | `wreq` → BoringSSL | inherits it |
| `aginxbrowser` | `wreq` → BoringSSL (pinned `=6.0.0-rc.28`) | inherits it |
| `phrona` | `wreq` → BoringSSL | inherits it |
| `crw` | plain `reqwest` + rustls | **no fingerprinting at all** |
| `pingly` | rustls (it's a *server*) | not a client — but see [§6.2](#62--pingly--adopt-as-the-test-oracle) |
| `ParallaX` | own Safari-26 TLS state machine | not an HTTP client; licence poison |

**Your `wreq` dealbreaker is confirmed, and I located it precisely.** It is not that `wreq` fails to
build — it builds fine on glibc. It is that BoringSSL is **C++**, so:

* the glibc build links **`libstdc++.so.6`**, which is what breaks "standalone";
* the static musl build **fails outright**, needing `x86_64-linux-musl-g++` — a musl **C++** cross-compiler
  that `musl-tools` does not ship and that is **not in Debian/Ubuntu apt at all**.

`koon` fails identically, same cmake error, same missing compiler. `impit` static-links with zero
toolchain setup.

### The one thing to correct in the TODO

The TODO says `--render` should *"drive a Chrome or Edge that is **already installed** over the
DevTools protocol"*. **None of `obscura`, `nokk`, or `aginxbrowser` do that.** They are *replacement*
browser engines — you would be shipping a second browser, which the same ruling says to never do
("Off by default, never bundled"). For CDP-to-an-installed-Chrome the crates are **`chromiumoxide`**
or **`headless_chrome`**, neither of which is in your list. See [§7](#7-the-gap-in-the-list).

---

## 2. Test environment

| | |
|---|---|
| Host | Linux 6.18 x86_64, 4 cores, Debian-family |
| Rust | `rustc 1.98.0 (88d9e12ae 2026-08-18)` — had to upgrade; `wreq` 0.16 demands **≥1.98** |
| Targets | `x86_64-unknown-linux-gnu`, `x86_64-unknown-linux-musl` |
| Toolchain present | cmake 3.x, ninja, clang, go, perl, `musl-gcc` (via `musl-tools`) |
| Release profile | `strip=true, opt-level="z", lto=true, codegen-units=1, panic="abort"` (identical for every candidate) |

Each client was given the **actual T-244 job**, not a hello-world: fetch a page, parse it, and emit
every `href` ending `.torrent`, every `magnet:` URI, and the anchor text beside each.

> ⚠️ **Sandbox caveat.** Outbound HTTPS here goes through a MITM agent proxy, so *live* HTTPS fetches
> fail for any client presenting a real browser ClientHello. All functional testing was therefore done
> against **localhost**. This is an artifact of my sandbox, not a defect in any library — and it is
> mildly confirmatory: a vanilla client sails through that proxy, a browser-shaped one does not.

---

## 3. Measured build results

The headline table. **This is the part that decides T-244.**

| Client | glibc build | glibc size | Links C++? | **Static musl** | **Static size** | Build time |
|---|---|---|---|---|---|---|
| **`impit`** | ✅ | 6.67 MB | no | ✅ **`static-pie`, fully static** | **6.80 MB** | 45 s |
| `wreq` 0.16.0 | ✅ | 4.65 MB | **yes — `libstdc++.so.6`** | ❌ **fails** | — | 2 m 10 s |
| `koon` 0.8.1 | ✅ | n/m¹ | yes (BoringSSL C++) | ❌ **fails** | — | 2 m 34 s |

¹ My `koon` probe linked the crate but never called it, so the linker dead-stripped it — the 288 KB
binary it produced is **meaningless** and I am not reporting it as a size. What *is* meaningful:
`koon-core` **compiled successfully** on glibc, and **failed on musl**.

**The exact failure, identical for `wreq` and `koon`:**

```
The CMAKE_CXX_COMPILER:  x86_64-linux-musl-g++
is not a full path and was not found in the PATH.
...
thread 'main' panicked at cmake-0.1.58/src/lib.rs:1132:
command did not execute successfully, got: exit status: 1
```

`apt-cache search musl` returns exactly four packages — `musl`, `musl-dev`, `musl-tools`, and an
unrelated Perl module. **There is no musl C++ toolchain in apt.** To static-link `wreq` or `koon` on
Linux you must first supply one yourself: build `musl-cross-make` from source, adopt
`cargo-zigbuild`, or move the whole release pipeline into an Alpine container (Alpine's native `g++`
*is* musl-based — which is precisely why upstream `pingly` publishes an Alpine image).

**And `impit` verified working end-to-end:**

```
$ t-impit http://127.0.0.1:8099/index.html
status=200 OK bytes=466
/files/ubuntu-24.04.torrent                        Ubuntu 24.04 LTS Desktop amd64
magnet:?xt=urn:btih:abc123def456&dn=Ubuntu+24.04   Ubuntu 24.04 (magnet)
https://example.org/other.torrent                  Debian 13 netinst
matches=3
```

That is your acceptance criterion's first half, already passing, from a 6.8 MB static binary.

---

## 4. Fingerprint quality — verified, not eyeballed

The TODO asks that the fingerprint be *"asserted against a recorded capture rather than eyeballed."*
I did a version of that now, so you know the recommendation rests on evidence.

I wrote a raw TCP listener that captures the ClientHello and computes JA3/JA4 from the bytes
(`ja3.py`, reproduced in [§9](#9-reproduction)), then pointed both `impit` and `curl` at it.

| | `impit` (`chrome_151`) | `curl` (OpenSSL) |
|---|---|---|
| **JA4** | `t13d1515h2_`**`8daaf6152771`**`_806a8c22fdea` | `t13d3111h2_e8f1e7e78f70_b26ce05bbdd6` |
| Cipher suites | 15 + **1 GREASE** | 31, **no GREASE** |
| Key share curves | **`X25519MLKEM768`** (`0x11ec`) + GREASE | classical only |
| ECH (`0xfe0d`) | ✅ present | ❌ absent |
| `compress_certificate` (`0x1b`) | ✅ present | ❌ absent |
| ALPS (`0x44cd`) | ✅ present | ❌ absent |

**`8daaf6152771` is the published Chrome/Chromium JA4 cipher hash** — I confirmed this against public
JA4 documentation, it is not my own inference. `impit` reproduces Chrome's cipher suite list *exactly*,
and carries the four extensions that separate a real modern Chrome from a generic TLS client: GREASE,
ECH, certificate compression, ALPS, plus the post-quantum `X25519MLKEM768` key share that current
Chrome sends. `curl` matches on none of them.

**Two honest caveats:**

1. Real Chrome has **randomised its extension order** since Chrome 110. `impit` emitted a fixed order
   across my captures. That is a *potential* tell for an origin that models order as a distribution
   rather than a constant. `koon` explicitly implements pinned-per-profile extension order and calls
   this out in its changelog — it is the one place `koon` is demonstrably ahead.
2. No SNI appeared in my capture because I connected to a bare IP. Correct behaviour, but it means
   SNI ordering is untested here.

### Profile coverage — where `impit` is genuinely weakest

| Library | Profiles | Newest Chrome |
|---|---|---|
| `koon` | **268** | Chrome 152 |
| `wreq-util` 0.2.0 | 113 | Chrome 149 |
| **`impit`** | **21** ⚠️ | Chrome 151 |

`impit` ships 13 Chrome, 4 Firefox, 3 OkHttp, 1 iOS Safari. That is *thin*. For T-244 it is arguably
sufficient — you need one current, credible Chrome, not a catalogue — but if you ever need Safari or
Edge specifically, `impit` does not have them today.

---

## 5. The cost of `impit` — read this before committing

`impit` is my recommendation, and it is not free. Four real problems, all verified:

**5.1 — It is not on crates.io in any usable form.** The `impit` crate on crates.io is `0.1.0`,
published **2025-01-10**, MIT-licensed, 1,332 downloads — an unrelated stale placeholder. The real
project is Apache-2.0 and far ahead. **You must use a git dependency pinned to a rev.**

**5.2 — It requires four `[patch.crates-io]` forks in *your workspace root*.** This is a hard
requirement, not a nicety — I tested it. Without them:

```
error: failed to select a version for `rustls`.
package `impit` depends on `rustls` with feature `impit` but `rustls` does not have that feature.
```

The apify `rustls` fork adds `impit = ["aws_lc_rs", "ring", "brotli", "zlib"]`, which upstream lacks.
So your root manifest must carry:

```toml
[patch.crates-io]
h2         = { git = "https://github.com/apify/h2",         rev = "7f393a728a8db07cabb1b78d2094772b33943b9a" }
rustls     = { git = "https://github.com/apify/rustls",     rev = "23b2c17427c095b768e22ccf0dadb97266860cf1" }
tower-http = { git = "https://github.com/apify/tower-http", rev = "f9efc0d9193e774d33aedc1022b922efefc22052" }
hyper-util = { git = "https://github.com/apify/hyper-util", rev = "9b7795dfd7158fc55e7c84b65bf1dae1d2dea67d" }
```

**`[patch]` only applies from a workspace root**, so this is contagious: it silently replaces `rustls`
for *the entire bit-cli tree*, including whatever already uses it for tracker HTTPS. Mitigating
factor: the fork is `rustls 0.23.43`, which is upstream's current release — it is **rebased, not
stale**, and the delta is a feature declaration, not a rewrite of the TLS core. Still, weigh it: it is
the single biggest risk in this recommendation, and `h2` was reported unused in my graph, so you may
only need three.

**5.3 — It forces `RUSTFLAGS='--cfg reqwest_unstable'` on every build of the whole tree.** `impit`
has **no `[features]` section**, so reqwest's unstable `http3` is unconditional:

```
error: The `http3` feature is unstable, and requires the
       `RUSTFLAGS='--cfg reqwest_unstable'` environment variable to be set.
```

That flag is global, invasive, cache-busting, and anyone doing `cargo install bit-cli` needs it too.
Consider a `.cargo/config.toml` `[build] rustflags` entry so it is not a documentation burden.

**5.4 — "one TLS stack" is true; "no C" is not.** Be precise about what you are buying. `impit`
pulls **`aws-lc-sys` 0.44.0** — AWS-LC, which is itself BoringSSL-derived C — plus `ring`, and it
does compile C (`cc` and `cmake` are both in the graph; 323 crates total). What makes it categorically
different from `wreq` is *architecture*, not C-freedom:

* **`wreq`/`koon`** bolt on a **second, complete TLS stack** — its own handshake state machine, its own
  socket layer — alongside your existing `rustls`.
* **`impit`** keeps **one** TLS stack (`rustls`, which you already have) and swaps the *crypto
  provider* underneath it.

The practical proof is the build table: aws-lc-sys cross-compiled to static musl **without
intervention**, and BoringSSL could not be made to at all.

**5.5 — a risk that turns out not to apply.** `obscura`'s source carries a warning that mixing
`aws-lc-rs` with reqwest's `ring` makes rustls' `CryptoProvider` auto-selection **panic at runtime**.
Since `impit` enables *both*, I checked: `impit` constructs its provider **explicitly**
(`CryptoProvider::builder()` in `src/tls/mod.rs`, cached in a `OnceLock`) rather than relying on
process-global `install_default()`. So it is safe — but if bit-cli ever calls
`CryptoProvider::install_default()` itself, re-check this.

---

## 6. Ranked findings

Ranked #1 first. Roles differ — #1 and #2 are complementary, not competing.

### 6.1 — `impit` — **ADOPT** (the static tier)

| | |
|---|---|
| **Stars / forks** | 578 ⭐ / 44 |
| **Licence** | **Apache-2.0** ✅ |
| **Owner** | **Apify** — a funded commercial scraping company. The only corporate-backed entry here. |
| **Stack** | `reqwest` 0.13 + **`rustls`** 0.23.43 + `tokio`; HTTP/1.1, /2, /3 |
| **Static musl** | ✅ **6.80 MB, `static-pie`** |
| **crates.io** | ❌ git dependency only (see §5.1) |
| **Recommendation** | **Adopt.** The only candidate that satisfies the hard constraint. |

Bindings for Node and Python, active development (streaming request bodies landed in the last few
commits), 498 commits. Already carries **`lol_html` 2.9**, so your HTML link extraction is a
dependency you are paying for anyway — you may not need `scraper` at all.

**Why it wins:** it is the only library in the survey that produces the artefact you require.
Everything else is a negotiation about how much of your "standalone binary" requirement to give up.

---

### 6.2 — `pingly` — **ADOPT** (as the test oracle)

| | |
|---|---|
| **Stars / forks** | 63 ⭐ / 7 |
| **Licence** | **Apache-2.0** ✅ |
| **Recommendation** | **Adopt — but not as a dependency.** |

**This is not a client and should not be compared to one.** It is a TLS/HTTP/1/2/3 **fingerprint
analysis server**: JA3, JA4, Akamai HTTP/2, HTTP/3, QUIC, passive TCP.

That makes it the direct answer to your acceptance criterion — *"the header set and the TLS
fingerprint are asserted against a recorded capture rather than eyeballed."* **`pingly` is the
recorded-capture oracle.** Stand it up in CI, point `bit-cli` at it, assert the JA3/JA4 and the
HTTP/2 SETTINGS against a stored golden value, and T-244's hardest acceptance clause becomes a
normal integration test.

Note it is by **`0x676e67`, the author of `wreq`** — so it is built to validate exactly this class of
client, and it is honest about it. Its own deps are `rustls`-based, so it builds without the
BoringSSL pain. Heads-up: it wants `libpcap` and `sdjournal` (systemd), so budget a little
system-dependency work, or use its published Alpine image `ghcr.io/0x676e67/pingly`. I used a
30-line Python listener instead ([§9](#9-reproduction)) — cheaper, and enough for JA3/JA4 alone.

---

### 6.3 — `obscura` — **CONDITIONAL** (the `--render` tier, as an external binary)

| | |
|---|---|
| **Stars / forks** | **22,200 ⭐** / 1,600 — by far the most popular |
| **Licence** | **Apache-2.0** ✅ |
| **Stack** | **`deno_core` 0.350** (→ V8) + `html5ever` + own DOM; CDP server; vendored `taffy` + `cosmic-text` for layout |
| **Recommendation** | Use as an **optional external binary**. **Do not link it into `bit-cli`.** |

Genuinely impressive and genuinely popular — Cloudflare credits it as the prototype for Kitesurf.
Real V8 via `deno_core` (that's why it builds in ~2 min rather than the hours a V8-from-source build
takes), speaks CDP so Puppeteer/Playwright connect, ~70 MB binary, ~30 MB RAM.

**Two catches you must not miss:**

1. **Its stealth tier is `wreq`.** `obscura-net`'s `stealth = ["wreq", "wreq-util", ...]` is
   **off by default**. So stock `obscura` uses plain `reqwest` with **no TLS fingerprinting**, and
   turning fingerprinting on drags BoringSSL back in. It pins `wreq-util =3.0.0-rc.12` exactly, with
   a source comment explaining that caret requirements broke the build when rc APIs shifted (their
   issue #234). That is a live maintenance hazard.
2. **It is a browser you ship, not a browser you drive.** The operator ruled "never bundled". Reconcile
   that first — see [§7](#7-the-gap-in-the-list).

As a `--render` fallback the user installs separately, and which `bit-cli` talks to over CDP if
present: reasonable. As a dependency: no.

---

### 6.4 — `wreq` — **FALLBACK** (keep as plan B)

| | |
|---|---|
| **Licence** | **Apache-2.0** ✅ |
| **crates.io** | 0.16.0 stable, **1,819,172 downloads** (660,538 recent) — by far the most-used |
| **MSRV** | **1.98** — aggressive; it forced a toolchain upgrade mid-test |
| **Recommendation** | Fallback only. Reach for it if `impit`'s forks prove unworkable. |

Your TODO's research checks out: `wreq-util` 0.2.0 shows **113 emulation variants** (to Chrome 149),
`rquest`'s 152 versions are **all yanked**, and the download counts confirm it is the de-facto choice.
It is the most mature, most-used, best-covered client here — and it **does** build (2 m 10 s, 4.65 MB,
*smaller* than `impit`).

It fails on exactly one axis: **the one you said was a dealbreaker.** `libstdc++` on glibc, no static
musl without a toolchain you must build yourself.

If you ever revisit: the honest path is **release from Alpine containers**, which is what upstream
does. That gets you Linux static. macOS never supports fully-static binaries anyway (libSystem must be
dynamic), so the real question there is only whether `libc++` is bundled; Windows `+crt-static` is
workable. It is not *impossible* — it is a release-engineering project rather than a dependency bump.

---

### 6.5 — `koon` — **WATCH** (best fingerprint work, wrong stack)

| | |
|---|---|
| **Stars / forks** | 17 ⭐ / 2 |
| **Licence** | **MIT** ✅ |
| **crates.io** | ❌ **not published** — despite its README saying `cargo install koon-cli` |
| **Recommendation** | Watch. Do not adopt today. |

Technically the most *ambitious* fingerprinting in the survey: **268 profiles**, ML-DSA signature
algorithms for Chromium 150+ (`mldsa44/65/87`, without which the JA4 suffix diverges from real
Chrome), and **pinned ClientHello extension order** so Firefox matches byte-for-byte. The changelog
reads like someone diffing against real browser captures, which is the right methodology.

But: BoringSSL via a **personal git fork** (`scrape-hub/btls`), plus a **forked `http2`** crate, plus
**not on crates.io**, at **17 stars**, first commit 2026-02-23. That is a lot of supply-chain surface
for a young project. Its musl build failed identically to `wreq`'s.

Worth revisiting **if** it publishes to crates.io *and* gains a rustls backend. The fingerprint
research in here is the best of the lot; the packaging is not ready.

---

### 6.6 — `nokk` — **WATCH** (honest alpha)

| | |
|---|---|
| **Stars / forks** | 7 ⭐ / 1 |
| **Licence** | **MIT OR Apache-2.0** ✅ (best licence terms in the survey) |
| **Stack** | V8 + own DOM + CDP; **`wreq`** for transport (needs cmake + libclang) |
| **Recommendation** | Watch. Too early. |

Architecturally the most interesting idea here — build the browser coherent from TLS to JS rather than
bolting stealth plugins onto Chromium — and refreshingly honest: its README says "**Alpha**", flags
that it is "**not yet a match for a dedicated fingerprinting suite like CreepJS", and its ROADMAP
marks CDP coverage, JS stealth, and scaling as 🟡/⬜. Phase 9 (**packaging, crates.io, prebuilt
binaries**) is ⬜ — nothing is published.

Same `wreq`/BoringSSL problem as everything else, at 7 stars and ~2 weeks old. Revisit in six months.

---

### 6.7 — `aginxbrowser` — **SKIP**

| | |
|---|---|
| **Stars / forks** | 4 ⭐ / 0 |
| **Licence** | Apache-2.0 ✅ |
| **Recommendation** | Skip — it is `obscura` plus a service wrapper. |

Repo is two days old (first commit 2026-08-23). It inlines `obscura`'s V8 path and adds an HTTP+MCP
service, meta-search, sessions, and a `diting` renderer. Its stealth is `wreq` pinned at
`=6.0.0-rc.28`/`rc.10` — **pre-release, exact-pinned**, with a source comment noting the rc APIs shift
under it, and another noting the `prefix-symbols` workaround "is only correct on Linux/Android (per
wreq's README)" — i.e. a **known cross-platform defect** in exactly the area you care about.

If you want what this offers, take `obscura` directly. Note it also advertises 2captcha integration,
which is outside your stated scope anyway.

---

### 6.8 — `crw` (fastCRW) — **SKIP** (licence + wrong shape)

| | |
|---|---|
| **Stars / forks** | 739 ⭐ / 53 |
| **Licence** | **AGPL-3.0** ❌ |
| **Recommendation** | Skip. |

A competent, popular Firecrawl-alternative scraping **service** (`/scrape`, `/crawl`, `/search`, MCP
server, managed cloud upsell). Two disqualifiers, either sufficient:

1. **AGPL-3.0.** For a distributed CLI binary, that is a licensing decision far above a TODO item.
   It also carries a CLA, i.e. the vendor retains relicensing rights you do not have.
2. **It has no browser fingerprinting.** Its HTTP client is plain `reqwest` with `rustls` — it does
   not solve the problem T-244 exists to solve.

---

### 6.9 — `phrona` — **SKIP** (licence + wrong domain)

| | |
|---|---|
| **Stars / forks** | **1 ⭐** / 0 |
| **Licence** | **AGPL-3.0** ❌ |
| **Recommendation** | Skip. |

A **metasearch engine** — queries 26 search engines, merges and ranks. Not an HTTP client, and not
what T-244 needs. Its impersonation is `wreq` (BoringSSL) at `6.0.0-rc.29`. AGPL-3.0, 1 star,
63 downloads, one of its two crates.io versions already yanked. Nothing here for you.

---

### 6.10 — `ParallaX` — **SKIP** (not applicable, and licence-blocked)

| | |
|---|---|
| **Stars / forks** | 5 ⭐ / 0 |
| **Licence** | **PolyForm Noncommercial 1.0.0** ❌❌ |
| **Recommendation** | Skip outright. |

**This is not an HTTP client and not a scraping tool.** It is a **censorship-resistance SOCKS5 proxy**
(GFW circumvention, ML-KEM-1024 post-quantum rekeying, TLS camouflage, fallback passthrough). It
shares the keyword "TLS fingerprint" with your search and nothing else.

Separately, **PolyForm Noncommercial** forbids commercial use — categorically incompatible with a
general-purpose open-source CLI regardless of technical merit. It appears to have landed in your list
on keyword overlap. Drop it.

---

## 7. The gap in the list

**Nothing you found does what the TODO's `--render` half actually specifies.**

The ruling: *"drive a Chrome or Edge that is **already installed** over the DevTools protocol… Off by
default, never bundled, and absent gracefully when no browser is found."*

`obscura`, `nokk`, and `aginxbrowser` are all **browser engines you ship** — the opposite of "already
installed, never bundled". Adopting one means shipping a second browser (70 MB+) or asking users to
install one anyway. They speak *server-side* CDP (they *are* the CDP endpoint); you need a *client*
that drives someone else's Chrome.

**The crates for the specified design are `chromiumoxide` (async, tokio, actively maintained) or
`headless_chrome`.** Both are pure-Rust CDP *clients* that attach to an installed browser, both are
Apache-2.0/MIT, and neither drags in a TLS stack. Please evaluate those before assuming the list is
the field — the list has no correct answer for this half of the task.

---

## 8. Recommended plan for T-244

1. **Static tier — `impit`, git-pinned.** Add the four `[patch.crates-io]` lines to the bit-cli
   workspace root and the `reqwest_unstable` rustflag to `.cargo/config.toml`. Pin to a rev, never a
   branch. Budget real time for §5.2 — it swaps `rustls` tree-wide.
2. **Extraction — `lol_html`, already in the graph.** `impit` pulls `lol_html` 2.9 transitively; a
   streaming rewriter suits "every `href` ending `.torrent`, every `magnet:`, plus anchor text" well
   and avoids a second HTML parser. My probe used `scraper` for speed of writing; `lol_html` is the
   cheaper long-term call. Multiple matches → report and refuse, per the ruling.
3. **Verification — `pingly` in CI.** Assert JA3/JA4 + HTTP/2 SETTINGS against a stored golden
   capture. This is the acceptance criterion, and it is now mechanisable.
4. **Render tier — evaluate `chromiumoxide`, not this list.** Keep it feature-gated and absent-gracefully.
5. **Watch `koon`.** If it lands on crates.io with a rustls backend, it becomes the strongest
   candidate on fingerprint fidelity — it is already ahead on extension-order realism.

**Do not** adopt `crw` or `phrona` (AGPL), `ParallaX` (noncommercial), or `aginxbrowser` (redundant
with `obscura`, pinned to pre-release `wreq` with a known cross-platform defect).

---

## 9. Reproduction

Everything above is reproducible. Working trees are under `/home/user/work`.

**Static build test:**
```bash
rustup target add x86_64-unknown-linux-musl
apt-get install -y musl-tools
cd tests/t-impit && RUSTFLAGS='--cfg reqwest_unstable' \
  cargo build --release --target x86_64-unknown-linux-musl
file target/x86_64-unknown-linux-musl/release/t-impit   # → static-pie linked
```

**The `wreq`/`koon` static failure** (expect the cmake `x86_64-linux-musl-g++` panic):
```bash
cd tests/t-wreq && cargo build --release --target x86_64-unknown-linux-musl
```

**Fingerprint capture** — `ja3.py` listens on a TCP port, parses the raw ClientHello, and prints
JA3 + JA4 + extension order + curves. No TLS termination needed; the ClientHello arrives before any
handshake completes, so an EOF error client-side is expected and harmless:
```bash
python3 ja3.py 8443 &
NO_PROXY=127.0.0.1 ./t-impit https://127.0.0.1:8443/    # → t13d1515h2_8daaf6152771_...
curl -sk --noproxy '*' https://127.0.0.1:8443/          # → t13d3111h2_e8f1e7e78f70_...
```

---

## 10. What to double-check before you commit

I was asked to be quick, so these are the places I traded depth for speed:

* **macOS and Windows were not tested at all.** Every build number here is Linux x86_64. `aws-lc-sys`
  has good support on both, but *verify* — cross-platform static linking is the whole premise of this
  recommendation, and I only proved one third of it.
* **`impit`'s HTTP/2 SETTINGS fingerprint is unverified.** I asserted the TLS ClientHello only. The
  TODO correctly notes that modern origins read the H2 fingerprint too, and that is precisely where a
  `rustls`-based client is most likely to diverge from BoringSSL-based ones. **This is the highest-value
  open question in the whole survey** — `pingly` will answer it, and it could change the ranking.
* **No live-origin testing.** The sandbox proxy blocks browser-shaped TLS, so nothing was tested
  against a real fingerprinting origin. Extension-order randomisation (§4, caveat 1) is the tell most
  likely to matter in practice.
* **Star counts** were read from GitHub web on 2026-08-25; the GitHub API was blocked in my sandbox.
* **`koon`'s binary size is not reported** because my probe dead-stripped it (§3, note 1).
* I did **not** audit any of these for vulnerabilities, nor run `cargo-deny` (several ship a
  `deny.toml`; `obscura`, `crw`, `ParallaX`, and `phrona` all do).
