# chinmay-dhok/.github

Central public repository hosting reusable, **zero-telemetry** GitHub Actions security & quality workflows for all `chinmay-dhok` public and private repositories.

## Reusable Workflow: `security-baseline.yml`

```yaml
name: Security Baseline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 3 * * 1'
  workflow_dispatch:

permissions:
  contents: read
  pull-requests: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  baseline:
    uses: chinmay-dhok/.github/.github/workflows/security-baseline.yml@main
    with:
      run_trivy: true
      run_gitleaks: true
      run_web_hygiene: false
      run_playwright_smoke: false
```

## Scanner & CLI Telemetry Disabled by Default

Every job in `security-baseline.yml` sets these environment variables:

| Env Var | Value | Purpose |
| :--- | :--- | :--- |
| `DO_NOT_TRACK` | `"1"` | Standard CLI opt-out across developer tools |
| `TRIVY_DISABLE_TELEMETRY` | `"true"` | Disables anonymous Trivy usage telemetry |
| `TRIVY_SKIP_VERSION_CHECK` | `"true"` | Stops Trivy outbound version-check calls |
| `GITLEAKS_ENABLE_COMMENTS` | `"false"` | Prevents automated PR comment posts (least-privilege `pull-requests: read`); Gitleaks itself has zero built-in telemetry |
| `NPM_CONFIG_FUND` | `"false"` | Disables npm funding checks |
| `NPM_CONFIG_AUDIT` | `"false"` | Avoids redundant npm audit pings (Trivy covers vulns) |
| `NPM_CONFIG_UPDATE_NOTIFIER` | `"false"` | Disables npm update-check pings |
| `WRANGLER_SEND_METRICS` | `"false"` | Disables Cloudflare Wrangler telemetry |
| `PLAYWRIGHT_SKIP_BROWSER_GC` | `"1"` | Keeps ephemeral CI browser cache predictable |
