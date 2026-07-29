# NEXO_CONFIG_BASELINE

NEXO configuration baseline packages, one folder per firmware version.

## Terminology

- **baseline** — the diffable JSON comparison document (`baseline.json`).
- **restore set** — the official-API files for upload/restore (`.lxcfg` + `.lx*`).
- **baseline package** — one firmware folder containing both, plus `meta.json`.

## Layout

```
<firmware-folder>/
    baseline.json        diffable JSON baseline (7 sections)
    meta.json            machine-readable provenance
    restore/
        *.lxcfg          full config snapshot (script-only restore)
        *.lxmod          mode config
        *.lxplc          PLC table
        *.lxscan         scanner config
        *.lxop           OpenProtocol config
```

Firmware folder name: `LUXAos-V4.00.STD.SP4.07` (flat, no generation prefix).

## Capturing a new baseline

From the main OGS workspace:

    python ToolInfo/capture_baseline.py --host <tool-ip> --user <u> --password <p> --out <this-repo-clone>

Credentials: SP4 and older `Bosch`/`Robert`; SP5 onwards `Admin`/`Admin`.
The capture is read-only against the tool (login + GET exports only).

## Consuming

The OGS NEXO side-panel reads `baseline.json` for its compliance check and
(later) uploads the granular `.lx*` restore files. `.lxcfg` restore stays
script-only.
