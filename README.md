# Bloom: The Saga of the Fertilizer Economy 

Events Described at: https://github.com/opengamedata/opengamedata-core/tree/master/src/ogd/games/BLOOM

## OGD 1.0 Data Schema

Bloom logs through `com.fieldday.opengamedata-unity` 3.0.0-rc1, which emits the **OpenGameData
Event Standard Schema 1.0**. The endpoint and schema version are inherited from the module and are
not set by this game.

### Elements sent with every event

| Element | Source | Notes |
| --- | --- | --- |
| `game_id` | `m_AppId` (`BLOOM`) | required |
| `session_id` | logger | required |
| `timestamp` | logger | required, `yyyy-MM-dd HH:mm:ss.fff±HH:mm` |
| `source_version` / `game_version` | `m_AppVersion` | required |
| `schema_version` | module | required, inherited — not set by this game |
| `log_version` | `CLIENT_LOG_VERSION` | required |
| `condition` | `BuildInfo.Branch()` | per request |
| `session_sequence_index` | logger | per-event counter |
| `game_time` | logger | seconds since session start |
| `event_id` | `OGDEventCodes` | **new** — standard catalog code, see below |
| `event_name` | call site | game-specific name |
| `event_data` | call site | per-event parameters, unchanged |
| `game_state` | `ResubmitGameState()` | `current_county`, `current_money`, `map_mode`, `phosphorus_view_enabled`, `county_policies`, `win_conditions_met` |
| `game_segment` | `ResubmitGameSegment()` | **new** — `county` |
| `player_history` | `ResubmitPlayerHistory()` | **new** — `sessions`, `counties_unlocked` (per request) |
| `player_id` / `instance_id` | user code | per request |

`game_segment` is deliberately a single scalar: it rides every event, so each field is paid on
every event. Bloom has no sim-year or season field, so none was invented to pair with the county.

`player_history` rides the upload header once per **request** under schema 1.0
(`OGDLog.cs:745-747`), not once per event — but it repeats on every flush, so it is held to two
small counters that are not otherwise visible to the player mid-session.

### `event_id` mapping

`event_id` costs nothing on the wire: schema 1.0 already sends `event_id` on every event,
defaulting to `9999` ("logged without an event id", `OGDLog.cs:813-816`), so using a real
four-digit catalog code is a like-for-like swap. Measured at **+0 bytes**.

Codes are defined in `Assets/Code/Data/Logging/OGDEventCodes.cs`, which aliases the generated
catalog (`OGD.OGDEvents`) rather than hard-coding integers, so catalog changes arrive with the
next package bump. All 73 of Bloom's logged events map to a standard type; none are invented.

| Event | `event_id` | Standard type |
| --- | --- | --- |
| `session_start` | 1100 | SessionStarted |
| `pause_game` | 1101 | SessionPaused |
| `unpause_game` | 1102 | SessionResumed |
| `click_credits` | 1202 | NavigateMenuScreen |
| `click_return_main_menu`, `close_credits` | 1203 | ReturnToPreviousMenu |
| `click_new_game`, `click_play_game`, `click_resume_game` | 1204 | SelectMenuOption |
| `set_music_volume`, `toggle_fullscreen_setting`, `toggle_hq_graphics` | 1301 | ChangeSetting |
| `cutscene_start` | 2010 | StartNarration |
| `cutscene_end` | 2011 | CompleteNarration |
| `click_cutscene_next`, `cutscene_page_displayed` | 2013 | AdvanceNarration |
| `dialogue_start` | 2110 | StartDialog |
| `dialogue_end` | 2111 | CompleteDialog |
| `character_line_displayed`, `click_next_character_line` | 2113 | AdvanceDialog |
| `game_start` | 3000 | StartGlobalSegment |
| `lose_game`, `win_game` | 3001 | EndGlobalSegment |
| `end_condition_achieved`, `end_condition_lost` | 3201 | EndSegmentQuestObjective |
| `county_changed` | 3300 | EnterRegion |
| `execute_build_queue` | 4000 | SubmitResponse |
| `click_build` | 4101 | PlaceObjectValid |
| `click_build_invalid`, `click_destroy_invalid` | 4102 | PlaceObjectInvalid |
| `click_destroy` | 4103 | RemoveObject |
| `hover_build_tile`, `hover_destroy_tile` | 4106 | PreviewPlacement |
| `click_global_alert`, `click_local_alert` | 4200 | SelectObject |
| `click_inspect_building`, `hover_policy_card` | 4204 | InspectObject |
| `change_zoom` | 4206 | StartPanView |
| `building_dequeued` | 4601 | Unassign |
| `select_policy_card` | 4603 | AdjustParameter |
| `building_queued` | 4604 | ScheduleAction |
| `click_open_policy`, `click_open_policy_category`, `open_economy_view`, `open_phosphorus_view` | 4701 | OpenInterface |
| `close_economy_view`, `close_phosphorus_view`, `dismiss_building_inspector` | 4702 | CloseInterface |
| `click_inspector_tab`, `enter_destroy_mode` | 4703 | NavigateToScreen |
| `exit_destroy_mode` | 4704 | ReturnToPreviousScreen |
| `select_building_type` | 4705 | SelectItem |
| `click_confirm_destroy` | 4706 | ConfirmSelection |
| `click_exit_destroy` | 4707 | CancelSelection |
| `toggle_map_mode` | 4708 | SwitchView |
| `click_destroy_mode` | 4709 | ToggleOverlay |
| `export_depot_spawned`, `skimmer_appeared` | 7110 | CreateEntity |
| `skimmer_disappeared` | 7111 | RemoveEntity |
| `algae_growth_begin`, `algae_growth_end` | 7304 | AdvanceSimulation |
| `building_type_unlocked`, `county_unlocked`, `policy_unlocked`, `view_unlocked` | 7400 | RevealInformation |
| `building_inspector_displayed`, `city_inspector_displayed`, `dairy_inspector_displayed`, `global_alert_displayed`, `grain_inspector_displayed`, `local_alert_displayed`, `storage_inspector_displayed` | 7500 | DisplayInterfaceElement |
| `bloom_alert` | 7600 | StartSystemSignal |

### Measured cost of this enrichment

Serializer-accurate computation against the rc1 serializer (no local Unity, so this is a
computation, not a capture), over a 283-event representative session derived from this file's
actual call sites:

| events/request | increase |
| --- | --- |
| 1 | +11.85% |
| 5 | +7.41% |
| all-in-one | +6.14% |

Worst case **+11.85%**, inside the project's +20% budget. Per-field at 5 events/request:
`event_id` **+0 B**, `+game_segment` +16,282 B, `+player_history` +20,272 B.
