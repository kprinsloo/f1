# Backups

`backup/2026/` is a frozen copy of `data/2026/` taken on 9 December 2026, after the final round (Abu Dhabi, round 23) was added. It includes the points tables, dashboard files, changelog and lap-by-lap data for all 23 rounds.

Nothing writes here automatically: `update.py` only writes under `data/`, the workflow only commits `data/`, and the GitHub Pages site is built from `index.html`, `assets/` and `data/` only. To restore, copy `backup/2026/` back to `data/2026/`.
