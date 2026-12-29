# SBOMPack Action Live Demo

[![SBOMPack Checked](https://img.shields.io/badge/SBOMPack-Compliance_Checked-0D9488?style=flat-square)](https://sbompack.com/?utm_source=github-action&utm_medium=readme-badge&utm_campaign=sbompack-action)
[![SBOMPack Compliance Check](https://github.com/sbompack/sbompack-action-demo/actions/workflows/sbompack.yml/badge.svg)](https://github.com/sbompack/sbompack-action-demo/actions/workflows/sbompack.yml)

Minimal demonstration repository verifying [`sbompack/sbompack-action@v1`](https://github.com/sbompack/sbompack-action) end-to-end on real GitHub Pull Requests:

- **Shallow-clone PR dependency diff** (`actions/checkout@v4` with default `fetch-depth: 1`)
- **Zero lockfile upload** (local-first parsing + public OSV / CISA KEV / deps.dev lookup)
- **Sticky PR comment upsert** with in-place updates on subsequent commits
- **OpenVEX `devDependencies` auto-mute** separating test-only CVEs from production risk
- **Graceful `contents: read` fallback** to Job Step Summary when `pull-requests: write` is not granted

See the open pull request in this repository for a live example of an automated SBOMPack PR comment flagging newly introduced CVEs and Strong Copyleft (GPL/AGPL) exposure.

Need a buyer-ready EU CRA, SOC2, or Japanese vendor compliance bundle? Export a signed 5-in-1 ZIP (Executive PDF + 5-Sheet Legal Excel + CycloneDX 1.6 + SPDX 2.3 + OpenVEX) at [sbompack.com](https://sbompack.com/?utm_source=github-action&utm_medium=demo-readme&utm_campaign=sbompack-action).
