# chinmay-dhok/.github

Central public repository hosting composable, **zero-telemetry**, **zero-skipped** GitHub Actions workflows for all `chinmay-dhok` public and private repositories.

## Composable Workflows

| Workflow | Purpose | Jobs (all run — 0 skipped) |
| :--- | :--- | :--- |
| `security-scan.yml` | Full security baseline for every repo (works on private repos too) | **Semgrep SAST** (`p/owasp-top-ten`, `p/javascript`, `p/python`), **Trivy** (`vuln,secret,misconfig`), **Gitleaks** (history), **Workflow Audit** (SHA-pins & least-privilege `permissions:`) |
| `web-hygiene.yml` | Static frontend quality & strict CSP | `node --check` on all JS/MJS, HTML strict CSP (`<script>`, `on*=`, `style=`, external `<img>`, `noopener`), optional `.innerHTML` & CSS `transition: all` |
| `playwright-smoke.yml` | Real headless Chromium E2E test | Installs Playwright Chromium cleanly and executes `tests/e2e/smoke.mjs` |

### Example Usage

```yaml
jobs:
  security:
    uses: chinmay-dhok/.github/.github/workflows/security-scan.yml@main
    with:
      trivy_skip_dirs: ".git,archived"

  hygiene:
    uses: chinmay-dhok/.github/.github/workflows/web-hygiene.yml@main
    with:
      check_innerhtml: true

  e2e:
    uses: chinmay-dhok/.github/.github/workflows/playwright-smoke.yml@main
```

## Scanner & CLI Telemetry Disabled by Default

| Env Var | Value | Purpose |
| :--- | :--- | :--- |
| `DO_NOT_TRACK` | `"1"` | Standard CLI opt-out |
| `SEMGREP_SEND_METRICS` / `SEMGREP_METRICS` | `"off"` / `"0"` | Disables Semgrep usage telemetry (`--metrics=off` also passed) |
| `TRIVY_DISABLE_TELEMETRY` | `"true"` | Disables anonymous Trivy usage telemetry |
| `TRIVY_SKIP_VERSION_CHECK` | `"true"` | Stops Trivy outbound version-check calls |
| `PIP_DISABLE_PIP_VERSION_CHECK` | `"1"` | Stops pip update-check pings |
| `GITLEAKS_ENABLE_COMMENTS` | `"false"` | Disables automated PR comments (Gitleaks itself has zero telemetry) |
| `NPM_CONFIG_FUND` / `NPM_CONFIG_AUDIT` / `NPM_CONFIG_UPDATE_NOTIFIER` | `"false"` | Stops npm outbound pings |
| `WRANGLER_SEND_METRICS` | `"false"` | Disables Cloudflare Wrangler telemetry |
| `PLAYWRIGHT_SKIP_BROWSER_GC` | `"1"` | Keeps ephemeral CI browser cache predictable |
