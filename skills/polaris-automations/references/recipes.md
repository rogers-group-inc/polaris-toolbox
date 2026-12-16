# Recipes

Each recipe is a complete body for `POST /api/v1/automations`. Before posting, replace every
`<placeholder>`:

| Placeholder | Where it comes from |
|---|---|
| `<email-channel-id>` | `GET /delivery-channels`, the id of an `smtp` or `oauth_m365` channel |
| `<recipient@example.com>` | a real mailbox. The placeholder fails the email check, and the 400 names `addresses` |
| `<asset-type>` | an asset type in the inventory. Preview the scope to confirm it selects devices |
| `<state-probe-id>` | `GET /automations/schema` → `stateProbes` |
| `<interface-name>`, `<mount-path>` | `POST /automations/dimension-values` for the scoped devices |

All recipes ship with `"enabled": false`. **A human reviews and enables each one.** Run
`POST /automations/preview` with the same body first.

## 1. Device down after 3 missed polls

Defines down for the scoped devices: down after 3 misses outstanding, back up after 3 answers.
It announces the recovery.

```json
{
  "name": "Device down — <asset-type>",
  "enabled": false,
  "severity": "critical",
  "trigger": { "type": "asset_state", "field": "monitorStatus", "operator": "==", "value": "down", "missedPolls": 3 },
  "scope": { "condition": { "op": "and", "children": [ { "field": "assetType", "operator": "equals", "value": "<asset-type>" } ] } },
  "reset": { "mode": "auto", "sustainPolls": 3 },
  "actions": [
    { "type": "notify", "channelId": "<email-channel-id>", "recipientDeviceRegionLevels": [1], "addresses": ["<recipient@example.com>"] }
  ],
  "resetActions": [
    { "type": "notify", "channelId": "<email-channel-id>", "recipientDeviceRegionLevels": [1], "addresses": ["<recipient@example.com>"] }
  ]
}
```

- **This changes down detection** for every device it covers (rule 36). If a broader down rule
  exists, this one carves its devices out (Device type beats All assets). If not, devices outside it
  stay `passive`. Run `removal-impact` on any down rule it replaces.
- `missedPolls` is the wizard's **Sustained for (polls)**. No `forPolls` goes with it.
- To keep paging for devices behind a dead switch, add `"alertWhenDependencyDown": true` to the
  trigger (**Dependency-Down Bypass**, rule 78).

## 2. CPU high for 3 polls, critical above 98 %, with escalation and reminders

```json
{
  "name": "CPU high — <asset-type>",
  "enabled": false,
  "severity": "serious",
  "trigger": { "type": "asset_metric", "metric": "cpuPct", "operator": ">", "threshold": 90, "aggregation": "latest", "forPolls": 3 },
  "scope": { "condition": { "op": "and", "children": [ { "field": "assetType", "operator": "equals", "value": "<asset-type>" } ] } },
  "reset": { "mode": "auto", "clearThreshold": 80, "sustainPolls": 2 },
  "severityBands": [ { "threshold": 98, "severity": "critical" } ],
  "actions": [
    { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"],
      "repeat": { "everyMin": 30, "stopOn": "acknowledge", "stopAfterHours": 12 } }
  ],
  "escalation": { "stopOn": "acknowledge", "tiers": [
    { "afterMin": 30, "actions": [ { "type": "notify", "channelId": "<email-channel-id>", "recipientDeviceRegionLevels": [2] } ] } ] },
  "resetActions": [ { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"] } ]
}
```

- Fires after 3 consecutive readings over 90. It clears after 2 readings at or below 80 (the hysteresis
  dead band). One alert climbs to critical in place over 98 and inherits the trigger's 3-poll hold.
- The reminder rides the notify action (rule 56). The escalation tier belongs to the base severity. A
  critical band with no `actions` of its own runs the base actions.

## 3. Interface errors: average of 5-poll groups, two groups in a row

```json
{
  "name": "Interface in-errors — <asset-type>",
  "enabled": false,
  "severity": "warning",
  "trigger": { "type": "asset_metric", "metric": "ifInErrorRate", "operator": ">", "threshold": 5,
               "aggregation": "avg", "windowPolls": 5, "forPolls": 2,
               "dimensionFilter": { "ifNamePattern": "<interface-name>" } },
  "scope": { "condition": { "op": "and", "children": [ { "field": "assetType", "operator": "equals", "value": "<asset-type>" } ] } },
  "reset": { "mode": "auto", "sustainPolls": 2 },
  "actions": [ { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"] } ]
}
```

- Poll groups (rule 66): about 10 polls to alert. Only **pinned** interfaces produce readings
  (rule 57). Drop `ifNamePattern` to cover every pinned port, one alert each, or join several
  names with `|`.

## 4. Interface down, one alert per device

```json
{
  "name": "Uplink down — <asset-type>",
  "enabled": false,
  "severity": "serious",
  "trigger": { "type": "asset_state", "field": "ifOperStatus", "operator": "==", "value": "down", "forPolls": 2,
               "dimensionFilter": { "ifNamePattern": "<interface-name>" } },
  "scope": { "condition": { "op": "and", "children": [ { "field": "assetType", "operator": "equals", "value": "<asset-type>" } ] } },
  "reset": { "mode": "auto" },
  "groupByAsset": true,
  "actions": [ { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"] } ]
}
```

- Admin-down ports are ignored. `groupByAsset` folds every down port on one device into one alert that
  ends when the last port recovers (rule 75).

## 5. Hardware sensor alarm (the device's own alarm bit)

```json
{
  "name": "Fan or PSU alarm",
  "enabled": false,
  "severity": "serious",
  "trigger": { "type": "asset_metric", "metric": "hwSensorAlarm", "operator": "==", "threshold": 1, "forPolls": 2 },
  "scope": { "allAssets": true },
  "reset": { "mode": "auto" },
  "actions": [ { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"] } ]
}
```

- Prefer the alarm bit over a threshold on `hwSensorValue` (rule 24). Narrow it with
  `"dimensionFilter": { "sensorClass": "fan" }` (or `power`, `temperature`, …). A 0/1 metric
  refuses severity bands and `clearThreshold`.

## 6. Storage full within 14 days

```json
{
  "name": "Storage full within 14 days",
  "enabled": false,
  "severity": "warning",
  "trigger": { "type": "asset_metric", "metric": "storageDaysUntilFull", "operator": "<=", "threshold": 14,
               "dimensionFilter": { "mountPathPattern": "<mount-path>" } },
  "scope": { "allAssets": true },
  "reset": { "mode": "auto" },
  "actions": [ { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"] } ]
}
```

- A forecast from the 30-day trend. A filesystem that is not growing gives no reading, so it never fires.
  The default email draws the forecast out to 14 days. Remove `dimensionFilter` to cover every mount.

## 7. State probe alarm (a manufacturer-profile state widget)

```json
{
  "name": "Device state flag — <state-probe-id>",
  "enabled": false,
  "severity": "serious",
  "trigger": { "type": "asset_metric", "metric": "customStateValue", "operator": "==", "threshold": 1, "forPolls": 2,
               "dimensionFilter": { "stateProbeId": "<state-probe-id>" } },
  "scope": { "allAssets": true },
  "reset": { "mode": "auto" },
  "actions": [ { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"] } ]
}
```

- `1` is the probe's true state. Check its two labels in `/schema` → `stateProbes` to confirm that
  `1` is the problem state. Add `"stateRowPattern": "<row label>"` to watch one row, e.g. one PSU.

## 8. Event pattern: agent disconnected, cleared by its reconnect

```json
{
  "name": "Polaris Agent disconnected",
  "enabled": false,
  "severity": "warning",
  "trigger": { "type": "event", "actionPattern": "agent.disconnected" },
  "scope": { "allAssets": true },
  "reset": { "mode": "event", "resetEvent": { "actionPattern": "agent.connected" } },
  "actions": [ { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"] } ],
  "resetActions": [ { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"] } ]
}
```

- The reset matches the **same subject**. No `event` action: on an event trigger it is a no-op.
  Agent upgrades and reinstalls hold the host in maintenance, so they do not page (rules 80, 80a).
- **Directional variant:** `"trigger": { "type": "event", "actionPattern": "capacity.severity_changed",
  "detailsMatch": { "direction": "escalated" } }` with a reset on `capacity.severity_recovered`.
  Capacity events name no device, so its scope must stay unconstrained (`{}` or `allAssets`). A filtered
  event rule never fires on an event with no asset (rule 46).
- **New-device variant (rule 212):** `"trigger": { "type": "event", "actionPattern": "auth.device.new",
  "resourceType": "user", "detailsMatch": { "firstDeviceForAccount": "false" } }` with
  `"reset": { "mode": "timed", "afterSec": 86400 }` (there is no counterpart event). Fires when an
  account signs in from a browser Polaris has not seen (details also carry `deviceLabel` and
  `deviceThumbprint`, the short code the Devices list shows); the `firstDeviceForAccount` row skips an
  account's very first sign-in. Add `"username": "<user>"` to `detailsMatch` to watch one account.
  The subject is a user, so the scope must stay unconstrained. The wizard's **Start from a common
  event → User signs in from a new device** fills the same trigger.

## 9. Composite AND: CPU and memory both high

```json
{
  "name": "CPU and memory both high — <asset-type>",
  "enabled": false,
  "severity": "serious",
  "trigger": { "type": "composite", "kind": "asset", "op": "and", "forPolls": 3,
    "children": [
      { "type": "asset_metric", "metric": "cpuPct", "operator": ">", "threshold": 90 },
      { "type": "asset_metric", "metric": "memPct", "operator": ">", "threshold": 90 } ] },
  "scope": { "condition": { "op": "and", "children": [ { "field": "assetType", "operator": "equals", "value": "<asset-type>" } ] } },
  "reset": { "mode": "auto", "sustainPolls": 2 },
  "actions": [ { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"] } ]
}
```

- One hold for the whole tree, one alert per device. No severity bands, `clearThreshold` or
  `groupByAsset` on a composite. Composites do not take part in carve-out.

## 10. Fibre-channel CRC errors climbing on a SAN switch port

```json
{
  "name": "FC CRC errors — <fc-switch>",
  "enabled": false,
  "severity": "warning",
  "trigger": { "type": "asset_metric", "metric": "fcCrcErrorRate", "operator": ">", "threshold": 0,
               "forPolls": 3,
               "dimensionFilter": { "ifNamePattern": "fc" } },
  "scope": { "condition": { "op": "and", "children": [ { "field": "hostname", "operator": "equals", "value": "<fc-switch>" } ] } },
  "reset": { "mode": "auto", "sustainPolls": 5 },
  "actions": [ { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"] } ]
}
```

- `ifNamePattern` matches part of a name, so `"fc"` covers every FC port. Rule 159a: the rate is per MINUTE, and only **pinned** FC ports (ifType fibreChannel) on a switch
  whose CISCO-FC-FE-MIB is uploaded produce readings. Swap the metric for `fcInvalidTxWordRate`
  (optic / cable), `fcLinkFailureRate`, `fcSyncLossRate` or `fcSignalLossRate`. A counter cleared
  on the switch gives one tick with no reading, never a negative rate.

## 11. TLS certificate renewed (renewals only)

Tells you when a site's certificate was renewed, meaning the certificate a path check sees now
expires later than the last one it saw. Needs Polaris rule 85(c).

```json
{
  "name": "TLS certificate renewed",
  "enabled": false,
  "severity": "informational",
  "trigger": { "type": "event", "actionPattern": "path_check.tls_cert_changed",
               "detailsMatch": { "direction": "later" } },
  "scope": { "allAssets": true },
  "reset": { "mode": "timed", "afterSec": 86400 },
  "actions": [ { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"] } ]
}
```

- **To email the new certificate itself** instead of a notice, replace the notify with a script
  action that sends through Polaris (rule 190):
  `{ "type": "script", "scriptId": "<script-id>", "runOn": "server", "argsTemplate": "target={check.target}\nrule={rule}\nsource={event.resource}\ntime={time.local}\nsummary={event.message}", "email": { "channelIds": ["<email-channel-id>"], "addresses": ["<recipient@example.com>"] } }`
  (the `email` block takes the notify action's recipient fields — `recipientDeviceRegionLevels`,
  `recipientRoles`, `cc`, `bcc`, … — Polaris rule 190(a))
  — the script is `polaris-automation-scripts` recipe 8. `{check.target}` (Polaris rule 85(e))
  is the URL of the check that saw the renewal, so the one automation covers every check.
- **Why an `event` trigger:** `detailsMatch` filters on the Event's own `direction`. The
  Path Monitor change trigger (recipe 12) fires on renewals *and* on replacements.
- **The scope stays unconstrained.** The Polaris server's own runs write an Event naming the
  check, not a device, so a device filter would drop them (rule 46).
- **One notice per renewal per host.** Every agent host that runs the check sees the new
  certificate and writes its own Event. To hear once per site, run the check from the Polaris server
  only, or narrow the scope to one host.
- The timed reset clears the notice after a day. The alert is news, not a state that recovers.
- The email names the host and the check and gives both expiry dates (`{message}`).

## 12. TLS certificate changed (renewed or replaced) — Path Monitor

```json
{
  "name": "TLS certificate changed",
  "enabled": false,
  "severity": "warning",
  "trigger": { "type": "change", "changeType": "path_check_tls_cert_changed", "includeServer": true },
  "scope": { "allAssets": true },
  "reset": { "mode": "timed", "afterSec": 86400 },
  "actions": [ { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"] } ]
}
```

- This is the wizard's **Path Monitor → A check's TLS certificate changes (renewed or replaced)**.
  The pool is the scope ANDed with "Polaris Agent installed". `includeServer` adds the server's runs.
- The message says "renewed — expiry moved N days later" or "replaced — expiry moved N days
  EARLIER". To page only on the second case, use recipe 11 with `"direction": "earlier"`.

## 13. TLS certificate expires within 30 days, critical within 7

```json
{
  "name": "TLS certificate expiring",
  "enabled": false,
  "severity": "warning",
  "trigger": { "type": "asset_metric", "metric": "pathTlsDaysLeft", "operator": "<", "threshold": 30,
               "aggregation": "latest", "includeServer": true },
  "scope": { "allAssets": true },
  "reset": { "mode": "auto" },
  "severityBands": [ { "threshold": 7, "severity": "critical" } ],
  "actions": [ { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"],
                 "repeat": { "everyMin": 1440, "stopOn": "acknowledge" } } ]
}
```

- One alert per check (the `checkId` dimension). It clears on its own when the renewed certificate
  is seen, so pair it with recipe 11 to hear that it was renewed.
- HTTPS checks only. A check that cannot connect has no reading, so `pathOk` stays the outage alert.

## 14. Wireless channel busy for a sustained period (FortiAP)

```json
{
  "name": "Wireless channel busy",
  "enabled": false,
  "severity": "warning",
  "trigger": { "type": "asset_metric", "metric": "apChannelUtilPct", "operator": ">", "threshold": 70, "aggregation": "latest", "forPolls": 10 },
  "scope": { "condition": { "op": "and", "children": [ { "field": "assetType", "operator": "equals", "value": "access_point" } ] } },
  "reset": { "mode": "auto" },
  "actions": [ { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"] } ]
}
```

- One alert per radio, named "Radio 2 (5 GHz, ch 36)" (rule 204). `forPolls` counts the AP's
  CPU & memory polls, so 10 is about ten minutes at a 60-second interval. Narrow to one band
  with `"dimensionFilter": { "radioBand": "2.4GHz" }`.
- Readings exist only for FortiAPs whose CPU & memory stream is polled over REST API (through
  the controlling FortiGate or FortiManager). An SNMP-polled AP never fires.
- The email draws the radio's last hour: `{chart.radioUtil}` (utilization, with this rule's
  threshold and each severity band dashed) and `{chart.radioClients}` (connected clients).
  Both are in the default email, `{chart.trigger}` resolves to the utilization chart, and on
  this alert they replace the CPU, memory, response-time and packet-loss charts (rule 204(a)).
- A more specific automation (e.g. scoped to one AP model) carves this one out on the models
  it covers (rule 18), and the radio's utilization graph then draws only that model's
  thresholds. A `radioBand`-filtered rule is its own trigger signature, so this unfiltered
  one never carves it out.

## 15. Container image update available (Unraid / TrueNAS)

```json
{
  "name": "Container update available",
  "enabled": false,
  "severity": "informational",
  "trigger": { "type": "asset_state", "field": "containerUpdateAvailable", "operator": "==", "value": "true" },
  "scope": { "condition": { "op": "and", "children": [ { "field": "assetType", "operator": "equals", "value": "container" } ] } },
  "reset": { "mode": "auto" },
  "actions": [ { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"] } ]
}
```

- One alert per container while the platform offers a newer image: the **Update Available**
  badge on its asset page (rule 223). It clears on its own once the container is updated.
- The reading is refreshed by the integration's discovery run (its Auto-Discovery Interval,
  default 1 h on Unraid), so the alert arrives up to one interval after the platform notices.
  No `forPolls`: the flag does not flicker, and a hold would only add whole discovery intervals.
- Only **monitored** containers alert (rule 37). Turn on Auto-Monitor on the integration's
  Monitoring → Containers subtab, or monitor the ones that matter. Proxmox LXCs give no reading.

## 16. Container or VM stopped (Unraid / TrueNAS / Proxmox)

```json
{
  "name": "Workload stopped",
  "enabled": false,
  "severity": "warning",
  "trigger": { "type": "asset_state", "field": "workloadState", "operator": "==", "value": "stopped" },
  "scope": { "allAssets": true },
  "reset": { "mode": "auto" },
  "actions": [ { "type": "notify", "channelId": "<email-channel-id>", "addresses": ["<recipient@example.com>"] } ]
}
```

- `{"allAssets": true}` is safe here: anything that is not a VM or container gives **no
  reading** (rule 223), so only workloads can fire. Exited, shut off and crashed all read `stopped`.
- Discovery-refreshed, like recipe 15: up to one discovery interval late, and it stays open
  through the outage (it does not hand off to asset-down). For "page me the moment it stops
  answering", pair it with recipe 1 on containers.
- A container that is meant to be stopped will alert. Tag those and add
  `{ "field": "tag", "operator": "notHas", "value": "<tag>" }` (in a `condition` tree, with `"op": "and"`) to the scope, or narrow the scope
  to the containers that matter.

## Add-ons for any recipe

- **Never at night except critical:** `"quietTime": { "ignoreGlobal": true }` keeps a rule paging
  through every global quiet time. See [actions-escalation-repeat.md](actions-escalation-repeat.md#quiet-time)
  for a policy of its own.
- **Book a reboot overnight on memory pressure:** add
  `{ "type": "reboot", "when": "at", "at": "02:00", "addresses": ["<recipient@example.com>"], "minGapHours": 24 }`
  to `actions` of a `memPct > 90` rule (needs `assets:write`). It books, never sends one inline, and never
  runs from a test (rule 115). **A human must review any automation that reboots production equipment.**
- **Webhook to a ticketing system:**
  `{ "type": "api_call", "method": "POST", "url": "https://tickets.example.com/api/incidents", "headers": { "Authorization": "<typed into the wizard, never in chat>" }, "bodyTemplate": "{\"title\": \"{rule}: {asset}\", \"severity\": \"{severity}\"}", "timeoutSec": 15 }`.
  Headers are sealed and masked (rule 114). Export drops this action.
- **Run a script:** `{ "type": "script", "scriptId": "<script-id>", "runOn": "server", "argsTemplate": "{asset.ip} {severity}" }`
  (needs `automationScripts:write`). The args arrive as **one** argument. Write the script with
  **`polaris-automation-scripts`**.
