# znexus-scanner

Isolated, ephemeral malware and supply-chain scanner for [ZNexus](https://nexus.zenithlang.dev) packages.

Every uploaded package artifact is quarantined and scanned inside a fresh throwaway GitHub Actions VM (zero access to ZNexus servers or Postgres) using:
- **SHA-256 integrity verification**
- **ClamAV** antivirus scanning on all source files, assets, and native binaries
- **Static heuristic checks** on `z-package.json` hooks and sources (blocking pipe-to-shell, credential harvesting, etc.)
