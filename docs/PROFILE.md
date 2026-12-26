# Profile design contract

Kept out of the public reading path. Its job is to keep the profile README focused,
verifiable, and free of decorative badge walls.

## Media budget

- Static WebP product captures at 1280px wide, roughly 30-40 KB each.
- Total under 1.5 MB, enforced by `scripts/check.py`.

## Content rules

1. Feature four projects deeply; keep the secondary list to four compact entries.
2. Every featured project gets one purpose line, one technology line, one **visible**
   engineering decision, and live/source evidence.
3. No activity widgets, badge walls, percentage skill bars, or view counters.
   `scripts/check.py` fails on known widget hosts.
4. Claims must match the linked repository or deployed product.

## Maintenance

```bash
python scripts/check.py                     # assets, widgets, budget
python scripts/check.py --network           # link rot check
```
