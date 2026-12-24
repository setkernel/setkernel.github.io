# AGENTS.md

What anyone, person or coding agent, needs to know to work in **this** repository.
`CLAUDE.md` only points here. Org-wide rules (tracking work on the board, when to stop and ask,
secrets, branches and commits, the end-of-run report) come from setkernel's central agent setup
(https://github.com/setkernel/hq/blob/main/docs/repo-standard.md); don't repeat them here.

## What this repo is
The GitHub Pages site at https://setkernel.github.io/: one static page that lets people download
the Set Kernel Root CA certificate (`SetKernel.pem`) and links back to https://setkernel.com.

## Commands
```sh
# install:  none (no package manager, no dependencies)
# dev:      python3 -m http.server 8000   # then open http://localhost:8000
# test:     none
# lint:     none
# build:    none (GitHub Pages builds it)
```
CI: `.github/workflows/guard.yml` runs on every pull request to `master`. It fails when a tracked
file holds a private key block or is a `*.key`, `*.p12` or `*.pfx` file, and when `SetKernel.pem` is
not exactly one certificate whose SHA-256 fingerprint matches the one pinned in the workflow. To run
the certificate part by hand:
`openssl x509 -in SetKernel.pem -noout -subject -enddate -fingerprint -sha256`.

## Deploy
GitHub Pages, legacy build from the root of `master`: every push to `master` publishes the site.
No deploy workflow and no secrets, so nothing in Infisical.

## Layout
- `index.html`: the whole site.
- `style.css`: the only stylesheet; sets the self-hosted Noto Sans with a `sans-serif` fallback.
- `fonts/`: the subset `woff2` with its `OFL.txt` and `PROVENANCE.txt`. Fonts follow the org rule
  (Google Fonts, self-hosted, licence beside every font file, no font CDN, no named system font).
- `SetKernel.pem`: the Set Kernel Root CA certificate (public, PEM; expires 2037-01-18).
- `.github/`: CODEOWNERS, the agent issue template and the `guard` workflow.

## Traps and don't-touch
- `SetKernel.pem` is what people install as a trusted root. Don't replace or re-encode it without
  Raghav; a changed file silently changes what everyone trusts. The `guard` check fails on a new
  fingerprint: replacing the CA means changing `PINNED_SHA256` in `.github/workflows/guard.yml` in the
  same PR, with Raghav's approval. Never commit the CA's private key; `guard` fails on one, but a key
  pushed to any branch is already exposed, so review is still the first defence.
- Everything at the root of `master` is published, including `README.md`, `AGENTS.md` and
  `CLAUDE.md`. Don't add anything that shouldn't be public.
