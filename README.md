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
![MVP](https://img.shields.io/badge/MVP-&nbsp;-blue)

I maintain shared clauses in one place. Each website gets its own Terms of Service and Privacy Policy, and I decide when to publish each update.

A Python compiler turns Markdown and YAML into static pages. Open a policy with a red dot to see what changed, then use the arrows to jump between edits.

[Case study](projects/legal-policies.md)

</td>
</tr>
<tr>
<td width="38%">
<a href="projects/utility-server.md">
<img src="assets/utility-server/admin-console.webp" alt="Utility Server admin console showing domain, TOTP, and rate-limit management">
</a>
</td>
<td>

### Utility Server

![Private](https://img.shields.io/badge/Private-&nbsp;-lightgrey)
![Stable](https://img.shields.io/badge/Stable-&nbsp;-green)

I kept needing the same login and rate-limit controls across several websites. Utility Server handles one-time codes, tokens and rate limits through a shared FastAPI service.

A PHP console lets me manage each domain’s settings and check connectivity.

[Case study](projects/utility-server.md)

</td>
</tr>
</table>

## Project Index

| Project | Visibility | Status | Summary | Links |
| --- | --- | --- | --- | --- |
| Biometrics Dashboard | ![Private](https://img.shields.io/badge/Private-&nbsp;-lightgrey) | ![MVP](https://img.shields.io/badge/MVP-&nbsp;-blue) | Authenticated lab-PDF parser and biomarker trend dashboard. | [Case study](projects/biometrics-dashboard.md) |
| Legal Policy Management System | ![Private](https://img.shields.io/badge/Private-&nbsp;-lightgrey) | ![MVP](https://img.shields.io/badge/MVP-&nbsp;-blue) | Shared clauses, independent releases and inline policy comparisons. | [Case study](projects/legal-policies.md) |
| Utility Server | ![Private](https://img.shields.io/badge/Private-&nbsp;-lightgrey) | ![Stable](https://img.shields.io/badge/Stable-&nbsp;-green) | FastAPI service and admin UI for TOTP, tokens, domains, and rate limiting. | [Case study](projects/utility-server.md) |
