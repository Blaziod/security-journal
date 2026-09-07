# OWASP Top 10:2025

Announced November 2025, finalised January 2026. Built from 175,000+ CVEs and
248 CWEs mapped across the ten categories, plus practitioner survey data.

## What changed from 2021

| Change | Detail |
|---|---|
| **New: A03 Software Supply Chain Failures** | Compromise in building, distributing or updating software. Broader than the old "Vulnerable and Outdated Components". |
| **New: A10 Mishandling of Exceptional Conditions** | Error and exception handling that produces unpredictable or insecure behaviour. |
| **SSRF absorbed** | No longer standalone — folded into Broken Access Control. |
| Four re-rankings, three renames | — |

## Why A03 matters to me specifically

My stack is split — Python/Flask backend, JavaScript frontend — so supply chain
risk arrives through two package ecosystems with different failure modes. The
dependency drift monitor in `tools/` exists because of this category.

`pip-audit` covers one half, `npm audit` the other, and neither knows about the
other. One combined report is the minimum useful thing.

## To do

- [ ] Read the full A01 Broken Access Control page — the category the access
      control labs sit under
- [ ] Read A03 properly and map it to what the dependency monitor should check
- [ ] Work out what A10 looks like in Flask specifically
