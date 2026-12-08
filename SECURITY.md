# Security policy

## Reporting a vulnerability

Please report security issues privately to **support@sightradar.com** with "Security" in the subject. Do not open a public GitHub issue for a vulnerability.

Include what you found, how to reproduce it, and which skill or file it affects. We aim to acknowledge reports within 2 business days and to tell you what we will do within 7 days.

## Scope

This repository contains Agent Skills (`SKILL.md` instructions) and a small standard-library Python helper script. The skills call the SightRadar API at `https://api.sightradar.com` with an API key read from the `SIGHTRADAR_API_KEY` environment variable.

- The skills never ask a user to paste an API key into chat, and never print it.
- The helper script uses only the Python standard library and sends images only to the SightRadar API (`https://api.sightradar.com` by default; `SIGHTRADAR_API_URL` overrides it, for testing).
- Issues in the SightRadar API or website can be reported to the same address.

## Supported versions

Only the latest release is supported. Fixes ship in a new release.
