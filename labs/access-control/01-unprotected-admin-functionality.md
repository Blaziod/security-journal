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

I found the admin url by exposing the robots.txt via the route. I checked robots.txt because it usually contains the routes most people do not want web crawlers and llm bots from crawling.

## The real fix

The check belongs on the request handler, server-side, evaluated per request:
does *this* authenticated principal hold the admin role? An unguessable path is
not a control, and neither is hiding the link in the UI, the endpoint is
reachable regardless of what the front-end renders.

Worth noting `robots.txt` did not cause this. It exposed it. Removing the entry
would hide the panel again while leaving it just as unprotected, which is the
tempting wrong fix.

## Where I've seen this

So earlier in august I had an issue with my product MyIdento where the authorization with clerk was hosted on a subdomain that was not serving anything and caused some users to experience some errors. Now this is not the same exact thing as leaving an admin route unprotected, this was just a configuration issue that made authorization to be decided somewhere else instead of how the handler should work, which is also where the two issues has some similarities.

## Open question

my open question is, in an actual enterprise with working systems and rules implemented, how would I have discovered this? I guess I will learn as I progress.
