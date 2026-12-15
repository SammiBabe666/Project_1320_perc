# Compliance note: self-audit, 14 December 2026

This repository was part of a self-audit of every Nola Drift repository on GitHub for intellectual property, licensing, trademark and security issues. The full report is [NOLA_DRIFT_GITHUB_COMPLIANCE_AUDIT.md](https://github.com/SammiBabe666/NolaDrift.com/blob/main/NOLA_DRIFT_GITHUB_COMPLIANCE_AUDIT.md).

## What was checked

- Source code, docs and assets compared against what Teenage Engineering publishes (code, manuals, artwork, logos, product photos, firmware).
- Licence files, copyright notices and attribution for everything that came from someone else.
- Fonts, images, audio and samples: where each came from and whether it may be shared.
- Trademark use: product names only to say what something works with; no implied endorsement.
- Credentials: the working tree and the full Git history were scanned for keys and tokens.

## Findings

| Class | Finding |
| --- | --- |
| CLEAR | No audio is in the repository. The engine's sound bank is built by each user from their own EP-1320 exports; md_bank.h and built plugins are git-ignored, and the README tells people not to share builds. |
| CLEAR | Code is GPL-3.0-or-later with the OP-1 firmware permission (ep1320/LICENSE, ep1320/NOTICE). The control-layout idea credited to GIN (MIT) uses none of its code. |
| MEDIUM | ep1320/p_peaks.h holds small waveform-outline tables (96 × 48 bytes) computed from the EP-1320 sounds for the screen, and ep1320/md_names.h holds the EP-1320's sound names. These are derived facts rather than audio and are likely fine, but they come from Teenage Engineering's sounds. |
| CLEAR | medieval-source.zip holds the older engine's source and tests only, no audio or built files (checked). |

Classes: CRITICAL, HIGH, MEDIUM, LOW, CLEAR (no issue found), INFO. "→ RESOLVED" means it was fixed in this audit.

## Changes made in this audit

- Added this note (COMPLIANCE_AUDIT.md) and a pointer to it in the README.

## Still open

- Human review of p_peaks.h and md_names.h. If you'd rather be strict, the peak tables can be generated at build time from the user's own exports, like md_bank.h.

## Limits

This is a self-audit, not legal advice. It confirms only what was checked above. Anything marked for review should go to someone qualified if it matters commercially. Hardware behaviour was not tested.

*Independent community-developed project. Not affiliated with, endorsed by, sponsored by, or officially connected to Teenage Engineering AB. Teenage Engineering and its product names are trademarks of their respective owners. Product names are referenced solely to identify compatibility and intended use.*
