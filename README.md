# LA Metro GTFS

> [!WARNING]  
> This is work in progress and the data in this repo may not be up-to-date or properly validated. Current GTFS can be found in these repos: [bus](https://gitlab.com/LACMTA/gtfs_bus), [rail](https://gitlab.com/LACMTA/gtfs_rail).

GTFS automation scripts for LA Metro.

## Getting started

### 1. Install `uv`

Follow the [uv installation instructions](https://docs.astral.sh/uv/getting-started/installation/). We use uv as a package and Python environment manager to make these operations portable across platforms.

### 2. Install Java

Java is required to run the GTFS validator. Install Java 17+ by following the instructions at:
https://github.com/MobilityData/gtfs-validator?tab=readme-ov-file#using-the-command-line

### 3. Download the validator

```bash
uv run poe download-validator
```

This downloads the GTFS validator JAR (defined in `pyproject.toml`) and saves it as `gtfs-validator.jar` in the project root.

### 4. (Optional) Configure environment variables

Some scripts require FTP credentials. Copy `.env.example` to `.env` and fill in the values:

```bash
cp .env.example .env
```

## Configuration

Configuration for GTFS handling is defined in `gtfs-config.toml`

- **`timeframes` and `services`**: We divide GTFS based on `timeframe` and `service`. GTFS files are saved as `gtfs/{timeframe}/gtfs_{service}.zip`.
- **`pathways`**: Defines which top-level stops should be merged by the `merge-rail-pathways` script (see below).

## Scripts

- All scripts are run via `uv run poe <task>`.
- All scripts, with the exception of `validate`, work from and update **unzipped** GTFS files, which are not checked into the repo due to size.
- Start by running `uv run poe unzip`, which will unzip all files into `gtfs-unzipped`, which is ignored by git.
- Remember to run `uv run poe zip` before committing, only the zipped archives are watched by git.

### `download-validator`

Downloads the GTFS validator JAR file specified by `validator-jar` in `pyproject.toml` and saves it as `gtfs-validator.jar` in the project root.

```bash
uv run poe download-validator
```

### `unzip`

Unzips GTFS feed `.zip` files from `gtfs/{timeframe}/` into `gtfs-unzipped/{timeframe}/{feed}/`. By default, unzips all timeframes (`current`, `future`) and services (`bus`, `rail`) that exist on disk. Accepts optional `--timeframe` and `--service` flags to narrow the scope.

```bash
uv run poe unzip
```

### `zip`

The inverse of `unzip`. Re-zips GTFS feeds from `gtfs-unzipped/{timeframe}/{feed}/` back into `gtfs/{timeframe}/{feed}.zip`. By default, zips all timeframes and services that exist on disk. Accepts optional `--timeframe` and `--service` flags. Uses a fixed timestamp so that identical file content always produces identical zips.

```bash
uv run poe zip
```

### `validate`

Runs the GTFS validator JAR against the GTFS feed `.zip` files. By default, validates all timeframes and services for which a `.zip` file exists on disk. Accepts optional `--timeframe` and `--service` flags. Automatically downloads the validator JAR if it is not already present. Outputs HTML and JSON reports to `validation-output/{timeframe}/{service}/` and exits with a non-zero status if any ERROR-severity notices are found.

```bash
uv run poe validate
```

### `fetch-current-gitlab`

Downloads the current bus and rail GTFS `.zip` files from their GitLab permalink URLs and saves them to `gtfs/current/`. By default, downloads both services. Accepts an optional `--service` flag to download only `bus` or `rail`. Note that this **does not merge pathways data from the existing rail GTFS** and isntead will just overwrite with data from GitLab. To instead fetch and merge with current pathways, use `uv run poe merge-gitlab-rail`.

```bash
uv run poe fetch-current-gitlab
```

### `fetch-events-gtfs`

Downloads the events GTFS `.zip` file from the URL defined as `EVENTS_GTFS_URL` in `.env` and saves it as `gtfs/current/gtfs_events.zip`.

Requires `EVENTS_GTFS_URL` to be set in `.env`.

```bash
uv run poe fetch-events-gtfs
```

### `fetch-process-wc-events`

Fetches the events GTFS, unzips it, applies WC-specific transformations, re-zips, and validates.

Requires `EVENTS_GTFS_URL` to be set in `.env`.

```bash
uv run poe fetch-process-wc-events
```

### `process-wc-events-gtfs`

Applies WC-specific transformations to the unzipped current events GTFS. Modifies `gtfs-unzipped/current/gtfs_events/routes.txt` in place:

- Clears `route_short_name` (leaves only `route_long_name` populated)
- Sets `route_color` to `5949a7`
- Sets `route_text_color` to `000000`

Requires the events GTFS to be unzipped first (`uv run poe unzip`).

```bash
uv run poe process-wc-events-gtfs
```

### `bus-ftp-calendar-dates-update`

Updates the current bus GTFS feed by merging updated calendar data from the FTP server into the current bus feed.

Requires `FTP_HOST`, `FTP_USER`, and `FTP_PASSWORD` to be set in `.env`.

```bash
uv run poe bus-ftp-calendar-dates-update
```

### `manual-bus-update`

Applies a new bus GTFS zip to `gtfs-unzipped/current/gtfs_bus/` with updated feed date range values. Interactively prompts for:

1. Path to the new GTFS `.zip` file.
2. `feed_start_date` (YYYYMMDD).
3. `feed_end_date` (YYYYMMDD).

Unzips the new GTFS into a temporary working directory, copies over the existing `feed_info.txt`, updates the date range fields, then overwrites `gtfs-unzipped/current/gtfs_bus/` with the result.

```bash
uv run poe manual-bus-update
```

### `merge-rail-pathways`

Merges GTFS pathways data (`pathways.txt`, `levels.txt`, and related stops from `stops.txt`) from one GTFS feed into another. The set of stations to include is controlled by `included_stops` in `gtfs-config.toml`.

> This will **only** merge in data from stations enumerated in `gtfs_config.toml` under `pathways.included_stops` -- ensure this list is updated if the incoming pathways includes stations not already enumerated in that list.

Requires `--pathways-source` and `--gtfs-target` arguments:
| Argument | Values | Description |
| ------------------- | --------- | --------------------------------------------------------------------- |
| `--pathways-source` | `current` | Use `gtfs-unzipped/current/gtfs_rail/` as the source of pathways data |
| | `prompt` | Prompt for a path to a GTFS `.zip` archive |
| `--gtfs-target` | `current` | Merge pathways into `gtfs-unzipped/current/gtfs_rail/` |
| | `gitlab` | Fetch the latest rail GTFS from GitLab and merge pathways into it |
| | `prompt` | Prompt for a path to a GTFS `.zip` archive to merge pathways into |

```bash
uv run poe merge-rail-pathways --pathways-source <source> --gtfs-target <target>
```

For the stations in `included_stops`, the pathways source is treated as the source of truth for the entire stop hierarchy (the station plus all of its descendant platforms, entrances, nodes, and boarding areas), not just for the pathway rows: the target's copies of those stops are overwritten with the source's, and any descendant stop that exists in the target but is absent from the pathways source is removed and logged by `stop_id`. As a safeguard, stale stops that are still referenced elsewhere in the target (`stop_times.txt`, `transfers.txt`, or a `pathways.txt` that survives the merge) are kept with a warning instead of being removed, since deleting them would break the feed's referential integrity.

### `manual-rail-pathways-import`

Use this to import a fresh set of pathways data from a local file into the current rail feed. This is a preset of `merge-rail-pathways` that uses the current rail feed as the target (`--gtfs-target current`) and prompts for the pathways source zip (`--pathways-source prompt`).

```bash
uv run poe manual-rail-pathways-import
```

### `merge-gitlab-rail`

Use this update the current rail GTFS from GitLab while retaining pathways data in this repo. This is a preset of `merge-rail-pathways` that fetches the latest rail GTFS from GitLab as the target (`--gtfs-target gitlab`) and uses the current rail feed as the pathways source (`--pathways-source current`).

```bash
uv run poe merge-gitlab-rail
```

### `revert-gtfs`

Reverts the `gtfs/` and `validation-output/` directories to their last committed state via `git checkout`, then re-unzips the feeds. Useful for discarding local changes and resetting to a clean state.

```bash
uv run poe revert-gtfs
```
