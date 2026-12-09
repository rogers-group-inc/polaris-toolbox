# Custom widgets and state probes

Widgets are how a profile carries what the five metric rows can't: battery runtime, PSU
state, fan tables, client counts, alarm bits, an HTTP health endpoint. They render on the
asset's **Manufacturer Profile** tab and are collected on their own cadence, at the device's
hardware-sensor interval (Polaris rule 130).

## When a widget is collected

All of these must hold, or the widget is silently skipped:

- **The profile governs the device**: keyed by the device's manufacturer, or reached through
  the profile's `matchPattern` when no profile has the device's own name (rule 131).
- `modelPattern`, if set, matches `Asset.model` (RE2, case-insensitive). An empty model
  fails a set pattern. See "One profile, several product lines" below — it is the ONLY way
  to keep a widget off a manufacturer's other products.
- **The widget is switched ON for that device.** A new widget starts OFF everywhere. It is
  switched on per device from the "enable on these devices" list Polaris opens when it is
  saved, its **Devices…** button, the switch on each card of the asset's Manufacturer Profile tab, or
  `PUT /server-settings/manufacturer-profiles/:id/widgets/:widgetId/assets` with
  `{ "enable": [assetId…] }` (needs `assets:write` too). Say so in every deliverable: a
  widget nobody switched on never collects.
- **SNMP widgets** need an SNMP credential on the device — the first SNMP one of custom-widget
  → hardware-sensor → CPU/memory → monitor credential, then a Fortinet integration's — and the
  symbol must resolve (the device's own uploads, then the profile's). There is no
  polling-method gate any more: a UPS with no CPU stream still polls its battery widgets.
- **HTTP widgets**: none of the SNMP conditions. They dial the asset's address, or its DNS
  name / hostname.

## One profile, several product lines

A manufacturer has ONE profile, and it governs every device with that manufacturer: APC's
covers its UPSes, rack PDUs, transfer switches and NetBotz monitors alike. A widget with no
`modelPattern` therefore applies to all of them, and a UPS battery widget shows up — and
polls nothing — on a PDU. Splitting the vendor into two profiles does not work: the profile
is chosen by the asset's manufacturer, and both products say "APC".

Give every widget that reads one product line's objects a `modelPattern` naming that line:

- **Write a positive pattern.** Patterns run on RE2: no lookahead, so "anything but `AP8`"
  (`^(?!AP8)`) cannot be written and is refused on save. Name what the widget IS for.
- **Know where the model comes from.** The pattern matches `Asset.model`, and a device with
  no model fails every set pattern — so a widget scoped this way needs its devices to have
  one. Check what model the target devices actually show before choosing the pattern.
- **APC, as shipped in this toolbox:** UPS models come from the profile's own
  `upsBasicIdentModel` row ("Smart-UPS 1500", "Symmetra LX 16000 RM"), so the UPS widgets
  carry `UPS|Symmetra|Galaxy`. Rack PDUs, rack ATSes and NetBotz Rack Monitor 200 units get
  their model from the management card's sysDescr (`MN:AP8870`, Polaris rule 161), so the
  shipped rack-PDU widgets (`rPDU2*`) carry `^(AP8|APDU)`, and a NetBotz one would carry
  `^NBRK`. A UPS's management card never supplies the UPS's model — that card is a removable
  add-on.

## One row of a table

A `gauge` / `line` / `value` widget on a table column reads the column's **first** readable row. To read another, append the row index to the symbol: `rPDU2PhaseStatusPower.2` (phase L2 of an APC PDU), `rPDU2BankStatusCurrent.3` (bank 3), `.1.3` for a two-part index. Polaris resolves the column and appends the index, and GETs exactly that instance (Polaris from 2026-11-11; an older install leaves the widget empty). The profile editor accepts it when the column is in the chosen MIB. Find the indexes with the asset's **Device Query → SNMP Walk** on the column. One widget per row: a device without that row (a single-phase PDU asked for L2) gets no reading — switch the widget off there.

## widgetType

| widgetType | `type` | What is stored / shown |
|---|---|---|
| `gauge` | `scalar` | walk the symbol, take the first numeric value, apply `transform` → one number. A dial, with `displayOptions` `min`, `max`, `unit`, `format`, `warningAt`, `criticalAt`, `warningWhen`. |
| `line` | `scalar` | same reading, charted over time. `unit`, `format`, `warningAt`, `criticalAt`, `warningWhen`. |
| `value` | `scalar` | the same reading shown as the latest number alone. `unit`, `format`, `warningAt`, `criticalAt`, `warningWhen`. |
| `table` | `table` | walk the subtree → `[{index, value}]` per row (numeric where possible). No display options. Point it at one **column**. The card shows each row's index as the table's INDEX objects, one column each, decoded from the widget's MIB (a VSAN and two WWNs, an ifIndex, a name; Polaris rule 210, from 2026-12-07) — so pick the MIB that defines the column's table. If the MIBs cannot describe the index, the card falls back to the raw index. |
| `state` | `scalar` or `table` | each reading mapped through `stateMap` to 0/1 and stored as a state sample, which **is alertable per row** in Automations ("…is Alarm"). |
| `http` | n/a | an HTTP(S) request and its verdict. No symbol, no MIB. |
| `entityTable` | `table` | a **table with history** (Polaris from 2026-12, business rule 202): every row of a table is kept over time, listed under the cards of the asset's Manufacturer Profile tab, each row with a page of charts. See below. |

## A table with history (`entityTable`)

Use it when the rows of a table are things an operator watches one by one: a load balancer's
virtual servers, a PDU's outlets, a router's BGP peers. A `table` widget shows only the latest
value of ONE column, rows named by SNMP index; this type keeps several columns per row, names the
rows, and keeps history.

The widget's own `symbol` is the **name column** (rows are tracked by name, so a reordered table
keeps its history). Everything else is under `displayOptions.entityTable`:

```json
{ "entityTable": {
  "stateSymbol": "vsvrState", "healthyValues": ["7"], "idleValues": ["4"],
  "stateLabels": { "ok": "Up", "idle": "Out of service", "problem": "Not up" },
  "addressSymbol": "vsvrIpAddress", "portSymbol": "vsvrPort",
  "columns": [
    { "slot": 1, "label": "Health", "symbol": "vsvrHealth", "reading": "raw", "unit": "%", "chart": null,
      "scale": 1, "warning": { "op": "below", "value": 75 }, "critical": { "op": "below", "value": 25 }, "inList": true },
    { "slot": 5, "label": "In", "symbol": "vsvrTotalRequestBytes", "reading": "rate", "unit": "b/s", "chart": "Traffic",
      "scale": 8, "warning": null, "critical": null, "inList": true }
  ],
  "maxRows": 200 } }
```

- **Every symbol is a column of the SAME table** as the name column, read from the uploaded MIB
  like any other symbol. Never write one from memory.
- **State**: `healthyValues` are healthy, `idleValues` are "off on purpose" (not a problem),
  anything else is a problem row. A state column needs at least one healthy value. Read the
  enumeration from the MIB's textual convention, not from another vendor's.
- **`expectedPattern`** (optional, with `stateLabels.expected`, default "Down by design"): a
  case-insensitive regular expression on the row NAME. A matching row that would be a problem
  is shown as down by design instead: never a problem row, never marked, never alerts. A
  healthy matching row stays healthy. It is for rows built to stay down, such as a NetScaler
  HTTP-to-HTTPS redirect virtual server (no bound services, DOWN on purpose). Row names are
  the operator's own convention, so ASK how such rows are named; never ship a guessed pattern
  in a library profile.
- **`addressSymbol`** (optional) is the row's own IP address. `portSymbol` is shown beside it.
- **`lookups`** (optional, needs `addressSymbol`; Polaris from 2026-12-08, business rule 202(a)):
  `{ "dns": true, "firewallVip": true, "ipam": true, "owningAsset": false }`. What Polaris looks
  up about the row's address, each a column under "Looked up by Polaris": reverse DNS name, the
  firewall VIP or virtual server that publishes it (matched on address and port), the IP
  management network, another asset with the address. All false by default; only `true` ticks.
  An unknown key, a non-boolean, or a tick without `addressSymbol` is refused on save. A library
  profile may tick them; the operator can untick each on the widget.
- **`reserveAddresses`** (optional, needs `addressSymbol`; Polaris from 2026-12-08, business rule
  218): `true` puts each row's address into IP management as a **Virtual server** reservation
  (named after the stored DNS name, else the row name; an HA pair shares one). An address
  another reservation holds raises an "address in use" card instead. A row the table stops
  reporting is released; unticking releases them all. False by default; a non-boolean or a tick
  without `addressSymbol` is refused on save. It writes to the operator's IP management, so a
  library profile should leave it false and say the operator may tick it.
- **`addressRows`** (optional, needs `addressSymbol`): `"all"` (default), `"with"` or
  `"without"`. Keeps only the rows that have an address, or only those that have none (empty,
  `0.0.0.0` or `::`). It splits one table between two widgets when nothing else tells two
  kinds of row apart: a NetScaler's GSLB virtual servers sit in `vserverTable` with no address
  or port. The filter runs before `maxRows`.
- **`columns`**: at most 8. `reading: "raw"` stores the value; `"rate"` stores the change per
  second between two polls, for a counter. Prefer a Counter64 total with `"rate"` over a vendor's
  pre-computed rate column, which is often an OCTET STRING. `scale` multiplies the stored value
  (8 turns a byte rate into bits per second; use unit `b/s`). `slot` (1-8) is where the column's
  history is stored: give each column its own and never renumber a column that has history.
  `chart` groups columns onto one chart on a row's page; `null` = a number only. `warning` and
  `critical` are `{ "op": "above" | "below", "value": n }`, both on the same side, critical beyond
  warning. `inList: false` keeps the column off the list and shows it on the row's page.
- **`maxRows`** rows are kept per device (default 200, at most 500).
- `transform` is not applied and `type` is always `table`.

Like every widget it polls a device only once switched on for it. Example:
`profiles/Citrix.manufacturer-profile.json`, widget `w18`.

`format` is `""` (a number with its unit, the default), `duration_s` (the value is seconds,
shown as "1 h 23 m") or `duration_ticks` (SNMP TimeTicks, hundredths of a second). A `unit`
of `°C` or `°F` marks a temperature: it is shown in the install's temperature unit,
converted when they differ. `warningAt` / `criticalAt` are the widget's own LEVELS (business
rule 181): the card turns amber at warning and red at critical, and ONE automation on the
`customWidgetLevel` metric (no widget picked) alerts on every widget that sets them, each at
its own levels — so put the per-model thresholds here, on the profile, rather than in one
automation per widget. `warningWhen: "below"` flips both to the low side (battery, runtime);
`criticalAt` must lie beyond `warningAt` on that side. A profile's card layout on the Manufacturer Profile tab (`layout` in the
export) is optional.

A widget's `mibId` must name an **uploaded** MIB, even when the symbol comes from a bundled
standard module. In that case upload that standard module as a generic MIB first.

## State probes

`stateMap`:

```json
{ "mode": "notEquals", "values": ["2"], "trueLabel": "Fault", "falseLabel": "Normal", "trueIsProblem": true }
```

| mode | true when | values |
|---|---|---|
| `nonzero` (default) | value ≠ 0 | none |
| `zero` | value = 0 | none |
| `equals` | value ∈ values | 1–20 |
| `notEquals` | value ∉ values | 1–20 |
| `gte` | value ≥ values[0] | exactly 1, numeric |
| `lte` | value ≤ values[0] | exactly 1, numeric |

- Comparison is numeric when both sides parse as numbers, else case-insensitive string, so
  `["2","alarm"]` covers a device answering either.
- Labels are ≤ 32 chars, must differ, and default to `Alarm` / `OK`.
- An unreadable or empty value yields **no reading**, never "OK". The row stops reporting
  rather than clearing an alert.
- `type: scalar` → one device-wide flag (the first readable row).
- `type: table` → one flag per row. Set `labelSymbol` to the sibling **name column** of the
  same table (e.g. `upsPhaseInputName` beside a status column). It joins on the shared index
  so alerts name the row ("PSU 2 is Fault"), not `.3`. Without it rows are named by bare
  index, which varies by model.
- Max 500 rows per probe per scrape; beyond that it truncates with a warning. Point it at a
  narrow column.
- After creating a probe, the automation builder lists it by name under that manufacturer.

## HTTP widgets

`httpCheck`: `useHttps` (bool), `port` (1–65535), `path` (e.g. `/healthz`), `expectStatus`
(100–599, absent = any 2xx), `expectBody`, `matchMode` (`contains` | `regex`, RE2),
`caseSensitive`, `failOnMismatch`, `verifyTls`. `{}` is a valid check: GET `/`, expecting any
2xx.

`credentialId` names an **`http`-typed** Credential (bearer / basic / digest). Null =
unauthenticated. A device *form* login (the firmware-repository kind) is refused. Credential
ids are per-install, so the profile file carries the credential's NAME (`"credential":
{ "name": "…" }`); import matches it by name, and a check whose credential has no match
imports unauthenticated (the preview says so).

## Good widget candidates by device class

Name the actual symbols from the operator's MIB. These are starting points, not symbols to
assume:

- **UPS**: battery capacity % (gauge), runtime remaining (line, `ticks_to_seconds`), battery
  status (state, enum), output load % (gauge), on-battery flag (state).
- **PDU**: per-outlet or per-bank load (table), overload status (state, table + name
  column).
- **Switch / router chassis**: PSU status table (state + name column), fan status table
  (state + name column), stack member state.
- **Wireless controller / AP**: associated client count (line).
- **Storage appliance**: per-volume status (state, table), RAID state (state).
- **Appliance with a web health endpoint**: `http`.
