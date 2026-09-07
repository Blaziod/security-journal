# Security journal

Working notes from moving into application security and GRC, kept as I go rather
than written up afterwards. Started September 2026.

I build and run [MyIdento](https://myidento.com), a multi-tenant identity
platform, so most of what's here gets tested against a system I actually operate.
Findings about that product are kept in a private repository — this one covers
public training targets, framework study, and tooling.

## What's in here

| | |
|---|---|
| [`labs/`](labs/) | Web Security Academy labs. One entry each: vulnerability class, how I found it, the real fix, and where I've hit the same class in production. |
| [`notes/`](notes/) | Framework study — OWASP, ISO 27001, SOC 2, Essential Eight. |
| [`tools/`](tools/) | Small Python utilities. Security header checking, dependency drift monitoring. |

## Why the commit history matters more than the prose

Entries are committed the day the work happens. The dates are the point — this is
a record of sustained practice, not a document assembled the week before
applications. If the history shows a gap, the gap was real.

## Current focus

Access control and authentication, working toward the OWASP Top 10:2025 — where
**A03 Software Supply Chain Failures** is newly added and **SSRF has folded into
Broken Access Control**.
