# Repository Guidelines

## Project Structure & Module Organization

This repository stores a Home Assistant configuration. The root `configuration.yaml` is the main entry point and uses `!include` and `!include_dir_merge_*` to load modular YAML from `includes/`.

- `includes/automation/`: automation definitions, split by room or domain.
- `includes/packages/`: package-based Home Assistant configuration.
- `includes/scripts/`, `includes/sensor/`, `includes/binary_sensor/`, `includes/template/`, `includes/sql/`: entity and helper definitions loaded by `configuration.yaml`.
- `lovelace/`: YAML dashboard views included by `ui-lovelace.yaml`.
- `music/`: local audio assets used by automations or notifications.
- `zigbee2mqtt/` and `zigbee2mqtt_slzb/`: Zigbee2MQTT configuration, device lists, groups, backups, and runtime state.
- `HS-repo/`: older or copied Home Assistant configuration files; verify before editing.

## Build, Test, and Development Commands

There is no application build step. Validate changes with Home Assistant before deploying:

- `ha core check`: run the Home Assistant configuration checker on a supervised/Home Assistant OS host.
- `docker run --rm -v "$PWD":/config ghcr.io/home-assistant/home-assistant:stable python -m homeassistant --script check_config --config /config`: validate from a machine with Docker.
- `git diff --check`: catch trailing whitespace and formatting issues before committing.

For Zigbee2MQTT edits, restart or validate using the service on the target host; avoid changing generated log, database, or backup files unless intentionally updating device state.

## Coding Style & Naming Conventions

Use YAML with two-space indentation. Keep Home Assistant keys lowercase and follow existing entity naming patterns, such as room/domain-oriented files (`kuchnya.yaml`, `vanna.yaml`, `temperatura_spalnya.yaml`). Prefer one logical area per file in `includes/automation/` and keep reusable helper configuration in `includes/packages/`.

Use `!secret` for credentials, coordinates, chat IDs, tokens, and private network values. Do not commit `secrets.yaml`.

## Testing Guidelines

Run a full Home Assistant config check after changing `configuration.yaml`, packages, templates, scripts, automations, Lovelace resources, or Zigbee2MQTT integration settings. When editing automations, verify entity IDs, service names, triggers, and template syntax against the target Home Assistant instance.

There is no separate unit test suite in this repository. Treat `ha core check` or the Docker `check_config` command as the required validation.

## Commit & Pull Request Guidelines

Recent commits use short, imperative messages such as `Update Home Assistant configuration` and `Add files via upload`. Keep commit subjects concise and focused on the changed area, for example `Update kitchen lighting automation`.

Pull requests should include a brief summary, validation performed, affected rooms/devices, and screenshots for Lovelace UI changes. Mention any required Home Assistant or Zigbee2MQTT restart, migration, or manual device verification.
