# Unprotected admin functionality

**Date:** 2026-09-07
**Class:** Broken access control
**OWASP:** A01:2025
**Difficulty:** Apprentice

## What the app got wrong

The admin panel had no authorisation check on it. Access was controlled only by
the URL being hard to guess — and then that URL was published in `robots.txt`.
Two separate failures: relying on secrecy of a path as an access control, and
then leaking the secret.

## How I found it

<!-- Fill in what you actually did. If robots.txt was the route, say what made
you check it — that instinct is the transferable part, not the answer. -->

## The real fix

The check belongs on the request handler, server-side, evaluated per request:
does *this* authenticated principal hold the admin role? An unguessable path is
not a control, and neither is hiding the link in the UI — the endpoint is
reachable regardless of what the front-end renders.

Worth noting `robots.txt` did not cause this. It exposed it. Removing the entry
would hide the panel again while leaving it just as unprotected, which is the
tempting wrong fix.

## Where I've seen this

<!-- MyIdento's org-invite redirect is the same class — authorisation decided
somewhere other than the handler that does the work. Write down how the two
differ as well as how they match; the differences are what make it your story
rather than a textbook recital. -->

## Open question

<!-- e.g. how would I detect this class in CI rather than by hand? Does Semgrep
have a rule shape for "route with no authz decorator"? -->
