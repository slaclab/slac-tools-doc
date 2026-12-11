# SQLite Database Contents

The examples below show the first two rows returned by this Python `sqlite3` query for each table, with no explicit sort order. `NULL` represents SQLite `NULL`; literal `\n` sequences in string cells represent embedded newlines.

```python
connection.row_factory = sqlite3.Row
rows = [
  dict(row)
  for row in connection.execute(f'SELECT * FROM "{table_name}" LIMIT 2')
]
```

## `slac_db/package_data/device.sqlite3`

### `accessors`

| device_name | accessor_name | py_type | cs_address |
| --- | --- | --- | --- |
| BCX10451 | bact | float | BEND:IN10:451:BACT |
| BCX10451 | bcon | float | BEND:IN10:451:BCON |

### `addresses`

| device_name | cs_address |
| --- | --- |
| AM01 | MIRR:IN20:191:AM1_IN |
| AM01 | MIRR:IN20:191:AM1_OUT |

### `areas`

| area |
| --- |
| *BC1B |
| *BC2B |

### `beampaths`

| area | beampath |
| --- | --- |
| BC1 | CU_HTXI |
| BC1 | CU_HXR |

### `device_meta`

| device_name | device_meta_name | meta_type |
| --- | --- | --- |
| AM00 | sum_l_meters | float |
| AM01 | sum_l_meters | float |

### `device_meta_float`

| device_name | device_meta_name | meta_value |
| --- | --- | --- |
| AM00 | sum_l_meters | 0.49061 |
| AM01 | sum_l_meters | 0.59522 |

### `device_meta_string`

| device_name | device_meta_name | meta_value |
| --- | --- | --- |
| WS01 | detectors | `- PMTINJ03:DL1\n- PMTINJ05:DL1\n- PMT21350:LI21\n` |
| WS01 | default_detector | `PMTINJ03:DL1\n...\n` |

### `devices`

| device_name | area | device_type | cs_name | is_active |
| --- | --- | --- | --- | --- |
| AM00 | GUN | INST | MIRR:IN20:181 | 1 |
| AM01 | GUN | INST | MIRR:IN20:191 | 1 |

## Expanded element generation implications

The element CSV can contain both `MAD` and `NONMAD` rows. A production all-types
export has been verified to contain 8,836 rows with unique element names:
6,142 `MAD` and 2,694 `NONMAD`. The `NONMAD` rows include 49 `LBLM` keywords and
44 element names beginning `PMT`.

When rebuilding `lcls_elements.sqlite3`, inactive rows are retained as well as
active rows. The UNDH LBLM names `LBLMH40A`, `LBLMH47A`, and `LBLMH47B` are
present in the CSV and rebuilt element SQLite database and are emitted under
`UNDH.lblms` by `db_to_yaml.build()`. They do not require a special
`wire_area_metadata.yaml` merge. A no-hard-code regression test should compare
all active LBLM and PMT-prefixed INST rows against generated YAML sections.

The parser maps Oracle/CSV keywords to YAML types, including
`LBLM -> lblm` and `INST -> pmt`. Device database rebuilding should retain
all rows that satisfy the device parser's nonempty field and element-name
rules; two colon-named active PMT rows have not been included in the current
device builder because their fields are incomplete.

Thirty-five `NONMAD` PMT rows in the web reference had blank
`V_BEAMPATH_ELEMENTS.beampath` values in the initial Oracle export. Oracle
metadata identifies `LCLS_ELEMENTS.BEAMPATH_NONMAD`; production comparison
confirmed `V_LCLS_ELEMENTS_REPORT.BEAMPATH_NONMAD` exactly matches all 35 web
Beampath strings. The exporter now selects it for `NONMAD` rows and retains
`V_BEAMPATH_ELEMENTS.beampath` for `MAD` rows. This is an exporter mapping
problem, not a SQLite schema problem.

## `slac_db/package_data/lcls_elements.sqlite3`

### `elements`

| area | element | control system name | keyword | beampath | suml (m) | effective length (m) | rf frequency (mhz) | engineering name | active | yaml_type |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GUNLEI | BEGGUNLEI | NULL | INST | NULL | 0.0 | 0.0 | NULL | NULL | A | pmt |
| GUNLEI | CATHODELEI | NULL | INST | SC_BSYD2, SC_DASEL2, SC_DIAG02, SC_DIAGIS, SC_HXR2, SC_S2_X2, SC_SFTS2, SC_STMO2, SC_STXI2, SC_SXR2,  | 0.0 | 0.0 | NULL | NULL | A | pmt |
