# Setup Poly GitHub Action ⚡

> Set up your GitHub Actions workflow with the **Poly Universal Polyglot Package & Dependency Orchestrator** for Node.js, Python, Rust, and Go.

[![CI](https://github.com/RitualDev-Lab/setup-poly/actions/workflows/ci.yml/badge.svg)](https://github.com/RitualDev-Lab/setup-poly/actions)
[![npm version](https://img.shields.io/npm/v/@ritualdev-lab/poly.svg?color=blue)](https://www.npmjs.com/package/@ritualdev-lab/poly)

### Zero-Friction 30-Second Action Snippet

```yaml
- uses: RitualDev-Lab/setup-poly@v1
```

<p align="center">
  <img src="assets/demo.gif" alt="Setup Poly GitHub Action Demo" width="820" />
</p>

> 7-second terminal demo (see [`assets/demo.tape`](assets/demo.tape)): Installing native Poly binary + deterministic `poly.lock` cache restore on CI runners.

### Hard Benchmarks: Before vs After

| CI Workflow Step | Manual `setup-node` + `uv` + `cargo` | With `setup-poly` | Improvement |
| :--- | :---: | :---: | :---: |
| **Toolchain & lock setup** | Separate actions & cache keys | **Single native binary + composite `poly.lock` cache** | **Zero Node.js prerequisite** |
| **Drift & CVE gate** | Ad-hoc ecosystem scripts | **`poly install --frozen && poly audit`** | **Cross-ecosystem CI gate** |
| **OS runner parity** | Different scripts per OS | **Linux, macOS, Windows uniform UX** | **1 standardized step** |


---

## Features

- ⚡ **Zero-Friction Setup**: Installs `@ritualdev-lab/poly` when npm is available, or the standalone binary otherwise.
- 📦 **Optional cache restore**: Restores Poly's local cache when a `poly.lock` exists. Cache failures warn and continue by default; set `cache-fail-on-error: 'true'` to make them fatal.
- 🛡️ **Zero-Drift & Live Firewall**: Run `poly install --frozen`, `poly lock --verify`, `poly audit --fail-on high`, or live supply-chain quarantine checks directly in CI.

---

## Usage

### Basic Usage

```yaml
steps:
  - name: Checkout repository
    uses: actions/checkout@v4

  - uses: RitualDev-Lab/setup-poly@v1
    with:
      version: 'latest'
      cache: 'true'
      cache-dependency-path: 'poly.lock'
      cache-fail-on-error: 'false'

  - name: Install & synchronize polyglot dependencies
    run: poly install --frozen

  - name: Verify the composite lock
    run: poly lock --verify

  - name: Audit cross-stack vulnerabilities and save SARIF
    run: poly audit --fail-on high --format sarif --output poly-security.sarif
```

### Run from a subdirectory

The optional `working-directory` input (default `.`) scopes the cache lookup and command's working directory. Cache restore is best-effort by default. Use `cache-fail-on-error: 'true'` only if restoring the cache is required for your workflow.

### Specifying Version & Disabling Cache

```yaml
- name: Set up Poly (v0.1.0 without cache)
  uses: RitualDev-Lab/setup-poly@v1
  with:
    version: '0.1.0'
    cache: 'false'
```

---

## Action Inputs

| Input | Description | Required | Default |
|---|---|---|---|
| `version` | Version of `@ritualdev-lab/poly` to install | No | `latest` |
| `cache` | Automatically restore dependency cache based on `poly.lock` | No | `true` |
| `cache-dependency-path` | Path to composite lockfile, relative to `working-directory` | No | `poly.lock` |
| `cache-fail-on-error` | Fail if optional cache restore fails | No | `false` |
| `working-directory` | Workspace path relative to `$GITHUB_WORKSPACE` | No | `.` |

## Action Outputs

| Output | Description |
|---|---|
| `poly-version` | Installed `poly` CLI version |

---

## License

MIT © [RitualDev Lab](https://ritualdev.in)

---

---

## 💖 Sponsor & Support

If you find this project valuable, consider supporting our open-source development:

[![Sponsor on Dodo Payments](https://img.shields.io/badge/Sponsor_via_Dodo-Payments-8b5cf6?style=for-the-badge&logo=shield&logoColor=white)](https://checkout.dodopayments.com/buy/pdt_0NpjONGugY5QkrFDUaPva)
[![Interactive Donation Portal](https://img.shields.io/badge/Donation_Portal-Cards%20%7C%20UPI%20%7C%20Apple%20Pay-ff5964?style=for-the-badge&logo=heart&logoColor=white)](https://ritualdev.in/donate)
[![GitHub Sponsors](https://img.shields.io/badge/GitHub_Sponsors-RitualDev--Lab-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/RitualDev-Lab)

- [**⚡ 1-Click Dodo Payments Checkout**](https://checkout.dodopayments.com/buy/pdt_0NpjONGugY5QkrFDUaPva)
- [**🎁 Interactive Donation Portal**](https://ritualdev.in/donate)
- [**❤️ GitHub Sponsors**](https://github.com/sponsors/RitualDev-Lab)

---

## 🛡️ Community & Governance
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Contributing Guidelines](CONTRIBUTING.md)
- [Security Policy](SECURITY.md)
- [Accessibility Statement](ACCESSIBILITY.md)
- [License](LICENSE)
