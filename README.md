# CE-Net Wrap Studio (`ce-wrap-studio`)

> **Wrap any open-source app, repository, or loopback HTTP service into a signed `ce://` `.cell/` capability in 1 command — deploy across all CE-Net Browser devices and list on `ce://market`.**

## What Is Included

- **`bin/ce-wrap-cap`** — 1-command CLI that validates a slug, runs a fail-closed 10-family secret and loopback-leak scanner, generates `.cell/` (`dna.json`, `policy.json`, `manifest.sha256.json`, `market-listing.json`) + `/.well-known/ce-capability.json` (`TRANA-CAP-CONTENT-1.0`) + `/api/trana/catalog`, deploys privately via `ce-scale-deploy`, and stages listings for the single shared **`ce://market`** commerce backend.
- **Reference Wrapped Capabilities (`apps/`):**
  - `apps/wrap` — Interactive Wrap Studio (`ce://wrap`)
  - `apps/t3-code` — Wrapped T3 Code capability (`ce://t3-code`)
  - `apps/canvas-oss` — Wrapped open-source canvas (`ce://canvas-oss`)
  - `apps/docs-oss` — Wrapped open-source documentation hub (`ce://docs-oss`)

## Security Guarantees (Fail-Closed by Design)

- **CE-SCOPE-20 Default-Deny:** Explicit capability policy manifests and SHA-256 content digests per wrapped app.
- **10-Family Secret & Loopback Leak Scanner:** Blocks API keys, PEM private keys, tokens, forbidden path segments (`.ssh`, `.aws`, `.gnupg`, `.kube`), and loopback proxy URLs before packaging.
- **4 Hardware Personal-Signature Passkey Locks:** `Pay`, `SignLegal`, `PermanentDelete`, and `ExternalSend` are strictly routed to `ce://approve`.
- **Single Shared Commerce Backend:** Every generated listing wires directly into **`ce://market`** (`cell:ce.market@2.0.0`).

## Quick Start

```bash
./bin/ce-wrap-cap --help
```

## License

Dual-licensed under **MIT OR Apache-2.0**. See [`LICENSE`](LICENSE).
