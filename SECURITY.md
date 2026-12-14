# Security Policy

## Supported Versions

Only the latest state (`HEAD`) of the default branch (`main`) is maintained. Older commits or archived backup snapshots are not maintained.

## Reporting a Vulnerability or Safety Issue

Please **do not** open a public issue for security vulnerabilities or sensitive disclosures.

Report privately via GitHub: **Security → Report a vulnerability** (Private Vulnerability Reporting) on this repository. Include:

- Affected project directory / commit
- Description of the issue and steps to reproduce
- Impact assessment

You can expect an initial acknowledgement within 7 days.

## Hardware & Repository Safety Notes

- **Electrical & Hardware Safety**: Switching DC-DC converters (buck and boost topologies) can generate elevated voltages, high switching currents, or thermal hazards if miswired, misconfigured, or assembled with unverified parts. Always run KiCad **ERC** (Electrical Rules Check) and **DRC** (Design Rules Check), verify IC pinouts against official manufacturer datasheets, and test boards initially with a current-limited bench power supply before deploying.
- **No Secrets in KiCad Files**: Never commit credentials, private keys, or `.env` files. KiCad project-local preference files (`*.kicad_prl`) contain workspace fields for repository credentials and SSH keys and must remain excluded via `.gitignore`.
