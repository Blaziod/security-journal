# QR code phishing: I trusted the wrong email

**Date:** 2026-12-31
**Source:** TryHackMe, "Data Trail" lab

## What happened

I was working through evidence emails from a senior analyst. The last one asked
me to scan a QR code. I scanned it without suspecting anything. The email was
from the attacker, who then took control of most of the devices in the office.

## Why it worked on me

- The sender looked like someone I already trusted.
- The four emails before it were real, so I had stopped checking.
- A QR code hides its link, so there was nothing obvious to question.

## What I'd do next time

Confirm with the senior analyst another way, such as a call, before scanning a QR
code or acting on an email that could give an outsider access.

## How a SOC analyst would use this

- Check the sender's real address and the email headers.
- Decode the QR code safely and check the link without visiting it.
- Find out who else received the email and who scanned it.
- Isolate affected devices, including smart devices on the network.

## Something I noticed

The log search in the lab didn't match the answer it gave: the time searched for
belonged to a different connection. In a real case I'd question that before
naming a suspect.
