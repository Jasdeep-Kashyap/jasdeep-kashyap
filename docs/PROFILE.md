# Profile design contract

Kept out of the public reading path. Its job is to keep the profile README focused,
verifiable, and free of decorative badge walls.

## Visual system

| Token | Value | Use |
|:--|:--|:--|
| Asphalt | `#0A0C10` | Hero ground |
| Warm white | `#F2F0EA` | Identity and readable type |
| Racing red | `#FF3040` | Callsign, starting lights |
| Telemetry cyan | `#5ED7E8` | Live / system signal |
| Steel | `#6B7480` | Utility copy |
| Hairline | `#1B212B` | Structure without noise |

The hero is always dark so identity stays stable in both GitHub themes. Everything
below it uses GitHub's native theme.

## Media budget

- One generated animated SVG hero (`assets/hero.svg`), ~2.5 KB.
- Static WebP product captures at 1280px wide, roughly 30-40 KB each.
- Total under 1.5 MB, enforced by `scripts/check.py`.

## Hero animation

Generated only — never hand-edit `assets/hero.svg`; edit `scripts/hero.py` and re-run.

Animation is **CSS, not SMIL**, so `prefers-reduced-motion` disables it cleanly.
**Only decoration animates — never the text.** The starting lights and telemetry trace
are the sole animated elements; the name, callsign, capability line, and footer are
always visible at `t=0`.

## Content rules

1. Feature four projects deeply; keep the secondary list to four compact entries.
2. Every featured project gets one purpose line, one technology line, one **visible**
   engineering decision, and live/source evidence.
3. No activity widgets, badge walls, percentage skill bars, or view counters.
   `scripts/check.py` fails on known widget hosts.
4. Claims must match the linked repository or deployed product.

## Maintenance

```bash
python scripts/hero.py                      # regenerate hero
git diff --exit-code -- assets/hero.svg      # must be clean
python scripts/check.py                     # assets, widgets, budget
python scripts/check.py --network           # link rot check
```
