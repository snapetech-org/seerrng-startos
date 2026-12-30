# SeerrNG on StartOS

[User instructions](instructions.md) · [Build and verify](#build-and-verify) · [Update procedure](UPDATING.md) · [Backup definition](startos/backups.ts) · [Checks](#security-scanning)

Open the Web UI and connect one media server. Check library visibility with a household account, then configure request destinations and test one request before enabling automatic approvals.

## Package and storage

This wrapper packages [SeerrNG](https://github.com/snapetech-org/seerrng) using
`docker.io/snapetech/seerrng:v3.27.1` for x86_64 and aarch64 StartOS systems.
It persists the application database and settings at `/app/config` and serves
the web UI on port 5055.

## Build and verify

Use the Start9 SDK and Docker in a packaging workspace.

```sh
npm ci
npm run check
npm run build
make
start-sdk verify s9pk seerrng.s9pk
```

The package must be sideload-tested on StartOS before marketplace submission.
Start9's current submission path is the wrapper-repo link plus package details
sent to `submissions@start9labs.com`.

Upstream: <https://github.com/snapetech-org/seerrng>

The wrapper uses StartOS SDK 4.0.0 and its dependency builder API. Regenerate the lockfile from a clean dependency tree when upgrading the SDK to avoid retaining obsolete bundled tooling.

## Security scanning

Run scripts/security-scan-local.sh for local Semgrep Community Edition and applicable Trivy scans. GitHub Actions Semgrep and Trivy scans run only on private ephemeral JIT runners. CodeQL is allowed. See [the scanning guide](docs/security-scanning.md) for offline setup and updates. Run scripts/install-security-hooks.sh once to enable the staged Semgrep pre-commit hook.
