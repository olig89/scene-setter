# Scene Setter: notes for Claude Code

Home Assistant custom integration. Saves a room's lights and covers, as they are now, as a named scene. Sibling of `olig89/watt-window` and `olig89/room-routines`; keep the same conventions.

## Layout

- `custom_components/scene_setter/`
  - `__init__.py`: setup, the four actions (`save`, `rename`, `delete`, `create`), panel and card registration.
  - `setter.py`: `SceneSetter`, all the work. Room contents (`rows`), scene listing (`scenes`), `capture`, `async_save` / `async_rename` / `async_delete`, `set_room`, `snapshot`.
  - `websocket.py`: `scene_setter/subscribe`, `save`, `rename`, `delete`, `try_suggestion` (`scene.apply`), `save_suggestion` (a new scene only, never over another), `dismiss_suggestion`, `save_room` (admin only).
  - `binary_sensor.py`: one "active" sensor per scene (`binary_sensor.<scene>_active`), reconciled on `ANY_SIGNAL`. Removed only when the scene's registry entry is gone or has no area, never while scenes are reloading. Scenes are re-read when a scene's state appears, goes, or its `entity_id` attribute changes: a scene reload sets each scene unavailable and back (it never removes the state), so watching only for appear/go misses an edit made in the scene editor.
  - `core/kinds.py`: **the table of device kinds** (`light`, `cover`). Each `Kind` holds that kind's rules: `capture` (state → what a scene stores), `matches` (is it as the scene wants), optional `brightness` (its share of a scene's rough brightness) and optional `level` (how the Create action sets it). Nothing else in Scene Setter names a kind; it asks this table. **To add a kind** (fans, say): a module like `core/light.py` / `core/cover.py`, then one `Kind` line in `KINDS`.
  - `core/light.py`, `core/cover.py`: each kind's rules. `core/common.py`: shared helpers.
  - `core/capture.py`, `core/names.py`, `core/match.py`: pure functions (`capture`/`match` are entry points over the table), **no Home Assistant imports** (CI greps for this). `match.py` decides whether a room matches a scene, for the sensor; the page reads the sensor (`active_sensor` in the snapshot) and only falls back to its own copy of the rules if the sensor is disabled.
  - `habits.py`: `HabitLog`, the log behind suggested scenes. Watches every room's lights (re-read on `ANY_SIGNAL`), and when a room has had no change for `SETTLE_S` (120 s) with a light on, logs its lights as a scene would store them, unless that's much the same as the room's last settled setting. Lights going unavailable or coming back never start a settle. All sources count (app, switch, automation), deliberately, so a scene dimmed at the switch can become its own scene. On only while the option `suggest_scenes` is on (default on; switching it reloads the entry). The settle timer must be a `@callback` (passed via `partial`): a plain lambda runs in the executor and breaks the Store.
  - `core/habits.py`: what counts as the same setting, grouping, the typical setting of a group, usual time (across midnight), offered names, and `suggest` (≥4 times on ≥3 days within 28; skips settings a saved scene gives and dismissed ones). Why our own log: HA core's light entity leaves brightness, colour mode, colour temperature, colours and effect out of the recorder (`_entity_component_unrecorded_attributes`), so history has on/off only.
  - `config_flow.py`: one empty step, single instance.
  - `www/scene-setter.js`: the sidebar page (`scene-setter-panel`) and the dashboard card (`scene-setter-card`) in one file. Plain web components, no build step.
  - `strings.json` and `translations/en.json` must be identical (a test checks).
- `tests/core` (no HA needed), `tests/integration` (real `scenes.yaml` in a temp config folder).

## Rules that must hold

- Scenes live only in Home Assistant's `scenes.yaml`. Our only store is the suggestion log (`habits.py`, `.storage/scene_setter.habits`): settled room settings for 60 days plus dismissed suggestions, never scenes. A scene belongs to a room through the scene entity's area.
- Scene name in HA is `<Area name> <name>`; the room shows it without the area. Rename changes the name only, never the entity ID.
- Option `no_apostrophes_in_ids` (options flow, off by default; the flow must keep `rooms` when it saves). When on, a new scene's entity ID is claimed in the entity registry before the reload, from the name without apostrophes (`core/names.py::id_text`): `scene.alexs_office_dim`, not `alex_s_`. Display names keep apostrophes. A failed save removes the claim.
- Unreachable entities (`unavailable` / `unknown`) are left out of a captured scene, never saved as off. `create` is different: it knows the wanted level, so it includes them.
- `create`'s white for a light: its own (`whites`), else the call's `color_temp_kelvin`, else the option `default_white_k`, else 2700. Never a white baked in where a person can't change it.
- All scene writes go through `SceneSetter._write` (one or many scenes, one reload, roll back everything if any scene fails to appear).
- A group (state has an `entity_id` list) is replaced by its members.
- Only the colour attribute of the light's current `color_mode` is saved.
- Values written to YAML must be plain: HA hands over `ColorMode` enums and tuples (`core/capture.py::_plain`).
- Every write: load `scenes.yaml`, change, atomic write, `scene.reload`, then wait for the entity. If the entity never appears the write is rolled back.
- The page is open to non-admins; only `save_room` is admin-only, enforced in `websocket.py`.
- Wording on the page and in the README is plain English, no jargon.

## Brand images

`custom_components/scene_setter/brand/` (icon and logo, light and dark) is generated by Oli's brand kit from one source for all his integrations. Don't edit the PNGs by hand; the README header loads the logo from there.

## Version and release

The version is in three places and a test checks they agree: `manifest.json`, `const.py` (`VERSION`), `www/scene-setter.js` (`PAGE_VERSION`).

To release: bump all three, update the README status line, commit to `main`, wait for both workflows (Tests, Validate) to pass, then `gh release create vX.Y.Z --target main --title "Scene Setter X.Y.Z" --notes "..."`. HACS installs from GitHub releases, so a tag alone is not enough.

## Testing

    pip install -r requirements_test.txt
    python -m pytest -q

Use Python 3.14 to get the current Home Assistant (3.13 resolves to an older one; both pass). `tests/core` alone: `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 python -m pytest tests/core`.

There are no automated tests for the JavaScript. To check the page for real: run `hass -c <dir>` with `home-assistant-frontend` installed, `custom_components/scene_setter` linked into the config folder, `scene: !include scenes.yaml`, and a few lights and a cover in an area; then drive `/scene-setter` with Playwright. This found the `ColorMode` bug that the unit tests missed.

## Not done yet

- No JavaScript tests.
