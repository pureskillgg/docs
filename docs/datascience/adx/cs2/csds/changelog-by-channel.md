---
sidebar_label: Changelog by Channel
sidebar_position: 3
description: Every change to the published CS2 CSDS data, channel by channel.
---

{/* Generated from igl-gotv-v2 scripts/csds-changelog/changes.yaml by render.py. Edit that file, not this page. */}

# CSDS Changelog by Channel

The [changelog](./changelog.md), channel by channel, newest first. Changes
that touch every channel are under [All channels](#all-channels), and
changes to the `csds` index object under [Index object](#index-object).
Dates are the day (UTC) a change reached production.

## All channels

- **2026-12-29**, delivery. The data set is downloaded from PureSkill.gg's own Amazon S3 bucket, and is no longer on AWS Data Exchange, which AWS is closing down. The files and their keys are unchanged. The bucket holds the matches processed from 2026-10-09 on, except the two days withdrawn on 2026-11-21. Of the earlier ones, only two small sets [on Google Drive](./getting-the-data.md#on-google-drive) are still offered. Access now also means agreeing not to try to identify anyone in the data, and not to use it to build cheats. [Getting the Data](./getting-the-data.md) says how to ask and how to download.
- **2026-11-21**, delivery. The revisions of 2026-10-15 and 2026-10-16 are revoked and can no longer be exported. Matches processed from 2026-10-15 02:51 UTC to 2026-10-16 01:59 UTC were published before the scrubber removed `convar`'s server session id and `player_personal`'s crosshair code and viewmodel settings (see [PII Removal](./pii-removal.md)), so both revisions were withdrawn, with the other matches they held. The changes dated 2026-10-15 and 2026-10-16 first appear in the 2026-10-17 revision.
- **2026-11-15**, file format. Every channel is written with the Parquet encoding that suits each column best, and compressed at ZSTD level 3, so a match's files are about a third smaller. Values, nulls, types, row order, and the saved schema are unchanged. Float columns in most channels now use Parquet's byte stream split encoding, which fastparquet can't read; pyarrow (pandas' default engine), polars, and DuckDB read both the old and the new files.
- **2026-11-14**, delivery. CS2's update of 2026-11-11 changed how demos encode some fields, and every demo recorded after it failed to parse from 2026-11-12 00:12 UTC until this release. Nearly all of those matches were processed again once it was fixed, on 2026-11-14. They sit in the revision dated 2026-11-13, which had no matches and so stayed open into 2026-11-14; there is no revision dated 2026-11-14, and the one dated 2026-11-12 holds 11 matches.
- **2026-11-03**, delivery. A match whose demo was cut in the middle of a message is published now, as a truncated match (`header.is_truncated` true, every channel holds what the demo reached); before, it failed to parse and was not published. Client (POV) recordings in which a fire had gone out before its entity came back into view no longer fail to parse either.
- **2026-10-21**, values changed. A team's coach is no longer written as a player. FACEIT seats a coach on the team they coach, so a coach had roster rows, positions, status, a death every round in `player_round_stats` and more, and showed up as an extra player. Now every row whose `player_id` is a coach is dropped from every channel; rows that name a coach only in another column, such as an attacker, stay. `header.max_unique_players` and `round_end.player_count` no longer count coaches. Matches without a coach are unchanged.
- **2026-10-12**, delivery. Each match is delivered as one zip, `csds/YYYY/MM/DD/<id>.zip`, instead of 43 separate objects. Its entries are the same files under their full keys, stored without recompression, so unzipping it where `csds/` sits rebuilds the old layout; dsdk 4.1.0's `extract_adx_zips` does that, and `download_adx_dataset_revision` unzips for you. Matches processed after 21:22 UTC are zipped, so the 2026-10-12 revision holds both kinds. See [Getting the Data](./getting-the-data.md#file-layout).
- **2026-09-07**, delivery. The daily revision now closes reliably. Before, when a close failed, that day's matches were published in the next revision, so one revision could hold more than one day.
- **2026-07-08**, file format. Parquet files are compressed with ZSTD instead of GZIP. Values are unchanged; your Parquet reader needs ZSTD support.
- **2026-07-07**, columns removed. The leftover row-number column `__index_level_0__`, never listed in the index, is no longer written in most channels. `header` and `player_vector` kept it until 2026-08-22.
- **2026-07-07**, file format. Files are written by a newer Parquet library, in format version 2.6 instead of 1.0.
- **2024-08-05**, values changed. `player_id`, `attacker_id` and `assister_id`, and with them every `*_id_fixed` and merged position column, are remapped round by round to the game's controller numbering, so events join to the right player.
- **2024-08-05**, fixes. Event rows whose player cannot be identified are kept, without the player's position columns.
- **2024-07-28**, fixes. The id remapping is skipped when a match's ids are already small, as on FACEIT.
- **2024-06-06**, fixes. Demos recorded after the CS2 update of 2024-05-29 parse again. The parser library update also fixes player data that could be corrupted or missing.
- **2024-04-28**, fixes. Demos recorded after the CS2 update of 2024-04-25 parse again.
- **About 2024-02-24**, delivery. Publishing fixes after AWS changed Data Exchange permissions. Matches from the days before may have been published late.
- **2024-02-12**, delivery. No matches are dated 2024-02-08 to 2024-02-11: the CS2 update of 2024-02-06 broke demo parsing until this release.
- **2023-11-23**, values changed. In some matches player ids came out about 65,000 too high; they are corrected, so events join to the right player.
- **2023-11-05**, CS2 data begins. The first CS2 matches are published, with 30 channels, described in the [archived spec](/datascience/old/cs2/csds/spec). `item_remove`, `player_name` and `bot_takeover` have no rows. `player_vector.second_diff` and a `__index_level_0__` column in every channel are written but not listed in the index, and `header.tick_save_rate` is a fixed 21.

## Index object

- **2026-10-16**, index object. `map_ping`, `player_round_stats`, `round_facts` and `vote` carry `available` too.
- **2026-10-15**, index object. More channels carry `available`: the new `hostage_state`, `hostage_vector`, `smoke_voxel`, `world_object`, `player_command` and `player_subtick_input`, and `player_blind`, `bomb_defuse` and `other_death`, which carry it, as `true`, only when they have rows; an empty one has no `available` key.
- **2026-10-06**, index object. Every column's entry gives the type it is written as and whether it can be null, and every merged and calculated column is declared nullable. Before, most columns declared a narrower type than the one written (`int32`, `float32`) or one with no width (`int`), and merged and calculated columns declared neither.
- **2026-09-07**, index object. The `tick` channel's category is now `telemetry` (was `single_event`).
- **2026-08-22**, index object. The index stops listing 62 columns that were never written. They are the header's `protocol`, `playback_time`, `playback_ticks`, `playback_frames`, `signon_length` and `second`, and the `player_tick` and `player_player_id` entries (and their `attacker_` and `assister_` forms) in 21 event channels. Duplicate entries are gone too: `player_vector`'s velocities, `round_state.second` and several header columns.
- **2026-08-03**, index object. A channel entry can carry `available`. False means the demo did not carry that data, so an empty channel means "not recorded" rather than "nothing happened". It is set on `bot_takeover`, `bullet_damage`, `player_inputs`, `player_sound`, `rank_update` and `round_mvp`.

## bomb_action

- **2026-11-03**, fixes. No `bomb_abort_plant` row without a plant begun; rare.
- **2026-10-27**, values changed: `site`. A missing value in these text columns is null, as everywhere else in the data, instead of the text `None`. `bomb_action.site` read `None` on most of its rows, every row with no bomb site, from 2026-10-15 until this date.
- **2026-10-15**, column added: `site`. The bomb site's letter, `A` or `B`, for the site that `site_code` names. Rows with no site read the text `None` until 2026-10-27, and null since.
- **2026-10-15**, fixes. `bomb_action` has `bomb_abort_plant` rows and `bomb_defuse` has `bomb_abort_defuse` rows, on every kind of demo. CS2 never sends the game events these came from, so no match had one before.
- **2026-10-15**, fixes. Recordings from servers that restrict GOTV (`header.is_gotv_recording` true, as on tournament servers) have flashes, bomb plants, defuses and other deaths. They don't carry those game events, so the channels were empty; the rows now come from what the game's entities record. On such recordings `bomb_action.site_code` and `entity_id` are null on plant rows, and `other_death` carries only `other_type` and `attacker_id`.
- **2026-10-06**, types changed: `event_type`. Written as the column's own type when a match has no value for it or the channel is empty. Before, such a column was written with Parquet's null type, so its type changed from match to match.
- **2026-10-05**, fixes: `player_id`. Set on `bomb_pickup` rows. It was null on all of them, so those rows joined to no player and carried no player position.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.

## bomb_defuse

- **2026-10-15**, fixes. `bomb_action` has `bomb_abort_plant` rows and `bomb_defuse` has `bomb_abort_defuse` rows, on every kind of demo. CS2 never sends the game events these came from, so no match had one before.
- **2026-10-15**, fixes. Recordings from servers that restrict GOTV (`header.is_gotv_recording` true, as on tournament servers) have flashes, bomb plants, defuses and other deaths. They don't carry those game events, so the channels were empty; the rows now come from what the game's entities record. On such recordings `bomb_action.site_code` and `entity_id` are null on plant rows, and `other_death` carries only `other_type` and `attacker_id`.
- **2026-10-06**, types changed: `event_type`. Written as the column's own type when a match has no value for it or the channel is empty. Before, such a column was written with Parquet's null type, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2026-08-22**, types changed: `has_kit`. Was int64 holding 0 or 1, now bool, as the index always declared. Still nullable.

## bomb_state

- **2026-10-27**, values changed: `site`. A missing value in these text columns is null, as everywhere else in the data, instead of the text `None`. `bomb_action.site` read `None` on most of its rows, every row with no bomb site, from 2026-10-15 until this date.
- **2026-10-15**, columns added: `x_pos`, `y_pos`, `z_pos`, `timer_seconds`, `timer_ends_at_tick`, `explode_at_tick`. On the `bomb_planted` rows, null on the others: where the planted bomb lies, its timer in seconds, the tick the timer runs out (the plant's tick plus the timer) and the tick `bomb_exploded` fires if nobody defuses (one second later).
- **2026-10-15**, column added: `site`. The bomb site's letter, `A` or `B`, for the site that `site_code` names. Rows with no site read the text `None` until 2026-10-27, and null since.
- **2026-10-06**, types changed: `event_type`. Written as the column's own type when a match has no value for it or the channel is empty. Before, such a column was written with Parquet's null type, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.

## bot_takeover

- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2026-08-03**, column added: `is_controlling`. True when a player takes over a bot, false when they give it back. `bot_takeover` has rows for the first time in CS2 data.
- **2026-08-03**, index object. A channel entry can carry `available`. False means the demo did not carry that data, so an empty channel means "not recorded" rather than "nothing happened". It is set on `bot_takeover`, `bullet_damage`, `player_inputs`, `player_sound`, `rank_update` and `round_mvp`.

## bullet_damage

- **2026-10-15**, columns added: `shoot_ang_x`, `shoot_ang_y`, `shoot_ang_z`, `aim_punch_x`, `aim_punch_y`, `aim_punch_z`, `attack_tick`, `attack_tick_frac`, `render_tick`, `render_tick_frac`, `inaccuracy_total`, `inaccuracy_move`, `inaccuracy_air`, `recoil_index`, `damage_type`. Fifteen more keys of the game's bullet damage event: the shot's angles (`shoot_ang_*`), the aim punch at the shot (`aim_punch_*`), when the player clicked and when the shot was drawn (`attack_tick`, `render_tick` and their `_frac`), the shot's inaccuracy and its movement and air parts, `recoil_index` and `damage_type`.
- **2026-10-05**, fixes: `num_penetrations`. Counts the surfaces the bullet went through. It was 0 on every row.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2026-08-03**, channel added. Per-bullet detail for each `player_hurt`: distance, damage direction, penetrations, and no-scope and in-air flags. Valve matchmaking demos only.
- **2026-08-03**, index object. A channel entry can carry `available`. False means the demo did not carry that data, so an empty channel means "not recorded" rather than "nothing happened". It is set on `bot_takeover`, `bullet_damage`, `player_inputs`, `player_sound`, `rank_update` and `round_mvp`.

## convar

- **2026-11-22**, values changed: `value`. The value of `mp_guardian_bomb_plant_custom_x_mark_location` reads `redacted` in the published data. FACEIT servers put their match id there, and the match id leads to the match and its players (see [PII Removal](./pii-removal.md)). FACEIT matches processed from 2026-10-15 until this date carry it as the server sent it.
- **2026-10-15**, channel added. Every setting the game server sent, one row per setting each time the server sent it, in the order sent: `round`, `tick`, `name` and `value` (the server's own string). Valve matchmaking demos send 41 to 47 rows at the start, all at tick 0 except the server's session id, a few dozen ticks later; FACEIT and league servers send 86 to 90 rows, and on FACEIT the match rules (`mp_startmoney`, cash awards) arrive mid-match after the warmup configuration. The setting in effect at a tick is the last row for that name at or before it. The server's session id (`steamworks_sessionid_server`) is redacted in the published data. Matches processed before this date don't have the channel.

## grenade_bounce

- **2026-10-05**, column added: `grenade_id`. One id per thrown grenade for the whole match (int64). Join the three grenade channels on it. From parser 5.6.0 the grenades are numbered 1, 2, 3 in the order the parser first meets them, so a match parsed again gets the same ids; parser 5.5.0, in production for part of 2026-10-05, drew them at random on each parse. `entity_id` is reused within a match, so grouping on it can merge different grenades. It can be null on `grenade_state`.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-08-03**, channel added. Every surface a thrown grenade hit.

## grenade_state

- **2026-10-15**, column added: `thrower_id`. The player who threw the grenade, on every row: `player_id` where the event names one, otherwise the player the grenade's entity resolves to; null when neither does. `decoy_started` rows name their thrower only here; their `player_id` stays 0.
- **2026-10-05**, column added: `grenade_id`. One id per thrown grenade for the whole match (int64). Join the three grenade channels on it. From parser 5.6.0 the grenades are numbered 1, 2, 3 in the order the parser first meets them, so a match parsed again gets the same ids; parser 5.5.0, in production for part of 2026-10-05, drew them at random on each parse. `entity_id` is reused within a match, so grouping on it can merge different grenades. It can be null on `grenade_state`.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2026-10-05**, values changed: `tick_throw`. Null where no throw was matched, not 0, -2 or -3. Declared nullable.
- **2026-10-03**, fixes: `entity_id_fixed`. A decoy with no `decoy_started` event keeps its -2 instead of being overwritten.
- **2026-06-05**, fixes: `entity_id_fixed`. -2 for a decoy with more than one start event. Such matches used to fail processing and were not published.

## grenade_vector

- **2026-10-15**, columns added: `vel_x`, `vel_y`, `vel_z`, `origin_x`, `origin_y`, `origin_z`, `thrower_vel_x`, `thrower_vel_y`, `thrower_vel_z`. How each grenade was thrown, on its first row: its velocity (`vel_*`) and position (`origin_*`) as it left the thrower's hand, and the thrower's own velocity (`thrower_vel_*`). Null on the grenade's later rows.
- **2026-10-05**, column added: `grenade_id`. One id per thrown grenade for the whole match (int64). Join the three grenade channels on it. From parser 5.6.0 the grenades are numbered 1, 2, 3 in the order the parser first meets them, so a match parsed again gets the same ids; parser 5.5.0, in production for part of 2026-10-05, drew them at random on each parse. `entity_id` is reused within a match, so grouping on it can merge different grenades. It can be null on `grenade_state`.
- **2026-10-05**, column added: `grenade_weapon_code`. The grenade's Valve item id (int64): 43 flashbang, 44 HE grenade, 45 smoke grenade, 46 molotov, 47 decoy and 48 incendiary. These are the same codes every other `*_weapon_code` column uses.
- **2026-10-05**, column removed: `grenade_type_code`. It held the parser library's own grenade numbering, 501 to 506, which collides with the item ids of knives. Read `grenade_weapon_code` instead.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-08-03**, channel added. The flight path of each thrown grenade, a row whenever its position changed.

## header

- **2026-12-13**, columns added: `server_region`, `continent`. Where the game server was, read from `server_name`. Both are strings. `server_region` is the region word in a Valve server's name, such as `eu_west`, `london`, or `south_america`, and null for FACEIT and league servers, whose names give no region. `continent` is its continent: `europe`, `north_america`, `south_america`, `asia`, or `australia`, and null when `server_region` is null or is a Valve region word the converter doesn't know yet. Matches processed before this date don't have them. See the [spec](./spec.md#header---header).
- **2026-12-02**, columns added: `visibility_map_version`, `visibility_source`. `visibility_map_version` names the map geometry `player_visibility` was computed against (`<map_name>/<n>`), and `visibility_source` what it is (`collision_model`). Both strings, null where the channel wasn't computed.
- **2026-10-16**, columns added: `round_time`, `objective`. `round_time` is the round length in seconds that the game itself reports (115 on most maps, 90 in wingman), nullable. It is the value most of the match's rounds started with. It is not always `round_time_defuse` times 60: on FACEIT and league servers the first round starts under a warmup configuration (two minutes) and the match rules (1.92 minutes, 115 seconds) are applied a few thousand ticks in, so `round_time_defuse` can hold the warmup value while `round_time` holds the one the match was played with. `objective` is what the map asks of the players: `bomb`, `hostage`, `none` or `both`, nullable. Matches processed before this date have both as null or missing.
- **2026-10-16**, column added: `patch_version`. Integer: the network protocol of the game build that recorded the demo (14176 to 14181 on the matches checked). `build_num` is the game build. This is a real value, unlike the old `network_protocol` column, which was always 1234 and was removed in parser 5.6.0.
- **2026-10-16**, columns added: `is_pov_recording`, `is_truncated`. Booleans. `is_pov_recording` is true for a recording made on a player's own computer rather than on a server. `is_truncated` is true when the demo ended early: every table holds what the demo reached, and the match is incomplete. Until parser 7.2.0 (2026-11-03), a demo cut in the middle of a message was rejected instead and not delivered.
- **2026-10-15**, columns added: `is_queued_matchmaking`, `queued_matchmaking_mode`. Nullable. `is_queued_matchmaking` is true when Valve's matchmaker queued the lobby (Premier, competitive, wingman) and false on FACEIT and league servers. `queued_matchmaking_mode` is 1 for Premier and 0 for the others. Both come from the game itself rather than from rank types and row counts.
- **2026-10-15**, column added: `server_start_tick`. Integer, nullable: the game server's tick when the recording's tick 0 was recorded, which differs from match to match. The game counts some times from the server's start; the converter uses this to put `player_status.progress_bar_start`, `last_injury_time` and `deploy_tick` on the recording's clock. Null on a demo with no server tick messages.
- **2026-10-15**, column removed: `bomb_time`. **Breaking:** no longer written, so code that reads it breaks. It came from a server setting that no CS2 demo carries, so it was null in every match; the bomb's timer is on `bomb_state`'s plant rows now.
- **2026-10-06**, types changed: `bomb_time`, `ppp_version`, `rushb_version`. Written as the column's own type when a match has no value for it or the channel is empty. Before, such a column was written with Parquet's null type, so its type changed from match to match.
- **2026-10-05**, column added: `rank_type`. The ladder the match was played on (int64), the rank type its players carry: 7 Wingman, 11 Premier, 12 Competitive; 0 when nobody is ranked; -1 off Valve's ladders, as on FACEIT. Null when the demo has no player information.
- **2026-10-05**, column removed: `network_protocol`. It was 1234 in every match, a fixed value rather than the demo's.
- **2026-10-03**, values changed: `t_starters_avg_rank`, `ct_starters_avg_rank`, `t_starters_avg_wins`, `ct_starters_avg_wins`. Averaged over the first half's players only, rounds up to `max_rounds / 2` (12, or 8 in Wingman). Before, CS:GO's 15-round half was used, which mixed in the other team's players, so both teams often got the same average. A team with no players is now null instead of -1.
- **2026-10-03**, values changed: `t_starters_score_final`, `ct_starters_score_final`. Each starting team's own final score, followed through the half-time and overtime side swaps. Before, it was the larger of the side scores, which could give a team the other team's score.
- **2026-10-03**, values changed: `tick_save_rate`. Now 64, since every tick is kept. It was a fixed 21 that did not describe the data.
- **2026-09-07**, columns added: `freeze_time`, `round_time_defuse`, `bomb_time`, `max_rounds`. The server's own settings for freeze time (seconds), round time (minutes), bomb timer (seconds) and maximum rounds. Null when the demo does not record the setting; `bomb_time` has been null in every match checked.
- **2026-08-22**, column added: `is_gotv_recording`. True when the match was recorded with GOTV transmission restricted, as on tournament servers. Such matches lack the per-player channels GOTV restricts, such as `player_footstep` and `item_equip`.
- **2026-08-22**, column added: `is_wingman`. True for a Wingman match.
- **2026-08-22**, column added: `max_unique_players`. Distinct human players over the whole match. Above the lobby size when someone was substituted or came back on another account.
- **2026-08-22**, column removed: `__index_level_0__`. A leftover row-number column, never listed in the index, is gone from the last two channels that still had it.
- **2026-08-22**, index object. The index stops listing 62 columns that were never written. They are the header's `protocol`, `playback_time`, `playback_ticks`, `playback_frames`, `signon_length` and `second`, and the `player_tick` and `player_player_id` entries (and their `attacker_` and `assister_` forms) in 21 event channels. Duplicate entries are gone too: `player_vector`'s velocities, `round_state.second` and several header columns.
- **2026-06-05**, values changed: `providence`. A match without the platform's metadata file is now published, without these columns. Before, it failed processing and was not published.
- **2026-01-25**, values changed: `network_protocol`. Always 1234; the demo no longer provides a meaningful value.
- **2024-07-07**, column added: `unique_steamids`. Number of distinct players in `player_personal`.
- **2024-07-07**, fixes: `t_starters_score_final`, `ct_starters_score_final`. Missing scores no longer spoil the result.

## hostage_state

- **2026-10-27**, values changed: `old_state`. A missing value in these text columns is null, as everywhere else in the data, instead of the text `None`. `bomb_action.site` read `None` on most of its rows, every row with no bomb site, from 2026-10-15 until this date.
- **2026-10-15**, channel added. Hostages, on hostage maps: `hostage_vector` has each hostage's position, state, health and carrier every tick, and `hostage_state` a row each time a hostage changes state (picked up, carried, dropped, rescued, killed) or is hurt, with the player involved. Both are empty on bomb maps. Matches processed before this date don't have the channels.

## hostage_vector

- **2026-10-15**, channel added. Hostages, on hostage maps: `hostage_vector` has each hostage's position, state, health and carrier every tick, and `hostage_state` a row each time a hostage changes state (picked up, carried, dropped, rescued, killed) or is hurt, with the player involved. Both are empty on bomb maps. Matches processed before this date don't have the channels.

## item_dropped

- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2026-08-03**, channel added. A weapon leaving a player's hands, with the reason (`death`, `replaced` or `manual`).

## item_equip

- **2026-10-15**, column added: `def_index`. Back, now with the real item id, read from the weapon itself; it was removed on 2026-10-05 because CS2's equip event always sends 0. It tells apart the weapons that share a name: `hkp2000` is the P2000 (32) or the USP-S (61), `m4a1` the M4A4 (16) or the M4A1-S (60), `mp7` the MP7 (33) or the MP5-SD (23), and `deagle` the Desert Eagle (1) or the R8 (64). Null when no weapon settles it.
- **2026-10-05**, column removed: `def_index`. It was 0 on every row, because CS2's equip event carries no item id. `item_pickup.def_index` carries it.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.

## item_pickup

- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.

## item_refund

- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2026-08-03**, channel added. Buy refunds.

## item_remove (removed 2026-08-03)

- **2026-08-03**, channel removed. It never had rows in CS2 data; it was a placeholder kept from CS:GO.

## map_ping

- **2026-10-16**, channel added. One row per marker a player placed with the ping button, not network latency (that is `player_status.ping`): when and where it appeared, the player who placed it, `ping_type`, and `is_urgent` when the player pressed again to make it urgent. Matches processed before this date don't have the channel.

## molotov_fire

- **2026-11-03**, values changed. Rarely, an inferno's not-burning rows come a little earlier (78 ticks on the one match seen), because the library now reports that inferno's end earlier.
- **2026-10-27**, file format. Rows come out in the same order on every parse of a demo: when several fires change on the same tick, their rows follow the fire's entity id. Before, that order could differ between two parses of one demo. The rows and their values are unchanged.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-08-22**, column added: `entity_id_fixed`. The `molotov_state.entity_id_fixed` of the fire this flame belongs to, or -1 if unmatched. Join on this, not on `entity_id`, which the game reuses.
- **2026-08-03**, channel added. Each flame of each molotov or incendiary fire, when it ignites and when it goes out.

## molotov_state

- **2026-10-06**, types changed: `was_extinguished_by_smoke`, `was_extinguished_by_thrown_smoke`, `was_thrown_into_smoke`. Booleans, not 0 and 1. They describe a burn, so they are null, not 0, on every row but `inferno_startburn`.
- **2026-10-05**, column added: `extinguisher_not_found`. True where the fire ended early but no smoke was near enough to credit (bool). Before, `extinguisher_id`, `extinguisher_id_fixed`, `smoke_entity_id` and `smoke_entity_id_fixed` held -2 there.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2026-10-05**, values changed: `player_id`, `player_id_fixed`, `tick_throw`, `burn_duration`. Null, not -1, where no thrower was found: every `inferno_expire` row, and a round whose throws and fires don't pair up. `burn_duration` is null on `inferno_expire` rows; every start row still has one. Declared nullable.
- **2026-10-05**, values changed: `extinguisher_id`, `extinguisher_id_fixed`, `smoke_entity_id`, `smoke_entity_id_fixed`. Null on `inferno_expire` rows and where nobody put the fire out, not -1 or 0; the -2 moved to `extinguisher_not_found`. A real player 0 who put a fire out keeps `extinguisher_id` 0, where before it read the same as nobody. Declared nullable.
- **2026-08-22**, column added: `smoke_entity_id_fixed`. Joinable id of the smoke that put the fire out, matching its `grenade_state.entity_id_fixed`. It is 0 when the fire was not put out and -2 when no smoke was found. `smoke_entity_id` is the raw id, which the game reuses within a match.
- **2026-08-22**, column added: `fraction_extinguished`. Share of the fire's flames, 0 to 1, that a smoke put out.
- **2026-08-22**, column added: `was_thrown_into_smoke`. 1 when the molotov or incendiary landed inside a smoke that was already up.
- **2026-08-22**, values changed: `was_extinguished_by_smoke`. No longer set for every incendiary that simply burned out. Reads 0 rather than -1 when the fire was not put out. Where `molotov_fire` is present, a fire counts as put out when any of its flames was, so partial extinguishes count. Smokes are taken to last 17.47 seconds (was 17).
- **2026-08-22**, values changed: `extinguisher_id`, `extinguisher_id_fixed`, `smoke_entity_id`. Only a smoke within 250 units of the fire is credited; otherwise -2. Before, smokes far from the fire were credited (the median was over 1,000 units away).
- **2026-08-22**, values changed: `was_extinguished_by_thrown_smoke`. Written in every match, as 0 or 1. Before, it was listed in the index but written only in some matches, and was never 1.

## other_death

- **2026-10-15**, fixes. Recordings from servers that restrict GOTV (`header.is_gotv_recording` true, as on tournament servers) have flashes, bomb plants, defuses and other deaths. They don't carry those game events, so the channels were empty; the rows now come from what the game's entities record. On such recordings `bomb_action.site_code` and `entity_id` are null on plant rows, and `other_death` carries only `other_type` and `attacker_id`.
- **2026-10-06**, types changed: `other_type`, `weapon_name`. Written as the column's own type when a match has no value for it or the channel is empty. Before, such a column was written with Parquet's null type, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2026-10-05**, values changed: `attacker_id`, `attacker_id_fixed`. Null where there is no attacker or assister, not 65535. Declared nullable.
- **2026-08-22**, types changed: `is_attacker_blind`, `is_noscope`, `is_through_smoke`. Was int64 holding 0 or 1, now bool, as the index always declared. Still nullable.

## pause_state

- **2026-10-15**, channel added. One start row and one end row per pause: `timeout_*` for a tactical timeout, `technical_pause_*` for a technical pause and `pause_*` for any other. `team_code` is the side that called it, `t_timeouts_left` and `ct_timeouts_left` count each side's tactical timeouts left, and `remaining_seconds` is the calling side's timeout clock. Most matchmaking matches have no rows. Matches processed before this date don't have the channel.

## player_action (removed 2026-08-03)

- **2026-08-03**, channel removed. Empty since CS2 demos stopped carrying these events (see 2026-01-22).
- **About 2026-01-22**, Change in CS2 demos. CS2 demos stopped carrying these events around this date; most matches from here on have no rows. The channel was removed on 2026-08-03.

## player_blind

- **2026-10-15**, fixes. Recordings from servers that restrict GOTV (`header.is_gotv_recording` true, as on tournament servers) have flashes, bomb plants, defuses and other deaths. They don't carry those game events, so the channels were empty; the rows now come from what the game's entities record. On such recordings `bomb_action.site_code` and `entity_id` are null on plant rows, and `other_death` carries only `other_type` and `attacker_id`.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2023-12-09**, values changed. Keeps only flashes on players alive at that tick. CS2 also reports flashes on dead and spectating players.

## player_chat

- **2026-10-06**, types changed: `text`. Written as the column's own type when a match has no value for it or the channel is empty. Before, such a column was written with Parquet's null type, so its type changed from match to match.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2026-08-22**, types changed: `is_chat_all`. Was int64 holding 0 or 1, now bool, as the index always declared. Still nullable.
- **2026-08-03**, channel added. In-game chat. `text` reads `redacted` in the published data.

## player_command

- **2026-11-03**, fixes. Have the user commands a player sends as deltas before their first full command: a few more rows in round 1 on some matches.
- **2026-10-15**, channel added. One row per user command, what each player's game sent the server for one tick, about a million rows a match. `mouse_dx` and `mouse_dy` are the mouse movement in raw counts, `forward_move` and `left_move` the movement keys (−1, 0 or 1), `weapon_select` the weapon switched to (0 when none), and `command_number` counts each player's commands. The view angles and held buttons are in `player_vector` and `player_inputs`. Matches processed before this date, and older CS2 recordings without full user commands, have no rows.

## player_connect

- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-08-03**, channel added. Player and bot connects, warm-up included.

## player_death

- **2026-10-15**, columns added: `distance`, `is_attacker_in_air`, `hit_box_code`, `health_removed`, `armor_removed`, `attacker_id_pawn`, `assister_id_pawn`, `wipe`. The killing hit's details from the same game event: `distance`, `is_attacker_in_air`, `hit_box_code`, and `health_removed` and `armor_removed` as `player_hurt` reports them, plus the attacker's and the assister's pawn entity indexes and `wipe`, the event's own key (0 on every death checked, so it doesn't mark aces). Each is null when the event lacks its key.
- **2026-10-05**, types changed: `player_id_fixed`, `attacker_id_fixed`, `assister_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2026-10-05**, values changed: `attacker_id`, `attacker_id_fixed`, `assister_id`, `assister_id_fixed`. Null where there is no attacker or assister, not 65535. Declared nullable.
- **2026-08-22**, types changed: `is_attacker_blind`, `is_flash_assist`, `is_noscope`, `is_through_smoke`. Was int64 holding 0 or 1, now bool, as the index always declared. Still nullable.

## player_disconnect

- **2026-10-06**, types changed: `disconnect_reason`. Written as the column's own type when a match has no value for it or the channel is empty. Before, such a column was written with Parquet's null type, so its type changed from match to match.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.

## player_footstep

- **2026-10-15**, fixes. One row per player, kind and tick. A step the game played twice on one tick, at a jump or a landing, was two rows (about 1 step in 300) and is now one. `player_sound` still has a row for every time the game played it.
- **2026-10-15**, columns added: `player_x_pos`, `player_y_pos`, `player_z_pos`, `player_x_vel`, `player_y_vel`, `player_z_vel`, `player_phi_ang`, `player_theta_ang`, `player_weapon_code`, `player_team_code`. The player's position, velocity, view angles, weapon and team at the row's tick, merged from `player_vector` as on the other player events, so each step, jump and landing has a place. Null where `player_vector` has no row for that player and tick, about 1 row in 20,000 on a 50-match sample.
- **2026-10-12**, values changed. **Breaking:** Holds every step, jump and landing a player was heard making, about 10,000 rows a match instead of about 560. The rows now come from the sounds the game played. Before, the channel came from a game event that CS2 fires almost only on jumps and landings: of 28,080 such rows on a 50-match sample, 1 was a running step. Code that read every row as a jump or a landing must now filter on the new `kind` column. A step the game played twice on one tick, at a jump or a landing, is two rows (about 1 step in 300). Matches parsed before this date keep the old channel.
- **2026-10-12**, columns added: `kind`, `surface`. Strings. `kind` is `step`, `jump` or `land`. `surface` is what was stepped or landed on (`Concrete`, `Sand`, `Wood` and so on), and empty for a jump.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.

## player_hurt

- **2026-10-15**, columns added: `health_taken`, `armor_taken`. The health and armor each hit actually took. `health_removed` and `armor_removed` still hold what the game event reports, which can differ: since CS2's update of 2025-10-16 a hit can take one health point more than it reports, and a killing hit reports more than the health the victim had left.
- **2026-10-05**, types changed: `player_id_fixed`, `attacker_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2026-10-05**, values changed: `attacker_id`, `attacker_id_fixed`. Null where there is no attacker or assister, not 65535. Declared nullable.
- **2026-10-05**, values changed: `weapon_name`. Null for damage with no weapon, not an empty string.

## player_info

- **2026-10-15**, columns added: `game_rank_if_win`, `game_rank_if_loss`, `game_rank_if_tie`. Integers, nullable: the rating the game itself predicts the player will hold after the match if their team wins, loses or ties, the "+N / -N" on the Premier scoreboard. Set once at the start of the match, so every round repeats them. 0 outside Premier, as on FACEIT and league demos.
- **2026-10-05**, fixes. Every player who spawns in a round that reaches freeze end has a row for that round. Before, a player missing from the round's roster, such as one who joined or reconnected late, had none, so their rows in that round joined to no player.
- **2026-10-03**, fixes: `rank_platform`, `elo_platform`. On FACEIT matches, each player's FACEIT level and Elo now belong to the right player. Before, they were matched by row position and could be another player's.
- **2026-09-07**, column added: `player_controller_id`. The player's controller id, as already in `player_status` and `player_personal`. Tells apart two players who share a `player_id` in one round.
- **2026-09-07**, fixes. A match in which two different players share a `round` and `player_id_fixed` now fails processing and is not published.
- **2026-07-07**, column added: `rank_type`. Which ladder `rank` is on: 11 Premier (CS Rating), 12 Competitive (skill group 0 to 18), 7 Wingman; 0 or -1 when unknown. Every player in a match has the same value.
- **2026-07-07**, column added: `elo_platform`. The player's FACEIT Elo, on FACEIT matches only. The column is absent from other matches.
- **2026-06-05**, values changed: `rank_raw`, `rank_platform`. A match without the platform's metadata file is now published, without these columns. Before, it failed processing and was not published.
- **2024-02-12**, fixes: `team_code`. The parser library update fixes players who could be given the wrong team, and disconnected players who were still treated as playing.

## player_inputs

- **2026-11-03**, fixes. Have the user commands a player sends as deltas before their first full command: a few more rows in round 1 on some matches.
- **2026-10-12**, fixes. Has rows again, on every kind of demo: which buttons each player held, a row whenever that changed (6,600 to 82,000 rows a match across a 50-match sample). The CS2 update of 2026-07-09 removed the player property the parser read them from, so the channel, added on 2026-08-03, has been empty on every match recorded since that update, whatever its source; the 2026-08-03 entry's "empty on Valve matchmaking demos" understated it. Parser 5.7.0 (demoinfocs-golang v6) rebuilds the button state from the user commands the demo carries. Matches parsed before this date keep their empty channel.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2026-08-03**, channel added. Which buttons each player held, a row whenever that changed. Empty on Valve matchmaking demos, which do not carry it.
- **2026-08-03**, index object. A channel entry can carry `available`. False means the demo did not carry that data, so an empty channel means "not recorded" rather than "nothing happened". It is set on `bot_takeover`, `bullet_damage`, `player_inputs`, `player_sound`, `rank_update` and `round_mvp`.

## player_name

- **2026-11-03**, fixes. Rare: where the old library read a player-info entry under the wrong slot, one player took another's name and Steam ID for a few rounds and the other's name reverted to a stale one. The entry is read under its own slot now. Players' names are otherwise unchanged: the parser keeps the name each player connected with, as before.
- **2026-10-06**, types changed: `name_new`, `name_old`. Written as the column's own type when a match has no value for it or the channel is empty. Before, such a column was written with Parquet's null type, so its type changed from match to match.
- **2026-08-03**, values changed. Records name changes. It had no rows in any CS2 data before.

## player_personal

- **2026-11-03**, fixes: `steam_id`, `name`. Rare: where the old library read a player-info entry under the wrong slot, one player took another's name and Steam ID for a few rounds and the other's name reverted to a stale one. The entry is read under its own slot now. Players' names are otherwise unchanged: the parser keeps the name each player connected with, as before.
- **2026-10-15**, columns added: `crosshair_code`, `viewmodel_offset_x`, `viewmodel_offset_y`, `viewmodel_offset_z`, `viewmodel_fov`. Each player's crosshair code and viewmodel settings. All five are redacted in the published data: `crosshair_code` reads `redacted` and the viewmodel settings are null (see [PII Removal](./pii-removal.md)).
- **2026-10-05**, fixes. Every player who spawns in a round that reaches freeze end has a row for that round. Before, a player missing from the round's roster, such as one who joined or reconnected late, had none, so their rows in that round joined to no player.
- **2026-06-07**, fixes: `player_id`. When a round records the same `player_id` for two players, the player's controller id is used instead. A match that would still have duplicate `tick` and `player_id_fixed` rows fails processing and is not published.
- **2023-12-09**, column added: `player_controller_id`. The player's controller id, stable for a player slot. Joins `player_status` rows to `player_personal`.

## player_round_stats

- **2026-10-16**, channel added. The game's own scoreboard numbers, one row per player per round: `kills`, `deaths`, `assists`, `headshot_kills`, `damage` (the health actually taken from enemies), `utility_damage`, `enemies_flashed`, `equipment_value`, `money_saved`, `kill_reward`, `cash_earned`, `live_time` and `objective` for that round, and the running match totals `total_damage` and `total_utility_damage`. The server keeps 30 rounds of them, so the per-round columns are null after round 30. Matches processed before this date don't have the channel.

## player_sound

- **2026-11-03**, fixes: `source`, `player_id`. A sound from an entity whose index the server had reused was credited to the stale weapon the parser library still kept at that index, and so to that weapon's last owner. Fixed in the library: about 0.7% of rows change, nearly all grenade sounds whose `source` moves from `weapon` to `grenade`, some of them to another `player_id`. Row counts are unchanged.
- **2026-10-15**, fixes: `player_id`, `source`. Set on more sounds. A sound whose source reaches the recording later in the same tick, such as a bought weapon or a molotov's fire, gets its player and its `source`, and an armor purchase goes to the player whose armor rose on that tick. Before, both had no player and `source` `other`. On a 50-match sample, `other` fell from 3.3% of sounds to 0.8%, and 21,250 sounds gained a player; no sound that had a player changed, and no rows were added or removed.
- **2026-10-12**, values changed. Holds every sound the game played, about 16,000 rows a match: each player's steps, jumps and landings, pickups and damage heard by others, and the world's and the grenades' sounds. Before, it came from the `player_sound` game event, which most demos don't carry, so the channel was empty on most matches. Its `available` flag in the index object is now true on every demo that carries the game's sound messages. A demo with none falls back to the game event, one row per event with `sound` `player_sound`. A sound the game played twice on one tick is two rows.
- **2026-10-12**, columns added: `sound`, `source`. Strings. `sound` is the game's name for the sound (`Player.PickupWeapon`), or its hash as 8 hex digits when the parser's list of names lacks it. `source` says what made it: `player`, `weapon` (one a player carries), `grenade`, `world` or `other`.
- **2026-10-12**, columns removed: `radius`, `duration`, `is_step`. **Breaking:** no longer written, so code that reads them breaks. They came from the `player_sound` game event, which most demos don't carry.
- **2026-10-12**, types changed: `player_id`. Now nullable, and null when no player is known, as for world sounds and about 3% of sounds whose source had not reached the recording when the sound did. The merged position columns are null with it.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2026-08-03**, channel added. Sounds a player made and how far they carried. Empty on Valve matchmaking demos, which do not carry it.
- **2026-08-03**, index object. A channel entry can carry `available`. False means the demo did not carry that data, so an empty channel means "not recorded" rather than "nothing happened". It is set on `bot_takeover`, `bullet_damage`, `player_inputs`, `player_sound`, `rank_update` and `round_mvp`.

## player_spawn

- **2026-10-27**, fixes. Round 1 has its spawn rows. The game respawns every player just before round 1 starts, and those rows used to be cut along with the warmup, so round 1 had none. Their position, velocity, angle, weapon and team columns come from the player's first `player_vector` row of the round, where they stand frozen at the start.
- **2026-10-27**, fixes: `player_id_fixed`. Set on the spawns of a round with no roster, which is a round that ends in freeze time, as a surrender does. It takes the player from the last earlier round whose roster lists the `player_id`, and stays null when none does or when that `player_id` disconnected in between.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2026-10-05**, fixes: `round`. The round the player spawned into. Before, many rows carried the round before it (7,913 in our 50 test matches).

## player_status

- **2026-11-03**, column added: `is_silent_reload`. Boolean, nullable: true while the player's held weapon is reloading silently. CS2's update of 2026-09-22 lets a player reload silently, and more slowly, by holding the reload key. It is true only while the weapon is in a reload (`is_in_reload`), from the moment the game marks the reload silent, about a quarter of a second in. A silent reload's magazine lands up to twice as late as a normal one's. It is null when no weapon is held, and on every match recorded before the 2026-09-22 update, since those demos don't carry the game's flag. Matches processed before this date don't have the column.
- **2026-10-21**, column removed: `is_spotted`. **Breaking:** no longer written, so code that reads it breaks. It was the game's own "spotted" flag on each player, and it proved unreliable as a sign of who could see whom: checked against real kills, it was never set for one victim who was being shot, and set only a fraction of a second before another kill. Matches published earlier keep the column. Some later manifests still list it, with origin `replay-deleted` and no data behind it.
- **2026-10-15**, columns added: `progress_bar_start`, `progress_bar_duration`, `last_injury_time`, `is_in_reload`, `reserve_ammo`, `deploy_tick`. The player's and the held weapon's own state, all nullable. `progress_bar_start` and `progress_bar_duration` are the defuse progress bar. `progress_bar_start` is when the player's last defuse began, in seconds on the clock of `second`, and keeps that value after the defuse ends. `progress_bar_duration` is the bar's length in seconds while it shows (10, or 5 with a kit) and negative otherwise. CS2 doesn't use the bar for planting. `last_injury_time` is when the player last took damage, on the clock of `second`. Both times are null until first set. `is_in_reload` is the held weapon's reload flag; unlike `is_reloading` it falls as soon as a reload stops, and about a third of reloads end early in a weapon switch. `reserve_ammo` is the held weapon's reserve and drops by one magazine per completed reload; null for knives, grenades and equipment. `deploy_tick` is the tick the held weapon was drawn, joinable on `tick`.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, types changed. Written compactly, with the same values. Each integer column is the smallest signed type that holds it, `int8`, `int16` or `int32`, where it was `int64`. The floats read from the demo are `float32`, where they were `double`. `place_name` is dictionary-encoded. The spec's tables give every column's type. pandas reads nullable `Int8`, `Int16` or `Int32` where it read `Int64`, and a category for `place_name`. Element-wise arithmetic stays narrow and can wrap (with `int16` `money`, `money * 5` gives 14,464 for 16,000), so cast to a wider type first. How to read old and new files together is in [The player tables](./spec.md#the-player-tables).
- **2026-10-05**, file format. Rows are sorted by `player_id`, then `tick`, where they were in tick order; sort by `tick`, then `player_id`, for tick order. The floats are stored with Parquet's byte stream split encoding, which fastparquet can't read. pyarrow (pandas' default engine), polars and DuckDB read both the old and the new files.
- **2026-10-05**, fixes: `inv_flashbang`, `equipment_value_calc`. `inv_flashbang` counts the flashbangs held, up to 2, and drops to 0 at the throw of the last one. Before, it read 1 for two flashbangs and could stay at 1 for about 0.7 seconds after the throw. `equipment_value_calc`, which counts them, follows.
- **2026-08-22**, column added: `is_reloading`. Whether the player is reloading (bool). Replaces `reload_visually_complete`.
- **2026-08-22**, column removed: `reload_visually_complete`. Null on every row since 2025-08-21. Use `is_reloading`.
- **2026-08-22**, types changed: `burst_mode`, `is_silenced`. Was int64 holding 0 or 1, now bool, as the index always declared. Still nullable.
- **2026-06-07**, fixes: `player_id`. When a round records the same `player_id` for two players, the player's controller id is used instead. A match that would still have duplicate `tick` and `player_id_fixed` rows fails processing and is not published.
- **2025-08-21**, values changed: `reload_visually_complete`. No longer filled, so null on every row. Removed on 2026-08-22 in favour of `is_reloading`.
- **2023-12-09**, column added: `player_controller_id`. The player's controller id, stable for a player slot. Joins `player_status` rows to `player_personal`.

## player_subtick_input

- **2026-11-03**, fixes. Have the user commands a player sends as deltas before their first full command: a few more rows in round 1 on some matches.
- **2026-10-15**, channel added. One row per sub-tick step inside a user command: a button pressed or released (`button`, the bit as in `player_inputs.buttons_mask`, and `pressed`), and `when`, the moment within the tick as a fraction of it. Steps that carry only analog movement have `button` 0. Matches processed before this date, and older CS2 recordings without full user commands, have no rows.

## player_vector

- **2026-10-15**, columns added: `is_airborne`, `x_vel_engine`, `y_vel_engine`, `z_vel_engine`, `shots_fired`, `velocity_modifier`, `view_offset_z`. The game's own movement and spray state for each player on each tick, all nullable. `is_airborne` is true when nothing is under the player's feet. `x_vel_engine`, `y_vel_engine` and `z_vel_engine` are the game's velocity at the tick, in units a second. dsdk's `x_vel`, `y_vel` and `z_vel`, which it calculates from positions, describe the move into the tick, half a tick earlier, so the two disagree most after missed ticks, on stairs and in the air. `shots_fired` counts the shots of the current spray and drops back to 0 soon after the player stops firing. `velocity_modifier` is the slowdown from being hit, 1 when there is none. `view_offset_z` is the eye's height above the player's position, about 64 standing and 46 crouched; the eye's height on the map is `z_pos + view_offset_z`.
- **2026-10-15**, columns added: `aim_punch_pitch`, `aim_punch_yaw`. Floats, in degrees: the recoil kick the player's shots have put on their aim, pitch negative upward. Across a spray they trace the weapon's recoil pattern. The game holds the last shot's value rather than letting it decay, so both are null unless the player fired within the last second (64 ticks), counting the shot's own tick.
- **2026-10-06**, columns removed: `second`, `x_vel`, `y_vel`, `z_vel`, `speed_2d`, `movement_angle`, `movement_angle_diff`, `phi_vel`, `theta_vel`, `ang_vel`. **Breaking:** these ten columns are no longer stored, so code that reads them from `player_vector` breaks. Each was computed from other columns, and together they were most of the file, which is now under a third of its size. Compute them on load with [pureskillgg-csgo-dsdk](https://pypi.org/project/pureskillgg-csgo-dsdk/) 3.3.1 or later: `add_player_vector_derived_columns(df)` adds all ten, from the columns that `player_vector_source_columns()` lists (`tick`, `round`, `player_id`, the positions and the angles). The index still lists the ten, with origin `calculated-deleted`.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed: `x_vel`, `y_vel`, `z_vel`, `theta_vel`, `phi_vel`, `ang_vel`, `speed_2d`, `movement_angle`. Computed per player per round, so a player's first sample in each round is 0. Before, positions and view angles were differenced across rounds, and a respawn read as a jump, as much as 365,000 units a second in our test matches. A velocity component over 3,500 within a round, the game's `sv_maxvelocity`, is taken as a teleport and reads 0. `speed_2d`, `movement_angle` and `ang_vel` follow from these.
- **2026-10-05**, values changed: `movement_angle_diff`. The angle between where the player looks (`theta_ang`) and where they move, in -180 to 180: 0 moving the way they look, ±90 sideways, ±180 backwards, and null while standing still. Before, it was `theta_ang` minus `movement_angle` with 360 added once to a negative result, so it ran from -180 to 360, the same angle could read 350 or -10, and standing still read -1.
- **2026-10-05**, types changed. Written compactly, with the same values. Each integer column is the smallest signed type that holds it, `int8`, `int16` or `int32`, where it was `int64`. The floats read from the demo are `float32`, where they were `double`. `place_name` is dictionary-encoded. The spec's tables give every column's type. pandas reads nullable `Int8`, `Int16` or `Int32` where it read `Int64`, and a category for `place_name`. Element-wise arithmetic stays narrow and can wrap (with `int16` `money`, `money * 5` gives 14,464 for 16,000), so cast to a wider type first. How to read old and new files together is in [The player tables](./spec.md#the-player-tables).
- **2026-10-05**, file format. Rows are sorted by `player_id`, then `tick`, where they were in tick order; sort by `tick`, then `player_id`, for tick order. The floats are stored with Parquet's byte stream split encoding, which fastparquet can't read. pyarrow (pandas' default engine), polars and DuckDB read both the old and the new files.
- **2026-10-05**, fixes: `current_ammo`. The number of bullets in the magazine, with 0 for an empty one. Before, every value was one low and an empty magazine read 4294967295. A replay parsed before this change and converted again after it holds -1 for an empty magazine, with the other values still one low.
- **2026-08-22**, column removed: `second_diff`. Internal working columns that were written but never listed in the index.
- **2026-08-22**, column removed: `__index_level_0__`. A leftover row-number column, never listed in the index, is gone from the last two channels that still had it.
- **2026-08-22**, index object. The index stops listing 62 columns that were never written. They are the header's `protocol`, `playback_time`, `playback_ticks`, `playback_frames`, `signon_length` and `second`, and the `player_tick` and `player_player_id` entries (and their `attacker_` and `assister_` forms) in 21 event channels. Duplicate entries are gone too: `player_vector`'s velocities, `round_state.second` and several header columns.
- **2026-06-07**, fixes: `player_id`. When a round records the same `player_id` for two players, the player's controller id is used instead. A match that would still have duplicate `tick` and `player_id_fixed` rows fails processing and is not published.
- **2026-06-05**, fixes: `team_code`. Matches with a bot takeover are published; they used to fail processing.
- **2026-04-29**, columns removed: `x_aimpunch`, `y_aimpunch`, `aim_punch_angle_vel_x`, `aim_punch_angle_vel_y`, `aim_punch_angle_vel_z`. The aim-punch columns are no longer written.

## player_visibility

- **2026-12-02**, channel added. Two channels the converter computes itself, from the other channels and each map's collision model. `player_visibility` (telemetry) has a row for every tick, viewer, and enemy whose body walls don't wholly hide, with which of nine body points are clear, the smoke on the line, whether a clear point is in the viewer's view at 4:3 and 16:9 (scopes included), and the viewer's remaining flash blindness; "a line" and "on screen" are formulas over those layers, which pureskillgg-csgo-dsdk 3.6.1's `add_visibility_measures` adds. `player_visibility_notice` (single event) has a row each time an enemy emerges on a viewer's screen, with the angle to the crosshair and when the viewer turned toward the enemy, turned away, and fired at them. Both are computed on 13 maps; on any other, they are empty and `available: false`. See the [spec](./spec.md#player_visibility---telemetry).

## player_visibility_notice

- **2026-12-02**, channel added. Two channels the converter computes itself, from the other channels and each map's collision model. `player_visibility` (telemetry) has a row for every tick, viewer, and enemy whose body walls don't wholly hide, with which of nine body points are clear, the smoke on the line, whether a clear point is in the viewer's view at 4:3 and 16:9 (scopes included), and the viewer's remaining flash blindness; "a line" and "on screen" are formulas over those layers, which pureskillgg-csgo-dsdk 3.6.1's `add_visibility_measures` adds. `player_visibility_notice` (single event) has a row each time an enemy emerges on a viewer's screen, with the angle to the crosshair and when the viewer turned toward the enemy, turned away, and fired at them. Both are computed on 13 maps; on any other, they are empty and `available: false`. See the [spec](./spec.md#player_visibility---telemetry).

## rank_update

- **2026-10-05**, types changed: `rank_change`. An integer (int64), like `rank_old` and `rank_new`. Before, a double holding whole numbers.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2026-08-03**, channel added. Rank changes at the end of the match, official matchmaking only. `win_count` above 2500 is published as 2501, as `player_info.wins` is.
- **2026-08-03**, index object. A channel entry can carry `available`. False means the demo did not carry that data, so an empty channel means "not recorded" rather than "nothing happened". It is set on `bot_takeover`, `bullet_damage`, `player_inputs`, `player_sound`, `rank_update` and `round_mvp`.

## round_end

- **2026-08-03**, column removed: `legacy_code`. No CS2 source.
- **2026-08-03**, values changed: `win_reason_code`, `win_reason_message`, `player_count`. Real round ends again. `win_reason_code` and `win_reason_message` come from the game, and `player_count` is the number of players on the team at the end of the round, bots included. Since 2024-02-12 the channel had been rebuilt from `round_state` with fixed values.
- **2024-02-12**, values changed: `win_reason_code`, `win_reason_message`, `legacy_code`, `player_count`. CS2 demos stopped carrying round-end events. The channel is rebuilt from `round_state`: `win_reason_code` is 8 (CT win) or 9 (T win), `win_reason_message` is the generic team-win message, `legacy_code` is 0 and `player_count` is 20.

## round_facts

- **2026-10-27**, values changed: `fun_fact_token`. A missing value in these text columns is null, as everywhere else in the data, instead of the text `None`. `bomb_action.site` read `None` on most of its rows, every row with no bomb site, from 2026-10-15 until this date.
- **2026-10-16**, channel added. The fun fact the scoreboard shows when a round ends, one row per `round_end` row: Valve's token for the fact (`fun_fact_token`), the player it's about (`player_id`, null for a fact about a team or the round) and the numbers it quotes (`fun_fact_data1` to `fun_fact_data3`). A round without a fun fact, as every surrender is, has them all null. Matches processed before this date don't have the channel.

## round_mvp

- **2026-08-03**, column added: `mvp_count`. The player's running MVP total. `round_mvp` has rows again, one whenever a player's MVP count rises; it had been empty on most matches since early 2024.
- **2026-08-03**, columns removed: `mvp_reason_code`, `music_kit_mvps`. No CS2 source.
- **2026-08-03**, index object. A channel entry can carry `available`. False means the demo did not carry that data, so an empty channel means "not recorded" rather than "nothing happened". It is set on `bot_takeover`, `bullet_damage`, `player_inputs`, `player_sound`, `rank_update` and `round_mvp`.
- **About 2024-03-01**, Change in CS2 demos. From February 2024 a growing share of matches have no rows; by July 2024 none of the matches checked do. The channel has rows again from 2026-08-03.

## round_start

- **2026-08-03**, columns removed: `time_limit`, `frag_limit`, `objective`. Always 0, 0 and empty in CS2 data.
- **2026-08-03**, values changed. Real round starts again, one row per round, round 1 included. The rebuilt channel used since 2024-02-12 was one row short.
- **2024-08-05**, values changed. When the demo has no round starts, the channel is rebuilt from those new `round_state` rows instead of from `round_prestart`.
- **2024-02-12**, values changed. CS2 demos stopped carrying round-start events. The channel is rebuilt from `round_state` and has one row fewer than the rounds played.

## round_state

- **2026-10-15**, columns added: `overtime`, `t_loss_streak`, `ct_loss_streak`. `overtime` is the overtime period, 0 in regulation and 1 in the first overtime, the same on every row of a round. `t_loss_streak` and `ct_loss_streak` are each side's run of round losses as the game counts it for the loss bonus: they climb by one per loss and step down on a win rather than resetting to 0.
- **2026-10-05**, fixes: `event_type`. The `freezetime_ended_inferred` row, the first tick a player moves in a round, no longer fires early on a late player's respawn. In 8 of the 927 rounds of our 50 test matches it came 43 to 3,520 ticks before `round_freeze_end`; it now lands one tick after it.
- **2026-08-22**, index object. The index stops listing 62 columns that were never written. They are the header's `protocol`, `playback_time`, `playback_ticks`, `playback_frames`, `signon_length` and `second`, and the `player_tick` and `player_player_id` entries (and their `attacker_` and `assister_` forms) in 21 event channels. Duplicate entries are gone too: `player_vector`'s velocities, `round_state.second` and several header columns.
- **2026-08-03**, values changed. The `round_start` and `round_end` event rows are back (missing since 2024-02-12). Each round now has two `round_start` rows: the game's own, and the one the converter adds after `round_poststart` (since 2024-08-05).
- **2026-08-03**, fixes: `t_score`, `ct_score`. On `round_end` rows, the final round is no longer counted twice in 24-round matches (a CS:GO 30-round rule had been applied).
- **2024-08-05**, values changed. A `round_start` row is added for each round, one tick after `round_poststart`.
- **2024-07-28**, fixes. `freezetime_ended_inferred` ignores the first 5 ticks of a round, where the spawn teleport looked like movement.
- **2024-07-07**, values changed: `event_type`. New event `freezetime_ended_inferred`: one row per round, at the first tick any player moves.
- **2024-02-12**, values changed. No more `round_start` and `round_end` event rows: CS2 demos stopped carrying them.

## score_update

- **2026-08-03**, channel added. Each change in a team's score.

## smoke_voxel

- **2026-10-15**, channel added. What the game sends about each smoke's volume: the cells its fill starts from (`kind` `seed`) and, block by block, the map's surfaces around it (`kind` `block`, a 4 × 4 × 4 block of 20-unit world cells whose bits `mask_lo` and `mask_hi` mark the cells that are part of the map). It is not the smoke itself: filling out from the seeds through free cells for 4 steps gives the shape the game draws, as the [spec](./spec.md) describes. Rows carry the smoke's `grenade_id`. Matches from CS2 builds before the voxel data, and smokes already burning when a demo's recording began, have no rows.

## team_change

- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.
- **2026-08-03**, channel added. Players switching teams, including the silent half-time swap.

## team_info

- **2026-11-22**, values changed: `clan_name`. Every `clan_name` that is set reads `redacted` in the published data, because FACEIT names each team after one of its players. Empty names, as on matchmaking and Premier matches, stay empty (see [PII Removal](./pii-removal.md)). FACEIT matches processed from 2026-10-15 until this date carry the names as the server sent them.
- **2026-10-15**, channel added. Each side's team name (`clan_name`), `flag`, surrender flag and score in each half, one row whenever any of them changes. `team_code` is the side, not the team: at halftime the names and half scores move to the other side's rows. Matchmaking and Premier matches have empty names; FACEIT and league matches name both teams. Matches processed before this date don't have the channel.

## tick

- **2026-10-16**, columns added: `host_time_us`, `host_time_sd_us`. Integers: the game server's computation time per frame and its standard deviation, in microseconds. A 64-tick frame lasts 15,625; on our 50-match test set the median is about 2,200 and the 99th percentile about 5,000. Matches processed before this date don't have them.
- **2026-10-05**, values changed: `second_since_previous_phase`. Null before the match's first phase, not -1. Declared nullable.
- **2026-09-07**, index object. The `tick` channel's category is now `telemetry` (was `single_event`).
- **2026-08-22**, columns removed: `next_valid_tick`, `next_valid_tick_round`. Internal working columns that were written but never listed in the index.
- **2026-07-07**, values changed: `previous_phase`, `second_since_previous_phase`. When several phase events share a tick, the phase now follows a fixed order instead of whichever event sorted last.
- **2024-08-05**, columns added: `next_valid_tick`, `next_valid_tick_round`. Internal working columns, written but not listed in the index. Removed on 2026-08-22.

## vote

- **2026-10-16**, channel added. One row per team vote that finished (a kick, a tactical timeout or a surrender): passed or failed, the team that voted, what the vote was about (`issue_index`), when it was called and the final tally. A demo doesn't record who called a vote or whom a kick was aimed at, so neither is here. Matches processed before this date don't have the channel.

## weapon_action

- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.

## weapon_fire

- **2026-10-15**, columns added: `inaccuracy_total`, `seed`, `origin_x`, `origin_y`, `origin_z`, `angle_pitch`, `angle_yaw`. The server's own record of each shot, on rows where a gun fired a bullet. `inaccuracy_total` is the inaccuracy the game applied to the shot, including the movement and jumping part that `player_vector.inaccuracy` (the firing penalty only) leaves out; on about a quarter of shots the total is more than 10% higher. `seed` is the random seed for the shot's spread, `origin_x`, `origin_y` and `origin_z` are where it was fired from, and `angle_pitch` and `angle_yaw` its direction in degrees. Null on grenade, knife and other rows that fire no bullet, and on the rare shot whose record never arrives. Matches parsed before parser 6.0.0 reached production don't have them.
- **2026-10-15**, columns added: `inaccuracy_move`, `inaccuracy_air`, `aim_punch_pitch`, `aim_punch_yaw`, `attack_tick`, `attack_tick_frac`. Sent only by Valve's matchmaking servers, so null on FACEIT and league matches as well as on rows that fire no bullet. `inaccuracy_move` and `inaccuracy_air` are the movement and air parts of `inaccuracy_total`. `aim_punch_pitch` and `aim_punch_yaw` are the recoil kick on the view at the shot, in degrees. `attack_tick` and `attack_tick_frac` are the tick, and the fraction of it, when the player clicked: almost always 3 ticks before to 1 after the row's `tick`.
- **2026-10-15**, fixes. Two shots by one player on the same tick used to make two identical rows, and the duplicate removal kept only one. The new columns tell them apart, so both are kept. It happens rarely: one match in a 50-match sample gained one row.
- **2026-10-06**, types changed: `missed_molotov`. A boolean, not 0 and 1.
- **2026-10-05**, types changed: `player_id_fixed`. An integer in every match, with nulls where no player matched. Before, a match in which any row found no player wrote the column as a double, so its type changed from match to match.
- **2026-10-05**, values changed. The `*_x_vel`, `*_y_vel` and `*_z_vel` columns merged from `player_vector` take its per-round velocities, so they no longer jump on a respawn.

## world_item_vector

- **2026-11-03**, fixes. No longer has a row for a gun that sits on the ground for one tick before its owner resolves, at the start of the demo (round 0).
- **2026-10-12**, fixes: `prev_owner_id`. The same on every parse of a demo. Before, on some matches (seen on FACEIT demos) about twenty rows a match could name a different previous owner from one parse to the next. A match is parsed once, so a published match was self-consistent, but processing the same demo again could change this column.
- **2026-08-03**, channel added. Positions of items lying on the ground, a row whenever one moved.

## world_object

- **2026-11-03**, fixes. Has the `cleanup` rows (and a few `broken` ones) of entities the server replaced at a reused index without deleting them, which the parser library never reported as removed: about 2,500 more rows a round on the matches affected, about half of them.
- **2026-10-15**, channel added. The map's doors and breakable parts, one row per change: doors opening and closing (`spawned`, `opening`, `open`, `closing`, `closed`), the doors built into the map on cs_office and Vertigo moving (`moving`), and props, vents and Nuke's glass being destroyed (`broken`), with the player who broke one when there is one (`by_player_id`). `cleanup` rows are the map being reset between rounds, not breaks. Matches processed before this date don't have the channel.
