# T-244 probes

Reproduction artifacts for the findings in [`../RESEARCH.md`](../RESEARCH.md).

| Path | What it is |
|---|---|
| `ja3.py` | Raw-socket ClientHello capture → JA3 + JA4 + extension order + curves. No TLS termination; run it, point a client at it, read the fingerprint. |
| `probes/t-impit/` | `impit` probe — fetch a page, extract every `.torrent` href / `magnet:` URI + anchor text. Note the mandatory `[patch.crates-io]` block. |
| `probes/t-wreq/` | `wreq` probe, same job. Builds on glibc; fails `--target x86_64-unknown-linux-musl`. |
| `fixture-page.html` | Test page: one `.torrent` link, one magnet link, one unrelated link, one off-host `.torrent`. |

## Run

```bash
rustup target add x86_64-unknown-linux-musl && apt-get install -y musl-tools

# impit — static build (succeeds)
cd probes/t-impit
RUSTFLAGS='--cfg reqwest_unstable' cargo build --release --target x86_64-unknown-linux-musl
file target/x86_64-unknown-linux-musl/release/t-impit     # → static-pie linked

# wreq — static build (fails: needs x86_64-linux-musl-g++)
cd ../t-wreq && cargo build --release --target x86_64-unknown-linux-musl

# fingerprint comparison
python3 ../../ja3.py 8443 &
NO_PROXY=127.0.0.1 ./target/.../t-impit https://127.0.0.1:8443/
curl -sk --noproxy '*' https://127.0.0.1:8443/
```

`impit` requires `RUSTFLAGS='--cfg reqwest_unstable'`; `wreq` requires rustc ≥ 1.98.
