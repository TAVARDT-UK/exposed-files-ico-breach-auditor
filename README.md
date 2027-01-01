<p align="center">
  <a href="https://ag.tavardt.com/uk/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# Exposed Files & UK GDPR Art. 33 & ICO Auditor

[![CI](https://github.com/TAVARDT-UK/exposed-files-ico-breach-auditor/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-UK/exposed-files-ico-breach-auditor/actions/workflows/ci.yml)
[![TAVARDT Web Diagnostics](https://img.shields.io/badge/TAVARDT-Web%20Diagnostics-1e00ff.svg)](https://tools.tavardt.com/uk/exposed-files-scanner/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

UK GDPR Article 33 (72-hour personal data breach notification to the ICO) and NCSC attack-surface hygiene for UK web applications.

***

## 1. Critical Routes & Soft-404 False-Positive Filtering

Unlike naive scanners that only check HTTP 200, this auditor validates content signatures (`.env`, `.git/HEAD`, `.sql`, `.json`, `.aws/credentials`) and discards HTML soft-404 pages.

***

## 2. Quick Start (Zero-Dependency CLI)

```bash
python scanner.py https://your-site.co.uk
python scanner.py https://your-site.co.uk --markdown --strict
```

```text
============================================================================
  TAVARDT: Exposed Files & UK GDPR Art. 33 & ICO Auditor
============================================================================
  Target: https://your-site.co.uk
  Score:  [####################] 100/100 (Grade A+)
  Status: SECURE (>= 80)
============================================================================
```

***

## 3. GitHub Actions Automation (CI/CD)

```yaml
name: Exposed Files Audit
on: [push, pull_request]

jobs:
  exposed-files:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-UK/exposed-files-ico-breach-auditor@v1
        with:
          target: https://your-site.co.uk
          strict: "true"
          format: "markdown"
```

***

## 4. Automated Tests

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

***

## 5. Frequently Asked Questions (Legal & Technical FAQ)

### 1. How does this support UK GDPR Article 33 and ICO breach prevention?

Publicly accessible `.sql` dumps, `.env` files, or `.git` repositories can constitute a notifiable personal data breach under UK GDPR Article 33 (72-hour ICO deadline). Automated checks catch misconfigurations before attackers do.

### 2. How are HTML soft-404 false positives filtered out?

The auditor verifies genuine file signatures rather than relying solely on HTTP 200 status codes, discarding HTML catch-all responses.

### 3. What immediate steps are required if an exposure is found?

Block dotfile access at NGINX/Apache/WAF level, purge exposed backups from webroots, and rotate all compromised secrets.

### 4. Can we block UK deployments if any sensitive file is exposed?

Yes. Enable `strict: "true"` in the GitHub Action or pass `--strict` on the CLI.

### 5. Does the tool perform intrusive scanning?

No. It only executes 12 read-only HTTP GET checks on standard misconfiguration routes.

***

## Useful Links

* **Free Web Scanner:** https://tools.tavardt.com/uk/exposed-files-scanner/
* **Corporate Portal:** https://ag.tavardt.com/uk/
* **Technical Contact:** https://ag.tavardt.com/uk/contact/

***

## Licence

Distributed under the MIT Licence. See [LICENSE](LICENSE).

© 2027 TAVARDT. All rights reserved.
