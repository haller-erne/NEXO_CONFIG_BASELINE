# NEXO_CONFIG_BASELINE

NEXO configuration baseline packages, one folder per firmware version.

## Terminology

- **baseline** — the diffable JSON comparison document (`baseline.json`).
- **restore set** — the granular official-API files for upload/restore (`.lx*`).
- **full snapshot** — the whole-tool `.lxcfg` export (`restore/full.lxcfg`):
  DR-only, encrypted/timestamped → undiffable, not panel-consumable. Restore
  via the official `zip-info` → `import-selection` route (subset-selectable).
- **baseline package** — one firmware folder containing all of the above, plus `meta.json`.

## Layout

```
<firmware-folder>/
    baseline.json        diffable JSON baseline: { "sections": {...} } - pure config data
    meta.json            provenance (firmware, host, timestamp, generator) - SINGLE source
    restore/
        mode.lxmod       mode config
        modules.lxplc    PLC table
        scanner.lxscan   scanner config
        openprtcl.lxop   OpenProtocol config
        full.lxcfg       full-tool snapshot - DR-only sidecar (see Notes)
```

Notes:

- Provenance lives **only** in `meta.json`; `baseline.json` carries no embedded meta.
- Restore files use **generic names** (no date/host) so re-captures diff cleanly.
- The full `.lxcfg` snapshot (`restore/full.lxcfg`) **is** stored, as a DR-only
  sidecar: whole-tool restore via the official `/api/setting/cfg/zip-info` →
  `/api/setting/cfg/import-selection` route (subset-selectable via excludeList).
  It is encrypted/timestamped → undiffable and NOT panel-consumable; the panel
  keeps using `baseline.json` and the 4 granular restore files. Packages
  captured before this convention gain `full.lxcfg` at their next re-capture.

Firmware folder name: `LUXAos-V4.00.STD.SP4.07` (flat, no generation prefix).

## Capturing a new baseline

Use the private tooling repo `forge.he-int.de/maher.sairawan/nexo-config-tools`:

    python capture_baseline.py --host <tool-ip> --user <u> --password <p> --out <this-repo-clone>

Credentials: SP4 and older `Bosch`/`Robert`; SP5 onwards `Admin`/`Admin`.
The capture is read-only against the tool (login + GET exports only).
The capture script is kept private (it encodes the REST routes and credential
conventions); this repo holds only the resulting data.

## Consuming

The OGS NEXO side-panel reads `baseline.json` for its compliance check and
(later) uploads the granular `.lx*` restore files.
