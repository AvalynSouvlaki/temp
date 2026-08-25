# T-244 — browser-fingerprinted HTTP client research

> ## ⚠️ This is a DRAFT. Verify before you trust it.
>
> Everything here is a **first-pass investigation done under time pressure**, on **one Linux x86_64
> box**, against **localhost only**. It is meant to *steer* an implementation, not to settle it.
>
> Revision 2 of `RESEARCH.md` already **corrects four claims from revision 1**, one of which reversed
> a stated weakness of the recommended library. That is the expected failure rate here — assume more
> errors remain.
>
> **Do not act on any load-bearing claim without re-running the check yourself.** Every finding ships
> with the tool that produced it, precisely so you can. Sections
> [§14 (five reviews)](RESEARCH.md#14-appendix-five-deep-reviews) and
> [§15 (what to double-check)](RESEARCH.md#15-what-to-double-check) list the known-weak claims — read
> those before the recommendations.
>
> **Not tested at all:** macOS, Windows, HTTP/3, any live origin, and the recommended static binary's
> full HTTPS happy path.

---

## What this is

A survey of nine Rust libraries for making HTTP requests that carry a real browser's TLS and HTTP/2
fingerprint, evaluated against one hard constraint: **the result must build into a standalone static
executable.**

The short answer: **`impit` is the only candidate that static-links**, because it is the only one that
is not BoringSSL. Its TLS fingerprint is excellent and its HTTP/2 fingerprint is currently broken for
a reason that is a small fix in a fork.

**Start with [`RESEARCH.md`](RESEARCH.md).** Everything else in this repo exists to support or
reproduce it.

## Tree

```
.
├── README.md                    ← you are here
├── RESEARCH.md                  ← THE DELIVERABLE. Findings, rankings, recommendations, 5 reviews
├── LICENSE                      ← The Unlicense (public domain)
├── LICENSE-MIT-0                ← MIT No Attribution (alternative, at your option)
└── research/
    ├── README.md                ← how to run the probes
    ├── fpsync.py                ← browser-version drift tracker + ground-truth capture (stdlib only)
    ├── ja3.py                   ← r1's throwaway JA3/JA4 script. SUPERSEDED by tlsprobe; kept for history
    ├── fixture-page.html        ← test page: 1 .torrent link, 1 magnet, 1 unrelated, 1 off-host
    ├── tlsprobe/                ← THE ORACLE: TLS + HTTP/2 fingerprint capture server (Rust)
    │   ├── Cargo.toml
    │   └── src/
    │       ├── main.rs          ← listener, TLS termination, CLI, --expect assertions
    │       ├── tlsfp.rs         ← ClientHello parser, JA3, JA4, JA4_r, browser markers
    │       ├── h2fp.rs          ← HTTP/2 frames, Akamai fingerprint, HPACK header order
    │       └── huffman.rs       ← RFC 7541 Huffman table + decoder
    └── probes/                  ← minimal build probes used for the size/static-link measurements
        ├── t-impit/             ← impit probe. NOTE the mandatory [patch.crates-io] block
        │   ├── Cargo.toml
        │   └── src/main.rs      ← fetch a page, extract .torrent/magnet links + anchor text
        └── t-wreq/              ← wreq probe, same job. Builds on glibc; FAILS on musl
            ├── Cargo.toml
            └── src/main.rs
```

## The two tools

| Tool | Language | Deps | What it answers |
|---|---|---|---|
| **`research/tlsprobe/`** | Rust | 4 crates | *What does my client actually put on the wire?* — JA3, JA4, JA4_r, Akamai HTTP/2, header order. `--json` and `--expect-*` for CI. |
| **`research/fpsync.py`** | Python 3.8+ | **stdlib only** | *Are my profiles still current, and what does a real browser emit?* — vendor version APIs, drift detection (exit 1), and ground-truth capture from an installed Chrome. |

```bash
# what my client emits
cd research/tlsprobe && cargo build --release
./target/release/tlsprobe --port 8443 &
NO_PROXY=127.0.0.1 my-client https://127.0.0.1:8443/

# whether my profiles have gone stale (exit 1 = drift)
python3 research/fpsync.py drift --impit-src vendor/impit

# what a real installed Chrome emits — the authoritative reference
python3 research/fpsync.py capture --tlsprobe research/tlsprobe/target/release/tlsprobe
```

## TODO / known gaps in these tools

Neither tool is finished. In rough priority order:

### `tlsprobe`

- [ ] **No HTTP/3 or QUIC.** The biggest gap. `impit` forces `http3` on, so its QUIC fingerprint is
      completely unmeasured — and since HTTP/2 turned out to be silently broken, H3 deserves
      suspicion. Needs a QUIC listener; `pingly` already does this and may be the better answer than
      building it here.
- [ ] **No golden-file mode.** `--expect-ja4` takes one string. It should read a JSON manifest of
      expected fingerprints per profile and check them in one run.
- [ ] **Single-threaded, one connection at a time.** Fine as a test oracle, useless for capturing a
      fleet. A thread per connection is a few lines.
- [ ] **Huffman decoder does a linear table scan per bit** (257 comparisons × up to 30 bits per
      symbol). Correct and fast enough for header blocks; replace with a lookup tree before using it
      anywhere hot.
- [ ] **No JA4_ro** (raw original ordering) — the variant that preserves extension order. Given that
      `impit` shuffles extensions, JA4_ro is what you would diff to see the shuffle precisely.
- [ ] **TLS 1.2 and HTTP/1.1 paths are thin.** Header order is captured for HTTP/1.1 but nothing else.
- [ ] **No PSK/session-resumption handling.** A second connection from the same client carries
      `pre_shared_key` and produces a different JA4; the tool does not flag this, and it briefly
      confused my own measurements.
- [ ] **No tests.** The ClientHello parser is bounds-checked and returns `None` rather than panicking,
      but there is not a single unit test. Fixture-based tests over recorded `.bin` hellos would be
      cheap and worth it.

### `fpsync.py`

- [ ] **`capture` was never actually run** — no browser exists in the environment it was written in.
      The no-browser path is verified; the happy path is **not**. This is the first thing to test.
- [ ] **Chromium-family only.** Firefox has no equivalent headless-CDP capture path here.
- [ ] **No Safari version source.** Apple publishes no machine-readable feed; tracked by hand.
- [ ] **Regex-based source parsing.** `impit_profiles()` and `wreq_util_profiles()` scrape version
      numbers with regexes over Rust source. That breaks the moment upstream renames anything. It is
      deliberately dumb so it has no dependencies, but it is fragile.
- [ ] **Cannot read `koon`'s profiles** — koon is not published to crates.io, so the tarball route
      does not work; it would need a git checkout.
- [ ] **Does not generate anything.** It detects drift and captures ground truth but will not *write*
      a new profile. The obvious next step is emitting a `Http2Fingerprint`/`TlsFingerprint` stub from
      a `capture` run, turning "your profile is stale" into "here is the replacement".
- [ ] **No caching or rate-limit handling** on the vendor APIs.

### The research itself

See [`RESEARCH.md` §15](RESEARCH.md#15-what-to-double-check). The two highest-value follow-ups:
**run `fpsync capture` on a machine with Chrome**, and **run the static musl binary against a real
HTTPS origin**.

## Licence — do whatever you want, no attribution

Everything in this repository — the research prose, the tools, the probes, the fixtures — is released
into the **public domain** under [The Unlicense](LICENSE).

**You may copy, modify, publish, use, compile, sell, or distribute any of it, in whole or in part,
for any purpose, commercial or otherwise, with no attribution, no credit, no notice, and no
permission required.** Paste it into your codebase, rewrite it, ship it, sell it, claim it as your
own — all explicitly fine.

If your organisation's policy is unhappy with public-domain dedications (some are), the same content
is **alternatively available under [MIT No Attribution](LICENSE-MIT-0)**, at your option. MIT-0 is
OSI-approved and also requires no attribution.

`SPDX-License-Identifier: Unlicense OR MIT-0`

**Two scope notes:**

1. These licences cover **this repository's own content**. They say nothing about the nine surveyed
   projects, which carry their own licences (Apache-2.0, MIT, AGPL-3.0, PolyForm Noncommercial) —
   `RESEARCH.md` records each one, and the AGPL and PolyForm entries are flagged as disqualifying.
   The probe manifests reference third-party crates that remain under their own terms.
2. Factual observations about third-party software — version numbers, measured build sizes, captured
   fingerprints — are not copyrightable in the first place. Use them freely regardless.

**No warranty.** This is draft research that is known to contain errors. It is provided as-is.
