---
sidebar_label: Getting the Data
sidebar_position: 0.7
description: Asking for access, day folders, downloading, the file layout, and the index object.
---

# Getting the Data

How the data set is delivered, from asking for access to reading the files. The
[Quickstart](./quickstart.md) walks through the same steps for one day.

## Access

The data set is free, and it sits in an Amazon S3 bucket that approved AWS
accounts can download from. You need an [AWS account]. To ask for access, fill
in the [access request form][form]. It asks for:

- your name, a contact email address, and your organization, school, or
  "personal";
- what you plan to do with the data;
- which data you want: the bucket, or one of the sets
  [on Google Drive](#on-google-drive);
- your AWS account ID, which is 12 digits. It's under your account name at the
  top right of the AWS console, or run `aws sts get-caller-identity`;
- a Gmail address, for the Google Drive sets.

You also accept the license, which means non-commercial use and credit to
PureSkill.gg, and agree not to try to identify anyone in the data, and not to use
it to develop, train, or test cheats. We read every request, which takes a few
days, and email you when you're in.

The data is licensed under [CC BY-NC-SA 4.0][license]. The promises not to
identify anyone and not to build cheats are conditions of access, on top of the
license.

:::note[Moved from AWS Data Exchange]

Until December 2026 the data set was a product on AWS Data Exchange, which AWS is
closing down. If you were subscribed then, your AWS account already has access
to the bucket, on the same two conditions. The files and their keys are
unchanged.

:::

## On Google Drive

Three smaller sets are in Google Drive folders. Tick the ones you want on the
[form], and we share the folder with your Gmail address.

| Set           | What it holds                                                           |
| ------------- | ----------------------------------------------------------------------- |
| October 2026  | CS2 matches, processed on October 9 to 14 and 17 to 23, and November 30 |
| February 2024 | 4,440 CS2 matches, processed on February 1 to 7 and 12 to 25            |
| December 2021 | 1,367 CS:GO matches, from December 1 and 2                              |

The two older sets have a folder per match with a file per channel, not a zip,
and fewer channels than today's matches. Archived specs describe them:
[CS2](/datascience/old/cs2/csds/spec) for February 2024, and
[CS:GO](/datascience/adx/csgo/csds/spec) for December 2021.

The rest of this page is about the bucket.

## Day folders

Everything is in one bucket, in **us-east-1**:

```text
s3://pureskillgg-csgo-production-dataexchange-csds-final-0/csds/YYYY/MM/DD/<id>.zip
```

- **One folder a day.** A folder holds the matches processed that UTC day, and
  each match appears a few minutes after it is processed.
  [Matches per Day](./revision-stats.md) lists how many each folder holds.
- **Processed, not played.** A match can be processed on a later day than it was
  played.
- **From 2026-10-09 on.** Of the earlier matches, only the two older sets
  [on Google Drive](#on-google-drive) are still offered.
- **Two days are withdrawn.** 2026-10-15 and 2026-10-16 can't be downloaded; the
  [changelog](./changelog.md#2026-11-21) says why. Their files still show in a
  listing, so leave the two folders out when you download all of October.
- **For about two years.** After that a match moves to an archive that can't be
  downloaded from.

## Downloading

**You pay AWS for your own downloads.** The bucket is a [Requester Pays] bucket,
so every request has to say you accept the charge. Without that, S3 answers
`403 Forbidden`. The [Cost FAQ](../../../README.md#cost-faq) says how much it is.

With the [AWS CLI], add `--request-payer requester`:

```shell
BUCKET=pureskillgg-csgo-production-dataexchange-csds-final-0

# See what a day holds
aws s3 ls s3://$BUCKET/csds/2026/12/20/ --request-payer requester

# Download a day
aws s3 sync s3://$BUCKET/csds/2026/12/20/ data/csds/2026/12/20/ --request-payer requester

# Download a month
aws s3 sync s3://$BUCKET/csds/2026/11/ data/csds/2026/11/ --request-payer requester

# Download all of October 2026, without the two withdrawn days
aws s3 sync s3://$BUCKET/csds/2026/10/ data/csds/2026/10/ --request-payer requester \
  --exclude "15/*" --exclude "16/*"
```

`sync` skips what you already have, so running it again picks up where it
stopped. Keep the `csds/YYYY/MM/DD` part of the path: the libraries find a
match's files by it.

With [boto3], pass `RequestPayer="requester"` to each call:

```python
import boto3

s3 = boto3.client("s3", region_name="us-east-1")
bucket = "pureskillgg-csgo-production-dataexchange-csds-final-0"

page = s3.list_objects_v2(
    Bucket=bucket, Prefix="csds/2026/12/20/", RequestPayer="requester"
)
key = page["Contents"][0]["Key"]
s3.download_file(bucket, key, "match.zip", ExtraArgs={"RequestPayer": "requester"})
```

**Permissions.** We let your account in, and your account decides which of its
users and roles may use that. An administrator already can. Anyone else needs
this policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::pureskillgg-csgo-production-dataexchange-csds-final-0"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::pureskillgg-csgo-production-dataexchange-csds-final-0/csds/*"
    }
  ]
}
```

## File layout

Each match comes as **one zip**. If you exported older matches from AWS Data
Exchange, those through 2026-10-12 came as loose files instead
([archive](/datascience/old/#what-older-revisions-hold)). Both unpack to the
same layout:

```text
csds/
  2026/10/07/            the UTC day the match was processed
    <id>.zip             the whole match, one object
    <id>/                one folder per match, named by its public id
      csds               the index object: gzipped JSON
      bomb_action        one Parquet file per channel
      bomb_defuse
      …                  57 channels in all
```

- **A match zip** is `csds/YYYY/MM/DD/<id>.zip`. Its entries are the match's
  files under their full keys (`csds/YYYY/MM/DD/<id>/csds`,
  `csds/YYYY/MM/DD/<id>/bomb_action`, …), stored without recompression, so
  each is byte for byte the loose file. Unzipping it in the folder that holds
  `csds/` rebuilds the layout above. dsdk's `extract_adx_zips(root_path)` does
  that for every zip under a folder. Any zip tool or Python's `zipfile` opens one, and a single
  channel can be read without unpacking the rest.
- **Keys** of the loose files are `csds/YYYY/MM/DD/<id>/<channel>`, with no
  file extensions. Keep the whole key when you download or unzip: the
  libraries find a match's files by it.
- **Channel files** are [Apache Parquet], compressed with ZSTD since
  2026-07-08 (GZIP before). Read them with pyarrow, polars, or DuckDB, for
  example `pandas.read_parquet(path, engine="pyarrow")`. fastparquet can't
  read the player tables, or most other channels of newer matches, because
  their floats use Parquet's byte stream split encoding (see
  [The player tables](./spec.md#the-player-tables) in the spec).
- **The index object** is JSON compressed with gzip:
  `json.loads(gzip.decompress(open(path, "rb").read()))`.
- **Object counts.** A match is one zip holding 58 files: 57 channel files and
  the index. Matches from converter 9.0.6 hold 56 channel files, and earlier ones
  fewer ([archive](/datascience/old/#what-older-revisions-hold)). Read the index
  rather than assuming a channel list.

### The index object

| Field                                                         | What it holds                                                                                      |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `id`                                                          | The match's public id, also its folder name.                                                       |
| `key`                                                         | The index object's own key.                                                                        |
| `createdAt`                                                   | When the match was processed (UTC); its date is the one in the key.                                |
| `matchDate`                                                   | When the match was played, cut to the minute. For a match uploaded by hand, when it was processed. |
| `platform`                                                    | `steam`, `faceit` or `unknown`. Matches uploaded by hand are `unknown`.                            |
| `matchType`                                                   | The match's type, such as `competitive`.                                                           |
| `game`                                                        | `csgo`, for every match, CS2 included.                                                             |
| `channels`                                                    | One entry per channel, below.                                                                      |
| `sharecode`, `demoId`                                         | `redacted`; see [PII Removal](./pii-removal.md).                                                   |
| `metadata`, `context`, `timings`, `jobId`, `type`, `redacted` | Pipeline bookkeeping.                                                                              |

Each entry in `channels` has:

- `channel`, the channel's name, and `key`, its file's key;
- `category`: `header`, `single_event`, `multi_event`, `telemetry` or
  `player_info`, as in the [CSDS Spec](./spec.md);
- `events`, the game events that write rows into it;
- `columns`, one entry per column with `name`, `type`, `nullable`, `origin`,
  `dependents`, `mergeKeys` and `comment`, as the spec's
  [How to read this](./spec.md#how-to-read-this) describes. Skip a column
  whose `origin` ends in `-deleted`: the file no longer stores it.
- `available`, on the channels whose data a demo may not carry:
  `bot_takeover`, `bullet_damage`, `hostage_state`, `hostage_vector`,
  `map_ping`, `player_command`, `player_inputs`, `player_round_stats`,
  `player_sound`, `player_subtick_input`, `player_visibility`,
  `player_visibility_notice`, `rank_update`, `round_facts`, `round_mvp`,
  `smoke_voxel`, `vote` and `world_object`, and, as `true`, on
  `bomb_defuse`, `other_death` and `player_blind` when they have rows (an empty
  one has no `available` key). `false` means the demo
  didn't carry the data, so the channel is empty for that reason; `true` means
  it did, though the channel can still be empty when nothing happened. For
  `player_visibility` and `player_visibility_notice`, `false` means the match
  is on a map they aren't computed for, or, rarely, that the computation failed ([the spec](./spec.md#player_visibility---telemetry)
  lists the maps).
  `player_inputs` is `true` on every kind of demo, and `player_sound` on every
  demo that carries the game's sound messages; in matches processed before
  2026-10-12 both were `false` on most demos (see
  [Known Flaws](./known-flaws.md#empty-channels)). Older matches carry
  `available` on fewer channels.

## Match identity and dates

- **A match's `id` is new each time a demo is processed.** A demo processed
  twice, for example one uploaded by two users, appears twice with different
  ids. Find duplicates by comparing `header` columns such as `map_name`,
  `server_name`, `build_num` and the final scores.
- **Which date to use.** `header.match_date` is when the match was played,
  except for matches uploaded by hand, where it is when they were processed.
  The date in the key is always when the match was processed.

[aws account]: https://aws.amazon.com/free/
[aws cli]: https://aws.amazon.com/cli/
[form]: https://forms.gle/PqN7bEoZwWkdnjSb7
[requester pays]: https://docs.aws.amazon.com/AmazonS3/latest/userguide/RequesterPaysBuckets.html
[license]: https://creativecommons.org/licenses/by-nc-sa/4.0/
[boto3]: https://boto3.amazonaws.com/v1/documentation/api/latest/guide/credentials.html
[apache parquet]: https://parquet.apache.org/
