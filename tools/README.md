# Tools

Small Python utilities. Stdlib-first — anything I can write without a dependency,
I do, because a security tool that drags in a supply chain is an awkward thing to
present.

| Tool | Status | Purpose |
|---|---|---|
| `header-check/` | planned | Fetch a domain list, assert expected security headers, fail on drift. |
| `dep-drift/` | planned | Combine `pip-audit` and `npm audit` into one report. OWASP A03. |
