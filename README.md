# nfl-injury-data

Raw nflverse data for the NFL injury / workload Poisson process project.
Pulled 2026-12-03T09:28:22 with nflreadpy 0.1.5, seasons 2013–2025.
Raw and unmodified: all cleaning, joins, injury classes and ACWR are done in the project notebook.
Full column lists are in `data/manifest.json`.

| Dataset | Rows | MB | Files | Source |
|---|---|---|---|---|
| `snap_counts` | 324,612 | 32.3 | 1 | nflreadpy.load_snap_counts (Pro Football Reference) |
| `injuries` | 70,936 | 9.9 | 1 | nflreadpy.load_injuries (weekly injury reports) |
| `rosters_weekly` | 562,246 | 184.8 | 13 | nflreadpy.load_rosters_weekly |
| `schedules` | 3,562 | 1.1 | 1 | nflreadpy.load_schedules |
| `players` | 26,512 | 7.9 | 1 | nflreadpy.load_players |
| `player_stats_weekly` | 234,738 | 108.7 | 13 | nflreadpy.load_player_stats(summary_level='week') |

## Keys
- `snap_counts` is keyed by `pfr_player_id`; `injuries` and `rosters_weekly` by `gsis_id`.
- Join through `players` (`pfr_id` <-> `gsis_id`).

## Loading in Colab
```python
import pandas as pd
from pathlib import Path
DATA = Path("/content/nfl-injury-data/data")

def load(name):
    f = DATA / f"{name}.csv"
    if f.exists():
        return pd.read_csv(f, low_memory=False)
    parts = sorted((DATA / name).glob("*.csv"))   # dataset was split by season
    return pd.concat((pd.read_csv(p, low_memory=False) for p in parts), ignore_index=True)
```
