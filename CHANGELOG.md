# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/)
and this project adheres to [Semantic Versioning](https://semver.org/).

## 1.0.22

### Changed

- Build and test on Node.js 26 instead of 22.

## 1.0.21

### Changed

- The data set is downloaded from our own S3 bucket instead of AWS Data Exchange, which AWS is closing down. Getting the Data, the Quickstart, the FAQ, the Cost FAQ, the datasheet, and the home page say how to ask for access with a form, how to download, and what it costs. The changelog entry is dated 2026-12-29, the day the bucket opened to the subscribers.
- Getting the Data lists three smaller sets on Google Drive, from October 2026, February 2024, and December 2021. The pages that said older matches are no longer offered now point to them.
- Revision Stats is now Matches per Day, counted from the bucket's day folders. Its address is unchanged.

## 1.0.20

### Added

- CS2 spec, data dictionary, and changelog: `header.server_region` and `header.continent`, where the game server was, read from `server_name` (date and converter version provisional).

## 1.0.19

### Added

- CS2 spec, data dictionary, changelog, README, Getting the Data, and How It Fits Together: the two channels the converter computes itself, `player_visibility` and `player_visibility_notice`, and `header.visibility_map_version` and `header.visibility_source`, with the body points, the formulas for a line and on screen, the notice rule and its caveats, how well the method agrees with the game, and the map versions. 57 channels and 58 files a match. Dated 2026-12-02 and converter 9.0.7, provisional: both are corrected when the release reaches production.

### Fixed

- CS2 spec and changelog: the csgo-dsdk helpers for `player_visibility` are in pureskillgg-csgo-dsdk 3.6.1, not 3.7.0.

## 1.0.18

### Changed

- CS2 PII Removal, spec, data dictionary and changelog: FACEIT's match id (`convar`'s `mp_guardian_bomb_plant_custom_x_mark_location`) and team names (`team_info.clan_name`, where set) are redacted in the published data, under 2026-11-22 (provisional: the date is corrected when the converter release with the scrubber change reaches production).
- CS2 changelog: the provisional dates move to the days the releases reached production (2026-10-14 to 2026-10-15, 2026-10-31 and 2026-11-02 to 2026-11-03, 2026-11-07 to 2026-11-15), with the releases named; the spec and How It Fits Together follow.
- CS2 changelog: add the data changes it was missing from 2026-10-15, 2026-10-16, 2026-10-21, 2026-10-27 and 2026-11-14, and the revocation of the 2026-10-15 and 2026-10-16 revisions.
- Revision Stats: counted through 2026-11-20 (447 revisions, 74,334 matches), keeping the earlier rows as published; Objects instead of Files; notes on the 1,162-match cap, the revisions that hold other days' matches, and the revoked revisions.
- The match counts and sizes on the FAQ, the datasheet, the data set page and the Quickstart are current, and Getting the Data lists every channel that carries `available`.
- The archive says what older revisions hold, and the current pages link there instead of describing each era; its About page and the archived pages' banners describe the data as it is now.

## 1.0.17

### Changed

- CI runs on pushes and PRs to master and `ver/**` only. Rename the workflows as they show on the Actions tab (CI, Format, Cut version, Publish) with readable run titles; one version cut at a time, with a required version input; the version tag is pushed only together with its branch (`git push --atomic`); format skips fork and Dependabot PRs.

## 1.0.16

### Added

- `player_status.is_silent_reload` in the CS2 spec and data dictionary, and in the CS2 changelog under 2026-10-31 (provisional: the date is corrected when the parser release with the column reaches production).

## 1.0.15

### Changed

- CS2 changelog: add the converter release's tuned Parquet encodings for every channel (provisional, 2026-11-07), and say in the spec and Getting the Data that fastparquet can't read most channels from that release.
- CS2 changelog: add the removal of `player_status.is_spotted` under 2026-10-21.
- Drop `player_status.is_spotted` from the CS2 spec and data dictionary.

## 1.0.14

### Changed

- CS2 changelog: add the `convar` channel and `header.is_queued_matchmaking` / `queued_matchmaking_mode` under 2026-10-15 (parser 6.0.0), and `header.round_time`, `objective`, `patch_version`, `is_pov_recording` and `is_truncated` under 2026-10-16 (parser 6.2.0), dated from the production deployments.

## 1.0.13

### Changed

- CS2 spec: the header gains `round_time`, `objective`, `patch_version`, `is_pov_recording` and `is_truncated` (parser 6.2.0). The CS2 changelog gets its entry when the parser reaches production.
- CS2 changelog: add `player_command` and `player_subtick_input` under 2026-10-14 (provisional).

### Added

- The CS2 spec and data dictionary describe four new channels, `map_ping` (ping-button markers), `player_round_stats` (the game's own per-round scoreboard), `round_facts` (the round-end fun fact) and `vote` (finished team votes), and `tick`'s `host_time_us` and `host_time_sd_us`. Channel counts across the docs go to 55.

## 1.0.12

### Changed

- Bring the CS2 spec, data dictionary and changelog pages up to date with parser 6.0.0 and converter 8.8.0 (2026-10-14): `player_footstep` has one row per player, kind and tick and gains the ten merged `player_*` columns, and `player_sound.player_id` is set on sounds whose source reaches the recording later in the tick and on armor purchases.

### Added

- `player_command` and `player_subtick_input` in the CS2 spec and data dictionary, and 51 channels in the counts.
- `player_personal`'s client-settings columns (`crosshair_code` and the four `viewmodel_*` columns) in the CS2 spec and data dictionary, marked as redacted in the data set.
- `grenade_vector`'s throw columns in the CS2 spec and data dictionary.
- `bomb_state`'s plant columns in the CS2 spec and data dictionary.
- `weapon_fire`'s per-shot columns in the CS2 spec and data dictionary: the shot's real inaccuracy, its seed, origin and angles, and, from Valve's servers, the movement and air parts, the aim punch and the click's tick.
- Changelog entries for parser 6.0.0's `weapon_fire` per-shot columns, and the same-tick shots they keep apart, provisionally dated 2026-10-14 until 6.0.0 reaches production.
- `team_info` and `pause_state`, and `round_state`'s overtime and loss-streak columns, in the CS2 spec and data dictionary.
- Parser 6.0.0's per-frame player columns in the CS2 spec, data dictionary and changelog pages: on `player_vector` the game's airborne flag, velocity, spray count, hit slowdown, eye height and recoil kick; on `player_status` the defuse progress bar, last injury, the weapon's own reload flag, reserve ammo and draw tick; on `player_info` the game's predicted ratings; and `header.server_start_tick`. The changelog entry is dated provisionally, 2026-10-14, until the release reaches production.
- `world_object`, `hostage_vector` and `hostage_state` in the CS2 spec, data dictionary and Enums page, with the channel counts (49 channels, 50 objects per match) on every page that gives them and the homepage tiles.
- `site`, the bomb site letter, on `bomb_action` and `bomb_state` in the CS2 spec, data dictionary and Enums page.
- `player_footstep` and `player_sound` from parser 5.7.0 in the CS2 spec, data dictionary, Known Flaws and Getting the Data: every step, jump and landing with its `kind` and `surface`, and every sound the game played with its `sound` and `source`. Changelog entries for 2026-10-12, which now also holds parser 5.7.0's earlier `player_inputs` and `prev_owner_id` entries (5.7.0 reached production on 2026-10-12 UTC, not 2026-10-11).
- A 2026-10-12 entry on the CS2 changelog pages: each match is delivered as one zip from that day.
- CSDS spec: the `smoke_voxel` channel (rushb 5.8.0): each smoke's seed cells and the map blocks around it, and how to fill in the smoke's shape from them.
- A changelog entry for `smoke_voxel` on the CS2 changelog pages, dated 2026-10-14 with the other parser 6.0.0 entries (provisional until its production day is known).

## 1.0.11

### Changed

- CS2 delivery: newer revisions deliver each match as one zip, `csds/YYYY/MM/DD/<id>.zip`, instead of 43 objects. Getting the Data, the Quickstart, the data set page and the FAQ's cost answers say how to unzip them (dsdk's `extract_adx_zips`) and what it changes for cost.

### Added

- Game constants on the CS2 Enums page: tick rate, rounds, freeze, buy and round time, money and health limits, overtime, the bomb and utility timers, player size, jump heights and eye height, and top movement speed by weapon, walking, crouched, scoped and carrying a hostage. All but the eye heights, which are the game's values, were measured on the 50-match regression corpus.

## 1.0.10

### Changed

- Bring the CS2 changelog pages up to date with parser 5.7.0 (2026-10-12): `player_inputs` has rows again on every kind of demo, after being empty on every match recorded since the CS2 update of 2026-07-09 (the channel itself dates from 2026-08-03), and `world_item_vector.prev_owner_id` is the same on every parse. Known Flaws no longer lists `player_inputs` among the channels most demos leave empty.

## 1.0.9

### Changed

- The data is licensed under CC BY-NC-SA 4.0. The CS2 data set page, datasheet, Getting the Data and the FAQ no longer call the Data Subscriber Agreement the license.
- Link the Known Flaws and Datasheet pages from the homepage's Explore the docs cards.
- Describe the compact `player_vector` and `player_status` in the CS2 spec, written since converter 8.6.0: rows sorted by player then tick, `current_ammo`'s `-1` where an older parser wrapped an empty magazine, the types pandas reads, narrow-integer wraparound, the old format, and how pandas, polars and DuckDB read old and compact files together. fastparquet can't read the compact files. The data dictionary notes `current_ammo` and `place_name`.
- Add the 2026-10-05 entries for the compact player tables and for parser 5.4.1's fixes to the CS2 CSDS changelog pages: `current_ammo` reads the real magazine count, `player_spawn.round` is the round spawned into, `player_info` and `player_personal` cover every spawn, and `inv_flashbang` counts up to 2.

## 1.0.8

### Added

- A CS2 page on how the data fits together: what a row is in each kind of channel, ticks and seconds, how rounds are numbered, following a player, sides and the half, where player state lives, and how event channels carry positions (with a tested example of joining another column), measured on the 89 matches published 2026-10-07.
- A CS2 Datasheet page. The Datasheets for Datasets answers move there from the data set page, which keeps its data dictionary and glossary and links to it.
- A landing page at `/` in place of the markdown homepage: what the data set is, how to get it, every object in a match linked to its section of the spec, and the docs worth reading first.
- A CS2 Quickstart page: subscribe, export a day to S3, download it, load a match with dsdk, add `player_vector`'s derived columns, and query a day through tomes. Every Python block was run on a copy of the 2026-10-07 revision.
- A CS2 Getting the Data page: access, daily revisions and pruning, the dsdk export functions and the permissions they need, the file layout, the index object's fields (including `available`), match identity, and which date to use.
- A CS2 Enums page: teams, win reasons, hit groups, weapon types, weapon and item codes (with a downloadable table), ranks, round phases, every channel's event types, bombsite ids and radar colours, read from the 1,752 matches published 2026-10-01 to 10-08.
- An unlisted CS2 AI Ethics Review page: an internal review of the data set's ethics, carried out by an AI agent and signed off by FPS Critic, Inc. The datasheet's ethical-review answer links to it.
- A CS2 Known Flaws page: matches uploaded by hand, linking players across matches by fingerprinting, `item_equip` item names and codes, duplicates, channels that can be empty, missing values, and what changed across the retained window.

### Changed

- CS2 datasheet, from the ethics review: some players can be linked across matches, the data almost certainly includes players under 18, the Terms of Service don't mention the data set, and it may not be used for cheats.
- Link Data Science, the CSDS Spec and the Changelog from the navbar, move the social links into the footer, and replace the "Beep Boop." tagline.
- Bring the CS2 spec, data dictionary and changelog pages up to date with parser 5.5.0 and 5.6.0 (2026-10-05): `grenade_id` in `grenade_vector`, `grenade_bounce` and `grenade_state`, and `grenade_vector.grenade_weapon_code` added; `grenade_vector.grenade_type_code` and `item_equip.def_index` removed; `header.rank_type` added and `header.network_protocol` removed; `rank_update.rank_change` an integer; `bomb_action.player_id` set on pickups and `bullet_damage.num_penetrations` counted.
- Bring the CS2 datasheet up to date: rounds removed before publication, Revision Stats for counts, splitting by match to avoid leakage, why duplicates happen, Known Flaws for what is missing, manual uploads (which may include no PureSkill.gg user), where radar data lives, how the data is extracted and processed, how long demos are kept, the yearly prune, the changelog as the erratum, and a plain "No" on third-party restrictions.
- Say what is removed before publication instead of calling identification impossible, on the datasheet and in the Data Science FAQ, and list on PII Removal what is published as recorded (`header.server_name`, and `header.match_date` to the second).
- Update the Data Science FAQ's retention answer (a yearly prune; 408 revisions from 2025-07-19 on 2026-10-09) and say a pruned revision may be restored on request with a good reason.
- Update the Cost FAQ's sizes, measured on 2026-10-09: about 10 MB per match since 2026-10-06, and `player_vector` with `player_status` about 7 MB of it.
- Point "How can I get started?" in the Data Science FAQ at the Quickstart; the tutorial stays as a longer course, noted as written for older data. The data set page links both new pages, and the landing page's "Start with the Quickstart" button and steps point at it, with the tutorial as an Explore card; Explore also gains Enums and Getting the Data.
- Add a data change column to the CS2 Revision Stats page, linking each revision to the changelog entries it is the first to carry.
- Date the removal of `player_vector`'s ten derived columns 2026-10-06, the day converter 8.7.3 reached production, not about 2026-10-05.
- Add converter 8.7.4's changes to the CS2 CSDS changelog pages, dated 2026-10-06: the molotov flags as booleans, empty columns written at their own type, and the index object declaring every column's written type and nullability.

## 1.0.7

### Added

- A CS2 CSDS page on positions and view angles: what x, y, z, `theta_ang` and `phi_ang` measure, with figures, and the formula for the angle between a player's view and any point. The spec links to it.
- Render LaTeX maths in the docs with `remark-math` and `rehype-katex`.

### Changed

- Refresh the CS2 Revision Stats page through the 2026-10-09 revision: 408 revisions, 37,881 matches, 1.37 TB.
- Add a size per match column to the CS2 Revision Stats page.

## 1.0.6

### Added

- The CS2 CSDS changelog's 2026-10-05 entries for three fixes that csgo-ppp 8.7.1 took to production: merged player ids an integer in every match, velocities computed per round, `movement_angle_diff` as the look-minus-move angle, "none" written as null, and `molotov_state.extinguisher_not_found`.

### Changed

- Pin workflow runners to `ubuntu-24.04`.
- Remove `player_vector`'s ten derived columns from the CS2 spec and dictionary (`second`, `x_vel`, `y_vel`, `z_vel`, `speed_2d`, `movement_angle`, `movement_angle_diff`, `phi_vel`, `theta_vel`, `ang_vel`): csgo-ppp stops storing them, and the spec says how to compute them on load with pureskillgg-csgo-dsdk.
- Add the removal of `player_vector`'s ten derived columns to the CS2 CSDS changelog pages, marked breaking, dated by the converter 8.7.3 release.
- Give every column in the CS2 spec the type it is written as and the nullability the index object now declares for it, the molotov flags as booleans null off burns, and rewrite the notes on types and nullability to match.

## 1.0.5 / 2026-10-05

### Changed

- Describe `player_vector.movement_angle` as csgo-ppp now writes it: null while standing still, where older matches stored 0, the same as moving along +x.

## 1.0.4 / 2026-10-05

### Changed

- Describe `player_vector.movement_angle_diff` as csgo-ppp now writes it: the look-minus-move angle in -180 to 180, null while standing still, with its old -180 to 360 range and -1 listed for older matches.

## 1.0.3 / 2026-10-05

### Changed

- Write "none" as null in the CS2 spec: the columns csgo-ppp now writes as null rather than a marker are nullable, with the old markers listed for readers of older matches, and `molotov_state.extinguisher_not_found` takes the place of the -2.

## 1.0.2 / 2026-10-04

### Added

- A CS2 Revision Stats page: matches, files and size in each daily revision that can still be exported.

### Changed

- Type the CS2 spec's merged player ids (`player_id_fixed`, `attacker_id_fixed`, `assister_id_fixed`) as integers in every channel, written as `int64` with nulls, and add `player_id` and `round` to the inputs of `player_vector`'s velocity columns, now differenced per player per round.

## 1.0.1 / 2026-10-04

### Added

- CS2 CSDS changelog pages, by date and by channel, covering every change to the published data since 2023-11-05.
- A "Changes over time" section in the CS2 spec, linking to them and noting that a revision can straddle a change.
- A CS2 PII Removal page listing what is removed or changed before a match is published.

### Changed

- Refresh the data science documentation and archive the pages it replaces.
  - Regenerate the CS2 `spec.md` and `csds_dictionary.csv`.
  - Update the dataset page and the Data Science FAQ.
  - Move the 2022 FAQ, the 2024 CS2 pages, and the CS:GO pages under `datascience/old/`.
- List the inputs csgo-ppp 8.5.3 declares for the CS2 spec's header rank averages and final scores.

## 1.0.0 / 2026-08-29

### Changed

- Harden the deploy workflows.
- Update GitHub Actions to Node.js 24 runtimes.

## 0.8.2 / 2026-07-05

### Changed

- Upgrade Docusaurus 2-beta to 3 (MDX 3).
- Upgrade `posthog-docusaurus` v1 to v2 and clear a Docusaurus v4 deprecation.
- Fall back the PostHog `apiKey` to `phc_placeholder` so keyless builds succeed.
- Upgrade the build toolchain (`prettier` 3, `npm-run-all2`) and clear its vulnerabilities.

## 0.8.1 / 2026-07-05

### Changed

- Modernize GitHub Actions workflows for current runners.
- Replace the deprecated `JS-DevTools/npm-publish` action with a guarded `npm publish`.
- Fix kebab-case GPG inputs in the `gh-pages` job.
- Bump the Node floor to 22.

## 0.8.0 / 2024-02-24

### Added

- CS2 documentation pages.
