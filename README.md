# navsync

Syncs inventory data from [NAV](https://nav.uninett.no/) into
[Netbox](https://netbox.dev/).

`navsync` discovers the NAV instances to read from by looking them up in Netbox
itself: any Device or VM with the role slug `verktykassecnaas`, status `Active`
and tag `navsync` is treated as a NAV server (see
[Netbox prerequisites](#netbox-prerequisites)). For each one it reads the NAV inventory over NAV's API and
creates or updates the corresponding sites, locations, racks, devices,
interfaces, IP addresses and prefixes in Netbox.

## Installation

To install navsync, its dependencies and development dependencies run:

```shell
uv sync
source .venv/bin/activate
```

To only install navsync and its runtime dependencies run:

```shell
uv sync --no-dev
source .venv/bin/activate
```

## Configuration

`navsync` needs credentials for both Netbox and the NAV instances it syncs from.

Configuration is read from `navsync.toml`, which is looked for in the current
working directory, in any of its parent directories, and in the system's
standard user configuration directory — e.g.
`~/.config/navsync/navsync.toml`. Settings can also be supplied through the
environment using the `NAVSYNC_` prefix, e.g. `NAVSYNC_NETBOX__TOKEN` can be used to
configure the netbox token.

See [`navsync.example.toml`](navsync.example.toml) for an example
configuration with all available options explained.

## Netbox prerequisites

The following must exist in Netbox before running `navsync`.

**Plugin**

- [netbox-inventory](https://github.com/ArnesSI/netbox-inventory), which is
  used for assets.

**Tags**

- `navsync`: set this on the NAV server devices and VMs you want to sync.
- `cnaas`: navsync puts it on everything it creates, and only cleans up
  objects that have both `navsync` and `cnaas`. If this tag does not exist, it
  is silently left off.

**Device roles**

These are matched by name. If a role is missing, the sync is aborted.

- `router`, `switch`, `PDU`, `server`, `Uninett Environmental`, `unknown`
- A role with slug `verktykassecnaas`, which marks NAV servers. It must be
  usable on both devices and VMs.

**Custom fields**

| Name               | Object types                 | Type                  |
| ------------------ | ---------------------------- | --------------------- |
| `nav_url`          | Site, Location, Device       | Text/URL              |
| `software_version` | Asset (inventory)            | Text                  |
| `owner`            | Virtual machine              | Object (Tenant)       |
| `nav_server`       | Site, Location, Device, Virtual chassis, Asset (inventory) | Text |

**NAV servers**

Each NAV server needs:

- role `verktykassecnaas`, status `Active` and tag `navsync`
- a name that is the hostname NAV is reachable on
- a tenant
- an owner. On a VM this is the `owner` custom field. On a device it is the
  owning tenant of its assigned inventory asset.

**Tenants (optional)**

NAV organizations under `cnaas` are mapped to the Netbox tenant with the same
name as the organization ID. If no tenant matches, the NAV server's tenant is
used.

Manufacturers, device types, sites, locations, interfaces, IP addresses,
prefixes and virtual chassis are all created automatically.

## NAV prerequisites

**Organizations**

- Only netboxes owned by the organization `cnaas` or one of its descendants
  are synced. All others are skipped.
- A netbox owned by `cnaas` itself gets the NAV server's Netbox tenant. A
  netbox owned by a descendant organization gets the Netbox tenant with the
  same name as that organization's ID, falling back to the NAV server's
  tenant.

**Locations and rooms**

- The Netbox site is taken from the room's location tree, walking up from the
  room. It is the nearest location with an address (the `addr` field in the
  location's data), or the top-level location if none has an address.
- The locations between the room and the site become nested Netbox locations,
  and the room becomes the innermost Netbox location.
- Site names must be unique across all NAV servers. A duplicate aborts the
  sync.
- The address is geocoded with Kartverket, so it must be a Norwegian address
  to get coordinates.
- Geocoding results can be cached on disk so repeated runs don't query
  Kartverket again for the same address. Caching is off by default; enable it
  with `geocode.cache_enabled`. The cache file is by default
  `~/.cache/navsync/geocode.json` (see `geocode.cache_path`). Results, including
  addresses that were not found, are cached for 30 days by default (see
  `geocode.cache_ttl`). Delete the file to force fresh lookups.

## Usage

```shell
navsync
```

Useful flags:

- `--nosync` — fetch data from the NAV instances but make no changes in Netbox.
  Useful for testing connectivity and permissions.
- `--loglevel {DEBUG,INFO,WARNING,ERROR,CRITICAL}` — defaults to `WARNING`.

## Running tests

If you have installed `tox`, the following command will test navsync code
against several Python versions and automatically compute code coverage.

```console
$ tox
```

Run a specific test file, class or test:

```shell
tox -- tests/test_location_hierarchy_parser.py
tox -- tests/test_location_hierarchy_parser.py::TestSimpleHierarchy
tox -- tests/test_location_hierarchy_parser.py::TestSimpleHierarchy::test_root_nav_location_should_become_a_site
```

## Development

This repository uses [ruff](https://docs.astral.sh/ruff/) as a Python source code
formatter and linter.

A pre-commit hook will format new code automatically before committing.
To enable this pre-commit hook, run

```console
$ pre-commit install
```

## License

Apache-2.0

Copyright 2025-2026 Sikt - Norwegian Agency for Shared Services in Education and
Research
