# SnapChat Explorer — Security Research

## Project status

Under security review. Not affiliated with Snap Inc.

## Security notice

The previous landing page contained obfuscated JavaScript and an external redirect. Do not execute unverified downloads referenced in historical versions.

## Current functionality

- Static information page
- Source code available for inspection
- GitHub workflow available for auditing

No verified Snapchat account unlocking, private data access, or software download is provided.

Only test systems you own or have explicit permission to assess.

## Offline source scanner

Open [`scanner/index.html`](scanner/index.html) locally in a browser. No installation, Python backend, credentials, or network service is needed.

1. Clone or download this repository from GitHub.
2. Open `scanner/index.html` from the extracted folder.
3. Paste authorized HTML/JavaScript or choose a local source file (up to 2 MiB).
4. Select **Analyze source**. Review the rule matches and first matching line for each rule.
5. Select **Save JSON report** to export findings, or **Run self-tests** to check the eight built-in examples.

The scanner never executes submitted source. Its pattern-based results may contain false positives and miss threats; a clean result does not establish safety. It does not connect to Snapchat or access accounts.
