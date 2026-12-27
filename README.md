<sub>A GitHub-native portfolio of public projects and selected private work.</sub>

## Featured Projects

This section is for larger, flagship, or especially representative work.

<table>
<tr>
<td width="38%">
<a href="projects/biometrics-dashboard.md">
<img src="assets/biometrics-dashboard/health-multi.webp" alt="Biometrics Dashboard showing multiple lab trend panels">
</a>
</td>
<td>

### Biometrics Dashboard

![Private](https://img.shields.io/badge/Private-&nbsp;-lightgrey)
![MVP](https://img.shields.io/badge/MVP-&nbsp;-blue)

Private case study. A single-user dashboard that uses AI-assisted parsing to turn lab PDFs into structured biometric trend data through an authenticated upload, review, and import workflow.

It combines a plain PHP/JavaScript interface, MySQL persistence, TOTP-backed access control, and a Python extraction pipeline that uses PDF text/table extraction, OCR fallbacks, and configurable LLM parsing.

**Links:** [Case study](projects/biometrics-dashboard.md)

</td>
</tr>
</table>

## Recent Work

<table>
<tr>
<td width="38%">
<a href="projects/legal-policies.md">
<img src="assets/legal-policies/policy-diff.webp" alt="Policy reader showing a deleted sentence and its replacement inline">
</a>
</td>
<td>

### Legal Policy Management System

![Private](https://img.shields.io/badge/Private-&nbsp;-lightgrey)
![MVP](https://img.shields.io/badge/Stable-&nbsp;-green)

Policy Management System which centralizes term and policy clauses which can be shared between web assets and provides the ability for site-specific clauses. Managed through a series of python scripts installed as `policyctl`.

As a user-convenience currently maintains `git` diffs and stylizes them, as well as, a soft-alert present when there are unread or modified clauses.

[Case study](projects/legal-policies.md)

</td>
</tr>
</table>

## Project Index

| Project | Visibility | Status | Summary | Links |
| --- | --- | --- | --- | --- |
| Biometrics Dashboard | ![Private](https://img.shields.io/badge/Private-&nbsp;-lightgrey) | ![MVP](https://img.shields.io/badge/MVP-&nbsp;-blue) | Authenticated lab-PDF parser and biomarker trend dashboard. | [Case study](projects/biometrics-dashboard.md) |
| Legal Policy Management System | ![Private](https://img.shields.io/badge/Private-&nbsp;-lightgrey) | ![MVP](https://img.shields.io/badge/Stable-&nbsp;-green) | Centralized management of policy and term clauses to share between sites. | [Case study](projects/legal-policies.md) |
| Utility Server | ![Private](https://img.shields.io/badge/Private-&nbsp;-lightgrey) | ![Stable](https://img.shields.io/badge/Stable-&nbsp;-green) | FastAPI service and admin UI for TOTP, tokens, domains, and rate limiting. | [Case study](projects/utility-server.md) |
