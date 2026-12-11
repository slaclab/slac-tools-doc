# LCLS elements: Oracle database structure

How `slac_db/create/lcls_elements.py` reads LCLS element data from Oracle to
reproduce the web `lcls_elements.csv` export.

## Connection

- Production only: `oracle+cx_oracle://lcls_read@slacprod` (read-only user,
  password fetched via `getPwd`). Use `get_connection()` as a context manager.
- All objects below live in the `LCLS_INFRASTRUCTURE` schema unless noted.

## Objects used by the export

### `V_LCLS_ELEMENTS_REPORT` (main source)

Wide report view, one row per element, keyed by `element_id`. Supplies almost
every column in the export. The current exporter has no element-type filter and
maps each Oracle column to its
web header via `_ORACLE_TO_REFERENCE` (101 columns, defines order). It does
**not** carry a beampath list, area2, or a source filename; those come from
`V_BEAMPATH_ELEMENTS` (below).

Historical MAD-only exports contained 6,136 rows: 4,695 active and 1,441
inactive. Production exports covering both web element types have shown 8,836
rows: 6,142 `MAD` and 2,694 `NONMAD`. The returned data contains 49 `LBLM` rows
and 44 element names beginning `PMT`, all under `NONMAD`. `NOMAD` is not a value
in the production `element_type` column.

### `V_BEAMPATH_ELEMENTS` (Area2, Beampath, Filename source)

Element-keyed view (`element_id`), ~1 row per element, left-joined to the report
view. It supplies three web columns the report view lacks:

- `area2` -> **Area2** (secondary area name).
- `beampath` -> **Beampath** (comma-separated list of pathnames per area).
- `beamline` -> **Filename** (one of ~13 machine/beamline labels).

Using this one view replaces the older `LCLS_ELEMENTS_UPD` + `LCLS_PATHWAY`
`LISTAGG` join: a prod parity check over the 6,136 MAD elements showed its
`area2`/`beampath` match that join exactly (0 differences).

For the expanded MAD+NONMAD export, 35 PMT rows have a web Beampath but an empty
`V_BEAMPATH_ELEMENTS.beampath`; all 35 are `NONMAD`. Oracle metadata identifies
`LCLS_ELEMENTS.BEAMPATH_NONMAD` and the exposed
`V_LCLS_ELEMENTS_REPORT.BEAMPATH_NONMAD` column as the direct source. A production
comparison matched `BEAMPATH_NONMAD` exactly to all 35 web Beampath values. This
is not a row-key or CSV column failure.

`LCLS_PATHWAY` columns: `ID, FILENAME, PATHNAME, AREANAME, AREAINDEX,
STATUS_AI_CHK`, audit columns. Its `FILENAME` is a single current-upload marker
(one distinct value), **not** a per-element value.

### Filename source

The web `Filename` is one of ~13 machine/beamline labels (`AD_ACCEL`, `FACET2`,
`Full Machine`, ...) and is present on every element, including the 1,640 with
no area2/beampath — so it is not derived from area2 or beampath. It is a
**beamline name**, supplied per element by `V_BEAMPATH_ELEMENTS.BEAMLINE`:

- Confirmed on prod: over MAD elements, `V_BEAMPATH_ELEMENTS.BEAMLINE` is
  exactly the 13 web Filenames on all 6,136 rows, one row per element.
- `SYMBOLS_UPLOAD_LOG.BEAMLINE` (a numeric id whose `FILENAME` is a dated
  upload file) was ruled out: joining via `symbols_upload_id` covers only
  4,721/6,136 elements (3 filenames).

## Web-column mapping summary

| Web column | Oracle source | Status |
| --- | --- | --- |
| most columns | `V_LCLS_ELEMENTS_REPORT.<col>` | done |
| `Beampath` | `V_BEAMPATH_ELEMENTS.beampath` for `MAD`; `V_LCLS_ELEMENTS_REPORT.beampath_nonmad` for `NONMAD` | done |
| `Area2` | `V_BEAMPATH_ELEMENTS.area2` | done |
| `Filename` | `V_BEAMPATH_ELEMENTS.beamline` (beamline name) | done |

## LBLM/PMT YAML regression

LBLM and PMT devices remain source-backed by the element CSV/SQLite data.
Verified UNDH LBLMs `LBLMH40A`, `LBLMH47A`, and `LBLMH47B` are emitted under
`UNDH.lblms` by `db_to_yaml.build()`. A regression test should dynamically
compare active LBLM rows and active PMT-prefixed `INST` rows in
`lcls_elements.sqlite3` against generated `lblms:` and `pmts:` sections; it
should not use hard-coded device names. `wire_area_metadata.yaml` is a wire
metadata overlay, not the standalone LBLM/PMT device source.

## Beampath discovery workflow

`scripts/export_nomad_device_elements.py` writes reusable production diagnostics:

- all 101-column element rows, grouped by `Type` and `Keyword`;
- `NONMAD` LBLM/PMT candidates with `BEAMPATH_NONMAD`, `area2`, `beampath`,
  and `beamline`;
- `LCLS_PATHWAY` area-to-Beampath mappings; and
- Oracle catalog matches for Beampath-related columns and candidate view/source
  definitions.

Run it on production with:

```bash
python scripts/export_nomad_device_elements.py \
  --output lcls_all_element_types.csv \
  --diagnostic-output nonmad_lblm_pmt_diagnostics.csv \
  --area-beampath-output lcls_pathway_area_beampaths.csv \
  --column-discovery-output oracle_beampath_columns.csv \
  --view-discovery-output oracle_beampath_views.csv
```

The catalog outputs remain available for Oracle provenance checks. The 35 PMT
Beampath mismatches are resolved by
`V_LCLS_ELEMENTS_REPORT.BEAMPATH_NONMAD`; package YAML and `LCLS_PATHWAY` are
not used as fallback sources for the exporter.

## Related objects (not currently used)

- `V_LCLS_ELEMENTS_DIAG` — diagnostic variant of the report view.
- `MACHINE_MODEL.RUNS` / `XML_DOCS` — model-run artifacts with their own
  `*_FILENAME` columns; unrelated to the web `Filename`.
- `LCLS_INVENTORY_DOCUMENTS` — document attachments.
