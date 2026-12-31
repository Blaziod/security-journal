# Content log

A short entry per study day, newest first. It feeds the videos and posts I make
about moving from software development into blue team security.

**Rules:** only what really happened. No flags, no room answers, no client or
private details.

---

## 2026-12-31: First day, and I got phished

**What I did**

- Chose my direction: blue team, aiming for a SOC analyst role
- Built a virtual PC in TryHackMe's Cold Boot lab
- Worked an evidence case in the Data Trail lab
- Finished Linux Fundamentals Part 2

**What went wrong**

- I scanned a QR code from an email that looked like it came from my senior
  analyst. It was the attacker, and I didn't suspect a thing.
- My virtual PC refused to boot because I fitted the wrong drive.
- I tried to tell hidden files from hidden folders by their colour.

**What I learned**

- Confirm unexpected requests another way before acting on them.
- Memory loses its evidence when the power goes, so don't rush to switch off a
  compromised machine.
- In `ls -la`, the first character tells you what an item is: `d` for a folder,
  `-` for a file.

**Content angles**

- "I got hacked in a training lab today, and I didn't suspect a thing"
- "Why you shouldn't switch off a hacked computer straight away"
- "The Linux permissions mistake I made as a developer"
- "Developer to cybersecurity in 2027: day one"

**Full notes**

- [QR code phishing](notes/qr-code-phishing.md)
- [Inside a computer](notes/inside-a-computer.md)
- [First look at a compromised Linux machine](notes/linux-first-look.md)
