# Inside a computer: why memory matters in an investigation

**Date:** 2026-12-31
**Source:** TryHackMe, "Cold Boot" lab

## What I did

Assembled a virtual computer from seven parts, booted it, and recovered evidence
in a simulated forensic case.

## What I learned

- RAM is volatile: it loses its data soon after the power goes.
- Storage keeps its data when the machine is off.
- So on a live machine, investigators usually capture memory first. It can hold
  running processes, network connections and encryption keys.

## How a SOC analyst would use this

If a machine looks compromised, don't switch it off straight away. Isolate it
from the network and follow the response plan, because a shutdown can destroy
evidence in memory.

## What tripped me up

I fitted a hard drive (HDD) instead of the solid-state drive (SSD), and the
machine refused to boot. That was the lab wanting a specific part: a real
computer can boot from an HDD, as long as the operating system is on it.
