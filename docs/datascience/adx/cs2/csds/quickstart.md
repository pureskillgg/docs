---
sidebar_label: Quickstart
sidebar_position: 0.5
description: From approved access to your first query, in Python.
---

# Quickstart

From approved access to your first query, in Python, using one day of
matches. [Getting the Data](./getting-the-data.md) explains each step in more
depth, and the [CSDS Spec](./spec.md) lists every channel and column.

## 1. Ask for access

[Fill in the access request form](./getting-the-data.md#access) with your AWS
account ID and what you plan to do with the data. We read each request, which
takes a few days, and email you when your account is in.

## 2. Install

You need Python 3.11 or newer, the [AWS CLI] signed in to the account we
approved, and the two PureSkill.gg libraries:

```shell
pip install "pureskillgg-dsdk>=4.0.3" "pureskillgg-csgo-dsdk>=3.3.1"
```

## 3. Download one day

Matches sit in one folder a day, by the UTC day they were processed.
[Matches per Day](./revision-stats.md) lists how many each folder holds. Copy a
day to your machine, keeping the `csds/YYYY/MM/DD` part of the path, because the
libraries find a match's files by it:

```shell
aws s3 sync \
  s3://pureskillgg-csgo-production-dataexchange-csds-final-0/csds/2026/12/23/ \
  data/csds/2026/12/23/ \
  --request-payer requester --region us-east-1
```

`--request-payer requester` says your account pays AWS for the download, and
without it S3 answers `403 Forbidden`. That day is 172 matches and 2.3 GB, about
$0.20. The [Cost FAQ](../../../README.md#cost-faq) has the details.

## 4. Unzip it

Each match is one zip. Unzip them into the layout the libraries read:

```python
from pureskillgg_dsdk import extract_adx_zips

extract_adx_zips("data", delete_zips=True)
```

## 5. Load one match

Each match is a folder holding one file per channel and an index object named
`csds` that lists them. Point a loader at a match's index:

```python
import glob
import os

from pureskillgg_dsdk import DsReaderFs, GameDsLoader

ROOT = "data"
keys = sorted(
    os.path.relpath(path, ROOT).replace(os.sep, "/")
    for path in glob.glob(os.path.join(ROOT, "csds", "*", "*", "*", "*", "csds"))
)
print(len(keys), "matches")

loader = GameDsLoader(reader=DsReaderFs(root_path=ROOT, manifest_key=keys[0]))
match = loader.get_channels([{"channel": "header"}, {"channel": "player_death"}])
print(match["header"][["map_name", "match_date", "platform"]])
print(match["player_death"][["round", "tick", "weapon_name", "is_headshot"]].head())
```

`player_vector` computes ten more columns on load, such as velocity and movement
angle. Add them like this:

```python
from pureskillgg_csgo_dsdk import add_player_vector_derived_columns

player_vector = loader.get_channel({"channel": "player_vector"})
add_player_vector_derived_columns(player_vector)
```

## 6. Query the whole day

A tome is one table of a channel across many matches, with each row tagged
with its match's `match_key`. Build tomes for the day, then query them with
pandas:

```python
from pureskillgg_dsdk import TomeCuratorFs

day = "-".join(keys[0].split("/")[1:4])  # the day you downloaded, from its key
curator = TomeCuratorFs(
    default_header_name=f"header.{day},{day}",
    ds_type="csds",
    tome_collection_root_path="tomes",
    ds_collection_root_path=ROOT,
)
tomes = curator.build_basic_tomes(["player_death"])
header = tomes.header.get_dataframe()
deaths = tomes.tomes["player_death"].get_dataframe()

kills = deaths[
    deaths["attacker_id"].notna() & (deaths["attacker_id"] != deaths["player_id"])
]
kills = kills.merge(header[["key", "map_name"]], left_on="match_key", right_on="key")
print(kills.groupby(["map_name", "weapon_name"]).size().sort_values().tail(10))
```

That keeps the deaths another player caused, dropping falls, suicides and the
like, and prints the ten most common map and weapon pairs among the day's
kills.

## Next

- [How the Data Fits Together](./how-it-fits-together.md): ticks, rounds,
  players and sides, and how to join events to positions.
- [CSDS Spec](./spec.md): every channel and column.
- [Enums](./enums.md): what the codes mean, from win reasons to weapons.
- [Positions and View Angles](./coordinates.md): what `x`, `y`, `z`,
  `theta_ang` and `phi_ang` measure.
- [Changelog](./changelog.md): what changed in the data, and when.
- [Datasheet](./datasheet.md): how the data was collected and processed, and
  what it may be missing.

[aws cli]: https://aws.amazon.com/cli/
