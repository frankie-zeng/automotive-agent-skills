# Automotive Agent Skills

Reusable Cursor Agent Skills for automotive software workflows.

This repository is focused on practical, high-signal skills for common vehicle-domain tasks such as CAN/DBC parsing, signal lookup, and data interpretation.

## 1. Purpose

This repo is a growing collection of domain-focused skills that help agents solve common automotive software tasks with consistent workflows and reliable outputs.

## 2. Repository Layout

- `README.md` - Project overview, catalog, and contribution guide
- `<skill-name>/SKILL.md` - Main instructions for one skill
- `<skill-name>/...` - Optional references, schemas, examples, or helper docs

## 3. Skill Catalog

### 3.1 `can-dbc-matrix`

Parses and analyzes canmatrix-exported CAN database JSON files (from DBC and other supported formats).

**Location**

- `can-dbc-matrix/SKILL.md`
- `can-dbc-matrix/json-schema.md`

**Input format**

```bash
canconvert input.dbc output.json --jsonExportAll
```

**Capabilities**

- Listing frames/messages with IDs, DLC, cycle time, and transmitters
- Finding a signal by name across all messages
- Decoding raw CAN payload bytes into physical values
- Applying scale/offset conversions
- Resolving value tables (raw-to-enum labels)
- Filtering by ECU transmitter/receiver

**Typical workflow**

1. Convert DBC to JSON using `canconvert --jsonExportAll`
2. Load JSON into Python (`json.load`)
3. Traverse `messages -> signals`
4. Apply signal metadata (`start_bit`, `bit_length`, endianness, sign, factor, offset)
5. Output decoded and human-readable results

**Key data fields**

At a high level, full-export JSON includes:

- `messages`
- `ecus`
- `attributes`
- `value_tables`
- `signal_defines`
- `frame_defines`
- `global_defines`
- `baudrate`, `fd_baudrate`

See `can-dbc-matrix/json-schema.md` for detailed field-level reference.

**Prompt examples**

- "Parse this canmatrix JSON and list all messages with cycle time and transmitters."
- "Find signal `VehicleSpeed` and tell me frame ID, bit position, factor, and unit."
- "Decode this raw frame for arbitration ID `0x123`: `01 7B 00 00 00 00 00 00`."
- "Show all signals received by ECU `BMS`."

## 4. Add a New Skill

When adding future skills, create a new folder and keep a predictable structure:

```text
<skill-name>/
  SKILL.md
  (optional) reference docs, examples, schemas
```

For each new skill section in this README, follow this mini-template:

- Skill name and one-line purpose
- Location (`<skill-name>/SKILL.md`)
- Expected input format
- Core capabilities
- Typical workflow
- Example prompts

## 5. Common Requirements

- Python 3.8+
- `[canmatrix](https://github.com/ebroecker/canmatrix)` for DBC conversion

Install:

```bash
pip install canmatrix
```

## 6. Implementation Notes

- Frame `id` is stored as decimal in JSON; convert to hex for display.
- `factor` and `offset` may be strings or floats; cast to `float`.
- `is_extended_frame=true` means 29-bit CAN ID.
- `is_fd=true` means CAN FD frame.

## 7. Roadmap

Potential future skills:

- UDS service/parameter helper
- J1939 PGN/SPN decoder patterns
- CAN FD payload diagnostics
- AUTOSAR ARXML extraction workflows

